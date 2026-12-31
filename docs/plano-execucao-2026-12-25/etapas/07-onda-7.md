# Onda 7 — Proteção quando um sistema vizinho cai (E121 a E128)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Recomendação 4 do relatório de QA de 22/07 ("pausa automática por provedor depois de erros consecutivos"). Só começa com o robô de cadência já rodando (E056) e com D22 respondida.

### E121 — Lógica do disjuntor por provedor, isolada e testada

- **Rastreio:** QA-R4 · RNF-05
- **Onda / ordem:** Onda 7 · depois de E056 · paralelizável com E127
- **Objetivo de negócio:** quando LUX, SINGU ou FATOR X saem do ar, o sistema para de insistir e não queima as tentativas dos leads.
- **Tipo:** código-back · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo:** hoje cada falha de provedor conta como tentativa do toque (backoff e, no limite, `dead_letter`). Uma queda de uma hora do SINGU pode levar alvos saudáveis ao fim das tentativas.
- **Escopo — fazer:**
  1. Função pura com três estados (fechado, aberto, meio-aberto): N erros 5xx/tempo esgotado seguidos abrem; depois de T minutos, uma chamada de teste decide. N e T vêm de D22 (recomendação: 5 erros, 10 minutos).
  2. Testes: abre no N-ésimo erro; erro 4xx não conta; meio-aberto fecha no sucesso e reabre na falha.
- **Escopo — NÃO fazer:** não ligar em nenhum robô ainda; não criar tabela.
- **Arquivos/objetos esperados:** `src/lib/circuit-breaker.ts` e o teste ao lado
- **Checklist de conclusão:**
  - [ ] 4 casos de teste passam na CI da PR
  - [ ] `git diff --stat` da PR mostra só os dois arquivos novos
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E122 — Preparar a tabela de estado do disjuntor

- **Rastreio:** QA-R4
- **Onda / ordem:** Onda 7 · depois de E121
- **Objetivo de negócio:** o estado "provedor pausado" vale para todas as rodadas, não só para uma.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D22
- **Contexto mínimo:** os robôs rodam em requisições separadas; o estado precisa ficar no banco. Tabela nova nasce com RLS, por regra do projeto.
- **Escopo — fazer:**
  1. Migration nova: tabela de uma linha por provedor (estado, erros seguidos, aberto até, última mudança), com RLS ligada, leitura para administrador/operador e escrita só pelo papel de serviço.
  2. Rollback no cabeçalho (`drop table`); PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não guardar corpo de erro do provedor.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_estado_disjuntor_provedor.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com RLS, políticas e rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E123 — Aplicar a tabela do disjuntor e atualizar os tipos

