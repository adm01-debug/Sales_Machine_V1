# Onda 3 — Robôs e rotinas que deveriam rodar sozinhos (parte A: E046 a E058)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Esta parte trata dos agendamentos do banco (pg_cron): para onde apontam, como se autenticam e quais ainda não existem. **Nenhum robô novo é ligado antes da verificação da Onda 1 (E032).** Os itens PC-21 e PC-22 da fonte são de segurança: reconfirmar antes de mexer.

### E046 — Comparar os agendamentos reais do banco com os arquivos do repositório

- **Rastreio:** PC-08 · PC-19 · QA-CRON · AG-16
- **Onda / ordem:** Onda 3 · depois de E005 · paralelizável com E049, E059, E061, E064
- **Objetivo de negócio:** saber quais robôs estão de fato rodando em produção antes de mexer em qualquer um.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** as migrations versionadas agendam 4 jobs (`sm-tick-marketing`, `sm-alert-sweep`, `sm-prune-target-events`, `sm-tick-journeys`). O relatório de QA de 22/07 afirmava que `sm-tick-cadence` estava ativo, mas nenhum arquivo o cria. O estado ao vivo é `⚠ não verificado`.
- **Escopo — fazer:**
  1. `select jobid, jobname, schedule, active from cron.job order by jobname`.
  2. Para cada job: últimas 20 linhas de `cron.job_run_details` (status e horário; **não** copiar a coluna `command` para o repositório).
  3. Para os jobs HTTP: registrar apenas o host de destino de cada um.
  4. Montar a tabela "job × existe no arquivo? × existe no banco? × último sucesso × host".
