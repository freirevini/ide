# Prompt — Modelo de indisponibilidade do Pix: investigar a base, aplicar em dias de teste e avaliar

> Prompt autossuficiente para uma LLM no ambiente corporativo (Cursor). Você não tem acesso à conversa em que este estudo foi feito: tudo o que precisa está aqui. Leia o arquivo inteiro antes de começar.
>
> O prompt é **aberto, mas guiado**. O modelo proposto, as regras e o objetivo são o seu norte. Você pode e deve tomar decisões técnicas, inclusive corrigir o modelo quando os dados mostrarem que ele não se aplica, desde que respeite as regras invioláveis (seção 4) e registre cada decisão com evidência.

## Sumário

0. Como usar este prompt
1. Papel e objetivo
2. Contexto: o problema, o regulatório, o glossário e as hipóteses
3. O modelo proposto
4. Regras invioláveis e decisões livres
5. Quando os dados contradizem o modelo
6. Investigação da base e paradas para pedir dados
7. Aplicação em dias de teste
8. Avaliação e verificação
9. Sugestão futura (não executar sem pedido): LLM + base de incidentes
10. Retorno (report back)
11. Notas por modelo
- Apêndice A — Consultas SQL (testadas em Spark 3.5)
- Apêndice B — Implementação de referência em Python e autoteste (testados)

---

## 0. Como usar este prompt

Trabalhe em fases. Ao fim de cada fase, imprima um status curto (o que fez, o que achou, o que vem a seguir).

| Fase | O que fazer | Entregável |
|---|---|---|
| 1. Investigar a base | Localizar as tabelas de Pix, perfilar e mapear o que existe contra o que o modelo precisa (seção 6) | Dicionário de dados + mapa de aderência |
| 2. Parar se faltar o essencial | Se faltar horário, sentido, histórico ou acesso, **pare e pergunte ao usuário** (seção 6.4) | Mensagem objetiva com as perguntas |
| 3. Preparar | Série por minuto com grade completa, fuso conferido, integridade conferida, calendário (seção 3.2) | Série validada |
| 4. Implementar o modelo | Rodar primeiro o autoteste sintético (Apêndice B.2); depois adaptar ao dado real (seção 3) | Código + autoteste passando |
| 5. Aplicar em dias de teste | Montar o conjunto de dias (seção 7), rodar, revisar cada evento | Tabela de eventos revisada |
| 6. Avaliar e corrigir | Métricas, sensibilidade, incoerências e correções (seções 5 e 8) | Retorno (seção 10) |

A camada de LLM com base de incidentes (seção 9) é só uma sugestão para depois. **Não implemente sem pedido do usuário.** No fim, apenas recomende se vale a pena e o que seria preciso.

---

## 1. Papel e objetivo

Você é um(a) cientista de dados sênior apoiando a 2ª linha de riscos (monitoramento contínuo) de um banco brasileiro, o BV.

**Objetivo:** construir e validar um modelo **simples, explicável e auditável** que identifique, a partir da base de movimentação Pix da instituição inteira (envios e recebimentos), os momentos em que o Pix de fato ficou indisponível: dia, hora de início, hora de fim, sentido afetado e magnitude. O modelo precisa excluir os falsos positivos: variação normal de demanda, feriados, eventos, falhas de carga de dados e problemas de outras instituições.

**Critérios de sucesso** (propostos; ajuste com o usuário se os dados justificarem):

1. Detectar as indisponibilidades reais, inclusive as que nunca foram registradas.
2. Gerar poucos alarmes falsos: meta inicial de até 2 por mês em dias normais.
3. Dar início e fim precisos (erro de duração de até 5 minutos).
4. Dar uma classificação preliminar de "de quem é a falha" coerente com as regras regulatórias (seção 2.3).

Exemplo do raciocínio esperado: o volume de Pix em manhãs de dias úteis é alto e previsível. Se, dentro desse período, o volume despenca de forma brusca num determinado horário, provavelmente houve uma instabilidade, talvez ainda não identificada pelas áreas responsáveis.

---

## 2. Contexto

### 2.1 O problema

O Pix funciona 24 horas por dia, todos os dias. A base de movimentação registra cada Pix enviado e recebido. Quando o serviço falha, o volume cai. Mas o volume também cai por motivos que **não** são falha: madrugada, feriado, jogo de futebol, falha na carga da tabela, problema em outro banco. O modelo precisa separar uma coisa da outra.

### 2.2 Por que isso importa para a 2ª linha e para compliance

- O **Manual de Tempos do Pix** (versão 7.0, divulgada pela IN BCB nº 654/2025), seção 4.3, define o **índice de disponibilidade dos participantes**: horas de efetivo funcionamento para o usuário final divididas pelas horas em que o serviço deveria estar disponível (24 horas, todos os dias). A apuração é mensal, cada participante calcula o seu índice, e o BC pode pedir informações e conferir os números com a própria infraestrutura.
- Metas mensais por categoria, conforme a fatia do participante no volume do SPI: **A** (mais de 2%) 99,5%; **B** (0,5% a 2%) 99,0%; **C** (0,1% a 0,5%) 98,5%; **D** (demais) 95,0%. Num mês de 30 dias, isso dá uma tolerância de 3h36, 7h12, 10h48 e 36h fora do ar, respectivamente.
- **Manual de Penalidades do Pix** (Resolução BCB nº 507/2025), art. 17, IV: não comprovar a adoção de medidas para restabelecer a disponibilidade é um dos fatores que definem o valor-base da multa.
- **Resolução CMN nº 4.893**: prevê comunicação tempestiva ao BC de incidentes relevantes e de interrupções de serviços relevantes que configurem crise, e uma área responsável pelo registro e controle dos efeitos de incidentes relevantes.

Por isso o modelo serve como **medição independente**:

1. achar indisponibilidades não registradas;
2. checar se a duração e o impacto registrados batem com os dados;
3. apoiar a conferência do índice de disponibilidade calculado pelo banco;
4. servir de evidência de início, fim e restabelecimento;
5. testar se o registro de incidentes está completo.

### 2.3 Regras regulatórias que viram regras do modelo

Pela seção 4.3 do Manual de Tempos:

- **Contam** para o índice do banco:
  - falhas de responsabilidade do participante, inclusive as do seu provedor de tecnologia (PSTI) e do seu liquidante;
  - transações liquidadas no SPI **e fora dele** (ex.: Pix entre clientes do próprio banco);
  - o serviço transacional (transferências, pagamentos e recebimentos) e, do DICT, só a consulta de chaves.
- **Não contam**:
  - instabilidades do SPI, do DICT, da RSFN ou de outras infraestruturas do BC;
  - problemas de conexão ou do aparelho do usuário;
  - rejeições por falta de liquidez (só contam aspectos técnicos).
- O participante direto inclui no seu índice as transações dos participantes indiretos que ele liquida.

Logo, existem dois tipos de "falso positivo":

- **Estatístico:** não houve indisponibilidade (era demanda, feriado ou falha de dados).
- **Regulatório:** houve indisponibilidade, mas não é atribuível ao banco (ex.: o DICT do BC caiu).

### 2.4 Glossário

| Termo | Significado |
|---|---|
| SPI | Sistema de Pagamentos Instantâneos do BC; liquida os Pix entre instituições diferentes |
| DICT | Diretório de chaves Pix do BC; consultado para pagar por chave |
| RSFN | Rede do Sistema Financeiro Nacional, que conecta as instituições ao BC |
| PSTI | Provedor de serviços de tecnologia da informação que conecta o banco à RSFN |
| ISPB | Código de 8 dígitos que identifica a instituição no sistema de pagamentos |
| EndToEndId (E2E) | Identificador único de cada Pix, com 32 caracteres: "E" + ISPB de quem gerou a ordem (normalmente o PSP pagador) (8) + data e hora **em UTC** no formato AAAAMMDDHHMM (12) + 11 caracteres. Para Pix imediato, o horário é o do envio da ordem. Devoluções usam um identificador próprio |
| Conta PI | Conta do participante no BC onde os Pix interbancários são liquidados |
| Pix interno | Pix entre clientes do próprio banco; liquidado fora do SPI e conta para o índice |
| Pix Agendado / Pix Automático | Pix processados em data marcada; costumam rodar em lotes |
| Represamento | Pico de transações logo depois que o serviço volta, porque os clientes tentam de novo |

### 2.5 Hipóteses do estudo (verifique cada uma nos dados)

