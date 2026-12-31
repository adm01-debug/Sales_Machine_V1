# Onda 3 — Robôs e rotinas que deveriam rodar sozinhos (parte B: E059 a E070)

> Continuação de `03-onda-3-a.md`. Aqui ficam as rotinas do GitHub Actions que falham ou pulam etapas e o tratamento dos eventos que chegam dos sistemas vizinhos.

### E059 — Destravar a rotina diária do grafo de código

- **Rastreio:** CI-01
- **Onda / ordem:** Onda 3 · depois de E003 · paralelizável com E046, E049, E061, E064
- **Objetivo de negócio:** o mapa de código que os agentes consultam volta a se atualizar sozinho.
- **Tipo:** configuração do repositório (CI) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D16
- **Contexto mínimo:** o workflow `Grafo do Graphify (diario)` (`.github/workflows/graphify-diario.yml`, 06:17 UTC) falhou em todas as execuções vistas de 25/12 a 31/12. Log da falha: `pull request create failed: GraphQL: GitHub Actions is not permitted to create or approve pull requests`. A causa é uma configuração do repositório, não o código do workflow.
- **Escopo — fazer:**
  1. Levar D16 ao dono com as duas saídas: permitir que o Actions abra PR neste repositório, ou trocar o workflow para só publicar a branch e avisar.
  2. Aplicar a saída escolhida (configuração do repositório ou PR no workflow — PR de workflow fica aberta para o dono).
- **Escopo — NÃO fazer:** não dar ao Actions permissão de aprovar PR além do que a opção do GitHub já concede; não mexer nos outros workflows.
- **Arquivos/objetos esperados:** configuração "Workflow permissions" do repositório **ou** `.github/workflows/graphify-diario.yml`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando), com a saída escolhida
  - [ ] Estado da configuração depois da mudança registrado (leitura pela API de permissões de workflow)
  - [ ] Se a saída foi alterar o workflow: PR mergeada com aprovação do dono
- **Evidência a anexar no fechamento:** registro da aprovação, saída da leitura da configuração ou link da PR.
- **Rollback:** voltar a configuração ao valor anterior (registrado antes da mudança) ou reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E060 — Confirmar uma execução verde do grafo diário

- **Rastreio:** CI-01
- **Onda / ordem:** Onda 3 · depois de E059
- **Objetivo de negócio:** prova de que a rotina voltou.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a rotina só abre PR quando o código mudou desde o último grafo; uma execução verde sem PR também vale.
- **Escopo — fazer:**
  1. Esperar a execução agendada seguinte (ou disparar manualmente pelo `workflow_dispatch`, se o workflow tiver).
  2. Conferir a conclusão e, se abriu PR, que os checks da PR rodaram.
- **Escopo — NÃO fazer:** não mergear a PR do grafo fora das regras do repositório.
- **Arquivos/objetos esperados:** nenhum arquivo; registro da execução
- **Checklist de conclusão:**
  - [ ] Execução com `conclusion: success` (id e data registrados)
  - [ ] Se abriu PR: número registrado e checks concluídos
  - [ ] Inventário atualizado: CI-01 → resolvido (E059, E060)
- **Evidência a anexar no fechamento:** id da execução, número da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E061 — Cadastrar a credencial de leitura do inventário semanal

- **Rastreio:** CI-02 · AG-10
- **Onda / ordem:** Onda 3 · depois de E003 · paralelizável com E046, E049, E059, E064
- **Objetivo de negócio:** o retrato semanal do estado real (banco × repositório) volta a ser gerado.
- **Tipo:** segredo/configuração (CI) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D15
- **Contexto mínimo:** o workflow `Inventário do estado real (semanal)` falhou em 28/12 no passo "Inventário do banco (somente leitura)" porque o segredo `SUPABASE_ACCESS_TOKEN` não existe no repositório (`.github/workflows/inventario-estado-semanal.yml:64-67`). O workflow só usa o caminho de leitura da API, mas o tipo de credencial pedido é de conta: quem decide se ela entra é o dono.
- **Escopo — fazer:**
  1. Levar D15 ao dono, dizendo que tipo de credencial é e que o repositório é público (D02).
  2. Se aprovado: o dono (ou o agente pela API de segredos, sem ver o valor) cadastra o segredo no Actions.
- **Escopo — NÃO fazer:** não colar a credencial em issue, PR, log ou conversa; não usar credencial de outro sistema.
- **Arquivos/objetos esperados:** segredo `SUPABASE_ACCESS_TOKEN` no Actions (só o nome)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Lista de nomes de segredos do Actions inclui `SUPABASE_ACCESS_TOKEN`
  - [ ] Nenhum valor registrado em arquivo ou comentário
