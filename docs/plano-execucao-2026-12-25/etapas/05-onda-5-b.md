# Onda 5 — Banco de dados e contratos com os sistemas vizinhos (parte B: E100 a E114)

> Continuação de `05-onda-5-a.md`. Aqui ficam o apagamento de dados pessoais, a passagem do lead quente para o PROMO CHAMPIONS, a chave mestra do banco e a limpeza das três migrations antigas.

### E100 — Preparar a função de apagamento/anonimização dos dados de uma pessoa (LGPD)

- **Rastreio:** RF-24 · QA-F5 · QA-R2
- **Onda / ordem:** Onda 5 · depois de E098
- **Objetivo de negócio:** atender o pedido "apaguem meus dados" sem perder o registro de que a pessoa pediu para não ser contatada.
- **Tipo:** banco (migration, só o arquivo) · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** ver E098. Apagar não tem volta. O registro de consentimento/opt-out precisa sobreviver (sem ele o sistema voltaria a contatar a pessoa), e as tabelas de auditoria são só-acréscimo por regra do projeto.
- **Escopo — fazer:**
  1. Definir, tabela por tabela (mesma lista de E098), o que é apagado, o que é anonimizado e o que é mantido — e levar essa tabela ao dono antes de escrever o SQL.
  2. Migration nova com a função, executável só pelo papel de serviço, que grava um registro do apagamento (quem pediu, quando, sem o dado apagado).
  3. Teste em banco local/descartável: depois da função, a exportação de E098 não devolve dado pessoal e o opt-out continua valendo.
  4. Rollback no cabeçalho (remove a função; **dado apagado não volta**); PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não aplicar; não apagar linhas de auditoria; não executar contra dado real.
- **Arquivos/objetos esperados:** `supabase/migrations/<timestamp>_lgpd_apagar_dados_pessoa.sql`
- **Checklist de conclusão:**
  - [ ] Tabela "tabela × apaga / anonimiza / mantém" aprovada pelo dono (registro com data)
  - [ ] Arquivo na PR com rollback no cabeçalho
  - [ ] Teste local registrado na PR (exportação vazia + opt-out mantido)
  - [ ] CI da PR verde; aprovação humana registrada; PR mergeada só depois da aprovação
- **Evidência a anexar no fechamento:** link da PR, registro da aprovação.
- **Rollback:** reverter a PR (nada foi aplicado).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E101 — Aplicar a função de apagamento

- **Rastreio:** RF-24 · QA-R2
- **Onda / ordem:** Onda 5 · depois de E100 e E099
- **Objetivo de negócio:** apagamento disponível em produção, restrito a administrador.
- **Tipo:** banco (aplicação em produção) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** migration de E100 aprovada. Aplicar a função não apaga nada; o apagamento só acontece quando ela é chamada.
- **Escopo — fazer:**
  1. Conferir o ref do projeto e aplicar.
  2. Conferir privilégios: usuário comum e papel anônimo não executam.
- **Escopo — NÃO fazer:** não chamar a função em produção nesta etapa (o teste real é E104, com contato de teste).
- **Arquivos/objetos esperados:** função de apagamento no banco
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] Função presente em `pg_proc`
  - [ ] `has_function_privilege('authenticated', …, 'EXECUTE')` e o mesmo para `anon` → `false` (saída registrada)
- **Evidência a anexar no fechamento:** saídas das consultas.
- **Rollback:** `drop function` (comando no cabeçalho da migration).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E102 — Ações de servidor para exportar e apagar, só para administrador

- **Rastreio:** RF-24
- **Onda / ordem:** Onda 5 · depois de E101
- **Objetivo de negócio:** o administrador atende o pedido do titular pela própria ferramenta, sem SQL.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** padrão obrigatório das ações de servidor: autenticação (`requireSupabaseAuth`) e validação com Zod. As funções do banco só rodam com o papel de serviço, então a ação confere o papel `admin` antes de chamar.
- **Escopo — fazer:**
  1. `exportPersonData(entity_id)` e `erasePersonData(entity_id, confirmacao)` em arquivo de funções de compliance, checando `has_role(admin)` no servidor.
  2. `erasePersonData` exige o texto de confirmação digitado e grava quem executou.
  3. Testes: operador é recusado; administrador sem confirmação é recusado; administrador com confirmação chama a função.