- **Escopo — NÃO fazer:** não criar, pausar nem remover job; não publicar o conteúdo dos comandos.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-3-cron.md`
- **Checklist de conclusão:**
  - [ ] Tabela com uma linha por job encontrado no banco ou nos arquivos
  - [ ] Resposta registrada: `sm-tick-cadence` existe no banco? (sim/não)
  - [ ] Nenhum valor de chave ou cabeçalho no arquivo publicado (`rg -n "apikey|eyJ|sb_" docs/plano-execucao-2026-12-25/evidencias/onda-3-cron.md` → 0)
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E047 — Preparar a migration que aponta os robôs HTTP para o endereço oficial

- **Rastreio:** PC-22 · DEP-03 · DEP-02
- **Onda / ordem:** Onda 3 · depois de E009 e E046
- **Objetivo de negócio:** os robôs de marketing, alertas e jornadas passam a chamar a produção oficial, não um endereço de pré-visualização.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo:** item PC-22 da fonte — reconfirmar antes de mexer. Três migrations (`20260726145822_…`, `20260726170010_…`, `20260726184515_…`) agendam chamadas HTTP com endereço e cabeçalho fixos no texto. O endereço oficial sai de E008/E009.
- **Escopo — fazer:**
  1. Criar uma migration nova que reagenda os 3 jobs HTTP (mesmo nome, mesma frequência) lendo o endereço de uma configuração do banco, e não de texto fixo no arquivo.
  2. Idempotente: `cron.unschedule` do nome antes de `cron.schedule`.
  3. Cabeçalho do arquivo com o rollback (reagendar com a configuração anterior).
  4. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não editar as 3 migrations antigas; não escrever endereço com credencial nem valor de chave no arquivo; não aplicar.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_reagendar_robos_host_oficial.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] `rg -n "lovable|eyJ|sb_publishable" <arquivo novo>` → 0 ocorrências
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando) para D03 e para a PR
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, registro da aprovação.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E048 — Aplicar o novo endereço dos robôs e conferir uma rodada de cada um

- **Rastreio:** PC-22 · DEP-03
- **Onda / ordem:** Onda 3 · depois de E047
- **Objetivo de negócio:** marketing, alertas e jornadas rodando contra a produção oficial, com prova.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03
- **Contexto mínimo:** migration de E047 mergeada e aprovada; produção `READY` (E007).
- **Escopo — fazer:**
  1. Conferir o ref do projeto (regra de E004) e gravar a configuração do endereço oficial.
  2. Aplicar a migration.
  3. Esperar uma rodada de cada job e conferir `cron.job_run_details` e a resposta HTTP registrada pelo `pg_net`.
- **Escopo — NÃO fazer:** não ligar job novo (cadência é E056); não mexer na autenticação (E049–E053).
- **Arquivos/objetos esperados:** 3 jobs reagendados em `cron.job`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] 3 jobs com execução `succeeded` depois da aplicação (saída registrada)
  - [ ] Resposta HTTP 200 dos 3 hooks no registro do `pg_net` (saída registrada, sem cabeçalhos)
  - [ ] Log de runtime da produção mostra as 3 chamadas chegando (horários registrados)
  - [ ] Inventário atualizado: PC-22 → endereço resolvido (E047, E048); chave no texto segue em E051
- **Evidência a anexar no fechamento:** saídas das consultas, trecho do log.
- **Rollback:** reagendar com a configuração anterior (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E049 — Os 5 robôs passam a aceitar também um segredo próprio

- **Rastreio:** PC-21 · RNF-01
- **Onda / ordem:** Onda 3 · depois de E003 · paralelizável com E046, E059, E061, E064
- **Objetivo de negócio:** preparar a troca da autenticação dos robôs sem parar nenhum deles.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D21
- **Contexto mínimo:** item PC-21 da fonte — reconfirmar antes de mexer. Os 5 hooks repetem a mesma checagem: `tick-cadence.ts:32-37`, `tick-journeys.ts:46-49`, `tick-marketing.ts:27-30`, `alert-sweep.ts:23-26`, `budget-reallocate.ts:16-19` (todos em `src/routes/api/public/hooks/`).
- **Escopo — fazer:**
  1. Extrair a checagem para uma função única (comparação em tempo constante, padrão de `verifyHmac`).
  2. A função aceita o segredo novo (variável de ambiente nova, lida em tempo de requisição) **ou**, enquanto durar a transição, o cabeçalho atual.
  3. Trocar os 5 hooks para a função única.
  4. Testes: segredo novo aceito, cabeçalho atual aceito, ausente recusado, errado recusado.
- **Escopo — NÃO fazer:** não remover a aceitação atual (é E053); não cadastrar o segredo (E050); não mudar o que cada robô faz.
- **Arquivos/objetos esperados:** os 5 hooks; `src/lib/hook-auth.server.ts` (`⚠ confirmar` nome) e o teste ao lado
- **Checklist de conclusão:**
  - [ ] `rg -c "apikey !== expected" src/routes/api/public/hooks` → 0 arquivos
  - [ ] 4 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Depois do deploy, os jobs existentes continuam `succeeded` (saída de `cron.job_run_details` registrada)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E050 — Cadastrar o segredo dos robôs na produção e no cofre do banco

- **Rastreio:** PC-21
- **Onda / ordem:** Onda 3 · depois de E049
- **Objetivo de negócio:** o segredo existe nos dois lados (aplicação e banco) sem passar por arquivo nem por conversa.
- **Tipo:** segredo/configuração · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo:** a aplicação lê variáveis em tempo de requisição; o banco precisa do mesmo valor para montar a chamada (cofre do Supabase).
- **Escopo — fazer:**
  1. Gerar o valor direto na ferramenta de segredos (nunca em arquivo, commit, log ou resposta).
  2. Cadastrar na produção da aplicação e no cofre do banco, com o mesmo nome registrado em E075.
  3. Republicar a produção para a variável valer.
- **Escopo — NÃO fazer:** não reutilizar outro segredo do sistema; não registrar o valor em lugar nenhum.
- **Arquivos/objetos esperados:** variável na produção; entrada no cofre do banco (só os nomes)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Nome da variável presente na lista de variáveis de produção (lista só de nomes registrada)
  - [ ] Entrada do cofre existe (`select name from vault.secrets where name = '<nome>'` → 1 linha; sem a coluna de valor)
  - [ ] Chamada de teste ao hook `alert-sweep` com o segredo novo responde 200 (feita a partir do banco, sem expor o valor)
- **Evidência a anexar no fechamento:** lista de nomes, saída da consulta, status da chamada.
- **Rollback:** remover a variável e a entrada do cofre (os robôs seguem no cabeçalho atual).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E051 — Preparar a migration em que os robôs enviam o segredo novo

- **Rastreio:** PC-21 · PC-22
- **Onda / ordem:** Onda 3 · depois de E048 e E050
- **Objetivo de negócio:** tirar do texto dos agendamentos qualquer chave fixa.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo:** depois de E048 os jobs leem o endereço de configuração; falta o cabeçalho de autenticação vir do cofre.
- **Escopo — fazer:**
  1. Migration nova que reagenda os jobs HTTP lendo o segredo do cofre no momento da chamada.
  2. Rollback no cabeçalho (voltar ao agendamento de E047).
  3. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não escrever valor de segredo no arquivo.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_robos_segredo_proprio.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] `rg -n "eyJ|sb_publishable|apikey'" <arquivo novo>` → 0 ocorrências
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E052 — Aplicar a migration do segredo dos robôs

- **Rastreio:** PC-21 · PC-22
- **Onda / ordem:** Onda 3 · depois de E051
- **Objetivo de negócio:** todos os robôs autenticando com o segredo próprio.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D21
- **Contexto mínimo:** E049 no ar (aceita os dois), E050 feito, migration de E051 aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Esperar uma rodada de cada job e conferir sucesso e resposta 200.
- **Escopo — NÃO fazer:** não remover ainda a aceitação antiga no código (E053).
- **Arquivos/objetos esperados:** jobs HTTP reagendados em `cron.job`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Todos os jobs HTTP com execução `succeeded` e resposta 200 depois da aplicação (saída registrada)
  - [ ] Log da aplicação mostra autenticação pelo segredo novo nas chamadas (contagem registrada)
- **Evidência a anexar no fechamento:** saídas das consultas, trecho do log.
- **Rollback:** reagendar com a migration de E047 (comando no cabeçalho).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E053 — Os robôs deixam de aceitar a autenticação antiga

- **Rastreio:** PC-21 · RNF-01
- **Onda / ordem:** Onda 3 · depois de E052 e de 48 h sem nenhuma chamada autenticada pelo modo antigo
- **Objetivo de negócio:** só o banco da empresa consegue acionar os robôs.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D21
- **Contexto mínimo:** a função única de E049 ainda aceita o cabeçalho antigo.
- **Escopo — fazer:**
  1. Conferir no log que, nas últimas 48 h, toda chamada usou o segredo novo.
  2. Remover o ramo de transição da função única e o teste correspondente; trocar pelo teste "cabeçalho antigo é recusado".
- **Escopo — NÃO fazer:** não alterar os hooks além da função única.
- **Arquivos/objetos esperados:** `src/lib/hook-auth.server.ts` (nome definido em E049) e o teste
- **Checklist de conclusão:**
  - [ ] Contagem de chamadas pelo modo antigo nas últimas 48 h = 0 (saída registrada)
  - [ ] Teste "cabeçalho antigo é recusado" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Jobs continuam `succeeded` depois do deploy (saída registrada)
  - [ ] Inventário atualizado: PC-21 → resolvido (E049–E053); documentação de RNF-01 corrigida em E137
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saídas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E054 — Preparar o agendamento do robô de cadência

- **Rastreio:** PC-19 · RF-03 · ARQ-08 · QA-CRON
- **Onda / ordem:** Onda 3 · depois de E032 e E052
- **Objetivo de negócio:** as campanhas 1:1 passam a andar sozinhas, minuto a minuto.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D04
- **Contexto mínimo:** `rg -l tick-cadence supabase/migrations` não devolve nada: o robô principal do produto não tem agendamento versionado. Ligá-lo dispara mensagens reais para leads; por isso só depois da Onda 1 (resposta para a cadência, aviso de IA, descadastro) e com o endereço e o segredo corretos (E048, E052).
- **Escopo — fazer:**
  1. Migration nova com `cron.schedule('sm-tick-cadence', '* * * * *', …)` no mesmo padrão de E051 (endereço de configuração, segredo do cofre), idempotente.
  2. Rollback no cabeçalho (`cron.unschedule('sm-tick-cadence')`).
  3. Se E046 mostrou que o job já existe no banco: a migration o substitui pelo padrão novo e o arquivo registra isso.
  4. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não mudar o tamanho do lote nem a lógica do robô.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_agendar_tick_cadence.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] E032 fechada (link registrado)
  - [ ] Aprovação humana registrada (quem/quando) para D04 e para a PR
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da aprovação.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E055 — Conferir a fila antes de ligar a cadência

- **Rastreio:** PC-19 · RNF-04
- **Onda / ordem:** Onda 3 · depois de E054
- **Objetivo de negócio:** o dono sabe quantas mensagens saem na primeira hora e no primeiro dia antes de dizer sim.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D04
- **Contexto mínimo:** o robô processa até 10 alvos por rodada, em ordem de `next_run_at` (`tick-cadence.ts`). Alvos antigos com data vencida seriam os primeiros a sair.
- **Escopo — fazer:**
  1. `select c.status, t.state, count(*), min(t.next_run_at) from campaign_targets t join campaigns_orchestration c on c.id = t.campaign_id group by 1,2`.
  2. Contar alvos com `next_run_at <= now()` em campanhas ativas e listar as campanhas (nome e quantidade, sem dados de contato).
  3. Estimar envios da primeira hora (até 600) e do primeiro dia, por canal.
  4. Levar o resumo ao dono: seguir, pausar campanhas antigas antes, ou reagendar alvos vencidos.
- **Escopo — NÃO fazer:** não alterar alvos nem campanhas; não listar nome, telefone ou e-mail de lead.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-3-fila.md`
- **Checklist de conclusão:**
  - [ ] Saída das consultas registrada (só contagens)
  - [ ] Estimativa de envios da primeira hora e do primeiro dia registrada
  - [ ] Resposta do dono registrada (seguir / pausar antes / reagendar)
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E056 — Ligar o robô de cadência em produção e acompanhar as primeiras rodadas

