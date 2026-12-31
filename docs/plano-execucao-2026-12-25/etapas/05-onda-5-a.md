# Onda 5 — Banco de dados e contratos com os sistemas vizinhos (parte A: E084 a E099)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Toda mudança de banco aqui segue o mesmo par: **uma etapa prepara o arquivo e deixa a PR aberta para o dono; outra aplica em produção depois do sim dele**. Itens de segurança são citados pelo ID da fonte: reconfirmar antes de mexer. Nenhuma etapa desta onda reaplica as três migrations antigas em bloco (ver D10).

### E084 — Triagem da migration antiga 009: o que ainda faz falta

- **Rastreio:** PC-15 · QA-F5 · RNF-03 · RF-14
- **Onda / ordem:** Onda 5 · depois de E005 · paralelizável com E085, E086
- **Objetivo de negócio:** decidir peça por peça o que recriar, em vez de reaplicar um pacote de julho que conflita com o banco de hoje.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D10
- **Contexto mínimo:** `supabase/migrations/20260720230000_009_consent_identity_templates_bugfixes.sql` é uma linha de base64 e, segundo a fonte, nunca foi aplicada. A fonte lista o que ela criaria (tabelas `stop_word_lists`, `agent_identity_config`, `marketing_templates`, `content_calendar`; funções de exportação/apagamento LGPD, `validate_template_vars`, `fn_recover_stale_locks`, `fn_archive_old_target_events`; uma terceira definição de `check_consent`). Parte disso já foi feita de outro jeito depois (consentimento, templates) e parte está em etapas deste plano (aviso de IA E021, LGPD E098–E101, anti-replay E087).
- **Escopo — fazer:**
  1. Decodificar o arquivo **localmente** (não publicar o SQL decodificado).
  2. Para cada objeto: existe no banco hoje (retrato de E005)? existe equivalente com outro nome? alguma etapa deste plano já cobre?
  3. Montar a tabela "objeto × situação × destino" com destino ∈ {já existe, coberto por E0xx, recriar (nova decisão), descartar}.
  4. Para `fn_recover_stale_locks` (RNF-03) e `validate_template_vars` (RF-14): dizer se a função é necessária ou se a documentação é que está errada (corrigida em E137).
- **Escopo — NÃO fazer:** não aplicar nada; não colar SQL decodificado no repositório.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5-triagem-009.md`
- **Checklist de conclusão:**
  - [ ] Tabela com uma linha por objeto da migration
  - [ ] Nenhum objeto com destino em branco
  - [ ] Objetos com destino "recriar" levados ao dono como complemento de D10 (lista registrada)
  - [ ] PR do arquivo mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E085 — Triagem da migration antiga 010: funções de apoio do robô

- **Rastreio:** PC-15
- **Onda / ordem:** Onda 5 · depois de E005 · paralelizável com E084, E086
- **Objetivo de negócio:** saber se o robô de cadência sente falta de alguma dessas funções ou se o código atual já resolve de outro jeito.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D10
- **Contexto mínimo:** `20260721090000_010_tick_support_functions.sql` (base64, não aplicada) criaria `fn_claim_cadence_batch`, `fn_try_decrement_quota`, `increment_sender_health`, `fn_reset_daily_quotas` e a view `v_security_audit`. O código atual não chama nenhuma delas: o robô reserva o lote com `locked_until` e soma `sender_health` direto (`tick-cadence.ts`).
- **Escopo — fazer:**
  1. Decodificar localmente e listar os objetos.
  2. `rg -n "<nome>" src` para cada função: confirmar que não há chamador.
  3. Tabela "objeto × situação × destino" como em E084. As funções de quota seguem o destino de D11.
- **Escopo — NÃO fazer:** não aplicar; não trocar a lógica do robô.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5-triagem-010.md`
- **Checklist de conclusão:**
  - [ ] Tabela com uma linha por objeto
  - [ ] Saída do `rg` de cada função registrada
  - [ ] PR do arquivo mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E086 — Triagem da migration antiga 012 e dos triggers de alvo de campanha