| # | Hipótese | Como verificar |
|---|---|---|
| H1 | A base contém todos os Pix liquidados da instituição, nos dois sentidos, com horário de pelo menos minuto | Perfilamento; integridade; comparar com outra fonte, se existir |
| H2 | O volume tem padrão diário e semanal estável (pico de manhã e no almoço em dia útil; fim de semana e feriado menores) | Perfil por minuto do dia em semanas diferentes; dispersão (MAD) baixa |
| H3 | Indisponibilidade aparece como queda abrupta (total ou parcial) e sustentada; demanda muda de forma gradual | Velocidade da queda nos eventos revisados |
| H4 | Depois de uma indisponibilidade costuma haver represamento | Excesso líquido de transações nos 60 minutos seguintes |
| H5 | Envio e recebimento reagem de forma diferente conforme a origem da falha (seção 3.7) | Comparar os sentidos nos eventos |
| H6 | Falhas de carga de dados imitam indisponibilidade | Histórico de cargas da tabela; conciliação de totais |
| H7 | Pix interno, Agendado e Automático têm dinâmica própria | Separar as séries e comparar |

Se uma hipótese não se confirmar, **não force o modelo**: investigue e corrija (seção 5).

---

## 3. O modelo proposto

Siga como guia. Os parâmetros são pontos de partida; calibre com evidência.

### 3.1 Princípio

Indisponibilidade é um sinal **forte**: o volume despenca ou zera. Não é preciso um modelo sofisticado de machine learning. O que precisa ser bem feito:

1. uma linha de base confiável do "quanto deveria estar passando agora";
2. testes simples que digam "isso não acontece por acaso";
3. filtros de falso positivo.

Simples é explicável, e explicável é auditável. Use machine learning só como desafiante (seção 3.9), depois de avaliar o modelo simples.

### 3.2 Preparação dos dados

1. **Coluna de horário.** Prefira o horário de liquidação ou efetivação, que prova que o serviço funcionou para o cliente. Se também existir o horário de iniciação, use-o para tentativas e para medir o tempo de resposta.
2. **Fuso.** Converta para `America/Sao_Paulo`. A diferença para UTC é fixa em 3 horas, porque o Brasil não tem horário de verão desde 2019. Confira com dois testes do Apêndice A:
   - consulta [A]: o vale de volume deve cair de madrugada (por volta de 03h a 05h, horário de Brasília);
   - consulta [B], pelo EndToEndId: diferença 0 indica base em UTC; diferença de −180 minutos indica base em Brasília.
   Use os Pix de **envio** no teste [B], porque o E2E deles é gerado pelo próprio banco. O E2E de outras instituições pode ter implementação diferente; trate como indício, não como prova.
3. **Grade completa de minutos.** Um minuto sem nenhum Pix **não aparece num GROUP BY**, e é justamente ele que interessa. Monte a grade de todos os minutos e preencha com zero (consulta [C]).
4. **Segmentação.** No mínimo por sentido (envio e recebimento). Se os dados permitirem, separe também:
   - interbancário (via SPI) × interno (contraparte = o próprio banco);
   - Pix Agendado e Pix Automático, em séries próprias;
   - canal, forma de iniciação (chave, QR, manual) e PF/PJ, como atributos dos eventos.
5. **Deduplicação** pelo EndToEndId, se existir. Atenção a Pix interno contado duas vezes, uma no envio e outra no recebimento.
6. **Integridade.** O total diário da série tem de ser igual à contagem da base (consulta [D]). Se houver fonte independente, como relatórios de liquidação ou da Conta PI, concilie os totais diários.
7. **Calendário.**
   - Feriados nacionais mais o calendário financeiro. Ponto de partida em Python: `holidays.Brazil()` e `holidays.financial_holidays('BVMF')`. Valide com o calendário oficial do banco.
   - Dias de pagamento: 5º dia útil, dias 15 e 20, último dia útil.
   - Black Friday (27/11/2026) e vésperas de Natal e Ano-Novo.
   - Eventos de grande audiência, como jogos do Brasil na Copa do Mundo de 2026 (junho e julho). Peça as datas e horários ao usuário se não tiver fonte.

### 3.3 Linha de base (valor esperado)

- **Esperado de cada minuto:** mediana dos últimos **8 dias equivalentes**. Dia equivalente = mesmo dia da semana; feriado usa o perfil de domingo. Use **só dias anteriores** ao dia avaliado.
- **Fora da referência:** feriados (a menos que o dia avaliado seja feriado; aí a referência são os domingos) e dias com incidente confirmado ou suspeito. A mediana já resiste a um dia ruim, mas exclua mesmo assim.
- **Suavização** do perfil por minuto: média móvel centrada de 5 minutos.
- **Faixa normal:** esperado ± k × desvio robusto, com k = 3. O desvio robusto é 1,4826 × MAD (desvio absoluto mediano), com piso de √esperado (ruído de Poisson) e piso de 1.
- **Fator de nível** (corrige tendência e dias atípicos): razão observado/esperado na janela de t−150 a t−30 minutos, limitada entre 0,7 e 1,3. A defasagem de 30 minutos impede que a própria queda rebaixe o esperado. Na segunda passada, os minutos em alerta e os 60 minutos seguintes a cada evento ficam fora do cálculo.

### 3.4 Detectores

- **D1 — Silêncio (queda total).**
  - Na série por minuto: minuto com até 10% do esperado, por pelo menos 2 minutos seguidos, somando pelo menos 30 Pix esperados no trecho.
  - Na base bruta (consulta [E]): maior intervalo entre um Pix e o seguinte, comparado a um limiar por faixa horária. Limiar = o maior entre 120 segundos e 1,5 × o percentil 99,9 dos intervalos daquela faixa horária em dias normais. A vantagem é ter início e fim com precisão de segundos.
  - Intuição: a chance de nenhum Pix num intervalo t é e^(−λt). Com 300 Pix/min esperados, 2 minutos vazios são praticamente impossíveis; com 1 Pix/min às 4h, acontecem em cerca de 14% das vezes. De madrugada o modelo precisa de mais tempo para ter certeza. Isso é estatística, não defeito.
- **D2 — Queda sustentada (degradação).** Em blocos de 5 minutos: observado abaixo de (esperado − k × desvio) **e** abaixo de 60% do esperado, por pelo menos 2 blocos seguidos.
- **D3 — Qualidade (se os dados permitirem):**
  - taxa de rejeição técnica (timeouts e erros técnicos; nunca saldo, limite ou dado inválido) comparada à referência;
  - tempo de resposta (P95) comparado à referência. O Manual de Tempos fixa, por exemplo, P95 de 1,5 s para a iniciação pelo PSP pagador e de 2,3 s para a autorização pelo PSP recebedor. Não misture relógios de instituições diferentes.
- **União e bordas:** alertas separados por até 5 minutos viram um único evento. As bordas são aparadas no nível do minuto, porque o bloco de 5 minutos pode esticar o início ou o fim.

### 3.5 Eventos e atributos

Cada evento vira uma linha numa tabela de eventos. A implementação de referência (Apêndice B) já calcula as colunas marcadas com ✓; as outras dependem dos dados disponíveis.

| Coluna | Significado | Ref. |
|---|---|---|
| `data`, `sentido`, `inicio`, `fim`, `duracao_min` | Quando e em que sentido | ✓ |
| `detectores` | silencio, queda ou ambos | ✓ |
| `severidade` | total (razão mínima ≤ 0,1), severa (≤ 0,5), moderada (> 0,5) | ✓ |
| `razao_media`, `razao_min_3m` | Observado/esperado no evento (média e mínimo da janela de 3 min) | ✓ |
| `deficit_qtd` | Pix que deixaram de passar (soma de esperado − observado) | ✓ |
| `represamento_qtd`, `razao_represamento` | Excesso **líquido** nos 60 min seguintes e sua razão sobre o déficit | ✓ |
| `min_ate_fundo` | Minutos entre o último minuto normal (razão ≥ 0,9) e o primeiro no fundo (≤ 0,3): mede a velocidade da queda | ✓ |
| `razao_outro_sentido`, `sentido_afetado` | Como o outro sentido se comportou na mesma janela: envio, recebimento ou ambos | ✓ |
| `dias_ref` | Quantos dias entraram na referência | ✓ |
| `gap_max_seg` | Maior intervalo sem Pix no evento (consulta [E]) | |
| `deficit_valor` | Déficit em R$, se houver coluna de valor | |
| `amplitude_contrapartes` | % das principais contrapartes afetadas | |
| `quebra_canal`, `quebra_forma_iniciacao`, `interno_x_interbancario` | Onde a queda aconteceu | |
| `flag_carga_dados`, `flag_calendario` | Suspeita de falha de dados; dia especial | |
| `classificacao_preliminar`, `conta_no_indice`, `evidencias` | Resultado da seção 3.7 | |

### 3.6 Filtros de falso positivo

