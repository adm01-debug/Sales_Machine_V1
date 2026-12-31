# Onda 6 — Qualidade do agente e conversa de e-mail (E115 a E120)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Duas frentes independentes: a avaliação automática do agente de IA e a continuidade da conversa por e-mail.

### E115 — Verificar se a suíte de avaliação do agente já rodou alguma vez

- **Rastreio:** BM-OP2 · RF-31
- **Onda / ordem:** Onda 6 · depois de E005 · paralelizável com E119
- **Objetivo de negócio:** saber se existe alguma medida de qualidade das mensagens do agente antes de aumentar o volume.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o benchmark fechou o item 9 pedindo, como passo operacional, "popular `agent_eval_cases` com ~10 casos e rodar a suíte em `/evals`". A fonte diz que há 10 casos semeados. Se a suíte já foi executada é `⚠ não verificado`.
- **Escopo — fazer:**
  1. `select count(*) from agent_eval_cases`.
  2. `select count(*), min(created_at), max(created_at) from agent_eval_runs` e a taxa de acerto da última execução.
  3. Registrar se os casos ainda representam o produto (lista dos títulos, sem dado de lead).
- **Escopo — NÃO fazer:** não rodar a suíte aqui (consome o agente); não alterar casos.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-6-evals.md`
- **Checklist de conclusão:**
  - [ ] Saída das duas consultas registrada
  - [ ] Resposta registrada: "já rodou em <data>, acerto X%" ou "nunca rodou"
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E116 — Rotina de avaliação do agente no GitHub Actions (manual e semanal)

- **Rastreio:** PC-12 · BM-09 · ARQ-07
- **Onda / ordem:** Onda 6 · depois de E115
- **Objetivo de negócio:** a qualidade do agente passa a ser medida toda semana, com histórico.
- **Tipo:** CI (workflow novo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D14
- **Contexto mínimo:** a suíte existe como ação de servidor (em `src/lib/orchestrator.functions.ts`) acionada pela tela `/evals`; nenhum workflow a executa. Workflow novo é mudança de perímetro pelas regras do repositório (PR aberta + dono). Cada execução chama o agente de verdade e tem custo de uso.
- **Escopo — fazer:**
  1. Extrair a lógica da suíte para um módulo que rode fora da tela (script), sem mudar o comportamento da tela.
  2. Workflow novo com `workflow_dispatch` e agenda semanal (conforme D14), permissões mínimas, ações fixadas por SHA, sem eco de segredo.
  3. A rotina grava o resultado em `agent_eval_runs` e falha se o acerto cair abaixo do limite definido em D14.
  4. PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não rodar em toda PR (custo); não tornar o resultado obrigatório para merge sem D14.
- **Arquivos/objetos esperados:** `.github/workflows/agent-evals.yml`; `scripts/evals/run.mjs` (`⚠ confirmar` nome)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando), com frequência e limite de acerto
  - [ ] Checks da PR verdes (incluindo a revisão de dependências/workflows existente)
  - [ ] Teste da tela `/evals` continua passando na CI
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da aprovação.
- **Rollback:** reverter a PR (o workflow some).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E117 — Cadastrar as credenciais da rotina de avaliação

- **Rastreio:** PC-12
- **Onda / ordem:** Onda 6 · depois de E116
- **Objetivo de negócio:** a rotina consegue falar com o agente e gravar o resultado.
- **Tipo:** segredo/configuração (CI) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D14
- **Contexto mínimo:** a rotina precisa do endereço e da credencial do FATOR X e de um jeito de gravar em `agent_eval_runs`. O repositório é público (D02): segredo do Actions não vai para PR de fork, mas a decisão é do dono.
- **Escopo — fazer:**
  1. Listar os nomes necessários (definidos em E116) e levar ao dono.
  2. Cadastro feito pelo dono, ou pelo agente via API de segredos sem ver o valor.
- **Escopo — NÃO fazer:** não usar a chave mestra do banco na rotina se houver alternativa de menor privilégio; não registrar valores.
- **Arquivos/objetos esperados:** segredos do Actions (só nomes)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Lista de nomes de segredos do Actions contém os nomes de E116
  - [ ] Nenhum valor em arquivo, log ou comentário
- **Evidência a anexar no fechamento:** lista de nomes.
- **Rollback:** apagar os segredos do Actions.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E118 — Confirmar a primeira execução da avaliação automática

- **Rastreio:** PC-12 · BM-09 · BM-OP2 · ARQ-07
- **Onda / ordem:** Onda 6 · depois de E117
- **Objetivo de negócio:** primeira nota de qualidade do agente registrada por rotina.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** disparo manual pelo `workflow_dispatch`.
- **Escopo — fazer:**
  1. Disparar a rotina e conferir a conclusão.
  2. `select created_at, <colunas de resultado> from agent_eval_runs order by created_at desc limit 1`.
  3. Conferir no log da execução que nenhum segredo foi impresso.
- **Escopo — NÃO fazer:** não ajustar casos para "passar".
- **Arquivos/objetos esperados:** linha nova em `agent_eval_runs`
- **Checklist de conclusão:**
  - [ ] Execução concluída (id e conclusão registrados)
  - [ ] Linha nova em `agent_eval_runs` com a data da execução (saída registrada)
  - [ ] Acerto registrado e comparado com o de E115
  - [ ] Inventário atualizado: PC-12, ARQ-07, BM-OP2 → resolvidos (E115–E118)
- **Evidência a anexar no fechamento:** id da execução, saída da consulta.
- **Rollback:** desabilitar o workflow.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E119 — E-mails da cadência seguem na mesma conversa

- **Rastreio:** LP-10b · BM-10
- **Onda / ordem:** Onda 6 · depois de E012 · paralelizável com E115
- **Objetivo de negócio:** o segundo e o terceiro e-mail chegam como resposta do primeiro, não como mensagens soltas.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** as colunas `email_message_id`, `email_in_reply_to` e `email_references` existem em `contact_touchpoints`, e o cliente do SINGU aceita `in_reply_to` e `references` (`src/integrations/external/singu.server.ts:79-89`). Mas o robô envia sem esses campos e não guarda o identificador devolvido (`tick-cadence.ts:376-380`). Se o SINGU devolve o identificador da mensagem é `⚠ não verificado` (parte do contrato de E011).
- **Escopo — fazer:**
  1. Conferir no contrato de E011 o que o envio de e-mail do SINGU devolve.
  2. Ao enviar: buscar o último toque de e-mail do mesmo alvo e preencher `in_reply_to`/`references`; guardar o identificador devolvido no toque.
  3. Testes: primeiro e-mail sem cabeçalho de conversa; segundo com o identificador do primeiro.
- **Escopo — NÃO fazer:** não alterar jornadas nem marketing (1:many não é conversa); não mudar o assunto dos e-mails.
- **Arquivos/objetos esperados:** `src/routes/api/public/hooks/tick-cadence.ts` e o teste
- **Checklist de conclusão:**
  - [ ] 2 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Em produção, par de e-mails de teste para o contato do dono: o segundo toque tem `email_in_reply_to` igual ao `email_message_id` do primeiro (consulta registrada)
  - [ ] Inventário atualizado: LP-10b → resolvido (E119)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E120 — Verificação da Onda 6

- **Rastreio:** PC-12 · BM-OP2 · LP-10b
- **Onda / ordem:** Onda 6 · última etapa da onda · depois de E118 e E119
- **Objetivo de negócio:** fechar a onda com a nota do agente e a prova da conversa de e-mail.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** duas frentes independentes.
- **Escopo — fazer:**
  1. Reunir as evidências de E118 e E119.
  2. Conferir que a execução agendada seguinte da avaliação também concluiu.
- **Escopo — NÃO fazer:** não corrigir nada aqui.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-6.md`
- **Checklist de conclusão:**
  - [ ] Duas execuções da avaliação registradas (manual e agendada)
  - [ ] Evidência da conversa de e-mail ligada
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