- **Rastreio:** PC-15 · PC-26 · QA-F2 · QA-F1 · AG-15
- **Onda / ordem:** Onda 5 · depois de E005 · paralelizável com E084, E085
- **Objetivo de negócio:** confirmar no banco real se cada mudança de estado de um alvo é registrada uma vez só.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D10
- **Contexto mínimo:** `20260721230000_012_hardening_fmea_fixes.sql` (base64, não aplicada) removeria triggers duplicados e semearia quotas. O relatório de QA diz que a duplicidade foi corrigida depois ("migration 013"), mas a fonte aponta que `20260721142041_….sql:3,8,14` recria três triggers de `campaign_targets`. O estado ao vivo é `⚠ não verificado`.
- **Escopo — fazer:**
  1. Do retrato de E005: listar os triggers de `campaign_targets` com a função de cada um.
  2. Contar, numa amostra de 20 mudanças de estado recentes, quantas linhas cada uma gerou em `campaign_target_events`.
  3. Conferir a restrição de `status` (aceita `completed`? — QA-F1).
  4. Tabela "objeto da 012 × situação × destino"; se houver duplicidade, E092 se aplica; se não, E092 e E093 fecham como "não se aplica".
- **Escopo — NÃO fazer:** não remover trigger aqui.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5-triagem-012.md`
- **Checklist de conclusão:**
  - [ ] Lista de triggers com função registrada
  - [ ] Resultado da amostra: "1 linha por mudança" ou "N linhas por mudança"
  - [ ] Veredito sobre E092 (aplica / não se aplica)
  - [ ] PR do arquivo mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E087 — Preparar a proteção contra evento repetido

- **Rastreio:** RF-01 · RNF-01
- **Onda / ordem:** Onda 5 · depois de E084 e E036
- **Objetivo de negócio:** o mesmo aviso de um sistema vizinho, reenviado, não é contado nem tratado duas vezes.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** os documentos afirmam "anti-replay por `UNIQUE(source, external_id)`", mas essa restrição só aparece na migration 009 (não aplicada); nenhuma migration em texto a cria. Os webhooks inserem sem tratar conflito.
- **Escopo — fazer:**
  1. Contar duplicados atuais: `select source, external_id, count(*) from sales_machine_events where external_id is not null group by 1,2 having count(*) > 1`.
  2. Migration nova: índice único parcial em `(source, external_id)` onde `external_id is not null`, criado sem travar a tabela; se houver duplicados, a migration **não** os apaga — registra a regra de qual linha fica e deixa a limpeza para decisão do dono.
  3. Rollback no cabeçalho (`drop index`).
  4. Abrir a PR e **deixá-la aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não apagar eventos; não mexer nas migrations antigas.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_eventos_unicos_por_origem.sql`
- **Checklist de conclusão:**
  - [ ] Contagem de duplicados registrada
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, saída da contagem.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E088 — Webhooks respondem "já recebido" para evento repetido

- **Rastreio:** RF-01
- **Onda / ordem:** Onda 5 · depois de E087 e E067
- **Objetivo de negócio:** quando a proteção do banco entrar, o sistema vizinho não recebe erro nem fica reenviando.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** hoje um erro de insert devolve 500 (`webhooks/lux.ts:41-44`), o que faria o emissor tentar de novo para sempre depois que o índice único existir. Esta etapa precisa estar em produção **antes** de E089.
- **Escopo — fazer:**
  1. Nos webhooks com `external_id` (`lux`, `singu`, `fatorx`, `fuxico`, `singu-bounce`): conflito de chave única → responder 200 com `duplicate: true`, sem tratar de novo.
  2. Testes: primeiro envio trata; segundo envio idêntico responde 200 e não trata.
- **Escopo — NÃO fazer:** não mudar a validação de assinatura; não engolir outros erros de banco.
- **Arquivos/objetos esperados:** os 5 webhooks em `src/routes/api/public/webhooks/` e seus testes
- **Checklist de conclusão:**
  - [ ] Testes de duplicado passam na CI da PR (5 webhooks)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Jobs e webhooks sem aumento de erro 5xx nas 24 h seguintes (contagem do log registrada)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, contagem do log.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E089 — Aplicar a proteção contra evento repetido