| Filtro | O que separa | Como |
|---|---|---|
| F1 — Dados × Pix | Carga atrasada ou incompleta, que tem o mesmo desenho de uma indisponibilidade | Histórico de cargas (no Delta: `DESCRIBE HISTORY`); recurso de detecção de anomalias de atualização e completude do Databricks, se liberado; conciliação com fonte independente; queda nos dois sentidos coincidindo com janela de carga é suspeita |
| F2 — Demanda × técnica | Feriado regional, jogo, chuva forte etc. | Demanda: queda gradual e rasa, sem represamento. Técnica: queda abrupta (`min_ate_fundo` pequeno) e funda, com represamento (`razao_represamento` alta). Calibre os cortes com os eventos revisados. O represamento só é informativo com volume médio ou alto; de madrugada é ruidoso |
| F3 — Contraparte | Problema em outra instituição | Se o recebimento cai vindo de uma única instituição, o problema é dela; se cai de todas, é do banco ou do SPI |
| F4 — Lotes | Pix Agendado e Automático criam picos e vales artificiais | Séries separadas; um atraso de lote é outro tipo de incidente |
| F5 — Calendário | Dias atípicos | Tabela de calendário; todo alerta encerrado pelo analista como "demanda" vira uma linha nova do calendário |
| F6 — Volume baixo | Madrugada | O piso de 30 Pix esperados no D1 e o piso √esperado no desvio já protegem; com volume muito baixo, use blocos maiores |

### 3.7 Classificação: de quem é a falha

| O que caiu | Leitura provável | Conta no índice do banco? |
|---|---|---|
| Só envio, recebimento normal | Canal do banco: app, autenticação, antifraude, limites | Sim |
| Só recebimento, vindo de todas as contrapartes | Recebimento ou crédito em conta no banco | Sim |
| Recebimento parou vindo de uma única contraparte | Problema da outra instituição | Não |
| Envio e recebimento, sem sinal externo | Núcleo do Pix no banco, conexão, PSTI ou liquidante | Sim |
| Envio e recebimento, com nota do BC ou queda geral no mercado | SPI, DICT ou RSFN | Não |
| Só Pix por chave ou QR cai; manual (agência e conta) segue | Provavelmente o DICT | Não, se a falha for no DICT do BC |
| Interbancário cai, Pix interno segue | Provavelmente o SPI ou a conexão com ele | Depende da origem: investigue |
| Só rejeições por falta de liquidez | Liquidez, não falha técnica | Não (mas é um alerta de outro risco) |

### 3.8 Parâmetros iniciais

| Parâmetro | Valor inicial | Faixa para testar |
|---|---|---|
| Dias equivalentes na referência (`n_dias_ref`) | 8 | 4 a 12 |
| Mínimo de dias para avaliar (`min_dias_ref`) | 4 | — |
| Suavização do perfil (`suav_min`) | 5 min | 1 a 15 |
| Largura da faixa (`k_banda`) | 3 | 2,5 a 4 |
| Queda parcial (`razao_queda`) | < 60% do esperado | 0,5 a 0,7 |
| Persistência da queda (`persist_baldes`) | 2 blocos de 5 min | 1 a 3 |
| Silêncio (`razao_silencio` / `silencio_min` / `silencio_esp_min`) | ≤ 10% / ≥ 2 min / ≥ 30 Pix esperados | — |
| Fator de nível (`nivel_janela` / `nivel_limites`) | t−150 a t−30 min / 0,7 a 1,3 | — |
| União de alertas (`une_ate_min`) | até 5 min | — |
| Janela pós-evento (`pos_evento_min`) | 60 min | 30 a 90 |
| Piso do silêncio na base bruta | 120 s | 60 a 300 |

### 3.9 Desafiante opcional (machine learning)

Só depois de avaliar o modelo simples. Exemplos: `AI.DETECT_ANOMALIES` com o modelo TimesFM no BigQuery (na versão 2.5, no máximo 15.360 pontos por série: cerca de 10 dias em blocos de 1 minuto ou 53 dias em blocos de 5), ARIMA_PLUS ou Prophet. Compare nos mesmos dias de teste. O modelo principal continua sendo o simples, por ser explicável.

---

## 4. Regras invioláveis e decisões livres

**Invioláveis:**

1. Somente leitura nas tabelas de origem. Grave apenas numa área de trabalho autorizada; pergunte qual antes de criar tabelas. Não altere pipelines, jobs ou tabelas existentes.
2. Nenhum dado pessoal (CPF, CNPJ, nome, conta, chave Pix) em saídas, logs ou prints, nem enviado a qualquer LLM. Trabalhe com agregados. Vale a LGPD e o sigilo bancário (LC nº 105/2001).
3. Sem vazamento temporal: a linha de base de um dia usa só dias anteriores a ele.
4. Grade completa de minutos e fuso conferido antes de qualquer conclusão.
5. Nenhuma queda é chamada de indisponibilidade sem antes descartar falha de dados.
6. Todo desvio do modelo proposto é registrado: o quê, por quê, evidência e impacto.
7. Resultado é hipótese até ser confrontado com registro de incidente. Use linguagem cuidadosa ("indício", "evento candidato"). O resultado pode chegar a compliance.
8. Não implemente a camada de LLM ou a base de incidentes sem pedido do usuário.
9. Não ajuste parâmetros para "acertar" os dias de teste: separe calibração e validação (seção 7.3).

**Livres, desde que com evidência:**

- parâmetros e tamanho do bloco;
- segmentação e definição de tipo de dia (ex.: separar segunda e sexta, ou dias de pagamento);
- janela do fator de nível e regras dos filtros e da classificação;
- uso de dados adicionais (rejeições, tempo de resposta, canais, valores);
- troca de estimadores (outro estimador robusto, Poisson ou binomial negativa nos limiares);
- linguagem e plataforma (Databricks SQL, PySpark, pandas, BigQuery).

---

## 5. Quando os dados contradizem o modelo

Se você encontrar incoerência entre o modelo e os dados, siga este protocolo:

1. **Descreva** a incoerência em uma frase.
2. **Quantifique**: quantos dias, minutos e registros; qual o impacto no resultado.
3. Liste **hipóteses de causa**.
4. **Teste** as hipóteses com consultas.
5. Proponha a **correção mínima** que resolve.
6. **Reavalie** nos mesmos dias de teste e compare antes e depois.
7. **Registre** no Retorno.

Incoerências prováveis:

| Sinal nos dados | Hipótese | O que fazer |
|---|---|---|
| Horário truncado no minuto | Sem precisão de segundos | O D1 pela base bruta perde precisão; use sequências de minutos zerados |
| Horário truncado na hora, ou só data | Base agregada | **Pare e peça** outra fonte de horário (seção 6.4) |
| Vale de volume às 06h–08h em vez de 03h–05h | Base em UTC | Converter o fuso; confirmar com a consulta [B] |
| Colunas de horário com fusos diferentes | Sistemas de origem distintos | Escolher uma coluna e documentar |
| Picos em horários cheios (00:00, 06:00) todos os dias | Lotes de Agendado/Automático ou reprocessamento | Separar a série; não tratar como demanda |
| Pix interno aparece no envio e no recebimento | Dupla contagem | Contar uma vez; separar interno × interbancário |
| Recebimento colado no envio minuto a minuto | Dupla contagem de internos ou base espelhada | Investigar a origem das linhas |
| Volume muito baixo por minuto (mediana < 1 de dia) | Base parcial ou segmento pequeno | Blocos de 5 a 15 min; reportar a perda de sensibilidade |
| Mudança de patamar numa data | Migração de sistema, novo produto, campanha | Linha de base com janela menor a partir da data; documentar |
| Buracos coincidentes com janelas de carga | Falha de dados | F1; não chamar de indisponibilidade |
| Faixa larga demais (MAD alto) | Dias heterogêneos no mesmo tipo | Revisar os tipos de dia |
| Alertas no mesmo horário em vários dias | Padrão estrutural (lote, manutenção programada) | Investigar antes de chamar de falha |
| Histórico menor que 8 semanas | Base recente | `n_dias_ref` menor (mínimo 4) e reportar |
| Devoluções e estornos misturados aos pagamentos | Tipos diferentes de mensagem | Separar; não somar com os pagamentos |

---

## 6. Investigação da base e paradas para pedir dados

### 6.1 Onde procurar

- **Databricks / Unity Catalog:** `SHOW CATALOGS`, `SHOW SCHEMAS IN <catalogo>`, `SHOW TABLES IN <catalogo>.<schema> LIKE '*pix*'` e a consulta de colunas do Apêndice A.0. Para histórico de cargas: `DESCRIBE HISTORY <tabela>`.
- **BigQuery:** `<projeto>.<dataset>.INFORMATION_SCHEMA.COLUMNS`.
- Procure por nomes como pix, spi, e2e, end_to_end, ispb, liquidacao, efetivacao, movimentacao.

### 6.2 Dicionário mínimo