- **Escopo — NÃO fazer:** não expor as ações como rota pública; não registrar em log o conteúdo exportado.
- **Arquivos/objetos esperados:** `src/lib/compliance.functions.ts` (`⚠ confirmar` arquivo) e o teste ao lado
- **Checklist de conclusão:**
  - [ ] 3 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E103 — Tela de atendimento ao titular na área de compliance

- **Rastreio:** RF-24
- **Onda / ordem:** Onda 5 · depois de E102
- **Objetivo de negócio:** exportar ou apagar os dados de uma pessoa em poucos cliques, com trava contra engano.
- **Tipo:** código-front · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a tela `src/routes/_authenticated/compliance.tsx` já existe. A parte de apagar só aparece para administrador.
- **Escopo — fazer:**
  1. Busca do contato; botão "Exportar dados" (baixa o JSON); botão "Apagar dados" com diálogo que exige digitar a confirmação e explica o que é mantido.
  2. Estados de carregando, erro e vazio; mensagem clara quando o usuário não é administrador.
- **Escopo — NÃO fazer:** não permitir apagamento em lote; não mostrar o JSON exportado na tela.
- **Arquivos/objetos esperados:** `src/routes/_authenticated/compliance.tsx` (e componente novo, se preciso)
- **Checklist de conclusão:**
  - [ ] CI da PR verde
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Com usuário operador, o botão de apagar não aparece (registro do teste manual com data)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, registro do teste.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E104 — Verificação: exportar e apagar um contato de teste em produção

- **Rastreio:** RF-24 · QA-F5 · QA-R2
- **Onda / ordem:** Onda 5 · depois de E103
- **Objetivo de negócio:** prova de que o direito do titular é atendido de ponta a ponta.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** usar um contato criado só para o teste, com e-mail e telefone do próprio dono, e com um opt-out registrado.
- **Escopo — fazer:**
  1. Criar o contato de teste, um toque e um opt-out.
  2. Exportar pela tela; conferir as chaves do arquivo.
  3. Apagar pela tela; conferir que a exportação seguinte não traz dado pessoal e que `check_consent` continua negando o envio.
