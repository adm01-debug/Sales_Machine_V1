# Onda 2 — Números e dados que aparecem errados (E033 a E045)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Esta onda corrige contadores que comparam valores inexistentes, um registro de auditoria que não é gravado, o rastreamento de abertura e clique (item PC-23 da fonte) e o score de churn que nunca é calculado.

### E033 — Verificar no banco os valores reais de status usados pelos painéis

- **Rastreio:** CTX-05 · RF-20
- **Onda / ordem:** Onda 2 · depois de E005 · paralelizável com E036, E042
- **Objetivo de negócio:** saber se os números de bounce, reclamação e opt-in do painel de operações estão zerados por erro de código ou por falta de dado.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `src/lib/ops.functions.ts:83-84` conta `status === "bounced"` e `"complaint"`, valores que não existem no enum `sm_touchpoint_status`; a linha 114 filtra `consent_ledger.status = 'opted_in'`. A auditoria de consistência gerada em 29/12 (branch `contexto`) aponta os três valores. O valor real gravado em `consent_ledger.status` é `⚠ não verificado` (sem acesso ao banco em 31/12).
- **Escopo — fazer:**
  1. `select status, count(*) from contact_touchpoints group by 1`.
  2. `select status, count(*) from consent_ledger group by 1`.
  3. `select event_type, count(*) from email_deliverability_events group by 1`.
  4. Registrar, para cada contador da tela `/ops`, de qual tabela e valor ele deveria sair.
- **Escopo — NÃO fazer:** não alterar dados; não corrigir o código aqui (é E034).
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-2-status.md`
- **Checklist de conclusão:**
  - [ ] Saída das 3 consultas registrada
  - [ ] Tabela "contador × fonte correta" com 3 linhas (bounce, reclamação, opt-in)
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** saídas das consultas, link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E034 — Corrigir os contadores de bounce, reclamação e opt-in do painel de operações

- **Rastreio:** CTX-05 · RF-20
- **Onda / ordem:** Onda 2 · depois de E033 · paralelizável com E035, E037
- **Objetivo de negócio:** o operador vê bounces, reclamações e consentimentos reais, não zeros.
- **Tipo:** código-back · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** ver E033. Bounce e reclamação são gravados em `email_deliverability_events` pelo webhook `singu-bounce`, não como status do toque.
- **Escopo — fazer:**
  1. Trocar as duas comparações de `ops.functions.ts:83-84` pela fonte definida em E033.
  2. Trocar o filtro da linha 114 pelo valor real de `consent_ledger.status` definido em E033.
  3. Cobrir com teste unitário os três contadores (dados simulados com os valores reais).
- **Escopo — NÃO fazer:** não mudar enum nem tabela; não redesenhar a tela.
- **Arquivos/objetos esperados:** `src/lib/ops.functions.ts` e o teste ao lado
- **Checklist de conclusão:**
  - [ ] `rg -n '"bounced"|"complaint"|opted_in' src/lib/ops.functions.ts` → 0 ocorrências
  - [ ] Teste dos três contadores passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: CTX-05 → resolvido (E034)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E035 — Gravar de verdade o registro de "lote enfileirado"

- **Rastreio:** CTX-02
- **Onda / ordem:** Onda 2 · depois de E003 · paralelizável com E034, E037
- **Objetivo de negócio:** toda prospecção em lote deixa rastro de auditoria (quem enfileirou quantos alvos).
- **Tipo:** código-back · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `src/lib/orchestrator.functions.ts:277` insere `batch_enqueued` em `sales_machine_events` com o cliente do usuário logado; nenhuma política das migrations versionadas permite `INSERT` nessa tabela para usuário, e o retorno não é conferido. O arquivo já importa `supabaseAdmin` (linha 4). O outro arquivo citado pela auditoria de consistência (`lead-forms-delivery.server.ts`) já usa o cliente de serviço: falso positivo.
- **Escopo — fazer:**
  1. Gravar o evento com o cliente de serviço, mantendo a autenticação da server function.
  2. Conferir o `error` do insert e registrar em log quando falhar (sem derrubar o lote).
  3. Teste: a função chama o insert de evento com `event_type = 'batch_enqueued'`.
- **Escopo — NÃO fazer:** não criar política de `INSERT` para usuário; não mexer nos outros inserts do arquivo.
- **Arquivos/objetos esperados:** `src/lib/orchestrator.functions.ts` e o teste ao lado
- **Checklist de conclusão:**
  - [ ] Teste do evento passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Depois de um lote real, `select count(*) from sales_machine_events where event_type = 'batch_enqueued'` ≥ 1 (saída registrada; depende de E004)
  - [ ] Inventário atualizado: CTX-02 → resolvido (E035)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E036 — Medir quantos eventos recebidos nunca saíram de "recebido"

- **Rastreio:** CTX-09 · ARQ-10
- **Onda / ordem:** Onda 2 · depois de E005 · paralelizável com E033, E042
- **Objetivo de negócio:** dimensionar o que os sistemas vizinhos já mandaram e ficou sem tratamento.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** os webhooks `lux`, `singu` e `fatorx` só inserem em `sales_machine_events`; nenhum código em `src/` muda o `status` do evento (enum `sm_event_status`: received, processing, processed, error, ignored). A contagem real é `⚠ não verificado`.
- **Escopo — fazer:**
  1. `select source, event_type, status, count(*), min(created_at), max(created_at) from sales_machine_events group by 1,2,3 order by 4 desc`.
  2. Registrar a tabela resultante: ela é a entrada do ADR de E065.
- **Escopo — NÃO fazer:** não reprocessar nem alterar eventos.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-2-eventos.md`
- **Checklist de conclusão:**
  - [ ] Saída da consulta registrada
  - [ ] Total de eventos em `received` por origem anotado
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** saída da consulta, link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E037 — Função única de assinatura do parâmetro de rastreamento, com testes