- **Evidência a anexar no fechamento:** lista de nomes, registro da aprovação.
- **Rollback:** apagar o segredo do Actions e revogar a credencial na origem.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E062 — Confirmar o inventário semanal e o que ele publica

- **Rastreio:** CI-02 · CTX-01
- **Onda / ordem:** Onda 3 · depois de E061 e E059
- **Objetivo de negócio:** ter o retrato do banco atualizado toda semana, sabendo exatamente o que fica público.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o inventário grava `inventario/estado/banco.json` (estrutura: tabelas, colunas, políticas, funções, agendamentos) e abre PR. O repositório é público.
- **Escopo — fazer:**
  1. Disparar o workflow manualmente e conferir a conclusão.
  2. Ler o `banco.json` gerado **antes** de mergear a PR: confirmar que só há estrutura (nenhuma linha de dado, nenhum comando de agendamento com cabeçalho, nenhum endereço com credencial).
  3. Comparar com o retrato manual de E005.
- **Escopo — NÃO fazer:** não mergear se o arquivo trouxer dado ou segredo; nesse caso, registrar e parar.
- **Arquivos/objetos esperados:** `inventario/estado/banco.json` (gerado pela rotina)
- **Checklist de conclusão:**
  - [ ] Execução com `conclusion: success` (id registrado)
  - [ ] `rg -n "eyJ|sb_|apikey|password" inventario/estado/banco.json` → 0 ocorrências
  - [ ] Diferenças em relação a E005 listadas (ou "sem diferença")
  - [ ] Inventário atualizado: CI-02 → resolvido (E061, E062)
- **Evidência a anexar no fechamento:** id da execução, saída do `rg`, link da PR.
- **Rollback:** fechar a PR gerada sem mergear.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E063 — Registrar a decisão sobre o retrato do banco na branch de contexto

- **Rastreio:** CI-03 · CTX-01
- **Onda / ordem:** Onda 3 · depois de E062
- **Objetivo de negócio:** ninguém cadastra por engano uma credencial que publicaria o retrato do banco num repositório público.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D15
- **Contexto mínimo:** o workflow `Contexto para agentes de IA` roda verde, mas pula o retrato do banco porque o segredo `SUPABASE_DB_URL` não existe (`.github/workflows/contexto.yml:231-237`). Esse segredo é a conexão direta do banco; a rotina publicaria o resultado na branch `contexto`, que é pública. A recomendação do plano em D15 é **não** cadastrar enquanto D02 não for resolvida.
- **Escopo — fazer:**
  1. Registrar a resposta do dono a D15 (parte do `SUPABASE_DB_URL`) em `.contexto-compartilhado/decisoes-recentes.md`.
  2. Anotar em `scripts/supabase_snapshot/README.md` que o retrato está desligado por decisão, com a data.
- **Escopo — NÃO fazer:** não cadastrar o segredo; não alterar o workflow.
- **Arquivos/objetos esperados:** `.contexto-compartilhado/decisoes-recentes.md`, `scripts/supabase_snapshot/README.md`
- **Checklist de conclusão:**
  - [ ] Resposta do dono registrada com data
  - [ ] `rg -n "SUPABASE_DB_URL" .contexto-compartilhado/decisoes-recentes.md` → ≥ 1 ocorrência
  - [ ] PR mergeada na main
  - [ ] Inventário atualizado: CI-03 → decidido (E063)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E064 — Diagnosticar o check "Supabase Preview" vermelho na main

- **Rastreio:** CI-04
- **Onda / ordem:** Onda 3 · depois de E003 · paralelizável com E046, E049, E059, E061
- **Objetivo de negócio:** saber se o vermelho permanente esconde um problema real das migrations ou é só uma integração mal configurada.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** em `b105445` os checks da CI própria estão verdes, mas o check "Supabase Preview" (aplicativo do Supabase no GitHub) está `failure`. A causa é `⚠ não verificado`. Hipótese a conferir, não a assumir: as três migrations em base64 (PC-15) não são SQL válido.
- **Escopo — fazer:**
  1. Ler o detalhe do check (título, resumo, link) nos 3 commits mais recentes da main.
  2. Se o detalhe só existir no painel do Supabase, pedir ao dono o texto do erro.
  3. Registrar a causa e a etapa deste plano que a resolve (E112, se forem as migrations em base64) ou abrir decisão nova.