- **Escopo — NÃO fazer:** não testar com lead real; não guardar o arquivo exportado.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5-lgpd.md` (sem dado pessoal)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (o dono autoriza o teste com o próprio contato)
  - [ ] Chaves do arquivo exportado registradas (só nomes)
  - [ ] Depois do apagamento: exportação sem dado pessoal e `check_consent` = falso (saídas registradas)
  - [ ] Registro do apagamento existe (quem/quando)
  - [ ] PR do arquivo de evidências mergeada; inventário atualizado: RF-24 → resolvido (E098–E104)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica ao dado apagado (era de teste).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E105 — Obter a especificação da passagem do lead quente para o PROMO CHAMPIONS

- **Rastreio:** RF-09 · FL-A4
- **Onda / ordem:** Onda 5 · depois de E003 · paralelizável com E084, E085, E086
- **Objetivo de negócio:** saber exatamente o que o time de vendas precisa receber quando um lead responde com interesse.
- **Tipo:** levantamento (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D09
- **Contexto mínimo:** o funil documentado termina em "handoff PROMO CHAMPIONS", mas o requisito RF-09 está marcado `[CONFIRMAR endpoint]`, não há variável de ambiente nem cliente para o Champions em `src/`, e nada no código executa a passagem.
- **Escopo — fazer:**
  1. Perguntar ao dono (D09): para onde vai (API do Champions, tabela, aviso a uma pessoa), quais campos, quem é avisado, o que conta como "quente".
  2. Se for API: ler no repositório do Champions o contrato de entrada e a autenticação.
  3. Registrar a especificação em `02-arquitetura-engenharia/05-contratos-api.md`, seção nova "Saída: PROMO CHAMPIONS".
- **Escopo — NÃO fazer:** não inventar endpoint; não criar nada no Champions.
- **Arquivos/objetos esperados:** `02-arquitetura-engenharia/05-contratos-api.md`
- **Checklist de conclusão:**
  - [ ] Resposta do dono a D09 registrada com data
  - [ ] Seção do contrato com destino, autenticação (sem valor de segredo), campos e resposta esperada
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E106 — Cliente de integração com o PROMO CHAMPIONS

- **Rastreio:** RF-09
- **Onda / ordem:** Onda 5 · depois de E105
- **Objetivo de negócio:** ter a peça que entrega o lead ao Champions, testada isoladamente.
- **Tipo:** código-back (integração) · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** D09
- **Contexto mínimo:** os clientes dos outros sistemas ficam em `src/integrations/external/` e leem configuração em tempo de requisição (`config.server.ts`, com `isConfigured()`/`assertConfigured`).
- **Escopo — fazer:**
  1. `champions.server.ts` no mesmo padrão: `isConfigured()`, `sendHandoff(payload)` com tempo limite e erro tipado.
  2. Testes com servidor simulado: sucesso, erro 5xx, não configurado.
  3. Acrescentar os nomes das variáveis novas ao `.env.example` (E075).
- **Escopo — NÃO fazer:** não chamar o Champions de verdade; não ligar no fluxo (é E107).
- **Arquivos/objetos esperados:** `src/integrations/external/champions.server.ts` e o teste; `.env.example`
- **Checklist de conclusão:**
  - [ ] 3 casos de teste passam na CI da PR
  - [ ] `rg -n "champions" src --glob '!*.test.ts' -il` mostra só o cliente novo
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E107 — Passar o lead ao Champions quando a resposta for qualificada

- **Rastreio:** FL-A4 · RF-09
- **Onda / ordem:** Onda 5 · depois de E106 e E015
- **Objetivo de negócio:** lead que respondeu com interesse chega ao vendedor sem ninguém copiar e colar.
- **Tipo:** código-back (integração) · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D08 · D09
- **Contexto mínimo:** depois da Onda 1, a resposta do lead muda o estado do alvo para `replied` (E012–E013). O projeto já classifica respostas (`src/lib/sentiment.ts`: `ReplyPriority` hot/warm/cold/blocked). O que conta como "qualificada" é a regra de D08. Esta etapa envia dado de lead para outro sistema: por isso o sim do dono.
- **Escopo — fazer:**
  1. No ponto em que a resposta é registrada: se a regra de D08 for atendida e o cliente estiver configurado, chamar `sendHandoff` uma única vez por alvo.
  2. Gravar o resultado como evento (`handoff_sent` / `handoff_failed`) e tentar de novo em falha, com limite.
  3. Testes: resposta qualificada envia uma vez; resposta não qualificada não envia; falha registra e reagenda.
- **Escopo — NÃO fazer:** não enviar respostas com opt-out; não enviar mais campos do que o contrato de E105.
- **Arquivos/objetos esperados:** `src/routes/api/public/webhooks/singu.ts` (ou o módulo de tratamento definido em E065) e os testes
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) para D08 e D09
  - [ ] 3 casos de teste passam na CI da PR
  - [ ] Variáveis do Champions presentes na produção (lista só de nomes)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR (ou remover a variável de configuração: sem ela o cliente não envia).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E108 — Tratar o pedido de passagem que vem do agente de IA

- **Rastreio:** ARQ-11 · RF-09
- **Onda / ordem:** Onda 5 · depois de E107 e E067
- **Objetivo de negócio:** quando o próprio agente conclui que é hora de um humano assumir, o lead segue o mesmo caminho.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o webhook do FATOR X documenta três sinais (`agent.reply`, `agent.tool_call`, `agent.handoff` — `src/routes/api/public/webhooks/fatorx.ts:11`), mas só guarda o evento.
- **Escopo — fazer:**
  1. Para `agent.handoff`: localizar o alvo, mudar o estado conforme a regra de D08 e reutilizar o envio de E107 (sem duplicar se já foi enviado).
  2. Marcar o evento com status final (regra de E067).
  3. Testes: handoff do agente envia uma vez; segundo evento igual não reenvia.
- **Escopo — NÃO fazer:** não tratar aqui `agent.reply` nem `agent.tool_call` além do que o ADR de E065 definiu.
- **Arquivos/objetos esperados:** `src/routes/api/public/webhooks/fatorx.ts` e o teste
- **Checklist de conclusão:**
  - [ ] 2 casos de teste passam na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: ARQ-11 → resolvido (E108)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E109 — Verificação: resposta de teste chega ao Champions

- **Rastreio:** FL-A4 · RF-09 · ARQ-11
- **Onda / ordem:** Onda 5 · depois de E108
- **Objetivo de negócio:** prova de que o fim do funil funciona.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** usar o contato de teste do próprio dono numa campanha de teste; combinar antes com quem recebe no Champions.
- **Escopo — fazer:**
  1. Responder com interesse à mensagem de teste.
  2. Conferir: estado do alvo, evento `handoff_sent`, registro correspondente no Champions (visto pelo dono ou por leitura do sistema de lá).
  3. Apagar/encerrar os registros de teste nos dois sistemas.
- **Escopo — NÃO fazer:** não usar lead real; não deixar oportunidade de teste aberta no Champions.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5-handoff.md`
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (o dono autoriza o teste)
  - [ ] Consulta do estado do alvo e do evento registradas
  - [ ] Confirmação do recebimento no Champions registrada (quem viu, quando)
  - [ ] Registros de teste encerrados nos dois lados
  - [ ] PR do arquivo de evidências mergeada; inventário atualizado: RF-09, FL-A4 → resolvidos (E105–E109)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** encerrar os registros de teste.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E110 — Conferir no painel do Supabase se a função auxiliar antiga ainda está publicada e removê-la