- **Rastreio:** PC-19 · RF-03
- **Onda / ordem:** Onda 3 · depois de E055
- **Objetivo de negócio:** a máquina de prospecção passa a funcionar sem acionamento manual.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D04
- **Contexto mínimo:** migration de E054 aprovada; resposta do dono em E055; produção `READY`.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar a migration.
  2. Acompanhar as 10 primeiras rodadas: resposta do hook (`processed`, `blocked_consent`, `blocked_budget`, `queued_approval`, `dead_lettered`) e toques criados.
  3. Conferir que o primeiro toque de um contato novo saiu com o aviso de IA (regra de E030).
- **Escopo — NÃO fazer:** não deixar ligado sem acompanhar as 10 rodadas; não aumentar o lote.
- **Arquivos/objetos esperados:** job `sm-tick-cadence` em `cron.job`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select jobname, schedule, active from cron.job where jobname = 'sm-tick-cadence'` → 1 linha ativa
  - [ ] 10 rodadas com `succeeded` e resposta 200 (contadores de cada rodada registrados)
  - [ ] Nenhum envio para contato sem consentimento (contagem de `blocked_consent` × consulta de conferência registrada)
  - [ ] Inventário atualizado: PC-19 (cadência) → resolvido (E054–E056)
- **Evidência a anexar no fechamento:** saídas das consultas, contadores das rodadas.
- **Rollback:** `select cron.unschedule('sm-tick-cadence')` — interrompe novos envios na rodada seguinte.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E057 — Preparar o agendamento da realocação automática de verba

- **Rastreio:** PC-19 · RF-18
- **Onda / ordem:** Onda 3 · depois de E052 · paralelizável com E054
- **Objetivo de negócio:** a verba por canal se ajusta sozinha na frequência que o dono escolher.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D04
- **Contexto mínimo:** o hook `budget-reallocate` existe e a documentação o lista como "sob demanda"; nenhum agendamento o chama. A lógica tem trava própria de intervalo (`src/lib/budget-reallocation-schedule.ts`). Realocar verba muda quanto cada canal pode gastar.
- **Escopo — fazer:**
  1. Migration nova com o agendamento na frequência decidida em D04 (recomendação: diária), no padrão de E051.
  2. Rollback no cabeçalho.
  3. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não mudar limites nem a regra de realocação.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_agendar_budget_reallocate.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando), com a frequência escolhida
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da aprovação.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E058 — Aplicar o agendamento da realocação de verba e conferir a primeira execução

- **Rastreio:** PC-19 · RF-18
- **Onda / ordem:** Onda 3 · depois de E057
- **Objetivo de negócio:** realocação de verba rodando com registro do que mudou.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D04
- **Contexto mínimo:** migration de E057 aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Depois da primeira execução, ler `budget_reallocations` e a resposta do hook.
- **Escopo — NÃO fazer:** não forçar realocação manual para "testar".
- **Arquivos/objetos esperados:** job de realocação em `cron.job`; linhas em `budget_reallocations` (se houver o que realocar)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Job presente e ativo em `cron.job` (saída registrada)
  - [ ] Primeira execução `succeeded` com resposta 200 e código de decisão registrado (`apply`, `no_plan`, `cooldown`…)
  - [ ] Inventário atualizado: PC-19 (realocação) e RF-18 → resolvidos (E057, E058)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** `cron.unschedule` do job (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