- **Rastreio:** RF-01 · RNF-01
- **Onda / ordem:** Onda 5 · depois de E088
- **Objetivo de negócio:** garantia no banco de que evento repetido não entra.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** migration de E087 aprovada; E088 em produção.
- **Escopo — fazer:**
  1. Conferir o ref do projeto; refazer a contagem de duplicados (tem que ser 0 ou tratada conforme a decisão do dono).
  2. Aplicar a migration.
  3. Enviar duas vezes um evento de teste assinado e conferir: 1 linha no banco, segunda resposta com `duplicate: true`.
- **Escopo — NÃO fazer:** não apagar duplicados sem decisão registrada.
- **Arquivos/objetos esperados:** índice único em `sales_machine_events`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select indexname from pg_indexes where tablename = 'sales_machine_events'` inclui o índice novo
  - [ ] Teste de duplo envio: `count(*) = 1` para o `external_id` de teste (saída registrada); linha de teste apagada
  - [ ] Inventário atualizado: RF-01 → resolvido (E087–E089)
- **Evidência a anexar no fechamento:** saídas das consultas e das duas respostas.
- **Rollback:** `drop index` (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E090 — Preparar a validação das mudanças de estado do alvo

- **Rastreio:** PC-25 · ARQ-09
- **Onda / ordem:** Onda 5 · depois de E086, E013 e E056
- **Objetivo de negócio:** o banco recusa mudança de estado sem sentido (por exemplo, reabrir um alvo encerrado).
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** a fonte registra que a função de validação de transição só existe nas migrations em base64: hoje o banco aceita qualquer mudança. O perigo de ligar é o contrário: uma regra mais estreita que o código derruba o robô. Por isso esta etapa vem depois de a cadência estar rodando (E056) e de a resposta mudar o estado (E013).
- **Escopo — fazer:**
  1. Levantar no código todas as mudanças de estado que o sistema faz (`rg -n "state:" src --glob '!*.test.ts'`) e, em `campaign_target_events`, as transições observadas nos últimos 30 dias.
  2. Escrever a tabela de transições permitidas = observadas ∪ previstas no código; levar ao dono as que parecerem indevidas.
  3. Migration nova com a função e o trigger de validação; primeira versão em modo "só registra" (grava o desvio, não bloqueia), com chave para virar bloqueio.
  4. Rollback no cabeçalho; PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não reaproveitar o SQL da migration antiga sem revisar contra o código atual.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_validar_transicao_estado_alvo.sql`
- **Checklist de conclusão:**
  - [ ] Tabela de transições (código × observadas) registrada na PR
  - [ ] Arquivo na PR com rollback no cabeçalho e modo "só registra"
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E091 — Aplicar a validação de estado e, depois de 7 dias limpos, ligar o bloqueio

- **Rastreio:** PC-25 · ARQ-09
- **Onda / ordem:** Onda 5 · depois de E090
- **Objetivo de negócio:** validação ativa sem surpresa para a operação.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** migration de E090 aprovada, em modo "só registra".
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Por 7 dias, ler os desvios registrados; cada desvio vira ajuste da tabela (PR) ou correção do código (etapa nova registrada no plano, não feita aqui).
  3. Com 7 dias sem desvio e novo sim do dono, virar a chave para bloqueio.
- **Escopo — NÃO fazer:** não ligar o bloqueio com desvio em aberto.
- **Arquivos/objetos esperados:** função e trigger de validação em `campaign_targets`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada para aplicar e, separadamente, para bloquear (quem/quando)
  - [ ] Trigger presente (`select tgname from pg_trigger where tgrelid = 'campaign_targets'::regclass`)
  - [ ] 7 dias consecutivos com 0 desvios (consulta registrada)
  - [ ] Robô de cadência com rodadas `succeeded` depois do bloqueio (saída registrada)
  - [ ] Inventário atualizado: PC-25 → resolvido (E090, E091)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** voltar a chave para "só registra"; se preciso, `drop trigger` (comando no cabeçalho).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E092 — Preparar a remoção dos triggers duplicados (só se E086 confirmar duplicidade)