- **Rastreio:** QA-R4
- **Onda / ordem:** Onda 7 · depois de E122
- **Objetivo de negócio:** base pronta para ligar a proteção.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D22
- **Contexto mínimo:** migration de E122 aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Regenerar `types.ts`, `dump-arquitetura.json` e acrescentar a tabela ao dicionário de dados (PR própria).
- **Escopo — NÃO fazer:** não inserir linhas à mão.
- **Arquivos/objetos esperados:** tabela nova; `src/integrations/supabase/types.ts`, `.contexto-compartilhado/dump-arquitetura.json`, `.contexto-compartilhado/dicionario-dados.md`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select relrowsecurity from pg_class where relname = '<tabela>'` → `true`
  - [ ] `pg_policies` da tabela registrado
  - [ ] PR dos gerados com CI verde e mergeada
- **Evidência a anexar no fechamento:** saídas das consultas, link da PR.
- **Rollback:** `drop table` (comando no cabeçalho da migration) e reverter a PR dos gerados.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E124 — Ligar o disjuntor nos envios (SINGU e FATOR X)

- **Rastreio:** QA-R4 · RNF-05
- **Onda / ordem:** Onda 7 · depois de E123
- **Objetivo de negócio:** provedor fora do ar pausa os envios daquele provedor sem gastar tentativa de ninguém.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo:** os três robôs de envio chamam os clientes de `src/integrations/external/` (`singu.server.ts`, `fatorx.server.ts`). Quando o agente falha, a cadência hoje usa um texto reserva fixo (`tick-cadence.ts`, perto da L213): com o disjuntor aberto para o FATOR X, a regra é adiar, não enviar o texto reserva.
- **Escopo — fazer:**
  1. Envolver as chamadas de envio dos três robôs: disjuntor aberto → não chama, reagenda o item sem somar tentativa, conta em `blocked_provider` na resposta do hook.
  2. Registrar sucesso/erro no estado do disjuntor a cada chamada.
  3. Testes por robô: aberto não chama o provedor e não soma tentativa.
- **Escopo — NÃO fazer:** não mudar backoff nem limite de tentativas; não tocar no LUX (E125).
- **Arquivos/objetos esperados:** `tick-cadence.ts`, `tick-journeys.ts`, `tick-marketing.ts` em `src/routes/api/public/hooks/` e seus testes
- **Checklist de conclusão:**
  - [ ] Testes "aberto não chama e não soma tentativa" passam na CI da PR (3 robôs)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Robôs com rodadas `succeeded` nas 24 h seguintes e disjuntores em "fechado" (consulta registrada)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E125 — Ligar o disjuntor nas chamadas ao LUX

- **Rastreio:** QA-R4
- **Onda / ordem:** Onda 7 · depois de E124
- **Objetivo de negócio:** a tela de prospecção avisa "LUX indisponível" em vez de travar ou falhar em cascata.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo:** o cliente do LUX fica em `src/integrations/external/lux.server.ts` e é usado pelas ações de servidor da prospecção.
- **Escopo — fazer:**
  1. Envolver as chamadas do cliente do LUX com o disjuntor.
  2. Ação de servidor devolve erro claro quando aberto; a tela mostra a mensagem e quando tentar de novo.
  3. Teste: aberto devolve o erro sem chamar o LUX.
- **Escopo — NÃO fazer:** não criar cache de resultados do LUX.
- **Arquivos/objetos esperados:** `src/integrations/external/lux.server.ts`, a ação de servidor que o chama e o teste
- **Checklist de conclusão:**
  - [ ] Teste passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E126 — Alerta operacional quando um provedor é pausado

- **Rastreio:** QA-R4 · RF-19
- **Onda / ordem:** Onda 7 · depois de E125
- **Objetivo de negócio:** o operador fica sabendo na hora que um sistema vizinho caiu e que os envios estão em espera.
- **Tipo:** código-back + código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** os alertas são montados por `buildOpsAlerts` (`src/lib/ops-alerts.ts:87`) e avaliados a cada 15 minutos pelo robô de alertas, com trava de repetição.
- **Escopo — fazer:**
  1. Regra nova: disjuntor aberto → alerta crítico com o nome do provedor e desde quando.
  2. Mostrar o estado dos disjuntores na tela `/ops`.
  3. Teste da regra.
- **Escopo — NÃO fazer:** não criar canal de notificação novo.
- **Arquivos/objetos esperados:** `src/lib/ops-alerts.ts`, `src/lib/ops.functions.ts`, `src/routes/_authenticated/ops.tsx` e teste
- **Checklist de conclusão:**
  - [ ] Teste da regra passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Tela `/ops` mostra os três provedores com estado (registro do teste manual com data)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E127 — Verificar quantos remetentes de e-mail existem de fato

- **Rastreio:** QA-R5 · BM-OP3
- **Onda / ordem:** Onda 7 · depois de E005 · paralelizável com E121
- **Objetivo de negócio:** dar ao dono o dado para decidir se rodízio de remetentes faz sentido agora.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D22
- **Contexto mínimo:** a recomendação 5 do QA pede rodízio de remetente por saúde. No código, o "remetente" é o agente da campanha (`tick-cadence.ts:112`: `fatorx_agent_id` ou `default`). Com um remetente só, não há o que rodiziar. O benchmark também pede revisão semanal da saúde dos remetentes.
- **Escopo — fazer:**
  1. `select sender_id, count(*), min(day), max(day), sum(sent) from sender_health group by 1`.
  2. Registrar quantos remetentes distintos enviaram nos últimos 30 dias e levar o número a D22.
- **Escopo — NÃO fazer:** não implementar rodízio.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-7-remetentes.md`
- **Checklist de conclusão:**
  - [ ] Saída da consulta registrada
  - [ ] Número de remetentes distintos anotado e levado a D22
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E128 — Verificação da Onda 7

- **Rastreio:** QA-R4 · QA-R5
- **Onda / ordem:** Onda 7 · última etapa da onda · depois de E126 e E127
- **Objetivo de negócio:** prova de que uma queda de provedor pausa e retoma sozinha.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** não se derruba provedor de verdade para testar; o teste usa o estado do disjuntor.
- **Escopo — fazer:**
  1. Com o sim do dono, em horário de baixo uso: marcar o disjuntor do SINGU como aberto por 10 minutos.
  2. Conferir: rodadas do robô com `blocked_provider` > 0, nenhuma tentativa somada, alerta crítico criado.
  3. Depois do prazo: disjuntor volta a fechado sozinho e os envios retomam.
- **Escopo — NÃO fazer:** não mexer na configuração do provedor.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-7.md`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Contadores das rodadas durante a pausa registrados
  - [ ] `select max(attempts)` dos toques afetados igual antes e depois (saída registrada)
  - [ ] Estado "fechado" depois do prazo e primeira rodada normal registrados
  - [ ] PR do arquivo de evidências mergeada; inventário atualizado: QA-R4 → resolvido (E121–E126)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** marcar o disjuntor como fechado.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
