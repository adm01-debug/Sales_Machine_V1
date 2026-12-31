# Onda 1 — O que o lead e o operador sentem (parte A: E006 a E019)

> Objetivo da onda: nenhuma pessoa recebe mensagem depois de responder ou pedir para sair, todo link enviado abre, e a primeira mensagem avisa que é IA.
> Só começa depois de E001–E003. Etapas com consulta ao banco esperam E004–E005.

### E006 — Diagnosticar o deploy de produção bloqueado na Vercel

- **Rastreio:** DEP-01 · PC-27 (🔄)
- **Onda / ordem:** Onda 1 · depois de E002 · paralelizável com E008, E016
- **Objetivo de negócio:** saber por que a versão atual do sistema não está no ar.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** em 31/12 o deployment de produção do commit `b105445` (29/12, 15:55 UTC) estava `BLOCKED`; o último `READY` de produção era o do commit `6fe0ae0` (27/12). Deployments de branches aparecem `CANCELED` ou `BLOCKED`. A pendência PC-27 (08/11) registrava previews em `ERROR`, com causa não verificada.
- **Escopo — fazer:**
  1. Listar os deployments do projeto `sales-machine-v1` com `target=production` e registrar `state` e SHA.
  2. Abrir o deployment bloqueado (log ou página de inspeção) e copiar o motivo exato dado pela Vercel.
  3. Classificar o motivo: autor do commit, limite da conta, proteção do projeto ou erro de build.
- **Escopo — NÃO fazer:** não republicar; não alterar configuração do projeto.
- **Arquivos/objetos esperados:** nenhum arquivo; projeto Vercel `sales-machine-v1`.
- **Checklist de conclusão:**
  - [ ] Lista de deployments de produção registrada (id, state, SHA, data)
  - [ ] Motivo do `BLOCKED` registrado com o texto da Vercel, ou `não verificado — motivo`
  - [ ] Resultado registrado no plano + decisão de fluxo (seguir para E007 / fechar se a produção já estiver `READY` no HEAD)
- **Evidência a anexar no fechamento:** saída da listagem e o texto do motivo.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E007 — Republicar a main em produção e confirmar que subiu

- **Rastreio:** DEP-01
- **Onda / ordem:** Onda 1 · depois de E006
- **Objetivo de negócio:** o que está aprovado na main volta a ser o que o operador usa.
- **Tipo:** infra/deploy · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma (precisa só do "sim" do dono para publicar)
- **Contexto mínimo:** merge na main gera deploy de produção por integração Git (`docs/agentes/deploy-lovable.md`). O deploy do HEAD ficou bloqueado; a produção serve um commit anterior.
- **Escopo — fazer:**
  1. Aplicar a correção apontada em E006 (por exemplo, republicar o HEAD com um autor aceito pela conta).
  2. Confirmar o deployment `READY`, `target: production`, no SHA do HEAD.
  3. Pedir a página inicial no domínio de produção e registrar o status HTTP.
- **Escopo — NÃO fazer:** não mudar plano da conta nem configuração de proteção sem o dono; não reescrever histórico.
- **Arquivos/objetos esperados:** projeto Vercel `sales-machine-v1`.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Id do deployment anterior `READY` registrado (ponto de retorno)
  - [ ] Deployment novo com `state: READY`, `target: production`, SHA = HEAD da main
  - [ ] `curl -s -o /dev/null -w '%{http_code}'` na página inicial do domínio de produção → `200`
  - [ ] Inventário atualizado: DEP-01 → resolvido (E007)
- **Evidência a anexar no fechamento:** id do deployment e saída do `curl`.
- **Rollback:** promover de volta o deployment `READY` anterior registrado no checklist.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E008 — Verificar o domínio de produção e o endereço usado nos links enviados

- **Rastreio:** AG-11 · AG-12
- **Onda / ordem:** Onda 1 · depois de E002 · paralelizável com E006, E016
- **Objetivo de negócio:** o lead não recebe link de descadastro ou de confirmação que não abre.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `docs/agentes/deploy-lovable.md` registra que o domínio que serve a produção não foi verificado e que os links (rastreamento, descadastro, confirmação) são montados com a variável `PUBLIC_SITE_URL` (`src/lib/lead-forms-delivery.server.ts:14-17`). Se ela divergir do host real, o link quebra.
- **Escopo — fazer:**
  1. Listar os domínios/aliases de produção do projeto na Vercel.
  2. Ler o valor de `PUBLIC_SITE_URL` no ambiente Production (é endereço público, não segredo) e comparar com o alias.
  3. Pedir `GET <PUBLIC_SITE_URL>/confirmar` e registrar o status.