- **Rastreio:** PC-23 · RF-27
- **Onda / ordem:** Onda 2 · depois de E003 · paralelizável com E034, E035
- **Objetivo de negócio:** só link gerado pelo próprio sistema conta como abertura ou clique.
- **Tipo:** código-back · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** item PC-23 da fonte — reconfirmar antes de mexer. O repositório já assina tokens de descadastro e de confirmação em `src/lib/unsubscribe-token.server.ts` com segredo lido em tempo de requisição; o mesmo padrão serve aqui.
- **Escopo — fazer:**
  1. Criar a função pura `assinar(tp)` / `conferir(tp, assinatura)` com comparação em tempo constante, reutilizando o padrão do token de descadastro.
  2. Testes: assinatura válida, adulterada, ausente e de outro toque.
- **Escopo — NÃO fazer:** não ligar nas rotas ainda (E039); não criar segredo novo sem registrar em E075.
- **Arquivos/objetos esperados:** `src/lib/tracking-signature.server.ts` (`⚠ confirmar` nome) e o teste ao lado
- **Checklist de conclusão:**
  - [ ] 4 casos de teste passam na CI da PR
  - [ ] PR mergeada na main
  - [ ] Nenhuma rota alterada nesta PR (`git diff --stat` registrado)
- **Evidência a anexar no fechamento:** link da PR, saída dos testes.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E038 — Localizar quem gera os links internos de rastreamento e passar a gerá-los assinados

- **Rastreio:** PC-23 · RF-27 · GL-FUX
- **Onda / ordem:** Onda 2 · depois de E037
- **Objetivo de negócio:** os e-mails enviados carregam links que o sistema reconhece como seus.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** em `b105445`, `rg -n "track/click|open\.gif|tp=" src` só encontra as duas rotas públicas; nenhum arquivo de `src/` monta link com `tp`. O rastreio dos envios passa por `withFuxicoTracking` (`src/lib/email-tracking.server.ts:27`), que usa links e pixel do FUXICO. Quem ainda gera links para as rotas internas é `⚠ não verificado` (pode ser só histórico de e-mails já enviados).
- **Escopo — fazer:**
  1. Confirmar com `rg` e com a consulta `select provider, count(*), max(created_at) from email_deliverability_events where provider in ('tracking_link','tracking_pixel') group by 1` se as rotas internas ainda recebem tráfego.
  2. Se algum código gerar esses links: fazê-lo incluir a assinatura de E037.
  3. Se nenhum código gerar: registrar que as rotas só atendem e-mails antigos e seguir para E039 com esse dado.
