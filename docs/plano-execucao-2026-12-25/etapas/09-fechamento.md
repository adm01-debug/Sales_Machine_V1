# Fechamento — Documentos que precisam dizer a verdade e prestação de contas (E134 a E143)

> Parte do plano em `../PLANO_200_ETAPAS.md`. As seis primeiras etapas corrigem documentos que hoje afirmam coisas que o repositório desmente; as quatro últimas fecham o plano. E134 a E139 mexem em arquivos diferentes e podem andar em paralelo. As correções que dependem de uma onda (por exemplo, "o robô está agendado") só são escritas depois que a etapa correspondente fechou; até lá o documento diz "não agendado".

### E134 — Corrigir as regras vencidas do guia principal dos agentes

- **Rastreio:** AG-01 · AG-02 · AG-03 · AG-04 · AG-09
- **Onda / ordem:** Fechamento · depois de E003 · paralelizável com E135, E136, E137, E138, E139
- **Objetivo de negócio:** todo agente que abrir o repositório lê regras que valem hoje.
- **Tipo:** documentação (regras do dono) · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D02
- **Contexto mínimo:** `AGENTS.md` diz: repositório privado (L89), `.env` versionado (L59, L214), linha de base vermelha com 2.639 problemas de lint e 61 testes falhando (L68, L205), único workflow (L207) e "nunca escreva CI verde" (L105, L165). Em 31/12: repositório público, `.env` fora do Git (PR #16), CI da main verde com lint, tipos, testes e build, 7 workflows. O arquivo é vigiado por `.github/workflows/agents-md-guard.yml` e traz as regras do dono: a mudança precisa do sim dele.
- **Escopo — fazer:**
  1. Reescrever só as frases vencidas, com a data da verificação e a evidência (id da execução da CI, PR #16).
  2. Visibilidade do repositório: escrever o estado decidido em D02.
  3. Trocar "nunca escreva CI verde" por "CI verde é condição necessária; continue colando a evidência do que você rodou".
  4. Rodar o guard localmente (`node scripts/ci/check-agents-md-integrity.mjs`).
- **Escopo — NÃO fazer:** não mudar regra que continua valendo; não reorganizar o arquivo.
- **Arquivos/objetos esperados:** `AGENTS.md` (e os espelhos que o guard exigir)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `rg -n "2\.639|61 de 478|único workflow|\*\*privado\*\*" AGENTS.md` → 0 ocorrências
  - [ ] Guard das instruções verde na PR
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E135 — Corrigir os guias detalhados dos agentes

- **Rastreio:** AG-05 · AG-06 · AG-07 · AG-08 · AG-10 · AG-11 · AG-15 · AG-16 · AG-17
- **Onda / ordem:** Fechamento · depois de E003 e E005 · paralelizável com E134, E136, E137, E138, E139
- **Objetivo de negócio:** os guias de banco, CI, deploy e integrações param de mandar o agente desconfiar do que já foi resolvido e passam a registrar o que foi verificado.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** pontos vencidos ou em aberto: `github-ci.md` (privado; "um único workflow"; "CI verde não é critério"; status da Vercel "nasce vermelho"), `banco.md` ("40 tabelas + 2 views" — o arquivo de tipos tem 36 tabelas; estado ao vivo dos agendamentos e dos triggers `NÃO VERIFICADO`; "nenhum MCP alcança o banco"), `deploy-lovable.md` ("único workflow"; domínio e aliases `NÃO VERIFICADO`), `integracoes.md` (`.env` versionado), `mapa-repo.md` (pendência do `package-lock.json`), `regras-dominio.md:63` (aviso de IA como regra pendente).
- **Escopo — fazer:**
  1. Para cada ponto: trocar pelo fato verificado, com data e evidência (etapas E002, E005, E006–E008, E046, E086), ou manter `NÃO VERIFICADO` com o motivo atual.
  2. Itens que dependem de etapa ainda aberta (E073, E030) ficam com a frase atual e uma nota "ver etapa E0xx".
- **Escopo — NÃO fazer:** não tocar em `AGENTS.md` (E134); não descrever falha de segurança além do que os guias já dizem.
- **Arquivos/objetos esperados:** os 6 arquivos de `docs/agentes/`
- **Checklist de conclusão:**
  - [ ] `rg -n "único workflow|40 tabelas|versionado no git" docs/agentes` → 0 ocorrências
  - [ ] Cada `NÃO VERIFICADO` restante tem motivo, data da nova verificação ou a etapa que resolve
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E136 — Reconciliar a lista de pendências e o registro de decisões

- **Rastreio:** PC-01 · PC-02 · PC-03 · PC-09 · PC-16 · PC-17 · PC-20 · PC-27 · CH-01 · CH-02
- **Onda / ordem:** Fechamento · depois de E003 · paralelizável com E134, E135, E137, E138, E139
- **Objetivo de negócio:** a lista de pendências volta a ser confiável: o que está lá está aberto, o que foi resolvido saiu.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `.contexto-compartilhado/pendencias-conhecidas.md` (verificada em 08–09/11) ainda lista como abertas pendências que o repositório já resolveu — lint vermelho e 61 testes falhando (a CI da main está verde), `.env` versionado (saiu na PR #16) — e diz que a pré-visualização da Vercel falha em qualquer branch (reconferir com E006). Ela é a fonte principal deste plano.
- **Escopo — fazer:**
  1. Para cada item da lista: marcar "resolvido em <data> — evidência" ou manter aberto com o número da etapa deste plano que o trata.
  2. Acrescentar em `decisoes-recentes.md` uma entrada datada para cada decisão D01–D25 já respondida pelo dono.
  3. Repetir a reconciliação ao fim de cada onda (a etapa só fecha depois da última onda executada).
- **Escopo — NÃO fazer:** não apagar o histórico dos itens resolvidos (riscar e datar); não acrescentar pendência que não esteja na fonte ou no plano.
- **Arquivos/objetos esperados:** `.contexto-compartilhado/pendencias-conhecidas.md`, `.contexto-compartilhado/decisoes-recentes.md`
- **Checklist de conclusão:**
  - [ ] Todo item da lista tem "resolvido" com evidência ou "aberto — etapa E0xx"
  - [ ] Cabeçalho do arquivo com a data da nova verificação
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E137 — Corrigir os documentos de negócio

- **Rastreio:** RF-08 · RF-14 · RNF-01 · RNF-03 · RNF-07 · FL-A1 · FL-A4 · FL-C
- **Onda / ordem:** Fechamento · depois de E084 · paralelizável com E134, E135, E136, E138, E139
- **Objetivo de negócio:** requisitos e jornadas descrevem o que o sistema faz, não o que se esperava que fizesse.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** pontos a corrigir em `01-contexto-negocio/`: RF-08 ("fallback de canal social" marcado `[CONFIRMAR detalhes]`); RF-14 cita `validate_template_vars()`, que só existe numa migration não aplicada; RNF-01 diz que os robôs autenticam com a chave pública e que há anti-replay no banco; RNF-03 pergunta se a recuperação de travas órfãs está agendada; RNF-07 cita "478 testes, 61 falhas"; as jornadas A e C descrevem passos (identidade a partir do LUX, resposta → handoff, e-mail de confirmação) que o código ainda não executa.
- **Escopo — fazer:**
  1. RF-08: ler `isRcsFallbackError` e `isSocialChannel` no código e descrever o comportamento real, com `arquivo:linha`.
  2. RF-14, RNF-03: escrever o resultado da triagem de E084.
  3. RNF-01, jornadas A e C: marcar cada passo como "implementado (etapa E0xx, data)" ou "não implementado — etapa E0xx"; nunca descrever como pronto o que não está.
  4. RNF-07: trocar pelos números da última execução da CI (id registrado).
- **Escopo — NÃO fazer:** não definir metas (KPI, SLA) — são de D24; não criar histórias de usuário.
- **Arquivos/objetos esperados:** `01-contexto-negocio/02-requisitos-funcionais.md`, `03-requisitos-nao-funcionais.md`, `05-personas-e-jornadas.md`
- **Checklist de conclusão:**
  - [ ] `rg -n "61 falhas|CONFIRMAR detalhes|CONFIRMAR: está agendada" 01-contexto-negocio` → 0 ocorrências
  - [ ] Cada passo das jornadas A e C tem marca de estado com etapa
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E138 — Corrigir os documentos de arquitetura

- **Rastreio:** ARQ-01 · ARQ-08 · ARQ-09 · ARQ-10 · ARQ-12
- **Onda / ordem:** Fechamento · depois de E046 · paralelizável com E134, E135, E136, E137, E139
- **Objetivo de negócio:** quem lê a arquitetura sabe o que roda sozinho e o que não roda.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** pontos a corrigir em `02-arquitetura-engenharia/`: a tabela de robôs de `05-contratos-api.md:37` marca o robô de cadência como agendado a cada minuto (✅) sem que exista o agendamento; o webhook do SINGU é descrito como tratando "reply, status de envio"; `02-arquitetura-software.md:45` marca `[CONFIRMAR]` o comportamento quando a checagem de consentimento falha; a modelagem fala de validação de transição de estado; o ADR-0001 tem data `[CONFIRMAR]`.
- **Escopo — fazer:**
  1. Tabela de robôs: uma coluna "agendado em produção?" preenchida com o resultado de E046 (e atualizada quando E056/E058 fecharem).
  2. Consentimento: ler os 5 pontos de envio e escrever o que cada um faz quando a checagem dá erro, com `arquivo:linha`; remover o `[CONFIRMAR]`.
  3. Webhook do SINGU e validação de estado: descrever o estado real e apontar as etapas (E012–E014, E090–E091).
  4. ADR-0001: datar pelo histórico do Git do primeiro commit que removeu as funções duplicadas.
- **Escopo — NÃO fazer:** não redesenhar diagramas; não criar OpenAPI (D23).
- **Arquivos/objetos esperados:** `02-arquitetura-engenharia/02-arquitetura-software.md`, `03-modelagem-dados.md`, `05-contratos-api.md`, `adr/ADR-0001-tanstack-start-unica-fonte-de-endpoints.md`
- **Checklist de conclusão:**
  - [ ] `rg -n "CONFIRMAR implementação exata|Data original: ~2026-07 .\[CONFIRMAR\]" 02-arquitetura-engenharia` → 0 ocorrências
  - [ ] Tabela de robôs com a coluna nova e a data da verificação
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E139 — Datar os documentos históricos e corrigir o cartão do projeto

- **Rastreio:** AG-18 · QA-CRON · BM-01 · BM-03 · BM-04 · BM-05 · BM-07 · BM-08
- **Onda / ordem:** Fechamento · depois de E046 · paralelizável com E134, E135, E136, E137, E138
- **Objetivo de negócio:** relatórios antigos deixam de ser lidos como retrato de hoje.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `docs/benchmark-sales-machine.md` abre com "STATUS FINAL: 10/10 ✅" e `docs/qa-report-2026-07-22.md` afirma "1 job ativo (`sm-tick-cadence`)" e "13 tabelas"; ambos são de julho. Este plano mostra o que ficou por ligar em 4 dos 10 itens (presets, canais sociais, avaliação em CI, conversa de e-mail). `.hermes.md:8` diz "Visibilidade: privado".
- **Escopo — fazer:**
  1. Nota datada no topo dos dois relatórios: "documento histórico de julho/2026; estado atual em `docs/plano-execucao-2026-12-25/MATRIZ_RASTREABILIDADE.md`".
  2. `.hermes.md`: visibilidade conforme D02.
  3. Nova entrada em `00-governanca/04-changelog-prompts.md` registrando a execução deste plano.
- **Escopo — NÃO fazer:** não reescrever o conteúdo dos relatórios históricos.
- **Arquivos/objetos esperados:** `docs/benchmark-sales-machine.md`, `docs/qa-report-2026-07-22.md`, `.hermes.md`, `00-governanca/04-changelog-prompts.md`
- **Checklist de conclusão:**
  - [ ] `head -5` dos dois relatórios mostra a nota datada
  - [ ] `rg -n "Visibilidade" .hermes.md` mostra o estado decidido em D02
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E140 — Regenerar os índices e rodar os guardas do repositório

- **Rastreio:** AG-02 · CTX-01
- **Onda / ordem:** Fechamento · depois de E134, E135, E136, E137, E138 e E139
- **Objetivo de negócio:** os índices que os agentes consultam refletem os documentos corrigidos.
- **Tipo:** documentação/gerados · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o repositório tem gerador de índice de arquitetura (`python3 scripts/gerar-dump-arquitetura.py`), guard das instruções (`scripts/ci/check-agents-md-integrity.mjs`) e a rotina que publica a branch `contexto` a cada push na main.
- **Escopo — fazer:**
  1. Regenerar o `dump-arquitetura.json` e rodar o guard.
  2. Conferir que a rotina de contexto rodou verde no commit do merge e que a branch `contexto` tem data nova.
- **Escopo — NÃO fazer:** não editar arquivos gerados à mão; não cadastrar segredo para o retrato do banco (D15).
- **Arquivos/objetos esperados:** `.contexto-compartilhado/dump-arquitetura.json`
- **Checklist de conclusão:**
  - [ ] Guard das instruções verde (saída registrada)
  - [ ] CI da PR verde; PR mergeada na main
  - [ ] Execução da rotina de contexto com `conclusion: success` no commit do merge (id registrado)
- **Evidência a anexar no fechamento:** link da PR, id da execução.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E141 — Reconciliar o inventário: situação final de cada item

- **Rastreio:** todos os itens da matriz
- **Onda / ordem:** Fechamento · depois de E140
- **Objetivo de negócio:** uma tabela única dizendo, item por item, como terminou.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `MATRIZ_RASTREABILIDADE.md` lista os 164 itens da fonte com a situação de 31/12/2026.
- **Escopo — fazer:**
  1. Acrescentar à matriz a coluna "situação final" ∈ {resolvido (etapa, PR, data), não se aplica (evidência), aguardando decisão Dnn, bloqueado (motivo)}.
  2. Preencher a partir do `plano_200_etapas.csv` e das evidências de cada onda.
- **Escopo — NÃO fazer:** não marcar "resolvido" sem PR mergeada, deploy confirmado e comportamento verificado.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/MATRIZ_RASTREABILIDADE.md`
- **Checklist de conclusão:**
  - [ ] 164 linhas com "situação final" preenchida
  - [ ] Nenhuma linha "resolvido" sem link de PR ou de evidência
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E142 — Relatório final de cobertura para o dono

- **Rastreio:** todos os itens da matriz
- **Onda / ordem:** Fechamento · depois de E141
- **Objetivo de negócio:** o dono lê em uma página o que mudou no negócio e o que ficou esperando por ele.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** linguagem de negócio, sem jargão; números tirados da matriz reconciliada.
- **Escopo — fazer:**
  1. Uma página: itens resolvidos, não se aplica, aguardando decisão, bloqueados (contagens); o que cada onda mudou para o lead e para o operador; decisões D01–D25 ainda abertas, com a etapa que cada uma trava.
  2. Lista do que não pôde ser verificado e por quê.
- **Escopo — NÃO fazer:** não propor trabalho novo fora da fonte.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/RELATORIO_FINAL.md`
- **Checklist de conclusão:**
  - [ ] Contagens do relatório = contagens da matriz (script ou conferência registrada)
  - [ ] Toda decisão aberta listada com as etapas travadas
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E143 — Mini-auditoria dos itens tocados por este plano

- **Rastreio:** todos os itens marcados "resolvido" na matriz
- **Onda / ordem:** Fechamento · última etapa do plano · depois de E142
- **Objetivo de negócio:** confirmar, com olhos novos, que o que foi dado como resolvido continua resolvido.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** executada por um agente que não fechou as etapas auditadas, lendo código e banco, não o histórico de PRs.
- **Escopo — fazer:**
  1. Para cada item "resolvido": repetir o comando ou a consulta do checklist da etapa que o fechou, no HEAD e no banco de hoje.
  2. Registrar "confirma" ou "regrediu" (com a saída).
  3. Item que regrediu volta a "aberto" na matriz, com a etapa a reabrir.
- **Escopo — NÃO fazer:** não corrigir regressão aqui; não auditar o que este plano não tocou.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/mini-auditoria.md`
- **Checklist de conclusão:**
  - [ ] Uma linha por item "resolvido", com a saída do comando repetido
  - [ ] Regressões (se houver) reabertas na matriz
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