- **Escopo — NÃO fazer:** não ler nem registrar valor de nenhuma outra variável.
- **Arquivos/objetos esperados:** nenhum arquivo.
- **Checklist de conclusão:**
  - [ ] Alias de produção registrado
  - [ ] Valor de `PUBLIC_SITE_URL` registrado e comparado com o alias (igual / diferente)
  - [ ] `GET <PUBLIC_SITE_URL>/confirmar` → status registrado
  - [ ] Resultado registrado no plano + decisão de fluxo (igual → fechar AG-11 e AG-12; diferente → E009)
- **Evidência a anexar no fechamento:** saídas das três leituras.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E009 — Corrigir o endereço dos links no ambiente de produção (só se E008 apontar diferença)

- **Rastreio:** AG-12
- **Onda / ordem:** Onda 1 · depois de E008 e E007
- **Objetivo de negócio:** todo link que sai numa mensagem abre no site certo.
- **Tipo:** infra/configuração · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D03 (qual é o host oficial)
- **Contexto mínimo:** ver E008. A variável vive no ambiente do destino (Vercel → Environment Variables).
- **Escopo — fazer:**
  1. Com o "sim" do dono, gravar em `PUBLIC_SITE_URL` (Production) o host decidido em D03.
  2. Republicar e confirmar `READY`.
  3. Gerar um link de descadastro num ambiente de teste do operador e abrir.
- **Escopo — NÃO fazer:** não tocar em outras variáveis; não enviar mensagem a lead real para testar.
- **Arquivos/objetos esperados:** variável `PUBLIC_SITE_URL` do projeto Vercel.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) e valor anterior anotado
  - [ ] Deployment `READY` em produção depois da troca (id registrado)
  - [ ] `GET <PUBLIC_SITE_URL>/api/public/unsubscribe` sem token → resposta do próprio sistema (não 404 de host errado)
  - [ ] Inventário atualizado: AG-12 → resolvido (E009), ou "fechado sem mudança" se E008 deu igual
- **Evidência a anexar no fechamento:** id do deployment e a resposta HTTP.
- **Rollback:** regravar o valor anterior e republicar.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E010 — Verificar no banco se alguma resposta de lead já virou estado "respondeu"

- **Rastreio:** FL-A4 · LP-10c · ARQ-10
- **Onda / ordem:** Onda 1 · depois de E005 · paralelizável com E011, E018
- **Objetivo de negócio:** confirmar se hoje o sistema percebe que o lead respondeu.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a documentação descreve "lead responde → toque `replied` → alvo `replied` → handoff" (`01-contexto-negocio/05-personas-e-jornadas.md`, Fluxo A, passo 4). No código de `b105445`, `src/routes/api/public/webhooks/singu.ts` só guarda o evento e trata palavra de descadastro; `rg '"replied"' src` só devolve leituras de painel, nenhuma escrita.
- **Escopo — fazer:**
  1. Contar `campaign_targets` por `state`.
  2. Contar `contact_touchpoints` por `status` e `direction`.
  3. Contar `sales_machine_events` por `source`, `event_type` e `status` nos últimos 30 dias.
- **Escopo — NÃO fazer:** não ler conteúdo de mensagem; nenhuma escrita.
- **Arquivos/objetos esperados:** tabelas `campaign_targets`, `contact_touchpoints`, `sales_machine_events` (leitura).
- **Checklist de conclusão:**
  - [ ] As três contagens registradas
  - [ ] Resposta registrada: existe algum alvo em `replied` ou toque `inbound`? Se sim, por qual caminho foi gravado
  - [ ] Resultado registrado no plano + decisão de fluxo (nada grava → seguir E011–E015; algo grava → revalidar E012 e E013 antes de executar)
- **Evidência a anexar no fechamento:** saída das consultas (só contagens).
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E011 — Obter do SINGU o formato dos eventos de resposta e de status de entrega

