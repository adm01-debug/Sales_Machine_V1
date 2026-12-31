# Onda 8 — Limpeza de estrutura sem uso (E129 a E133)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Uma única limpeza: a tabela de quotas por canal, vazia e sem uso desde julho. Só acontece se o dono confirmar D11 (recomendação: remover).

### E129 — Preparar a remoção da tabela de quotas por canal

- **Rastreio:** PC-10 · QA-F11 · QA-R3
- **Onda / ordem:** Onda 8 · depois de E085 e E114
- **Objetivo de negócio:** tirar do banco uma peça que não limita nada e confunde quem lê (o limite real é o teto diário por remetente e a verba por canal).
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D11
- **Contexto mínimo:** a fonte registra `channel_quotas` vazia (a carga inicial falhou em julho) e sem efeito: o robô usa `compute_daily_cap` + `sender_health`. Em `b105445` não há nenhum `.from("channel_quotas")` em `src/`. A alternativa (popular por usuário, recomendação 3 do QA) exigiria desenhar uma regra de quota que hoje não existe.
- **Escopo — fazer:**
  1. Conferir: `select count(*) from channel_quotas`; dependências (`pg_depend`, visões, funções, políticas) no retrato atual.
  2. Se a contagem for 0 e não houver dependente: migration nova com `drop table`; cabeçalho com o `create table` original para rollback.
  3. Se houver linha ou dependente: parar e levar ao dono.
  4. PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não remover `compute_daily_cap`, `sender_health` nem `channel_budgets`.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_remover_channel_quotas.sql`
- **Checklist de conclusão:**
  - [ ] Contagem = 0 e lista de dependentes vazia (saídas registradas)
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando) para D11 e para a PR
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, saídas das consultas.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E130 — Aplicar a remoção da tabela de quotas

- **Rastreio:** PC-10 · QA-F11
- **Onda / ordem:** Onda 8 · depois de E129
- **Objetivo de negócio:** banco sem a peça morta.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D11
- **Contexto mínimo:** migration de E129 aprovada; contagem conferida de novo na hora.
- **Escopo — fazer:**
  1. Conferir o ref do projeto; refazer a contagem (tem que ser 0).
  2. Aplicar a migration.
  3. Conferir uma rodada de cada robô.
- **Escopo — NÃO fazer:** não aplicar se a contagem for diferente de 0.
- **Arquivos/objetos esperados:** tabela `channel_quotas` removida
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select to_regclass('public.channel_quotas')` → nulo
  - [ ] Robôs com rodada `succeeded` depois da aplicação (saída registrada)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** recriar a tabela vazia com o `create table` do cabeçalho da migration.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E131 — Tirar a tabela de quotas dos documentos

- **Rastreio:** PC-10 · BM-06
- **Onda / ordem:** Onda 8 · depois de E130 · paralelizável com E132
- **Objetivo de negócio:** os documentos descrevem o limite que existe de verdade.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** documentos vivos que citam a tabela: `02-arquitetura-engenharia/03-modelagem-dados.md`, `.contexto-compartilhado/dicionario-dados.md`, `.contexto-compartilhado/pendencias-conhecidas.md`, `docs/agentes/banco.md`. Os históricos (`docs/qa-report-2026-07-22.md`, `docs/benchmark-sales-machine.md`) não são reescritos: recebem só uma nota datada.
- **Escopo — fazer:**
  1. Remover/ajustar as menções nos 4 documentos vivos, dizendo qual é o mecanismo de limite vigente.
  2. Nota datada de uma linha no topo dos 2 documentos históricos.
- **Escopo — NÃO fazer:** não editar arquivos gerados (`types.ts`, `dump-arquitetura.json`, `inventario/`, `graphify-out/`) — são de E132.
- **Arquivos/objetos esperados:** os 6 documentos citados
- **Checklist de conclusão:**
  - [ ] `rg -n "channel_quotas" 02-arquitetura-engenharia .contexto-compartilhado/dicionario-dados.md docs/agentes` → 0 ocorrências (ou só a frase "removida em <data>")
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E132 — Atualizar tipos e índices gerados depois da remoção

- **Rastreio:** PC-10
- **Onda / ordem:** Onda 8 · depois de E130 · paralelizável com E131
- **Objetivo de negócio:** as fontes geradas param de listar a tabela.
- **Tipo:** documentação/gerados · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** mesma regra de E029 e E113.
- **Escopo — fazer:**
  1. Regenerar `types.ts` e `dump-arquitetura.json`.
  2. Rodar a CI completa (um tipo removido pode quebrar import esquecido).
- **Escopo — NÃO fazer:** não editar `types.ts` à mão.
- **Arquivos/objetos esperados:** `src/integrations/supabase/types.ts`, `.contexto-compartilhado/dump-arquitetura.json`
- **Checklist de conclusão:**
  - [ ] `rg -n "channel_quotas" src` → 0 ocorrências
  - [ ] CI da PR verde
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E133 — Verificação da Onda 8

- **Rastreio:** PC-10 · QA-F11 · QA-R3
- **Onda / ordem:** Onda 8 · última etapa da onda · depois de E131 e E132
- **Objetivo de negócio:** limpeza concluída sem efeito colateral.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a tabela não tinha leitor; a prova é a operação seguir igual.
- **Escopo — fazer:**
  1. Conferir 24 h de rodadas dos robôs e a ausência de erro novo no log da aplicação citando a tabela.
  2. Registrar o fechamento do item no inventário.
- **Escopo — NÃO fazer:** não iniciar outra limpeza.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-8.md`
- **Checklist de conclusão:**
  - [ ] Rodadas das últimas 24 h `succeeded` (saída registrada)
  - [ ] Busca no log por `channel_quotas` → 0 ocorrências nas 24 h
  - [ ] Inventário atualizado: PC-10, QA-F11, QA-R3 → resolvidos (E129–E132)
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