- **Rastreio:** PC-14 · CH-01
- **Onda / ordem:** Onda 5 · depois de E004
- **Objetivo de negócio:** fechar a pendência de segurança que a fonte registra desde 09/11 como "ação do dono".
- **Tipo:** configuração (painel do banco) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo:** item PC-14 da fonte — reconfirmar antes de mexer. O código da função saiu do repositório em 09/11; se ela ficou publicada no projeto é `NÃO VERIFICADO` desde então.
- **Escopo — fazer:**
  1. Listar as funções publicadas no projeto (painel ou API de gestão, com o acesso de E004).
  2. Se a função existir: com o sim do dono, removê-la.
  3. Registrar o resultado (existia / não existia) e a data.
- **Escopo — NÃO fazer:** não invocar a função; não remover outras funções.
- **Arquivos/objetos esperados:** lista de funções publicadas do projeto
- **Checklist de conclusão:**
  - [ ] Lista de funções publicadas antes registrada (só nomes)
  - [ ] Aprovação humana registrada (quem/quando), se houve remoção
  - [ ] Lista depois não contém a função
- **Evidência a anexar no fechamento:** as duas listas.
- **Rollback:** não há (a função não deve voltar); o código-fonte antigo está no histórico do Git se for preciso consultar.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E111 — Trocar a chave mestra do banco e atualizar a produção

- **Rastreio:** PC-14 · CH-01
- **Onda / ordem:** Onda 5 · depois de E110, E007 e E053
- **Objetivo de negócio:** a chave que pode ter ficado exposta deixa de valer.
- **Tipo:** segredo/configuração · **Risco:** R3 · **Esforço:** M · **Aprovação humana:** sim
- **Decisão pendente:** D20
- **Contexto mínimo:** item PC-14 da fonte — reconfirmar antes de mexer. A aplicação usa a chave mestra só no servidor (`src/integrations/supabase/client.server.ts`, variável `SUPABASE_SERVICE_ROLE_KEY`). Há dois lugares onde a aplicação roda (Vercel e Lovable — ver D03); os dois precisam do valor novo. A troca derruba o servidor da aplicação até a variável ser atualizada e a produção republicada: escolher horário de baixo uso.
- **Escopo — fazer:**
  1. Listar onde a chave está configurada (só nomes de ambiente): produção e pré-visualização na Vercel, Lovable, qualquer rotina externa.
  2. Com o dono presente: gerar a chave nova no painel, atualizar as variáveis (sem que o valor passe por arquivo, log ou conversa), republicar.
  3. Conferir login, uma tela que usa o servidor e uma rodada de cada robô.
- **Escopo — NÃO fazer:** não trocar a chave pública no mesmo passo; não registrar valor em lugar nenhum.
- **Arquivos/objetos esperados:** variável `SUPABASE_SERVICE_ROLE_KEY` nos ambientes (só nomes)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) e horário combinado
  - [ ] Lista de ambientes atualizados registrada (só nomes)
  - [ ] Deploy de produção `READY` depois da troca (id registrado)
  - [ ] Robôs com rodada `succeeded` e resposta 200 depois da troca (saída registrada)
  - [ ] Chamada com a chave antiga é recusada (status registrado; teste feito pelo dono ou sem expor o valor)
  - [ ] Inventário atualizado: PC-14 → resolvido (E110, E111)
- **Evidência a anexar no fechamento:** id do deploy, saídas das consultas.
- **Rollback:** não há volta para a chave antiga; se algo quebrar, corrigir a variável e republicar (o deployment `READY` anterior não serve, pois carrega a chave revogada).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E112 — Trocar as três migrations em base64 por registros legíveis