- **Rastreio:** FL-A4 · LP-10c · ARQ-10
- **Onda / ordem:** Onda 1 · depois de E003 · paralelizável com E010
- **Objetivo de negócio:** programar o tratamento de resposta sobre o formato real, não sobre suposição.
- **Tipo:** especificação com o dono · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D08
- **Contexto mínimo:** o webhook aceita `event_type`, `external_id` e `payload` livre (`webhooks/singu.ts:6-10`) e lê `direction`, `message`, `channel`, `contact_id` de forma tolerante. Não há contrato escrito dos eventos de resposta, entregue, lido e falha.
- **Escopo — fazer:**
  1. Pedir ao dono (ou extrair do SINGU) um exemplo real, sem dado pessoal, de cada evento: resposta, entregue, lido, falha.
  2. Registrar os campos que identificam o contato, a interação de origem, o canal e, no e-mail, os cabeçalhos de conversa.
  3. Escrever o contrato em `02-arquitetura-engenharia/05-contratos-api.md`, seção `webhooks/singu`.
- **Escopo — NÃO fazer:** não deduzir campos; não alterar código.
- **Arquivos/objetos esperados:** `02-arquitetura-engenharia/05-contratos-api.md`
- **Checklist de conclusão:**
  - [ ] Quatro exemplos anonimizados versionados no documento
  - [ ] Campo que liga a resposta ao toque de origem identificado por nome
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E012 — Registrar a resposta do lead e ligá-la ao toque de origem

- **Rastreio:** LP-10c · FL-A4
- **Onda / ordem:** Onda 1 · depois de E010 e E011
- **Objetivo de negócio:** o sistema passa a saber quem respondeu e a qual mensagem.
- **Tipo:** integração (webhook) · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D08
- **Contexto mínimo:** item 10 do plano do Lovable previa "webhook de reply usa `In-Reply-To` para vincular ao toque pai"; as colunas `email_message_id`, `email_in_reply_to` e `email_references` existem em `contact_touchpoints`, mas o webhook não as usa.
- **Escopo — fazer:**
  1. No webhook do SINGU, para evento de resposta, localizar o toque de saída pelo campo definido em E011.
  2. Marcar esse toque como `replied` e gravar um toque `inbound` com o mesmo `entity_id` e canal.
  3. Cobrir com teste usando `src/test/fake-supabase.ts`.
- **Escopo — NÃO fazer:** não mexer no bloco de palavra de descadastro nem na verificação de assinatura; não mudar o estado do alvo aqui (é E013).
- **Arquivos/objetos esperados:** `src/routes/api/public/webhooks/singu.ts`; teste novo ao lado (`⚠ confirmar` nome na execução)
- **Checklist de conclusão:**
  - [ ] Teste "resposta marca o toque de origem como replied e cria toque inbound" passa na CI da PR
  - [ ] PR mergeada na main
  - [ ] Deploy de produção `READY` no SHA (id registrado)
  - [ ] `select count(*) from contact_touchpoints where direction='inbound' and created_at > '<data do deploy>'` registrado (> 0 após a primeira resposta real, ou "sem resposta no período")
  - [ ] Inventário atualizado: LP-10c → resolvido (E012)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E013 — Parar a cadência quando o lead responde

- **Rastreio:** FL-A4
- **Onda / ordem:** Onda 1 · depois de E012
- **Objetivo de negócio:** quem respondeu não recebe a mensagem automática seguinte.
- **Tipo:** código (regra de cadência) · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D08
- **Contexto mínimo:** `src/routes/api/public/hooks/tick-cadence.ts` escolhe alvos em `queued` ou `running` (L42–49) e `src/lib/cadence-engine.ts` não consulta resposta (busca por `reply`/`inbound` nos dois arquivos = 0). A regra crítica 5 proíbe `UPDATE` direto no estado fora do fluxo do worker.
- **Escopo — fazer:**
  1. Dar ao motor de cadência o fato "há toque inbound depois do último envio" e a decisão "parar: respondeu".
  2. No worker, transicionar o alvo para `replied`, limpando `locked_until`; o trigger existente grava a transição em `campaign_target_events`.
  3. Teste de regressão no motor e no worker.
- **Escopo — NÃO fazer:** não disparar handoff (é E107); não alterar gates de consentimento, cooldown ou orçamento.
- **Arquivos/objetos esperados:** `src/lib/cadence-engine.ts`, `src/lib/cadence-engine.test.ts`, `src/routes/api/public/hooks/tick-cadence.ts`
- **Checklist de conclusão:**
  - [ ] Teste "alvo com resposta não gera próximo toque e vai para replied" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Consulta: toques `outbound` criados depois de um `inbound` do mesmo contato, para alvos em `replied` → 0 linhas
  - [ ] Inventário atualizado: FL-A4 → parada resolvida (E013); handoff segue em E105–E109
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E014 — Aplicar aos toques o status de entrega e leitura informado pelo SINGU