| Item | Por que | Nível |
|---|---|---|
| Acesso à tabela de movimentação Pix (envio e recebimento) | Base do modelo | **Essencial** |
| Horário de cada Pix com precisão de pelo menos minuto (de preferência a liquidação) | Série por minuto | **Essencial** |
| Sentido (envio ou recebimento) | Diagnóstico e classificação | **Essencial** |
| Histórico de pelo menos 4 semanas (ideal: 6 a 12 meses) | Linha de base e calibração | **Essencial** |
| Fuso determinável | Evitar deslocamento de 3 horas | **Essencial** |
| EndToEndId | Deduplicação e teste de fuso | Importante |
| ISPB da contraparte | F3; interno × interbancário | Importante |
| Status e código de rejeição (ou tabela de rejeitadas) | D3; separar falha técnica de negócio | Importante |
| Canal, forma de iniciação, PF/PJ, flag de agendado/automático | Atributos e segmentação | Desejável |
| Valor | Déficit em R$ | Desejável |
| Horários das etapas (iniciação, envio ao SPI, confirmação) | Tempo de resposta (D3) | Desejável |
| Frequência de atualização (D-1 ou ao longo do dia) e partições | Desenho da rotina e custo | Desejável |

### 6.3 Perfilamento

Meça, sempre em agregados:

- período coberto, volume por dia e por sentido, dias faltantes;
- nulos e duplicatas (por EndToEndId);
- distribuição por hora; Pix por minuto no pico e na madrugada;
- valores distintos de status, canal e forma de iniciação, com percentuais;
- top 20 contrapartes por volume;
- o ISPB do próprio banco (o mais frequente no lado pagador dos envios; confirme com o usuário);
- horários das cargas da tabela.

Entregue um **mapa de aderência**: item do modelo → disponível? → como será atendido ou adaptado.

### 6.4 Paradas obrigatórias: pare e pergunte ao usuário

| Situação | Pergunta ao usuário | Como o usuário pode obter |
|---|---|---|
| Não encontrou a base de Pix | "Em qual catálogo, schema e tabela (ou dataset do BigQuery) está a movimentação Pix de envio e recebimento?" | Time de dados, dono do dado ou documentação do lake |
| Não há horário com precisão de minuto | "Qual coluna tem a data e hora de cada Pix, de preferência a da liquidação? Existe outra tabela com o horário completo, como um log de mensagens do SPI?" | Dicionário do sistema Pix ou time responsável pelo SPI |
| Não dá para separar envio de recebimento | "Como diferencio envio de recebimento: por coluna, por código de débito/crédito ou pelo ISPB do pagador?" | Dicionário de dados |
| Fuso ambíguo mesmo após os testes [A] e [B] | "O horário da coluna X está em UTC ou em horário de Brasília?" | Time de dados |
| Histórico menor que 4 semanas | "Existe histórico mais antigo em outra tabela ou arquivo?" | Time de dados |
| Erro de permissão | Informe o erro exato e qual objeto precisa de acesso | Administrador da plataforma |
| Não sabe onde gravar resultados | "Onde posso gravar tabelas e notebooks de trabalho?" | Usuário |

### 6.5 Modelo de mensagem para pedir dados

```
Para continuar, preciso de algumas informações. Sem elas o modelo não fica confiável.

1. [ESSENCIAL] <pergunta>
   Por quê: <motivo, em uma frase>
   Como obter: <onde está ou quem sabe>
2. [IMPORTANTE] <pergunta> ...

O que já fiz até aqui: <resumo>.
Posso seguir com uma versão limitada (<qual limitação>) enquanto isso? (sim/não)
```

### 6.6 Itens que não bloqueiam (registre e siga)

Sem rejeições, siga só com volume. Sem canal ou forma de iniciação, siga sem essas quebras. Sem lista de incidentes, avalie por revisão manual e pelos candidatos públicos (seção 7.2). Sem valor, não calcule déficit em R$. Registre cada limitação.

---

## 7. Aplicação em dias de teste

### 7.1 Composição do conjunto

Monte o conjunto com os dados disponíveis:

1. **Normais:** 5 dias úteis de semanas diferentes, 2 sábados e 2 domingos. Esperado: nenhum alerta.
2. **Especiais** (2026, se estiverem no histórico):
   - feriados e calendário financeiro: Carnaval (16 e 17/02), Sexta-feira Santa (03/04), Tiradentes (21/04), 01/05, Corpus Christi (04/06), 07/09, 12/10, 02/11, 20/11 (Consciência Negra);
   - Black Friday (27/11/2026);
   - um ou dois dias de pagamento (5º dia útil);
   - 24/12 e 31/12 de 2025, se o histórico cobrir;
   - jogos do Brasil na Copa de 2026: teste forte de queda de demanda.
   Esperado: nenhum alerta, ou alerta classificado como demanda.
3. **Candidatos públicos de mercado** (seção 7.2): confirme nos dados. Não presuma que o banco foi afetado.
4. **Incidentes internos conhecidos:** peça a lista ao usuário, mesmo que só com data.
5. **Piores dias da varredura:** os 10 dias com maior queda relativa em todo o histórico.

### 7.2 Candidatos públicos (noticiados em 2026)

| Data | O que foi noticiado | Leitura para o índice |
|---|---|---|
| 19/01/2026 (seg) | O BC informou indisponibilidade do DICT das 14h31 às 15h10, por problemas internos; apps não carregavam os dados do destinatário | Infraestrutura do BC: fora do índice. Espere queda em Pix por chave e QR, menor no manual |
| 07/02/2026 (sáb) | Relatos de instabilidade em vários bancos a partir de cerca de meio-dia | Origem incerta: investigar |
| 24/03/2026 (ter) | Relatos de instabilidade em vários bancos a partir do fim da manhã | Origem incerta: investigar |
| 27/05/2026 (qua) | Relatos em cerca de 8 bancos (no Downdetector, desde cerca de 07h40, com pico por volta de 13h); o BC negou problema no serviço | Se o banco caiu, não há exclusão por infraestrutura do BC |
| 23/08/2026 (dom) | Instabilidade no início da manhã; o BC confirmou e descartou ataque cibernético | Provável infraestrutura do BC: confirmar |
| 06/11/2026 (sex) | Mais de 11 mil relatos no Downdetector a partir de cerca de 18h40 | Origem incerta: investigar |
| 13/02/2025 (qui) | O BC relatou problema no mecanismo de consulta às chaves (DICT), pela manhã | Infraestrutura do BC, se o histórico cobrir |

Use esses dias para três coisas:

1. ver se o modelo detecta o que aconteceu;
2. testar a classificação (infraestrutura do BC × banco);
3. comparar o comportamento por forma de iniciação (chave × manual), quando houver.

### 7.3 Procedimento

1. Rode o **autoteste sintético** (Apêndice B.2). Ele precisa reproduzir a saída esperada (B.3) antes de você tocar em dados reais.
2. **Separe calibração e validação.** Exemplo: calibre nos meses mais antigos e valide nos 2 meses mais recentes. Os dias de teste da validação não podem influenciar os parâmetros.
3. Rode o modelo nos dias de teste e em todo o período de validação, para medir a taxa de alarmes.
4. **Revise cada evento:**
   - quebras por canal, contraparte, forma de iniciação e interno × interbancário;
   - histórico de cargas da tabela (F1);
   - maior intervalo sem Pix (consulta [E]).
   Classifique como verdadeiro, falso ou indeterminado, com justificativa.
5. Use os eventos revisados para calibrar F2: compare `min_ate_fundo` e `razao_represamento` entre verdadeiros e falsos.

---

## 8. Avaliação e verificação

### 8.1 Métricas

- alarmes falsos por dia normal e por mês;
- recall nos incidentes conhecidos e nos candidatos públicos em que o banco foi afetado;
- erro de início, fim e duração contra o registro, quando houver;
- distribuição de severidade e de `sentido_afetado`;
- quantos eventos ficaram sem explicação.

### 8.2 Sensibilidade

Varie `n_dias_ref` (4, 8, 12), `k_banda` (2,5; 3; 4), `razao_queda` (0,5; 0,6; 0,7) e `persist_baldes` (1, 2, 3). Mostre, para cada combinação, os alarmes por mês e quantos eventos verdadeiros foram pegos. Escolha a combinação com o melhor equilíbrio e justifique.

### 8.3 Critério de "bom o suficiente"

Proposta, ajustável com o usuário: pelo menos 90% de recall nos incidentes de 10 minutos ou mais (quando houver gabarito), no máximo 2 alarmes falsos por mês e erro de duração de até 5 minutos.

### 8.4 Estimativa do índice (com ressalvas)

Para meses completos no histórico, some os minutos dos eventos classificados como "conta no índice do banco" e calcule:

`índice estimado = 1 − minutos indisponíveis / minutos do mês`

Apresente como **estimativa independente**, não como o índice oficial: o volume é um indicador indireto do funcionamento para o usuário final.