- **Rastreio:** PC-26 · QA-F2 · AG-15
- **Onda / ordem:** Onda 5 · depois de E086
- **Objetivo de negócio:** cada mudança de estado gera um único registro de auditoria.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** etapa condicional ao veredito de E086. Se E086 concluiu "1 linha por mudança", fechar como "não se aplica" com link para a evidência.
- **Escopo — fazer:**
  1. Migration nova que remove apenas os triggers apontados como duplicados em E086 (nomes exatos do retrato), mantendo um por função.
  2. Rollback no cabeçalho (recriar os removidos).
  3. PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não renomear triggers; não "padronizar" prefixos (a inconsistência de nomes fica registrada, sem etapa).
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_remover_triggers_duplicados_alvo.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho (ou etapa fechada como "não se aplica" com link para E086)
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR ou da evidência de E086.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E093 — Aplicar a remoção dos triggers duplicados (só se E092 se aplicar)

- **Rastreio:** PC-26 · QA-F2
- **Onda / ordem:** Onda 5 · depois de E092
- **Objetivo de negócio:** auditoria de estado sem linhas em dobro.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** migration de E092 aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Repetir a amostra de E086 com mudanças de estado novas.
- **Escopo — NÃO fazer:** não apagar linhas antigas duplicadas de `campaign_target_events`.
- **Arquivos/objetos esperados:** triggers de `campaign_targets`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) — ou etapa fechada como "não se aplica"
  - [ ] Lista de triggers depois da aplicação registrada
  - [ ] Amostra nova: 1 linha por mudança (saída registrada)
  - [ ] Inventário atualizado: PC-26 → resolvido ou "não se aplica" (E086, E092, E093)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** recriar os triggers removidos (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E094 — Preparar o ajuste de quem pode ler os toques de contato

- **Rastreio:** PJ-VIEW · CTX-12 · PC-15
- **Onda / ordem:** Onda 5 · depois de E005
- **Objetivo de negócio:** cada papel (administrador, operador, leitor) vê só o que o dono decidir.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D19
- **Contexto mínimo:** itens PJ-VIEW e CTX-12 — reconfirmar antes de mexer. O documento de personas marca como `[CONFIRMAR]` o que o papel de leitura enxerga; a política de leitura de `contact_touchpoints` está em `supabase/migrations/20260720132748_….sql:175`. A migration 009 (não aplicada) trazia um ajuste para essa tabela.
- **Escopo — fazer:**
  1. Do retrato de E005: listar as políticas vigentes das tabelas com dado pessoal (`contact_touchpoints`, `entity_map`, `lead_form_submissions`, `consent_ledger`) e a contagem de usuários por papel.
  2. Levar a D19 a tabela "papel × tabela × lê hoje? × deve ler?".
  3. Migration nova ajustando só as políticas que o dono mandar mudar; rollback no cabeçalho; PR **aberta**.
- **Escopo — NÃO fazer:** não aplicar; não mexer em políticas de escrita; não publicar a tabela de usuários.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_leitura_por_papel.sql`
- **Checklist de conclusão:**
  - [ ] Resposta do dono a D19 registrada
  - [ ] Arquivo na PR com rollback no cabeçalho (ou "nenhuma política muda", com a decisão registrada)
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da decisão.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E095 — Aplicar o ajuste de leitura por papel e testar com cada papel

- **Rastreio:** PJ-VIEW · CTX-12
- **Onda / ordem:** Onda 5 · depois de E094
- **Objetivo de negócio:** prova de que cada papel vê exatamente o decidido.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D19
- **Contexto mínimo:** migration de E094 aprovada. Telas que dependem da leitura: contatos, perfil 360, aprovações, operações.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Com um usuário de teste de cada papel: abrir as 4 telas e registrar o que carrega.
- **Escopo — NÃO fazer:** não criar usuário de teste com papel de administrador sem o dono.
- **Arquivos/objetos esperados:** políticas das tabelas listadas em E094
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select policyname, cmd, roles from pg_policies where tablename in (…)` depois da aplicação registrado
  - [ ] Matriz "papel × tela × carrega?" igual ao decidido em D19
  - [ ] Inventário atualizado: PJ-VIEW, CTX-12 → resolvidos (E094, E095)
- **Evidência a anexar no fechamento:** saída da consulta, matriz de teste.
- **Rollback:** recriar as políticas anteriores (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E096 — Preparar o ajuste de duas funções do banco apontadas pela auditoria de acesso

- **Rastreio:** CTX-04
- **Onda / ordem:** Onda 5 · depois de E005 · paralelizável com E094
- **Objetivo de negócio:** fechar um apontamento de boa prática antes que vire problema.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** item CTX-04 — reconfirmar antes de mexer. As funções são `fn_refresh_roi_stats` (`supabase/migrations/20260802124518_….sql:34-38`) e `fn_calculate_churn_risk` (`20260802125202_….sql:31-35`). As demais funções do mesmo tipo já fixam o caminho de busca.
- **Escopo — fazer:**
  1. Confirmar no retrato de E005 a definição vigente das duas.
  2. Migration nova que só ajusta a configuração das duas funções (`alter function … set search_path`), sem mudar o corpo.
  3. Rollback no cabeçalho; PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não reescrever as funções; não mudar permissões.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_ajustar_config_funcoes.sql`
- **Checklist de conclusão:**
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E097 — Aplicar o ajuste das duas funções

- **Rastreio:** CTX-04
- **Onda / ordem:** Onda 5 · depois de E096 e E044
- **Objetivo de negócio:** apontamento fechado com prova, sem quebrar o painel de retorno por canal nem o churn.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** migration de E096 aprovada. `fn_refresh_roi_stats` é chamada pela tela de operações (`src/lib/ops.functions.ts:406`); `fn_calculate_churn_risk` pelo agendamento de E044.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Acionar a atualização de retorno por canal pela tela e conferir a execução seguinte do churn.
- **Escopo — NÃO fazer:** não alterar outras funções.
- **Arquivos/objetos esperados:** configuração das duas funções
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `select proname, proconfig from pg_proc where proname in ('fn_refresh_roi_stats','fn_calculate_churn_risk')` mostra a configuração nova
  - [ ] Tela de operações atualiza o retorno por canal sem erro (horário registrado)
  - [ ] Execução seguinte do churn `succeeded`
  - [ ] Inventário atualizado: CTX-04 → resolvido (E096, E097)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** `alter function … reset search_path` (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E098 — Preparar a função de exportação dos dados de uma pessoa (LGPD)

- **Rastreio:** RF-24 · QA-F5 · QA-R2
- **Onda / ordem:** Onda 5 · depois de E084
- **Objetivo de negócio:** atender em minutos o pedido de um titular: "quais dados meus vocês têm?".
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** o requisito RF-24 e o documento de requisitos não funcionais afirmam que existem funções de exportação e apagamento; a fonte registra que elas só existem na migration 009 (não aplicada). O dicionário de dados marca as colunas com dado pessoal (`[PII]`).
- **Escopo — fazer:**
  1. A partir do dicionário de dados, listar toda tabela com dado pessoal ligada a `entity_id`.
  2. Migration nova com a função de exportação (devolve um JSON por pessoa, cobrindo as tabelas listadas), executável só pelo papel de serviço.
  3. Teste de migration em banco local/descartável com uma pessoa fictícia.
  4. Rollback no cabeçalho; PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não copiar a função antiga sem conferir as tabelas criadas depois de julho.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_lgpd_exportar_dados_pessoa.sql`
- **Checklist de conclusão:**
  - [ ] Lista de tabelas cobertas registrada na PR e igual à lista do dicionário
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] CI da PR verde
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] PR mergeada na main só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E099 — Aplicar a função de exportação

- **Rastreio:** RF-24 · QA-R2
- **Onda / ordem:** Onda 5 · depois de E098
- **Objetivo de negócio:** exportação disponível em produção.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** migration de E098 aprovada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Executar a função para o contato de teste do próprio dono e conferir que o resultado cobre as tabelas listadas.
- **Escopo — NÃO fazer:** não exportar dado de lead real para arquivo, log ou conversa.
- **Arquivos/objetos esperados:** função de exportação no banco
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Função presente em `pg_proc` e sem permissão de execução para usuário comum (consulta de privilégios registrada)
  - [ ] Execução de teste devolve as chaves esperadas (só os nomes das chaves registrados, sem os dados)
- **Evidência a anexar no fechamento:** saídas das consultas (sem dado pessoal).
- **Rollback:** `drop function` (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