- **Rastreio:** ARQ-10
- **Onda / ordem:** Onda 1 · depois de E012 (mesmo arquivo)
- **Objetivo de negócio:** o funil do painel mostra "entregues" e "lidos" de verdade.
- **Tipo:** integração (webhook) · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `05-contratos-api.md` diz que o webhook recebe "reply, status de envio"; o enum `sm_touchpoint_status` tem `delivered` e `read`, e o painel conta esses valores (`src/lib/analytics-aggregate.ts:112-114`), mas nenhum código os grava.
- **Escopo — fazer:**
  1. Para eventos de entregue, lido e falha, atualizar o `status` do toque identificado pelo campo de E011, sem regredir status (lido não volta para entregue).
  2. Teste cobrindo ordem trocada e evento repetido.
- **Escopo — NÃO fazer:** não criar status novo no enum; não tocar em `email_deliverability_events` (é do webhook de bounce).
- **Arquivos/objetos esperados:** `src/routes/api/public/webhooks/singu.ts` e o teste de E012
- **Checklist de conclusão:**
  - [ ] Teste "status só avança" passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] `select status, count(*) from contact_touchpoints where updated_at > '<data do deploy>' group by 1` mostra `delivered` ou `read` (ou "sem evento no período")
  - [ ] Inventário atualizado: ARQ-10 → resolvido (E014)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, saída da consulta.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E015 — Verificação: resposta real interrompe a cadência em produção

- **Rastreio:** FL-A4 · LP-10c · ARQ-10
- **Onda / ordem:** Onda 1 · depois de E013 e E014
- **Objetivo de negócio:** provar, com dado de produção, que quem responde para de receber.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** E012–E014 no ar. É proibido enviar mensagem a lead real só para testar (`AGENTS.md`).
- **Escopo — fazer:**
  1. Sete dias depois do deploy de E013 (ou após as 10 primeiras respostas), repetir as contagens de E010.
  2. Para cada alvo em `replied`, conferir que não há toque `outbound` posterior.
- **Escopo — NÃO fazer:** não simular resposta com contato real; nenhuma escrita.
- **Arquivos/objetos esperados:** tabelas de E010 (leitura).
- **Checklist de conclusão:**
  - [ ] Contagens antes/depois registradas lado a lado
  - [ ] Consulta de toques posteriores à resposta → 0 linhas
  - [ ] Resultado registrado no plano + decisão de fluxo (ok → liberar E054; falhou → reabrir E013)
- **Evidência a anexar no fechamento:** saída das consultas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E016 — Unificar a lista de palavras de descadastro numa única fonte

- **Rastreio:** PC-24
- **Onda / ordem:** Onda 1 · depois de E003 · paralelizável com E006, E008, E012
- **Objetivo de negócio:** quando o lead escreve "chega" ou "não quero", ele sai da lista na hora.
- **Tipo:** código (consentimento) · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D05
- **Contexto mínimo:** há três listas: a do código (`STOP_WORDS` em `src/lib/unsubscribe-token.server.ts`, L66–76 em `b105445`, a que vale), a expressão do preflight (`src/lib/message-preflight.ts:49`) e a tabela `stop_word_lists` da migration `009` (não aplicada), com termos que o código não reconhece.
- **Escopo — fazer:**
  1. Incluir em `STOP_WORDS` os termos aprovados em D05.
  2. Tratar termos com mais de uma palavra sem trocar a comparação por "contém" (evita falso descadastro).
  3. Ampliar os casos em `src/lib/security-tokens.test.ts`.
- **Escopo — NÃO fazer:** não criar tabela de palavras; não remover nenhum termo que já vale.
- **Arquivos/objetos esperados:** `src/lib/unsubscribe-token.server.ts`, `src/lib/security-tokens.test.ts`
- **Checklist de conclusão:**
  - [ ] Teste lista cada termo aprovado em D05 e passa na CI da PR
  - [ ] Teste de falso positivo (frase comum que contém o termo dentro de outra palavra) passa
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: PC-24 → lista única resolvida (E016)
- **Evidência a anexar no fechamento:** link da PR e id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E017 — Alinhar a exigência de opt-out do preflight à lista única

