# Onda 1 — O que o lead e o operador sentem (parte B: E020 a E032)

> Continuação de `01-onda-1-a.md`. Aqui ficam o e-mail de confirmação, o aviso de IA na primeira mensagem e a sinalização dos canais sociais.

### E020 — Enviar automaticamente o e-mail de confirmação do cadastro

- **Rastreio:** RF-16 · FL-C
- **Onda / ordem:** Onda 1 · depois de E019
- **Objetivo de negócio:** quem preenche o formulário recebe o e-mail de confirmação sem depender do operador.
- **Tipo:** integração (envio transacional) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D07
- **Contexto mínimo:** `src/lib/lead-forms-delivery.server.ts:1-8` explica que o SINGU só envia para contato já cadastrado, por isso o envio ficou para "um worker futuro". Um provedor novo é custo novo e segredo novo.
- **Escopo — fazer:**
  1. Implementar o envio pelo caminho escolhido em D07, lendo credencial em tempo de requisição (padrão de `src/integrations/external/config.server.ts`).
  2. Fazer `deliverConfirmation` devolver `delivered: true` só quando o provedor aceitar; em falha, manter o cadastro pendente e visível na tela de E019.
  3. Teste com provedor simulado (sucesso e falha).
- **Escopo — NÃO fazer:** não enviar e-mail de teste para endereço de lead; não gravar credencial em arquivo; não mudar a regra de expiração do token.
- **Arquivos/objetos esperados:** `src/lib/lead-forms-delivery.server.ts`; cliente do provedor em `src/integrations/` (`⚠ confirmar` nome na execução)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando), com o provedor e o custo aceitos
  - [ ] Teste "falha do provedor mantém pendente" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Cadastro de teste com e-mail do próprio dono muda de `pending` para `confirmed` (consulta registrada)
  - [ ] Inventário atualizado: RF-16 → resolvido (E019, E020)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR (a tela de E019 continua valendo).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E021 — Preparar a migration da configuração do aviso de IA

- **Rastreio:** PC-18 · RF-25 · QA-F5
- **Onda / ordem:** Onda 1 · depois de E005 · paralelizável com E012, E016
- **Objetivo de negócio:** ter onde guardar o texto do aviso "você está falando com uma IA".
- **Tipo:** banco (migration revisável) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D06 · D10
- **Contexto mínimo:** a regra crítica 8 (aviso de IA na primeira mensagem) não tem implementação: a tabela `agent_identity_config` só existe na migration `009`, gravada em base64 e nunca aplicada; `rg -i "disclosure|agent_identity" src` = 0.
- **Escopo — fazer:**
  1. Escrever migration nova, em texto, criando a tabela de configuração do aviso (texto obrigatório, campanha e canal opcionais, no máximo um registro global), com RLS: leitura para admin/operator, escrita só admin.
  2. Incluir o registro global com o texto aprovado em D06.
  3. Descrever no corpo da PR o plano de rollback (`DROP TABLE`) e a consulta de verificação.