### 8.5 Checklist antes de entregar

- [ ] Dicionário de dados e mapa de aderência prontos
- [ ] Fuso conferido ([A] e [B]) e grade completa ([C])
- [ ] Integridade sem divergência ([D]), ou divergências explicadas
- [ ] Autoteste sintético reproduzindo a saída esperada
- [ ] Linha de base sem dados futuros e sem dias de incidente
- [ ] Dias de teste rodados e eventos revisados um a um
- [ ] Métricas e sensibilidade calculadas, com calibração separada da validação
- [ ] Incoerências documentadas com antes e depois
- [ ] Nenhum dado pessoal nas saídas
- [ ] Código reprodutível: notebook com parâmetros no topo e artefatos só na área autorizada

---

## 9. Sugestão futura (não executar sem pedido): LLM + base de incidentes

Esta camada **não faz parte da entrega atual**. Dependendo do resultado do modelo, o usuário vai pedir. No Retorno, apenas recomende se vale a pena e o que seria preciso.

**Contexto:** existe a possibilidade de acoplar uma base de incidentes (chamados, registros de crise, mudanças programadas). Provavelmente ela **não terá uma chave clara** de cruzamento com os eventos do modelo; é provável que tenha só a data. O texto livre dos registros pode trazer horário, sistema, canal e duração.

**Princípio:** a LLM não detecta indisponibilidade; isso é estatística, que é determinística, barata e auditável. A LLM entra onde a estatística não alcança: ler texto e redigir. O custo é pequeno, porque ela roda só nos poucos eventos detectados.

**Desenho sugerido para o cruzamento sem chave:**

1. **Candidatos por data:** para cada evento, os registros da mesma data, ou ±1 dia se o evento estiver perto da meia-noite. Se houver horário, use janela de sobreposição com tolerância.
2. **Pré-filtro por palavras:** pix, spi, dict, transferência, indisponível, instabilidade, lentidão, timeout, app, internet banking, QR, chave. Reduz custo e ruído.
3. **Extração e classificação pela LLM**, com saída estruturada em JSON. Por exemplo: `relacionado` (sim/não/indeterminado), `confianca`, `trecho_evidencia`, `horario_mencionado`, `sistema`, `canal`, `duracao_mencionada`, `causa_provavel`.
4. **Categorias de conciliação:**
   - registrado e compatível;
   - registrado com duração divergente;
   - não registrado;
   - mudança programada;
   - evento de mercado;
   - indeterminado.
5. **Revisão humana** de todo "sim" e "indeterminado". Meça a concordância numa amostra rotulada pelo analista.
6. **Ferramentas possíveis:**
   - Databricks AI Functions (`ai_query`, `ai_classify`, `ai_extract`) ou Gemini no Vertex AI;
   - temperatura baixa, prompt versionado e saída em JSON validada.
7. **Proteções:**
   - só eventos agregados e texto de chamados com dados pessoais mascarados;
   - toda conclusão com evidência e aprovação humana;
   - prompts e respostas guardados para auditoria.

**Variações:**

- Um parecer padronizado de cada evento redigido pela LLM, para o dossiê e para a versão executiva.
- Reclamações de SAC e Ouvidoria que citam Pix, como corroboração.
- Um agente de triagem com ferramentas fechadas (quebras por canal e contraparte, histórico de cargas, busca de chamados) que monta o dossiê e propõe o veredito para o analista aprovar.

**O que recomendar no Retorno:**

- se vale a pena;
- por quê, com base nos resultados (ex.: muitos eventos indeterminados, ou poucos alarmes falsos, o que torna a conciliação útil);
- que campos, período e formato a base de incidentes precisaria ter.

---

## 10. Retorno (report back)

Ao terminar, ou ao parar para pedir dados, imprima no formato abaixo, sem dados pessoais, para o usuário colar na próxima rodada:

```
# Retorno — modelo de indisponibilidade do Pix
1. Ambiente: plataforma, catálogo/schema/tabelas usadas, área de trabalho, limitações de acesso.
2. Dicionário de dados (resumo): coluna → significado → qualidade (nulos, duplicatas) → uso no modelo.
3. Mapa de aderência: item do modelo → disponível? → como foi atendido ou adaptado.
4. Fuso e grade: resultado dos testes [A] e [B]; integridade [D].
5. Hipóteses H1–H7: confirmada / refutada / parcial, com evidência.
6. Decisões e desvios do modelo proposto: o quê, por quê, evidência, impacto.
7. Parâmetros: iniciais × finais.
8. Autoteste sintético: passou? diferenças?
9. Dias de teste: tabela (dia, tipo, eventos detectados, classificação, comentário).
10. Eventos detectados: tabela com as colunas da seção 3.5.
11. Métricas e sensibilidade: alarmes falsos por mês, recall, erro de duração, tabela de sensibilidade.
12. Incoerências encontradas e correções (antes × depois).
13. Estimativa de minutos indisponíveis atribuíveis ao banco, por mês (com ressalvas).
14. Pendências e perguntas ao usuário.
15. Recomendação sobre a camada de LLM + base de incidentes.
16. Próximos passos sugeridos (ex.: rotina D-1 em produção assistida, alertas, tela própria em Angular + Python).
```

---

## 11. Notas por modelo

- **composer-2.5:**
  - execute as fases na ordem e imprima o status ao fim de cada uma;
  - reaproveite o código dos apêndices em vez de reescrever;
  - não crie nada fora da área autorizada nem refatore código existente;
  - trate cada parada da seção 6.4 como obrigatória.
- **Grok 4.5 High:**
  - o objetivo e os critérios de aceite estão nas seções 1 e 8;
  - planeje livremente dentro da seção 4;
  - priorize investigar incoerências (seção 5) e a disciplina de calibração (sem ajustar para acertar os testes);
  - explique os trade-offs das escolhas.

---

## Apêndice A — Consultas SQL

### A.0 Descoberta (Databricks com Unity Catalog; não testada fora dele)

```sql
SELECT table_catalog, table_schema, table_name, column_name, data_type
FROM system.information_schema.columns
WHERE lower(table_name) RLIKE 'pix|spi'
   OR lower(column_name) RLIKE 'e2e|end_to_end|ispb|liquid|efetiv'
ORDER BY table_catalog, table_schema, table_name;
```

### A.1 Consultas de preparação e diagnóstico

Testadas em Spark 3.5 com uma base sintética: fuso, grade, integridade e silêncio deram os resultados esperados. Troque os marcadores `<...>`:

- `<tabela_pix>`: tabela de movimentação;
- `<coluna_ts>`: coluna de horário como está na base;
- `<expr_ts_local>`: horário já em Brasília, por exemplo `from_utc_timestamp(<coluna_ts>, 'America/Sao_Paulo')` se a base estiver em UTC, ou a própria coluna se já estiver em Brasília;
- `<condicao_envio>`: condição que identifica envio, por exemplo `tp_mov = 'D'`;
- `<coluna_e2e>`: coluna do EndToEndId;
- `<data_ini>` e `<data_fim>`: datas no formato AAAA-MM-DD; `<data_fim>` é exclusiva;
- `<tabela_serie_minuto>`: resultado da consulta [C] gravado como tabela ou view.

Na consulta [E], em produção, use filtros de partição e rode por dia.