- **Escopo — NÃO fazer:** não desligar a integração; não alterar migrations.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-3-supabase-preview.md`
- **Checklist de conclusão:**
  - [ ] Detalhe do check de 3 commits registrado
  - [ ] Causa registrada com evidência, ou "não verificado" com o motivo exato
  - [ ] Etapa que resolve apontada
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E065 — Decidir e registrar como os eventos recebidos são tratados (ADR)

- **Rastreio:** FL-A1 · CTX-09 · ARQ-10 · RF-11
- **Onda / ordem:** Onda 3 · depois de E036 e E015
- **Objetivo de negócio:** uma regra escrita única para o que acontece quando LUX, SINGU ou FATOR X avisam alguma coisa.
- **Tipo:** documentação (ADR) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** hoje cada webhook valida a assinatura e guarda o evento; nada lê os eventos depois. A Onda 1 (E012–E014) já trata resposta e status do SINGU dentro do próprio webhook. Falta a regra geral: tratar na chegada ou por rotina, quem marca `processed`/`ignored`/`error`, e o que fazer com o acúmulo medido em E036.
- **Escopo — fazer:**
  1. Escrever `02-arquitetura-engenharia/adr/ADR-0002-tratamento-de-eventos.md` com contexto, opções (na chegada × por rotina), decisão e consequências. Recomendação do plano: tratar na chegada, como a Onda 1 já faz, e marcar o status na mesma requisição.
  2. Listar por origem e tipo de evento a ação esperada (tabela), marcando `ignored` para o que não tem ação.
  3. Dizer explicitamente o que acontece com os eventos antigos (não reprocessar, salvo decisão do dono).
- **Escopo — NÃO fazer:** não implementar aqui; não criar tabela.
- **Arquivos/objetos esperados:** `02-arquitetura-engenharia/adr/ADR-0002-tratamento-de-eventos.md`
- **Checklist de conclusão:**
  - [ ] ADR com as 4 seções e a tabela "origem × tipo × ação"
  - [ ] Referência aos números de E036
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E066 — Evento do LUX cria ou atualiza a identidade da empresa/contato

- **Rastreio:** RF-02 · FL-A1
- **Onda / ordem:** Onda 3 · depois de E065
- **Objetivo de negócio:** o que o LUX descobre aparece no Sales Machine sem cadastro manual.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `src/routes/api/public/webhooks/lux.ts:31-40` só insere o evento. O requisito RF-02 pede identidade única entre sistemas em `entity_map` (colunas `lux_id`, `singu_id`, `fatorx_thread_id`, `fuxico_id`). Os tipos de evento e o formato do `payload` do LUX são `⚠ não verificado` (o schema aceita qualquer objeto).
- **Escopo — fazer:**
  1. Obter com o dono ou no repositório do LUX o formato real dos eventos; registrar no ADR de E065.
  2. Função pura "evento do LUX → dados de `entity_map`" com testes (evento novo, repetido, sem identificador).
  3. No webhook, depois de guardar o evento: gravar em `entity_map` por `lux_id` (atualiza se já existe).
- **Escopo — NÃO fazer:** não enfileirar campanha automaticamente; não copiar para `entity_map` dado pessoal que o sistema não usa.
- **Arquivos/objetos esperados:** `src/routes/api/public/webhooks/lux.ts`; `src/lib/lux-events.ts` (`⚠ confirmar` nome) e o teste ao lado
- **Checklist de conclusão:**
  - [ ] 3 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Evento de teste assinado → 1 linha em `entity_map` com o `lux_id` de teste; reenvio do mesmo evento não duplica (consultas registradas)
  - [ ] Inventário atualizado: RF-02 → resolvido (E066)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saídas das consultas.
- **Rollback:** reverter a PR; apagar a linha de teste de `entity_map` (id registrado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E067 — Todo evento recebido termina com um status final

- **Rastreio:** CTX-09 · ARQ-10
- **Onda / ordem:** Onda 3 · depois de E066
- **Objetivo de negócio:** dá para ver, por origem, o que foi tratado, ignorado ou deu erro.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `sm_event_status` tem `received`, `processing`, `processed`, `error`, `ignored`; nenhum código muda o valor inicial.
- **Escopo — fazer:**
  1. Nos webhooks `lux`, `singu`, `fatorx` e `fuxico`: ao fim do tratamento, marcar o evento como `processed`, `ignored` (tipo sem ação, conforme a tabela do ADR) ou `error` (com a mensagem em campo próprio, se existir — `⚠ confirmar` coluna).
  2. Erro de tratamento não muda a resposta HTTP ao sistema de origem quando o evento já foi guardado.
  3. Testes por webhook: os três desfechos.
- **Escopo — NÃO fazer:** não reprocessar eventos antigos; não mudar a validação de assinatura.
- **Arquivos/objetos esperados:** os 4 webhooks em `src/routes/api/public/webhooks/` e seus testes
- **Checklist de conclusão:**
  - [ ] Testes dos três desfechos passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] 24 h depois: `select status, count(*) from sales_machine_events where created_at > <data do deploy> group by 1` sem linhas em `received` com mais de 5 min (saída registrada)
  - [ ] Inventário atualizado: CTX-09 → resolvido (E067)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E068 — Ligar os gatilhos de jornada aos eventos recebidos

- **Rastreio:** RF-11
- **Onda / ordem:** Onda 3 · depois de E067 e E030
- **Objetivo de negócio:** uma jornada configurada para começar "quando acontecer X" começa de fato.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D18
- **Contexto mínimo:** `src/lib/journey-triggers.ts` tem `matchesTrigger` (L83) e `decideEnrollment` (L132) prontos e testados, mas nenhum arquivo os chama; hoje uma inscrição só nasce pela confirmação de formulário (`src/lib/lead-forms.server.ts:195-202`). Ligar isso faz jornadas ativas começarem a enviar mensagens a partir de eventos: por isso o sim do dono.
- **Escopo — fazer:**
  1. No tratamento de evento (E067), para cada jornada ativa: `matchesTrigger` → `decideEnrollment` (respeita consentimento, reentrada, limite de entradas) → criar a inscrição.
  2. Registrar em `journey_enrollment_events` o motivo quando a inscrição for bloqueada.
  3. Testes: evento que casa inscreve; sem consentimento não inscreve; já inscrito não duplica.
- **Escopo — NÃO fazer:** não ativar nenhuma jornada; não mudar as regras de `decideEnrollment`.
- **Arquivos/objetos esperados:** módulo de tratamento de eventos definido em E065/E067; teste ao lado
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) para D18
  - [ ] `rg -n "decideEnrollment\(" src --glob '!*.test.ts' --glob '!journey-triggers.ts'` → ≥ 1 ocorrência
  - [ ] 3 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: RF-11 → resolvido (E068)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR (inscrições já criadas seguem a jornada; pausar a jornada se preciso).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E069 — Verificação: evento de teste percorre o caminho inteiro

- **Rastreio:** FL-A1 · RF-02 · RF-11 · CTX-09
- **Onda / ordem:** Onda 3 · depois de E068
- **Objetivo de negócio:** prova de ponta a ponta de que um aviso do LUX vira identidade, status final e (se houver jornada de teste) inscrição.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** usar identificadores claramente de teste e uma jornada de teste em rascunho/ativa só para o contato do próprio dono.
- **Escopo — fazer:**
  1. Enviar um evento assinado de teste ao webhook do LUX.
  2. Conferir: linha em `entity_map`, evento `processed`, inscrição (ou motivo do bloqueio) registrada.
  3. Apagar os registros de teste (ids anotados).
- **Escopo — NÃO fazer:** não usar dado de lead real; não deixar jornada de teste ativa.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-3-evento-teste.md`
- **Checklist de conclusão:**
  - [ ] Resposta 200 do webhook com `event_id` registrado
  - [ ] 3 consultas registradas (identidade, status do evento, inscrição)
  - [ ] Registros de teste apagados (consulta de conferência → 0 linhas)
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** apagar os registros de teste pelos ids anotados.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E070 — Verificação da Onda 3

- **Rastreio:** PC-08 · PC-19 · PC-21 · PC-22 · CI-01 · CI-02 · CI-03 · CI-04 · RF-02 · RF-11 · CTX-09
- **Onda / ordem:** Onda 3 · última etapa da onda · depois de E053, E056, E058, E060, E063, E064 e E069
- **Objetivo de negócio:** fechar a onda sabendo quais robôs e rotinas rodam, onde, com que autenticação e com que prova.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a tabela de E046 é o "antes"; esta etapa produz o "depois".
- **Escopo — fazer:**
  1. Repetir a consulta de E046 e montar a tabela "job × antes × depois × último sucesso".
  2. Listar os workflows do Actions com a última conclusão de cada um.
  3. Reunir as evidências das etapas da onda.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha vira reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-3.md`
- **Checklist de conclusão:**
  - [ ] Tabela de jobs com uma linha por job, todos com sucesso nas últimas 24 h ou motivo registrado
  - [ ] Tabela de workflows com a última conclusão de cada um
  - [ ] Etapas bloqueadas por decisão listadas com a decisão que falta
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