- **Escopo — NÃO fazer:** não decodificar e reaplicar a `009`; não criar os demais campos de persona daquela migration; não aplicar em produção nesta etapa.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_aviso_ia_config.sql` (arquivo novo)
- **Checklist de conclusão:**
  - [ ] Migration nova contém `ENABLE ROW LEVEL SECURITY` e as policies no mesmo arquivo
  - [ ] CI da PR verde
  - [ ] Plano de rollback e consulta de verificação escritos na PR
  - [ ] PR aberta e **não mergeada** até a aprovação registrada em E022
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** fechar a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E022 — Aplicar em produção a migration do aviso de IA

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E021
- **Objetivo de negócio:** a configuração do aviso passa a existir no banco real.
- **Tipo:** banco (DDL em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D06
- **Contexto mínimo:** ordem da casa: arquivo → PR → merge → aplicar com o dono (`docs/agentes/banco.md`).
- **Escopo — fazer:**
  1. Com a aprovação, mergear a PR de E021 e aplicar a migration no projeto oficial.
  2. Rodar a consulta de verificação.
- **Escopo — NÃO fazer:** não aplicar a partir de branch aberta; não editar a migration depois de aplicada.
- **Arquivos/objetos esperados:** tabela nova do aviso no schema `public`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Estado anterior registrado: a tabela não existia (consulta em `information_schema.tables` → 0 linhas)
  - [ ] PR de E021 mergeada na main
  - [ ] Depois de aplicar: a tabela existe, tem RLS ligado e exatamente 1 registro global
- **Evidência a anexar no fechamento:** saídas das consultas antes e depois.
- **Rollback:** `DROP TABLE` da tabela nova (sem dado de cliente) por migration nova.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E023 — Função única que decide e aplica o aviso de IA na primeira mensagem

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E022
- **Objetivo de negócio:** uma só regra, testada, para "esta é a primeira mensagem a este contato neste canal?".
- **Tipo:** código (lógica pura + leitura) · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D06
- **Contexto mínimo:** há cinco caminhos de envio (`tick-cadence`, `tick-journeys`, `tick-marketing`, `agent-tools/send-message`, `decideApproval`); todos já chamam `check_consent` antes de enviar.
- **Escopo — fazer:**
  1. Criar módulo com a função pura "aplicar aviso" (texto + mensagem → mensagem com aviso) e a consulta "já houve toque de saída enviado a este contato neste canal?".
  2. Testes: primeira mensagem recebe o aviso; segunda não; sem configuração, o envio falha fechado (não sai sem aviso).
- **Escopo — NÃO fazer:** não ligar em nenhum caminho de envio aqui; não alterar `check_consent`.
- **Arquivos/objetos esperados:** `src/lib/ai-disclosure.ts` e `src/lib/ai-disclosure.test.ts` (nomes sugeridos, `⚠ confirmar`)
- **Checklist de conclusão:**
  - [ ] Três testes descritos acima passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] `rg -n "ai-disclosure" src/routes` → 0 (ainda não ligado; a ligação é E024–E027)
- **Evidência a anexar no fechamento:** link da PR e id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E024 — Ligar o aviso de IA no robô de cadência

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E023 e E013 (mesmo arquivo) · paralelizável com E025, E026, E027
- **Objetivo de negócio:** a primeira mensagem 1:1 de cada contato avisa que é IA.
- **Tipo:** código (worker) · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (D06 já aplicada em E022)
- **Contexto mínimo:** `src/routes/api/public/hooks/tick-cadence.ts` obtém o texto do FATOR X (L209–215) e despacha por canal depois dos gates.
- **Escopo — fazer:**
  1. Aplicar a função de E023 ao texto antes do despacho e antes de gravar o toque (inclusive quando o toque vai para aprovação humana).
  2. Teste no arquivo de testes do worker.
- **Escopo — NÃO fazer:** não mudar ordem nem conteúdo dos gates; não alterar o texto de reserva usado quando o FATOR X falha.
- **Arquivos/objetos esperados:** `src/routes/api/public/hooks/tick-cadence.ts` e seu teste
- **Checklist de conclusão:**
  - [ ] Teste "primeiro toque da cadência leva o aviso" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Verificação em produção fica em E030
- **Evidência a anexar no fechamento:** link da PR e id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E025 — Ligar o aviso de IA nas jornadas

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E023 · paralelizável com E024, E026, E027
- **Objetivo de negócio:** a primeira mensagem enviada por uma jornada avisa que é IA.
- **Tipo:** código (worker) · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `src/routes/api/public/hooks/tick-journeys.ts` chama `check_consent` na L229 e despacha por `src/lib/journey-dispatch.server.ts`.
- **Escopo — fazer:**
  1. Aplicar a função de E023 no ponto de despacho do nó de envio.
  2. Teste em `src/lib/journeys.server.test.ts` ou no teste do worker (`⚠ confirmar` qual cobre o despacho).
- **Escopo — NÃO fazer:** não tocar na liberação de `locked_until` nem nos demais tipos de nó.
- **Arquivos/objetos esperados:** `src/routes/api/public/hooks/tick-journeys.ts`, `src/lib/journey-dispatch.server.ts`
- **Checklist de conclusão:**
  - [ ] Teste "primeiro envio da jornada leva o aviso" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Verificação em produção fica em E030
- **Evidência a anexar no fechamento:** link da PR e id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E026 — Ligar o aviso de IA nas campanhas de marketing

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E023 · paralelizável com E024, E025, E027
- **Objetivo de negócio:** a primeira mensagem de campanha a cada contato avisa que é IA.
- **Tipo:** código (worker) · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `src/routes/api/public/hooks/tick-marketing.ts` chama `check_consent` na L142 e envia o conteúdo do modelo aprovado.
- **Escopo — fazer:**
  1. Aplicar a função de E023 ao corpo antes do envio.
  2. Teste em `tick-marketing.test.ts`.
- **Escopo — NÃO fazer:** não mudar o preflight nem a contagem de orçamento.
- **Arquivos/objetos esperados:** `src/routes/api/public/hooks/tick-marketing.ts` e seu teste
- **Checklist de conclusão:**
  - [ ] Teste "primeiro envio de campanha leva o aviso" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Verificação em produção fica em E030
- **Evidência a anexar no fechamento:** link da PR e id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E027 — Ligar o aviso de IA no envio manual do agente e na aprovação humana

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E023 · paralelizável com E024, E025, E026
- **Objetivo de negócio:** nenhum caminho de envio fica de fora do aviso.
- **Tipo:** código (endpoint + server function) · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** os outros dois caminhos são `src/routes/api/public/agent-tools/send-message.ts` (consentimento na L66) e `decideApproval` em `src/lib/orchestrator.functions.ts` (L360; consentimento na L388).
- **Escopo — fazer:**
  1. Aplicar a função de E023 nos dois pontos, depois do gate de consentimento.
  2. Acrescentar caso em `send-message.test.ts`; criar teste para `decideApproval` se não houver (`⚠ confirmar`).
- **Escopo — NÃO fazer:** não alterar a autenticação por bearer nem a validação Zod.
- **Arquivos/objetos esperados:** `src/routes/api/public/agent-tools/send-message.ts`, `src/lib/orchestrator.functions.ts`
- **Checklist de conclusão:**
  - [ ] Testes dos dois caminhos passam na CI da PR
  - [ ] `rg -l "ai-disclosure" src/routes src/lib/orchestrator.functions.ts` lista os 5 caminhos de envio
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E028 — Tela de administração do texto do aviso de IA

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E022 · paralelizável com E024–E027
- **Objetivo de negócio:** o dono muda o texto do aviso sem depender de programador.
- **Tipo:** código-front + server function · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D06 (quem pode editar)
- **Contexto mínimo:** a tela `/compliance` já reúne termos e violações (`src/routes/_authenticated/compliance.tsx`, `src/lib/compliance.functions.ts`).
- **Escopo — fazer:**
  1. Server functions de ler e salvar o aviso (só admin, Zod, tamanho máximo).
  2. Bloco na tela `/compliance` com estados de carregando, erro e salvo.
- **Escopo — NÃO fazer:** não permitir texto vazio; não criar edição por campanha nesta etapa.
- **Arquivos/objetos esperados:** `src/lib/compliance.functions.ts`, `src/routes/_authenticated/compliance.tsx`
- **Checklist de conclusão:**
  - [ ] Teste "operator não salva; admin salva; texto vazio é recusado" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Em produção: salvar um texto pela tela e ler de volta no banco (`select` do registro global) → igual
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E029 — Atualizar tipos, índice e dicionário depois da migration do aviso

- **Rastreio:** PC-18
- **Onda / ordem:** Onda 1 · depois de E022 · paralelizável com E023
- **Objetivo de negócio:** os agentes seguintes enxergam a tabela nova nas fontes de consulta.
- **Tipo:** documentação/gerados · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a Lei 12 do repositório pede regenerar `.contexto-compartilhado/dump-arquitetura.json` (`python3 scripts/gerar-dump-arquitetura.py`) e atualizar `dicionario-dados.md` no mesmo ciclo; `src/integrations/supabase/types.ts` é gerado do banco real.
- **Escopo — fazer:**
  1. Regenerar `types.ts` a partir do banco (`⚠ confirmar` o comando usado pelo projeto) e o `dump-arquitetura.json`.
  2. Acrescentar a tabela ao `dicionario-dados.md` e corrigir a regra crítica 8 para "implementada".
- **Escopo — NÃO fazer:** não editar `types.ts` à mão; não mexer em `AGENTS.md` aqui (é E134).
- **Arquivos/objetos esperados:** `src/integrations/supabase/types.ts`, `.contexto-compartilhado/dump-arquitetura.json`, `.contexto-compartilhado/dicionario-dados.md`
- **Checklist de conclusão:**
  - [ ] `rg -n "<nome da tabela do aviso>" src/integrations/supabase/types.ts .contexto-compartilhado/dump-arquitetura.json` → ocorrências nos dois
  - [ ] CI da PR verde (tipos compilam)
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR e saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E030 — Verificação: o primeiro toque de cada contato novo contém o aviso

- **Rastreio:** PC-18 · RF-25
- **Onda / ordem:** Onda 1 · depois de E024, E025, E026 e E027
- **Objetivo de negócio:** provar em produção que o aviso sai de verdade.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o texto enviado fica em `contact_touchpoints.payload`. É proibido disparar mensagem a lead real só para testar.
- **Escopo — fazer:**
  1. Depois do deploy de E027, consultar os primeiros toques de saída por contato e canal criados desde então.
  2. Contar quantos contêm o texto do aviso vigente.
- **Escopo — NÃO fazer:** não copiar conteúdo de mensagem para o plano (só contagens); nenhuma escrita.
- **Arquivos/objetos esperados:** tabela `contact_touchpoints` (leitura).
- **Checklist de conclusão:**
  - [ ] Contagem "primeiros toques desde o deploy" = contagem "primeiros toques com o aviso" (ou "sem envio no período", repetir em 7 dias)
  - [ ] Resultado registrado no plano + decisão de fluxo (ok → liberar E054; diferença → reabrir a etapa do caminho que falhou)
  - [ ] Inventário atualizado: PC-18 e RF-25 → resolvidos (E021–E030)
- **Evidência a anexar no fechamento:** saída da consulta.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E031 — Sinalizar na tela que LinkedIn e Instagram ainda não enviam

- **Rastreio:** PC-11 · BM-OP1
- **Onda / ordem:** Onda 1 · depois de E003 · paralelizável com E016, E019
- **Objetivo de negócio:** o operador não monta campanha contando com um canal que não dispara nada.
- **Tipo:** código-front · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D12
- **Contexto mínimo:** os canais sociais são stub por projeto: sem provedor configurado, o envio vira `pending_provider` (`src/integrations/social/types.ts`). Os canais aparecem como opção em `src/routes/_authenticated/prospecting.tsx` (L22, L158) e em `campaigns.$id.tsx` (L439).
- **Escopo — fazer:**
  1. Conferir nas duas telas o que já é mostrado junto dos canais sociais.
  2. Onde faltar, exibir o rótulo "sem provedor — não envia" e impedir que a campanha tenha só canais sociais.
- **Escopo — NÃO fazer:** não remover os canais do enum nem o adaptador; não configurar provedor.
- **Arquivos/objetos esperados:** `src/routes/_authenticated/prospecting.tsx`, `src/routes/_authenticated/campaigns.$id.tsx`
- **Checklist de conclusão:**
  - [ ] `rg -n "não envia" src/routes/_authenticated/prospecting.tsx src/routes/_authenticated/campaigns.\$id.tsx` → ao menos 1 ocorrência em cada tela
  - [ ] CI da PR verde
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: PC-11 → sinalizado (E031); contratação segue em D12
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E032 — Verificação da Onda 1

- **Rastreio:** DEP-01 · AG-12 · FL-A4 · PC-24 · RF-16 · PC-18 · PC-11
- **Onda / ordem:** Onda 1 · última etapa da onda · depois de E007, E009, E015, E017, E019, E030 e E031
- **Objetivo de negócio:** fechar a onda com prova de que o lead está protegido antes de ligar qualquer robô novo.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a Onda 3 liga o robô de cadência; ela só começa se esta verificação fechar.
- **Escopo — fazer:**
  1. Reunir as evidências de E007, E009, E015, E017, E019, E030 e E031 numa tabela "comportamento × prova".
  2. Conferir que a produção está `READY` no HEAD da main.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha vira reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-1.md`
- **Checklist de conclusão:**
  - [ ] Tabela com 7 linhas, cada uma com link de PR, id de deploy e saída de consulta ou request
  - [ ] Deployment de produção `READY` no SHA do HEAD da main (id registrado)
  - [ ] Etapas bloqueadas por decisão listadas com a decisão que falta
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