- **Escopo — NÃO fazer:** não alterar o cliente do FUXICO; não reescrever corpo de e-mail já enviado.
- **Arquivos/objetos esperados:** o gerador encontrado (se houver); registro em `docs/plano-execucao-2026-12-25/evidencias/onda-2-rastreamento.md`
- **Checklist de conclusão:**
  - [ ] Saída do `rg` e da consulta registradas
  - [ ] Decisão anotada: "há gerador (arquivo:linha)" ou "não há gerador"
  - [ ] Se há gerador: teste mostra link com assinatura e CI da PR verde
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saídas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E039 — Rotas de abertura e clique passam a conferir a assinatura, com período de transição

- **Rastreio:** PC-23 · RF-27
- **Onda / ordem:** Onda 2 · depois de E038
- **Objetivo de negócio:** parar de contar como engajamento uma requisição que o sistema não originou, sem quebrar o redirecionamento de e-mails já enviados.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** item PC-23 da fonte — reconfirmar antes de mexer. As rotas são `src/routes/api/public/track/click.ts` e `src/routes/api/public/track/open[.]gif.ts`; ambas gravam em `email_deliverability_events` e em `sales_machine_events`.
- **Escopo — fazer:**
  1. Com assinatura válida: comportamento atual.
  2. Sem assinatura ou com assinatura inválida: continuar respondendo (redirecionar / devolver o pixel), mas **não gravar** evento; contar a rejeição em log.
  3. Chave de configuração para o fim da transição (usada em E040).
  4. Testes das duas rotas nos dois casos.
- **Escopo — NÃO fazer:** não mudar a regra de destino permitido do redirecionamento; não apagar eventos antigos.
- **Arquivos/objetos esperados:** as duas rotas e os testes ao lado
- **Checklist de conclusão:**
  - [ ] Testes "sem assinatura não grava evento" passam na CI da PR (2 rotas)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Request real sem assinatura à rota de clique: responde 302 e a contagem de eventos do toque de teste não muda (consulta antes/depois registrada)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saídas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E040 — Encerrar a transição do rastreamento

- **Rastreio:** PC-23
- **Onda / ordem:** Onda 2 · depois de E039 e de 30 dias corridos do deploy de E039
- **Objetivo de negócio:** depois do prazo, só vale o rastreamento assinado.
- **Tipo:** configuração · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** E039 mantém as rotas respondendo a links antigos. O prazo de 30 dias cobre a vida útil normal de um e-mail de prospecção.
- **Escopo — fazer:**
  1. Conferir no log quantas requisições sem assinatura chegaram nos últimos 7 dias.
  2. Desligar a transição pela chave criada em E039.
- **Escopo — NÃO fazer:** não remover as rotas.
- **Arquivos/objetos esperados:** configuração de produção (nome da variável registrado, sem valor)
- **Checklist de conclusão:**
  - [ ] Contagem dos últimos 7 dias registrada
  - [ ] Transição desligada (data e quem registrados)
  - [ ] Inventário atualizado: PC-23 → resolvido (E037–E040)
- **Evidência a anexar no fechamento:** saída do log, registro da mudança.
- **Rollback:** religar a chave de transição.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E041 — Verificação: requisição montada à mão não vira abertura nem clique

- **Rastreio:** PC-23 · RF-27
- **Onda / ordem:** Onda 2 · depois de E040
- **Objetivo de negócio:** prova de que as métricas de engajamento e o score de sinais não podem ser inflados de fora.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o score de sinais (`signal_score`) pesa eventos de abertura e clique.
- **Escopo — fazer:**
  1. Escolher um toque de teste do próprio dono.
  2. Contar eventos do toque; chamar as duas rotas sem assinatura; contar de novo.
  3. Abrir o e-mail de teste de verdade e contar de novo.