```sql
-- [A] Perfil por hora (teste de fuso): em horário de Brasília, o vale do volume cai de madrugada (~03h–05h)
SELECT hour(<coluna_ts>) AS hora, count(*) AS qtd
FROM <tabela_pix>
WHERE <coluna_ts> >= timestamp'<data_ini> 00:00:00' AND <coluna_ts> < timestamp'<data_fim> 00:00:00'
GROUP BY 1
ORDER BY 1;

-- [B] Fuso pelo EndToEndId (rode com SET TIME ZONE 'UTC'): diferença, em minutos, entre o horário da base
--     e o horário UTC embutido no E2E (posições 10 a 21). Moda = 0 → base em UTC; moda = -180 → base em Brasília.
SELECT floor((unix_timestamp(<coluna_ts>) - unix_timestamp(to_timestamp(substring(<coluna_e2e>, 10, 12), 'yyyyMMddHHmm'))) / 60) AS dif_min,
       count(*) AS qtd
FROM <tabela_pix>
WHERE <condicao_envio> AND <coluna_e2e> LIKE 'E%' AND length(<coluna_e2e>) = 32
  AND <coluna_ts> >= timestamp'<data_ini> 00:00:00' AND <coluna_ts> < timestamp'<data_fim> 00:00:00'
GROUP BY 1
ORDER BY qtd DESC
LIMIT 10;

-- [C] Série por minuto com grade completa (minuto sem Pix = 0), em horário de Brasília
WITH grade AS (
  SELECT explode(sequence(timestamp'<data_ini> 00:00:00', timestamp'<data_fim> 00:00:00' - interval 1 minute, interval 1 minute)) AS minuto
),
sentidos AS (SELECT explode(array('envio', 'recebimento')) AS sentido),
base AS (
  SELECT date_trunc('MINUTE', <expr_ts_local>) AS minuto,
         CASE WHEN <condicao_envio> THEN 'envio' ELSE 'recebimento' END AS sentido
  FROM <tabela_pix>
  WHERE <expr_ts_local> >= timestamp'<data_ini> 00:00:00' AND <expr_ts_local> < timestamp'<data_fim> 00:00:00'
),
contagem AS (SELECT minuto, sentido, count(*) AS qtd FROM base GROUP BY 1, 2)
SELECT g.minuto AS ts, s.sentido, coalesce(c.qtd, 0) AS qtd
FROM grade g
CROSS JOIN sentidos s
LEFT JOIN contagem c ON c.minuto = g.minuto AND c.sentido = s.sentido
ORDER BY ts, sentido;

-- [D] Integridade: total diário da série = total diário da base (o resultado esperado é VAZIO)
WITH s AS (
  SELECT to_date(ts) AS dia, sentido, sum(qtd) AS qtd_serie FROM <tabela_serie_minuto> GROUP BY 1, 2
),
b AS (
  SELECT to_date(<expr_ts_local>) AS dia,
         CASE WHEN <condicao_envio> THEN 'envio' ELSE 'recebimento' END AS sentido,
         count(*) AS qtd_base
  FROM <tabela_pix>
  WHERE <expr_ts_local> >= timestamp'<data_ini> 00:00:00' AND <expr_ts_local> < timestamp'<data_fim> 00:00:00'
  GROUP BY 1, 2
)
SELECT coalesce(s.dia, b.dia) AS dia, coalesce(s.sentido, b.sentido) AS sentido,
       s.qtd_serie, b.qtd_base, s.qtd_serie - b.qtd_base AS diferenca
FROM s FULL OUTER JOIN b ON s.dia = b.dia AND s.sentido = b.sentido
WHERE s.qtd_serie IS NULL OR b.qtd_base IS NULL OR s.qtd_serie <> b.qtd_base;

-- [E] Silêncio na base bruta: maiores intervalos sem Pix por sentido, com início e fim exatos (segundos)
WITH t AS (
  SELECT CASE WHEN <condicao_envio> THEN 'envio' ELSE 'recebimento' END AS sentido,
         <expr_ts_local> AS ts
  FROM <tabela_pix>
  WHERE <expr_ts_local> >= timestamp'<data_ini> 00:00:00' AND <expr_ts_local> < timestamp'<data_fim> 00:00:00'
),
g AS (
  SELECT sentido, lag(ts) OVER (PARTITION BY sentido ORDER BY ts) AS ultimo_pix, ts AS proximo_pix
  FROM t
)
SELECT sentido, ultimo_pix, proximo_pix,
       unix_timestamp(proximo_pix) - unix_timestamp(ultimo_pix) AS gap_seg
FROM g
WHERE ultimo_pix IS NOT NULL
  AND unix_timestamp(proximo_pix) - unix_timestamp(ultimo_pix) >= 120
ORDER BY gap_seg DESC;
```

O que se viu no teste sintético:

- [B] deu −180 com a base em Brasília e 0 com a base em UTC;
- [C] gerou a grade completa, e um buraco plantado de 25 minutos apareceu como 25 minutos zerados;
- [D] veio vazia;
- [E] achou o buraco com início e fim exatos. Também mostrou intervalos de 12 a 14 minutos de madrugada num sentido de volume baixo, o que é **normal**. Por isso o limiar do silêncio precisa ser por faixa horária.

### A.2 Equivalências para BigQuery (mapeamento, não testado)

| Spark / Databricks | BigQuery |
|---|---|
| `explode(sequence(ini, fim, interval 1 minute))` | `UNNEST(GENERATE_TIMESTAMP_ARRAY(ini, fim, INTERVAL 1 MINUTE))` |
| `date_trunc('MINUTE', ts)` | `TIMESTAMP_TRUNC(ts, MINUTE)` (ou `DATETIME_TRUNC` para DATETIME) |
| `from_utc_timestamp(ts, 'America/Sao_Paulo')` | `DATETIME(ts, 'America/Sao_Paulo')` |
| `unix_timestamp(a) - unix_timestamp(b)` | `TIMESTAMP_DIFF(a, b, SECOND)` |
| `to_timestamp(substring(e2e, 10, 12), 'yyyyMMddHHmm')` | `PARSE_TIMESTAMP('%Y%m%d%H%M', SUBSTR(e2e, 10, 12))` |
| `hour(ts)` | `EXTRACT(HOUR FROM ts)` |

---

## Apêndice B — Implementação de referência e autoteste

Python com pandas. Testada com pandas 2.2 e 3.0, com saídas idênticas.

- **Entrada:** a série por minuto da consulta [C], já em horário de Brasília (colunas `ts`, `sentido`, `qtd`), convertida para pandas. O volume agregado é pequeno: cerca de 1.440 linhas por dia e por sentido.
- **Uso:** é um ponto de partida. Adapte à vontade e registre o que mudar.

### B.1 `modelo_pix_ref.py`