- **Rastreio:** PC-15 · CI-04
- **Onda / ordem:** Onda 5 · depois de E084, E085, E086 e E064
- **Objetivo de negócio:** a pasta de migrations volta a ser legível e aplicável do zero; ninguém reaplica por engano um pacote antigo.
- **Tipo:** higiene do repositório (migrations) · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D10
- **Contexto mínimo:** os três arquivos (`…_009_…`, `…_010_…`, `…_012_…`) são uma linha de base64, não são SQL. As triagens (E084–E086) já deram destino a cada objeto. Se o histórico de migrations do banco registra essas três versões é `⚠ não verificado` (conferir no retrato de E005).
- **Escopo — fazer:**
  1. Conferir em `supabase_migrations.schema_migrations` se as três versões constam.
  2. Substituir o conteúdo de cada arquivo por um comentário SQL que diz: "conteúdo original nunca aplicado; destino de cada objeto em `docs/plano-execucao-2026-12-25/evidencias/onda-5-triagem-0xx.md`" — mantendo o nome do arquivo.
  3. Rodar a CI e conferir o check do Supabase (E064).
  4. PR **aberta** para o dono.
- **Escopo — NÃO fazer:** não colar o SQL decodificado; não renomear nem apagar os arquivos; não reescrever histórico do Git.
- **Arquivos/objetos esperados:** os 3 arquivos em `supabase/migrations/`
- **Checklist de conclusão:**
  - [ ] Resultado da consulta ao histórico de migrations registrado
  - [ ] `for f in supabase/migrations/*_009_* supabase/migrations/*_010_* supabase/migrations/*_012_*; do head -c 2 "$f"; echo; done` → `--` nos três
  - [ ] CI da PR verde; estado do check do Supabase registrado (antes/depois)
  - [ ] Aprovação humana registrada (quem/quando); PR mergeada só depois
  - [ ] Inventário atualizado: PC-15 → resolvido (E084–E086, E112)
- **Evidência a anexar no fechamento:** link da PR, saídas.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E113 — Atualizar tipos, índice e dicionário depois das mudanças de banco da onda

- **Rastreio:** PC-15 · RF-01 · RF-24 · PC-25
- **Onda / ordem:** Onda 5 · depois de E089, E091, E093, E095, E097, E101 e E112
- **Objetivo de negócio:** as fontes de consulta dos agentes mostram o banco como ele ficou.
- **Tipo:** documentação/gerados · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** mesma regra de E029: `types.ts` é gerado do banco; `dump-arquitetura.json` vem de `python3 scripts/gerar-dump-arquitetura.py`; o dicionário de dados é atualizado no mesmo ciclo.
- **Escopo — fazer:**
  1. Regenerar `types.ts` e o `dump-arquitetura.json`.
  2. Atualizar `dicionario-dados.md`: funções LGPD, índice único de eventos, validação de estado, políticas alteradas.
- **Escopo — NÃO fazer:** não editar `types.ts` à mão.
- **Arquivos/objetos esperados:** `src/integrations/supabase/types.ts`, `.contexto-compartilhado/dump-arquitetura.json`, `.contexto-compartilhado/dicionario-dados.md`
- **Checklist de conclusão:**
  - [ ] `rg -n "<nome da função de exportação>" src/integrations/supabase/types.ts` → ≥ 1 ocorrência
  - [ ] CI da PR verde (tipos compilam)
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E114 — Verificação da Onda 5

- **Rastreio:** PC-14 · PC-15 · PC-25 · PC-26 · RF-01 · RF-09 · RF-24 · PJ-VIEW · CTX-04 · ARQ-11
- **Onda / ordem:** Onda 5 · última etapa da onda · depois de E104, E109, E111 e E113
- **Objetivo de negócio:** fechar a onda com o banco conferido contra o que o plano prometeu.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o retrato de E005 é o "antes".
- **Escopo — fazer:**
  1. Refazer o retrato estrutural (`scripts/inventario/banco.sql`) e comparar com o de E005: só podem aparecer as diferenças criadas por etapas deste plano.
  2. Reunir as evidências das etapas da onda numa tabela.
- **Escopo — NÃO fazer:** não corrigir nada aqui; diferença inesperada vira registro e reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-5.md`
- **Checklist de conclusão:**
  - [ ] Lista de diferenças entre os dois retratos, cada uma ligada a uma etapa (nenhuma sem dono)
  - [ ] Tabela de evidências com uma linha por etapa aplicada em produção
  - [ ] Etapas bloqueadas por decisão listadas com a decisão que falta
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