- **Rastreio:** PC-24
- **Onda / ordem:** Onda 1 · depois de E016
- **Objetivo de negócio:** a instrução de saída que a mensagem ensina é uma palavra que o sistema reconhece.
- **Tipo:** código (compliance de texto) · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma (usa a lista de D05)
- **Contexto mínimo:** `message-preflight.ts:47-49` exige menção de opt-out em SMS e WhatsApp com uma expressão própria (`sair|descadastr|cancelar|parar|opt-out|não quero`), independente de `STOP_WORDS`.
- **Escopo — fazer:**
  1. Derivar a expressão do preflight da mesma constante de E016 (uma fonte só).
  2. Ajustar `src/lib/message-preflight.test.ts`.
- **Escopo — NÃO fazer:** não mudar os outros critérios do preflight (links, encurtadores, tamanho).
- **Arquivos/objetos esperados:** `src/lib/message-preflight.ts`, `src/lib/message-preflight.test.ts`
- **Checklist de conclusão:**
  - [ ] `rg -n "OPTOUT_RE = /" src/lib/message-preflight.ts` → 0 ocorrências (a expressão deixou de ser literal)
  - [ ] Testes do preflight passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: PC-24 → resolvido (E016, E017)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E018 — Verificar quantos cadastros aguardam confirmação e como o link chega ao lead

- **Rastreio:** RF-16 · FL-C
- **Onda / ordem:** Onda 1 · depois de E005 · paralelizável com E010
- **Objetivo de negócio:** saber quantas pessoas preencheram um formulário e nunca receberam o e-mail de confirmação.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o Fluxo C da documentação promete "e-mail de confirmação". `src/lib/lead-forms-delivery.server.ts:1-8` diz que o link fica guardado para "o operador (ou um worker futuro)" entregar, e a função devolve `delivered: true` sem enviar nada.
- **Escopo — fazer:**
  1. Contar `lead_form_submissions` por `status` e por faixa de idade (até 1 dia, 1–7, mais de 7).
  2. Ler `src/routes/_authenticated/forms.$id.tsx` e registrar se a tela mostra o link de confirmação ao operador.
- **Escopo — NÃO fazer:** não ler e-mail ou telefone de ninguém; nenhuma escrita.
- **Arquivos/objetos esperados:** tabela `lead_form_submissions` (leitura); `src/routes/_authenticated/forms.$id.tsx` (leitura)
- **Checklist de conclusão:**
  - [ ] Contagem por status e idade registrada
  - [ ] Resposta registrada: a tela mostra o link? (sim/não, com arquivo:linha)
  - [ ] Resultado registrado no plano + decisão de fluxo (seguir para E019; E020 espera D07)
- **Evidência a anexar no fechamento:** saída da consulta e a referência de código.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E019 — Tela do operador com confirmações pendentes e ação de copiar o link

- **Rastreio:** RF-16 · FL-C
- **Onda / ordem:** Onda 1 · depois de E018 · paralelizável com E012, E016
- **Objetivo de negócio:** enquanto não houver envio automático, o operador consegue entregar o link e o cadastro não morre.
- **Tipo:** código-front + server function · **Risco:** R1 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D07 (esta etapa é o caminho seguro, válido em qualquer resposta)
- **Contexto mínimo:** o link é gravado em `lead_form_submissions.payload.confirm_url` (`lead-forms-delivery.server.ts:37-40`). Só executar se E018 registrou que a tela não mostra o link.
- **Escopo — fazer:**
  1. Server function autenticada (admin/operator, Zod) que lista pendentes com idade.
  2. Na tela do formulário, lista de pendentes com botão "copiar link" e estados de vazio, carregando e erro.
- **Escopo — NÃO fazer:** não enviar e-mail; não expor o link para o papel `viewer`; não mudar a expiração do token.
- **Arquivos/objetos esperados:** `src/lib/lead-forms.functions.ts`, `src/routes/_authenticated/forms.$id.tsx`
- **Checklist de conclusão:**
  - [ ] Teste da server function (lista só `pending`, nega `viewer`) passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Em produção: a rota `/forms/<id>` de um formulário com pendentes devolve a lista (request autenticado com status 200 e contagem igual à da consulta de E018)
  - [ ] Inventário atualizado: RF-16 → caminho manual resolvido (E019)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, resposta do request.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