- **Escopo — NÃO fazer:** não usar toque de lead real.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-2-rastreamento.md`
- **Checklist de conclusão:**
  - [ ] Contagem igual antes e depois das chamadas sem assinatura
  - [ ] Contagem aumenta depois da abertura real
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** saídas das consultas, link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E042 — Verificar se o score de churn tem algum dado

- **Rastreio:** RF-30
- **Onda / ordem:** Onda 2 · depois de E005 · paralelizável com E033, E036
- **Objetivo de negócio:** saber se o quadro de risco de churn da tela de operações mostra algo real.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a tabela `contact_churn_scores` e a função `fn_calculate_churn_risk()` existem (`supabase/migrations/20260802125202_….sql`), a tela `/ops` lê a tabela (`src/lib/churn.functions.ts:12,33`), mas nenhum código nem cron versionado chama a função.
- **Escopo — fazer:**
  1. `select count(*), max(last_calculated_at) from contact_churn_scores` (`⚠ confirmar` nome da coluna de data na migration).
  2. Ler a função e registrar o que ela calcula e quanto custa rodar (tabelas varridas).
- **Escopo — NÃO fazer:** não executar a função em produção.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-2-churn.md`
- **Checklist de conclusão:**
  - [ ] Saída da consulta registrada
  - [ ] Resumo da função (entradas, tabelas lidas, tabela escrita) registrado
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** saída da consulta, link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E043 — Preparar o agendamento diário do cálculo de churn

- **Rastreio:** RF-30
- **Onda / ordem:** Onda 2 · depois de E042
- **Objetivo de negócio:** o risco de churn passa a ser recalculado todo dia sem ninguém lembrar.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D17
- **Contexto mínimo:** ver E042. Os outros agendamentos do sistema estão em migrations (`cron.schedule`). Este chama uma função SQL direto, sem HTTP.
- **Escopo — fazer:**
  1. Criar a migration com `cron.schedule('sm-churn-daily', <horário de baixa carga>, 'select public.fn_calculate_churn_risk()')`, idempotente (remove o job de mesmo nome antes).
  2. Incluir no cabeçalho o `cron.unschedule` de rollback.
  3. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não alterar a função.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_agendar_churn_diario.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo da migration na PR, com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando) para D17 e para a PR
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da aprovação.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E044 — Aplicar em produção o agendamento do churn e conferir a primeira execução

- **Rastreio:** RF-30
- **Onda / ordem:** Onda 2 · depois de E043
- **Objetivo de negócio:** o quadro de churn passa a ter dado do dia.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D17
- **Contexto mínimo:** migration de E043 mergeada e aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto antes de aplicar (regra de E004).
  2. Aplicar a migration.
  3. No dia seguinte, conferir `cron.job_run_details` do job e a contagem da tabela.
- **Escopo — NÃO fazer:** não rodar a função à mão fora do agendamento sem o dono.
- **Arquivos/objetos esperados:** job `sm-churn-daily` em `cron.job`; linhas em `contact_churn_scores`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select jobname, schedule from cron.job where jobname = 'sm-churn-daily'` → 1 linha
  - [ ] Primeira execução com `status = 'succeeded'` em `cron.job_run_details` (saída registrada)
  - [ ] Inventário atualizado: RF-30 → resolvido (E043, E044)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** `select cron.unschedule('sm-churn-daily')` (registrado no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E045 — Verificação da Onda 2

- **Rastreio:** CTX-05 · CTX-02 · CTX-09 · PC-23 · RF-30
- **Onda / ordem:** Onda 2 · última etapa da onda · depois de E034, E035, E036, E041 e E044
- **Objetivo de negócio:** fechar a onda com prova de que os painéis mostram números verdadeiros.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a Onda 3 liga robôs que alimentam esses mesmos painéis.
- **Escopo — fazer:**
  1. Reunir as evidências de E034, E035, E036, E041 e E044 numa tabela "número × prova".
  2. Abrir a tela `/ops` em produção e comparar os três contadores de E034 com as consultas de E033.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha vira reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-2.md`
- **Checklist de conclusão:**
  - [ ] Tabela com 5 linhas, cada uma com link de PR ou saída de consulta
  - [ ] Os 3 contadores da tela batem com as consultas (valores registrados)
  - [ ] Etapas bloqueadas por decisão listadas com a decisão que falta
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