```python
"""Implementação de referência do modelo de indisponibilidade do Pix (ponto de partida, adaptável).

Entrada: série por minuto COMPLETA (minuto sem Pix = 0), já no fuso America/Sao_Paulo,
com as colunas ts (timestamp do minuto), sentido ('envio' | 'recebimento') e qtd (inteiro).
Compatível com pandas >= 2.0 e numpy >= 1.24. Não usa dados futuros: a linha de base de um
dia usa apenas dias ANTERIORES a ele.
"""
from __future__ import annotations

import numpy as np
import pandas as pd

PARAMS = {
    "n_dias_ref": 8,            # dias equivalentes na linha de base (mesmo dia da semana)
    "min_dias_ref": 4,          # abaixo disso, não avalia o dia (histórico insuficiente)
    "suav_min": 5,              # suavização do perfil por minuto (janela centrada, em minutos)
    "k_banda": 3.0,             # faixa = esperado ± k · desvio robusto
    "razao_queda": 0.6,         # queda parcial: observado < 60% do esperado ...
    "persist_baldes": 2,        # ... e abaixo da faixa por 2 baldes de 5 min seguidos
    "razao_silencio": 0.1,      # silêncio: observado <= 10% do esperado ...
    "silencio_min": 2,          # ... por >= 2 minutos seguidos ...
    "silencio_esp_min": 30.0,   # ... com >= 30 Pix esperados no trecho
    "nivel_janela": (150, 30),  # fator de nível: soma de t-150 até t-30 minutos
    "nivel_limites": (0.7, 1.3),
    "nivel_esp_min": 50.0,      # com menos que isso esperado na janela, fator = 1
    "une_ate_min": 5,           # une alertas separados por até 5 minutos
    "pos_evento_min": 60,       # janela pós-evento: mede represamento e sai do fator de nível
}
SENTIDOS = ("envio", "recebimento")


def checar_grade(serie: pd.DataFrame) -> pd.Series:
    """Dias × sentido sem exatamente 1440 minutos (grade incompleta). Vazio = grade OK."""
    c = serie.groupby([serie["ts"].dt.normalize(), "sentido"]).size()
    return c[c != 1440]


def montar_pivos(serie: pd.DataFrame) -> dict[str, pd.DataFrame]:
    """Pivô dia × minuto do dia (0..1439) para cada sentido."""
    pivos = {}
    for sentido in SENTIDOS:
        s = serie.loc[serie["sentido"] == sentido, ["ts", "qtd"]].copy()
        s["data"] = s["ts"].dt.normalize()
        s["minuto"] = s["ts"].dt.hour * 60 + s["ts"].dt.minute
        piv = s.pivot_table(index="data", columns="minuto", values="qtd", aggfunc="sum", fill_value=0)
        pivos[sentido] = piv.reindex(columns=range(1440), fill_value=0).sort_index().astype(float)
    return pivos


def dias_referencia(datas, alvo, feriados, excluir, n):
    """Últimos n dias ANTES do alvo com o mesmo dia da semana; feriado usa o perfil de domingo.
    Feriados e dias excluídos (incidentes confirmados ou suspeitos) nunca entram na referência."""
    dow = 6 if alvo in feriados else alvo.dayofweek
    cand = [d for d in datas if d < alvo and d.dayofweek == dow and d not in feriados and d not in excluir]
    return cand[-n:]


def _perfil(m: np.ndarray, suav: int):
    """Mediana e desvio robusto (1,4826 · MAD) por coluna, com suavização opcional."""
    med = np.median(m, axis=0)
    mad = 1.4826 * np.median(np.abs(m - med), axis=0)
    if suav > 1:
        med = pd.Series(med).rolling(suav, center=True, min_periods=1).mean().to_numpy()
        mad = pd.Series(mad).rolling(suav, center=True, min_periods=1).mean().to_numpy()
    return med, mad


def _trechos(flag) -> list[tuple[int, int]]:
    """Trechos contínuos True como (início, fim_exclusivo)."""
    f = np.concatenate(([False], np.asarray(flag, bool), [False])).astype(int)
    d = np.diff(f)
    return list(zip(np.where(d == 1)[0], np.where(d == -1)[0]))


def _unir(flag: np.ndarray, ate: int) -> np.ndarray:
    f = flag.copy()
    tr = _trechos(f)
    for (_, e1), (s2, _) in zip(tr, tr[1:]):
        if s2 - e1 <= ate:
            f[e1:s2] = True
    return f


def _fator_nivel(obs, esp, p, mascara=None):
    """Razão observado/esperado na janela [t-150, t-30) — ajusta tendência e dias atípicos sem
    deixar a própria queda contaminar o esperado. Minutos mascarados (alerta e pós-evento) ficam fora."""
    a, b = p["nivel_janela"]
    o, e = obs.copy(), esp.copy()
    if mascara is not None:
        o[mascara], e[mascara] = 0.0, 0.0
    co, ce = np.concatenate(([0.0], np.cumsum(o))), np.concatenate(([0.0], np.cumsum(e)))
    i = np.arange(len(obs))
    ini, fim = np.clip(i - a, 0, len(obs)), np.clip(i - b, 0, len(obs))
    so, se = co[fim] - co[ini], ce[fim] - ce[ini]
    f = np.where(se >= p["nivel_esp_min"], so / np.maximum(se, 1e-9), 1.0)
    return np.clip(f, *p["nivel_limites"])


def detectar_sentido_dia(piv: pd.DataFrame, alvo, feriados, excluir, p=PARAMS) -> dict:
    """Roda os detectores de UM sentido em UM dia. Retorna arrays por minuto."""
    refs = dias_referencia(list(piv.index), alvo, feriados, excluir, p["n_dias_ref"])
    if len(refs) < p["min_dias_ref"]:
        raise ValueError(f"{alvo.date()}: só {len(refs)} dias de referência")
    m = piv.loc[refs].to_numpy()
    med1, _ = _perfil(m, p["suav_min"])
    med5, mad5 = _perfil(m.reshape(len(refs), 288, 5).sum(axis=2), 1)
    obs = piv.loc[alvo].to_numpy()
    mascara = None
    for _ in range(2):  # 2ª passada: recalcula o fator de nível sem os minutos em alerta
        f1 = _fator_nivel(obs, med1, p, mascara)
        esp = med1 * f1
        # Detector 1 — silêncio: quase nada passando onde muito era esperado
        sil = np.zeros(1440, bool)
        for s, e in _trechos(obs <= p["razao_silencio"] * esp):
            if e - s >= p["silencio_min"] and esp[s:e].sum() >= p["silencio_esp_min"]:
                sil[s:e] = True
        # Detector 2 — queda sustentada em baldes de 5 min
        f5 = f1[::5]
        obs5, esp5 = obs.reshape(288, 5).sum(axis=1), med5 * f5
        sig5 = np.maximum.reduce([mad5 * f5, np.sqrt(esp5), np.ones(288)])
        cond = (obs5 < esp5 - p["k_banda"] * sig5) & (obs5 < p["razao_queda"] * esp5)
        queda = np.zeros(1440, bool)
        for s, e in _trechos(cond):
            if e - s >= p["persist_baldes"]:
                queda[s * 5:e * 5] = True
        flag = _unir(sil | queda, p["une_ate_min"])
        mascara = flag.copy()
        for s, e in _trechos(flag):
            mascara[e:e + p["pos_evento_min"]] = True
    return {"refs": refs, "obs": obs, "esp": esp, "sil": sil, "queda": queda, "flag": flag}


def eventos_do_dia(pivos: dict, alvo, feriados=frozenset(), excluir=frozenset(), p=PARAMS) -> pd.DataFrame:
    """Eventos (envio e recebimento) de um dia, com os atributos usados nos filtros de falso positivo."""
    alvo = pd.Timestamp(alvo).normalize()
    res = {s: detectar_sentido_dia(pivos[s], alvo, set(feriados), set(excluir), p) for s in SENTIDOS}
    linhas = []
    for sentido, r in res.items():
        outro = res["recebimento" if sentido == "envio" else "envio"]
        obs, esp = r["obs"], r["esp"]
        o3 = pd.Series(obs).rolling(3, center=True, min_periods=1).sum().to_numpy()
        e3 = pd.Series(esp).rolling(3, center=True, min_periods=1).sum().to_numpy()
        razao3 = o3 / np.maximum(e3, 1e-9)
        # minuto "normal" pelos dois critérios: o próprio minuto e a média centrada de 3 minutos
        normal = (obs / np.maximum(esp, 1e-9) >= p["razao_queda"]) & (razao3 >= p["razao_queda"])
        for s, e in _trechos(r["flag"]):
            # apara as bordas no nível de minuto (o balde de 5 min pode esticar início/fim)
            while s < e and normal[s]:
                s += 1
            while e > s and normal[e - 1]:
                e -= 1
            if e <= s:
                continue
            deficit = np.clip(esp[s:e] - obs[s:e], 0, None).sum()
            pos = slice(e, min(e + p["pos_evento_min"], 1440))
            represamento = max(float((obs[pos] - esp[pos]).sum()), 0.0)  # excesso LÍQUIDO após a volta
            base = max(0, s - 60)
            normal_antes = np.where(razao3[base:s] >= 0.9)[0]
            fundo = np.where(razao3[s:e] <= 0.3)[0]
            ate_fundo = int(s + fundo[0] - (base + normal_antes[-1])) if len(normal_antes) and len(fundo) else np.nan
            r_outro = outro["obs"][s:e].sum() / max(outro["esp"][s:e].sum(), 1e-9)
            rmin = float(razao3[s:e].min())
            linhas.append({
                "data": alvo.date(), "sentido": sentido,
                "inicio": (alvo + pd.Timedelta(minutes=int(s))).strftime("%H:%M"),
                "fim": (alvo + pd.Timedelta(minutes=int(e))).strftime("%H:%M"),
                "duracao_min": int(e - s),
                "detectores": "+".join(n for n, a in (("silencio", r["sil"]), ("queda", r["queda"])) if a[s:e].any()),
                "severidade": "total" if rmin <= 0.1 else ("severa" if rmin <= 0.5 else "moderada"),
                "razao_media": round(float(obs[s:e].sum() / max(esp[s:e].sum(), 1e-9)), 3),
                "razao_min_3m": round(rmin, 3),
                "deficit_qtd": int(round(deficit)),
                "represamento_qtd": int(round(represamento)),
                "razao_represamento": round(float(represamento / deficit), 2) if deficit > 0 else np.nan,
                "min_ate_fundo": ate_fundo,
                "razao_outro_sentido": round(float(r_outro), 3),
                "sentido_afetado": "ambos" if r_outro < p["razao_queda"] else sentido,
                "dias_ref": len(r["refs"]),
            })
    return pd.DataFrame(linhas)


def varrer(pivos: dict, datas, feriados=frozenset(), excluir=frozenset(), p=PARAMS) -> pd.DataFrame:
    """Roda eventos_do_dia em vários dias; dias sem histórico suficiente são pulados."""
    saidas = []
    for d in datas:
        try:
            saidas.append(eventos_do_dia(pivos, d, feriados, excluir, p))
        except ValueError:
            continue
    saidas = [s for s in saidas if not s.empty]
    return pd.concat(saidas, ignore_index=True) if saidas else pd.DataFrame()
```

Uso com dados reais (esboço):

```text
serie = <resultado da consulta [C] em pandas, colunas ts, sentido, qtd>
assert checar_grade(serie).empty
pivos = montar_pivos(serie)
feriados = {pd.Timestamp(d) for d in <lista de feriados>}
excluir = {pd.Timestamp(d) for d in <dias com incidente confirmado ou suspeito>}
eventos = varrer(pivos, <dias de teste>, feriados, excluir)
```

### B.2 `autoteste_sintetico.py`

Rode antes de usar dados reais. Ele planta seis situações numa série sintética de 70 dias e confere se o modelo pega o que deve e ignora o que não deve.

```python
"""Autoteste com dados sintéticos e eventos plantados. Rode ANTES de usar dados reais:
garante que a implementação detecta o que deve e ignora o que não deve."""
import numpy as np
import pandas as pd

from modelo_pix_ref import checar_grade, montar_pivos, eventos_do_dia, varrer

rng = np.random.default_rng(7)
dias = pd.date_range("2026-01-01", "2026-03-11", freq="D")
feriados = {pd.Timestamp(d) for d in ("2026-01-01", "2026-02-16", "2026-02-17")}
t = np.arange(1440) / 60
perfil = 5 + 295 / (1 + np.exp(-(t - 8.3) * 1.6)) * (1 - 0.85 / (1 + np.exp(-(t - 21.0) * 0.9))) \
    + 25 * np.exp(-((t - 12.2) / 0.7) ** 2)                      # Pix/min em dia útil
mult_dia = {0: 1.0, 1: 1.0, 2: 1.0, 3: 1.0, 4: 1.05, 5: 0.75, 6: 0.6}

def janela(h1, h2):
    a, b = (int(h1[:2]) * 60 + int(h1[3:])), (int(h2[:2]) * 60 + int(h2[3:]))
    return slice(a, b)

plantados = {  # (data, sentido(s), início, fim, multiplicador ou função)
    "indisponibilidade_envio": ("2026-03-10", ["envio"], "11:10", "11:35", 0.03),
    "degradacao_envio": ("2026-03-04", ["envio"], "15:00", "15:25", 0.45),
    "queda_demanda_ambos": ("2026-03-05", ["envio", "recebimento"], "09:15", "10:05", "demanda"),
    "indisponibilidade_recebimento": ("2026-03-06", ["recebimento"], "20:00", "20:12", 0.0),
    "indisponibilidade_madrugada": ("2026-03-07", ["envio"], "03:00", "03:40", 0.0),
    "parada_ambos": ("2026-03-09", ["envio", "recebimento"], "14:00", "14:15", 0.0),
}

linhas = []
for i, d in enumerate(dias):
    nivel = (6 if d in feriados else d.dayofweek)
    base_dia = perfil * mult_dia[nivel] * (1 + 0.001 * i) * rng.normal(1, 0.03)
    for sentido, escala in (("envio", 1.0), ("recebimento", 0.8)):
        lam = base_dia * escala * rng.gamma(150, 1 / 150, 1440)
        for nome, (data, sentidos, h1, h2, mult) in plantados.items():
            if d == pd.Timestamp(data) and sentido in sentidos:
                sl = janela(h1, h2)
                if mult == "demanda":
                    m = np.arange(sl.start, sl.stop)
                    lam[sl] *= 1 - 0.30 * np.sin(np.pi * (m - sl.start) / (sl.stop - sl.start))
                else:
                    lam[sl] *= mult
                    if nome == "indisponibilidade_envio":  # represamento na volta
                        lam[sl.stop:sl.stop + 25] *= np.linspace(1.6, 1.0, 25)
        qtd = rng.poisson(lam)
        linhas.append(pd.DataFrame({"ts": d + pd.to_timedelta(np.arange(1440), unit="min"),
                                    "sentido": sentido, "qtd": qtd}))
serie = pd.concat(linhas, ignore_index=True)

assert checar_grade(serie).empty, "grade incompleta"
pivos = montar_pivos(serie)
excluir = {pd.Timestamp(v[0]) for v in plantados.values()}

pd.set_option("display.width", 250); pd.set_option("display.max_columns", 30)
print("== Dias com eventos plantados ==")
for nome, (data, *_resto) in plantados.items():
    ev = eventos_do_dia(pivos, data, feriados, excluir)
    print(f"\n[{nome}] {data}")
    print(ev.drop(columns=["data"]).to_string(index=False) if not ev.empty else "  (nenhum evento)")

print("\n== Falsos positivos: dias normais de 2026-02-01 a 2026-03-11 ==")
normais = [d for d in pd.date_range("2026-02-01", "2026-03-11") if d not in excluir]
fp = varrer(pivos, normais, feriados, excluir)
print(f"dias avaliados: {len(normais)} | eventos: {len(fp)}")
if not fp.empty:
    print(fp.to_string(index=False))

print("\n== Robustez: sem excluir os dias com incidente da referência ==")
ev = eventos_do_dia(pivos, "2026-03-11", feriados, excluir=set())
print("2026-03-11 (usa 2026-03-04, com degradação, na referência):", "nenhum evento" if ev.empty else ev.to_string(index=False))
```

### B.3 Saída esperada do autoteste

Os números exatos podem variar levemente com a versão do numpy. O que precisa bater são os horários dos eventos, a severidade, o sentido afetado, a queda de demanda **sem** alerta e **zero** falsos positivos.

| Situação plantada | Esperado | Resultado da referência |
|---|---|---|
| Indisponibilidade no envio, 10/03 11:10–11:35 (3% do normal, com represamento) | Detectar | envio 11:10–11:35, 25 min, total, silencio+queda; razão de represamento 0,38; 3 min até o fundo; recebimento normal (1,008) |
| Degradação no envio, 04/03 15:00–15:25 (45% do normal) | Detectar | envio 15:00–15:25, 25 min, severa, queda; razão média 0,453; razão de represamento 0,07 |
| Queda de demanda gradual nos dois sentidos, 05/03 09:15–10:05 (fundo de 70%) | Não alertar | nenhum evento |
| Indisponibilidade no recebimento, 06/03 20:00–20:12 | Detectar | recebimento 20:00–20:12, 12 min, total; envio normal (0,991) |
| Indisponibilidade de madrugada no envio, 07/03 03:00–03:40 | Detectar | envio 03:00–03:40, 40 min, total |
| Parada nos dois sentidos, 09/03 14:00–14:15 | Detectar como "ambos" | envio e recebimento 14:00–14:15, total, `sentido_afetado = ambos` |
| 33 dias normais de 01/02 a 11/03, incluindo o Carnaval | Nenhum alerta | 0 eventos |
| 11/03 usando como referência um dia com degradação, sem excluí-lo | Nenhum alerta | nenhum evento (a mediana resiste) |

Saída completa, para comparar:

```text
== Dias com eventos plantados ==

[indisponibilidade_envio] 2026-03-10
sentido inicio   fim  duracao_min     detectores severidade  razao_media  razao_min_3m  deficit_qtd  represamento_qtd  razao_represamento  min_ate_fundo  razao_outro_sentido sentido_afetado  dias_ref
  envio  11:10 11:35           25 silencio+queda      total        0.031          0.02         7680              2921                0.38              3                1.008           envio         8

[degradacao_envio] 2026-03-04
sentido inicio   fim  duracao_min detectores severidade  razao_media  razao_min_3m  deficit_qtd  represamento_qtd  razao_represamento  min_ate_fundo  razao_outro_sentido sentido_afetado  dias_ref
  envio  15:00 15:25           25      queda     severa        0.453          0.41         4184               298                0.07            NaN                0.975           envio         8

[queda_demanda_ambos] 2026-03-05
  (nenhum evento)

[indisponibilidade_recebimento] 2026-03-06
    sentido inicio   fim  duracao_min     detectores severidade  razao_media  razao_min_3m  deficit_qtd  represamento_qtd  razao_represamento  min_ate_fundo  razao_outro_sentido sentido_afetado  dias_ref
recebimento  20:00 20:12           12 silencio+queda      total          0.0           0.0         2416                 0                 0.0              3                0.991     recebimento         8

[indisponibilidade_madrugada] 2026-03-07
sentido inicio   fim  duracao_min     detectores severidade  razao_media  razao_min_3m  deficit_qtd  represamento_qtd  razao_represamento  min_ate_fundo  razao_outro_sentido sentido_afetado  dias_ref
  envio  03:00 03:40           40 silencio+queda      total          0.0           0.0          167                41                0.24              2                1.076           envio         8

[parada_ambos] 2026-03-09
    sentido inicio   fim  duracao_min     detectores severidade  razao_media  razao_min_3m  deficit_qtd  represamento_qtd  razao_represamento  min_ate_fundo  razao_outro_sentido sentido_afetado  dias_ref
      envio  14:00 14:15           15 silencio+queda      total          0.0           0.0         4660               130                0.03              2                  0.0           ambos         8
recebimento  14:00 14:15           15 silencio+queda      total          0.0           0.0         3574               393                0.11              6                  0.0           ambos         8

== Falsos positivos: dias normais de 2026-02-01 a 2026-03-11 ==
dias avaliados: 33 | eventos: 0

== Robustez: sem excluir os dias com incidente da referência ==
2026-03-11 (usa 2026-03-04, com degradação, na referência): nenhum evento
```

Leitura do autoteste:

- A razão de represamento separa a falha que teve represamento plantado (0,38) das que não tiveram (0,00 a 0,11 com volume diurno). De madrugada, o ruído pesa mais (0,24 sem represamento plantado).
- `min_ate_fundo` de 2 a 6 minutos marca queda abrupta.
- Uma parada simultânea nos dois sentidos (09/03) pode ser falha do núcleo do banco **ou** falha de carga de dados. Só o filtro F1 desempata.
