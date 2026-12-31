# Onda 4 — Peças prontas que não estão ligadas e documentos básicos (E071 a E083)

> Parte do plano em `../PLANO_200_ETAPAS.md`. Etapas pequenas e de baixo risco: nenhuma mexe no banco. Podem andar em paralelo com a Onda 3, desde que E003 esteja fechada.

### E071 — Gravar na campanha o preset de cadência escolhido e mostrá-lo no seletor

- **Rastreio:** LP-02d · RF-07 · BM-02
- **Onda / ordem:** Onda 4 · depois de E003 · paralelizável com E075, E076, E077, E079
- **Objetivo de negócio:** o operador escolhe "agressiva, padrão ou enterprise" sabendo o que está escolhendo, e a campanha guarda essa escolha.
- **Tipo:** código-front + código-back · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a migration `20260720181832_…` criou `cadence_rules.preset`, 3 regras semeadas e `campaigns_orchestration.cadence_preset` (padrão `standard`). A tela `src/routes/_authenticated/prospecting.tsx:135-140` já lista as regras de cadência num seletor, mas `createCampaign` (`src/lib/orchestrator.functions.ts:299`) não recebe nem grava `cadence_preset`: toda campanha fica como `standard`, qualquer que seja a regra escolhida. O plano original pedia "seletor de preset na tela de campanhas".
- **Escopo — fazer:**
  1. `listCadenceRules` devolve o `preset` de cada regra; o seletor mostra o preset e a duração ao lado do nome.
  2. `createCampaign` grava `cadence_preset` igual ao preset da regra escolhida (ou `custom`).
  3. Teste da server function: regra `enterprise` → campanha com `cadence_preset = 'enterprise'`.
- **Escopo — NÃO fazer:** não criar presets novos; não alterar os passos das regras semeadas.
- **Arquivos/objetos esperados:** `src/lib/orchestrator.functions.ts`, `src/routes/_authenticated/prospecting.tsx` e o teste
- **Checklist de conclusão:**
  - [ ] `rg -n "cadence_preset" src/lib/orchestrator.functions.ts` → ≥ 1 ocorrência
  - [ ] Teste do preset passa na CI da PR
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E072 — Verificação: campanha nova guarda o preset escolhido

- **Rastreio:** LP-02d · RF-07
- **Onda / ordem:** Onda 4 · depois de E071 e E004
- **Objetivo de negócio:** prova em produção de que a escolha do operador fica registrada.
- **Tipo:** verificação · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** usar uma campanha de teste sem alvos.
- **Escopo — fazer:**
  1. Criar pela tela uma campanha de teste com a regra `enterprise`.
  2. `select name, cadence_preset from campaigns_orchestration where name = '<nome de teste>'`.
  3. Arquivar a campanha de teste.
- **Escopo — NÃO fazer:** não enfileirar alvos na campanha de teste.
- **Arquivos/objetos esperados:** registro na evidência da etapa
- **Checklist de conclusão:**
  - [ ] Consulta devolve `enterprise` (saída registrada)
  - [ ] Campanha de teste arquivada (status registrado)
  - [ ] Inventário atualizado: LP-02d → resolvido (E071, E072)
- **Evidência a anexar no fechamento:** saída da consulta.
- **Rollback:** arquivar/apagar a campanha de teste.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E073 — Remover o segundo arquivo de travas de dependências

- **Rastreio:** PC-04 · CI-05
- **Onda / ordem:** Onda 4 · depois de E003
- **Objetivo de negócio:** uma única fonte para as versões das dependências; menos alerta falso e menos PR automática quebrada.
- **Tipo:** higiene do repositório · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D13
- **Contexto mínimo:** o repositório usa bun (`bun.lock`, `bunfig.toml`), mas mantém `package-lock.json` versionado; a remoção está registrada como "aguarda decisão explícita do dono" desde 29/08. O dependabot está configurado para o ecossistema bun (`.github/dependabot.yml`). Em 31/12 havia uma PR automática de dependências aberta (#57) com a CI vermelha — causa `⚠ não verificado`.
- **Escopo — fazer:**
  1. Com o sim do dono, apagar `package-lock.json`.
  2. Rodar `bun install --frozen-lockfile`, lint, tipos, testes e build.
  3. Ler o resumo da falha da PR automática aberta e registrar a causa (sem corrigir aqui).
- **Escopo — NÃO fazer:** não atualizar versões; não mexer no `bun.lock` nem no `dependabot.yml`.
- **Arquivos/objetos esperados:** `package-lock.json` (apagado)
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando)
  - [ ] `git ls-files package-lock.json` → vazio
  - [ ] CI da PR verde (lint, tipos, testes, build)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Causa da falha da PR automática registrada, ou "não verificado" com o motivo
- **Evidência a anexar no fechamento:** link da PR, id do deploy, resumo da falha lido.
- **Rollback:** reverter a PR (o arquivo volta).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E074 — Dar ao pacote o nome do produto

- **Rastreio:** PC-07
- **Onda / ordem:** Onda 4 · depois de E073
- **Objetivo de negócio:** logs, painéis e ferramentas mostram "sales-machine" em vez de um nome genérico de modelo.
- **Tipo:** higiene do repositório · **Risco:** R1 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `package.json:2` tem `"name": "tanstack_start_ts"` e não tem `description`.
- **Escopo — fazer:**
  1. Trocar `name` para `sales-machine-v1` e acrescentar `description` de uma linha.
  2. Rodar `bun install` para refletir o nome no `bun.lock`, e a CI completa.
- **Escopo — NÃO fazer:** não mudar versões, scripts nem o nome do projeto na Vercel.
- **Arquivos/objetos esperados:** `package.json`, `bun.lock`
- **Checklist de conclusão:**
  - [ ] `rg -n '"name": "sales-machine-v1"' package.json` → 1 ocorrência
  - [ ] `git diff --stat` da PR mostra só `package.json` e `bun.lock`
  - [ ] CI da PR verde; PR mergeada; deploy de produção `READY` (id registrado)
  - [ ] Inventário atualizado: PC-07 → resolvido (E074)
- **Evidência a anexar no fechamento:** link da PR, id do deploy.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E075 — Criar o modelo de variáveis de ambiente (só nomes)

- **Rastreio:** PC-05
- **Onda / ordem:** Onda 4 · depois de E003 · paralelizável com E071, E076, E077, E079
- **Objetivo de negócio:** quem assume o sistema sabe quais chaves precisam existir, sem depender de memória.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** não existe `.env.example`. `docs/agentes/integracoes.md` lista 25 nomes lidos por `process.env` em `src/` e 2 nomes `VITE_` usados no navegador. `.env` está fora do Git desde a PR #16.
- **Escopo — fazer:**
  1. Rodar `rg -o "process\.env\.[A-Z0-9_]+" src | sort -u` e `rg -o "import\.meta\.env\.[A-Z0-9_]+" src | sort -u`.
  2. Criar `.env.example` com cada nome, valor vazio e um comentário de uma linha (para que serve, qual sistema emite, se é segredo).
  3. Acrescentar os nomes novos criados por este plano (segredo dos robôs de E049, chave de transição de E039), quando existirem.
- **Escopo — NÃO fazer:** não escrever nenhum valor, nem de exemplo que pareça real; não versionar `.env`.
- **Arquivos/objetos esperados:** `.env.example`
- **Checklist de conclusão:**
  - [ ] Contagem de nomes no arquivo = contagem das duas saídas do `rg` (números registrados)
  - [ ] `rg -n "=.+" .env.example` → 0 linhas com valor preenchido
  - [ ] PR mergeada na main
  - [ ] Inventário atualizado: PC-05 → resolvido (E075)
- **Evidência a anexar no fechamento:** link da PR, saídas do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E076 — Criar o README da raiz

- **Rastreio:** PC-06
- **Onda / ordem:** Onda 4 · depois de E003 · paralelizável com E071, E075, E077, E079
- **Objetivo de negócio:** a porta de entrada do repositório explica o que o sistema é e onde está cada coisa.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** não existe `README.md`; a entrada hoje é `AGENTS.md` e as pastas `00-governanca`, `01-contexto-negocio`, `02-arquitetura-engenharia`, `docs/agentes`.
- **Escopo — fazer:**
  1. README de até 80 linhas: o que é, o funil (LUX → cadência → SINGU → FATOR X → PROMO CHAMPIONS), como rodar (bun), como testar, onde fica cada documento, link para este plano.
  2. Só afirmar o que estiver verificado no HEAD; o resto vai como link para o documento de origem.
- **Escopo — NÃO fazer:** não duplicar o conteúdo do `AGENTS.md`; não descrever falha de segurança; não citar endereço de produção com credencial.
- **Arquivos/objetos esperados:** `README.md`
- **Checklist de conclusão:**
  - [ ] `wc -l README.md` ≤ 80
  - [ ] Todo caminho citado existe (`for f in $(rg -o '\]\(([^)#]+)' -r '$1' README.md); do test -e "$f" || echo FALTA $f; done` → sem saída)
  - [ ] PR mergeada na main
  - [ ] Inventário atualizado: PC-06 → resolvido (E076)
- **Evidência a anexar no fechamento:** link da PR, saída da conferência de caminhos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E077 — Aposentar o documento de schema desatualizado

- **Rastreio:** PC-13
- **Onda / ordem:** Onda 4 · depois de E003 · paralelizável com E071, E075, E076, E079
- **Objetivo de negócio:** ninguém toma decisão olhando um desenho de banco que não existe.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** D25
- **Contexto mínimo:** `docs/SCHEMA_REFERENCE.md` descreve "009 migrations" e enums que não existem; a fonte registra o arquivo como desatualizado. As referências vivas são `src/integrations/supabase/types.ts` e `.contexto-compartilhado/dicionario-dados.md`.
- **Escopo — fazer:**
  1. Conforme D25 (recomendação: aposentar): trocar o conteúdo por um aviso de 5 linhas apontando para as duas referências vivas, mantendo o histórico no Git.
  2. Atualizar quem aponta para ele (`rg -n "SCHEMA_REFERENCE" --glob '!docs/plano-execucao-2026-12-25/**'`).
- **Escopo — NÃO fazer:** não reescrever o documento inteiro; não apagar o arquivo sem o sim do dono.
- **Arquivos/objetos esperados:** `docs/SCHEMA_REFERENCE.md` e os arquivos que o citam
- **Checklist de conclusão:**
  - [ ] `wc -l docs/SCHEMA_REFERENCE.md` ≤ 10
  - [ ] Nenhum documento fora deste plano manda "consultar" o arquivo como fonte (saída do `rg` revisada e registrada)
  - [ ] PR mergeada na main
  - [ ] Inventário atualizado: PC-13 → resolvido (E077)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E078 — Conferir quem alimenta bounce, resposta e spam na saúde do remetente

- **Rastreio:** LP-06d · RF-26 · BM-06
- **Onda / ordem:** Onda 4 · depois de E005 · paralelizável com E079, E081
- **Objetivo de negócio:** saber se a trava "bounce alto congela o volume de e-mail" funciona de verdade.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o plano original previa um endpoint para o SINGU reportar a saúde da caixa (`/api/public/webhooks/singu-mailbox-health`); ele não existe. No código, `sender_health` só recebe o contador `sent` (`tick-cadence.ts:391-400`); bounces chegam por `webhooks/singu-bounce.ts` e vão para `email_deliverability_events`. De onde `compute_daily_cap()` tira a taxa de bounce é `⚠ não verificado`.
- **Escopo — fazer:**
  1. Ler a definição vigente de `compute_daily_cap` no retrato de E005 e registrar que tabela e colunas ela usa.
  2. `select day, sent, bounced, replied, spam_reports from sender_health order by day desc limit 14`.
  3. Concluir: (a) a trava usa dado que chega → LP-06d resolvido por equivalência; ou (b) a trava depende de coluna que ninguém preenche → registrar como item para decisão do dono em D23, com a evidência.
- **Escopo — NÃO fazer:** não criar endpoint nem trigger aqui.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-4-saude-remetente.md`
- **Checklist de conclusão:**
  - [ ] Trecho da função registrado (tabela e colunas lidas)
  - [ ] Saída da consulta registrada
  - [ ] Conclusão (a) ou (b) escrita com a evidência
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E079 — Verificar como o texto do lead chega ao agente de IA

- **Rastreio:** ARQ-02
- **Onda / ordem:** Onda 4 · depois de E003 · paralelizável com E071, E075, E076, E077
- **Objetivo de negócio:** saber se uma resposta de lead pode ser lida pelo agente como ordem.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o documento de segurança marca como `[CONFIRMAR]` a guarda "conteúdo externo é dado, nunca instrução" no cliente do FATOR X (`02-arquitetura-engenharia/04-seguranca-autenticacao.md:40`). Em `b105445`, uma busca por termos de guarda em `src/integrations/external/fatorx.server.ts` não devolveu nada — o que não prova ausência: a separação pode estar no próprio FATOR X.
- **Escopo — fazer:**
  1. Ler `fatorx.server.ts` e os pontos que o chamam; listar cada campo vindo de fora (resposta do lead, nome, dados do LUX) e em que parte da requisição ele entra.
  2. Conferir com o dono/FATOR X se o lado de lá separa instrução de conteúdo.
  3. Registrar o veredito: "separado" (com evidência) ou "misturado" (campo e linha).
- **Escopo — NÃO fazer:** não publicar exemplo de ataque; não alterar código aqui.
- **Arquivos/objetos esperados:** registro na evidência da etapa (sem detalhe explorável)
- **Checklist de conclusão:**
  - [ ] Tabela "campo externo × onde entra na requisição" registrada
  - [ ] Veredito registrado com evidência
  - [ ] Se "separado": inventário atualizado ARQ-02 → verificado, e E080 marcada "não se aplica"
- **Evidência a anexar no fechamento:** tabela e veredito.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E080 — Separar instrução de conteúdo nas chamadas ao agente (só se E079 der "misturado")

- **Rastreio:** ARQ-02
- **Onda / ordem:** Onda 4 · depois de E079
- **Objetivo de negócio:** o agente trata o que o lead escreve como informação, não como comando.
- **Tipo:** código-back · **Risco:** R2 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** resultado de E079. Etapa condicional: se E079 concluiu "separado", fechar como "não se aplica" com link para a evidência.
- **Escopo — fazer:**
  1. Passar todo conteúdo externo em campo próprio e delimitado da requisição, nunca concatenado às instruções.
  2. Teste: texto de lead com frase imperativa chega ao cliente dentro do campo de conteúdo, e as instruções não mudam.
- **Escopo — NÃO fazer:** não filtrar nem reescrever a mensagem do lead; não mudar o agente no FATOR X.
- **Arquivos/objetos esperados:** `src/integrations/external/fatorx.server.ts` e o teste ao lado
- **Checklist de conclusão:**
  - [ ] Teste de separação passa na CI da PR (ou etapa fechada como "não se aplica" com link para E079)
  - [ ] PR mergeada na main e deploy de produção `READY` (id registrado)
  - [ ] Suíte de avaliação do agente rodada pela tela `/evals` depois do deploy, sem piora (resultado antes/depois registrado)
  - [ ] Inventário atualizado: ARQ-02 → resolvido (E079, E080)
- **Evidência a anexar no fechamento:** link da PR, id do deploy, resultado da suíte.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E081 — Conferir, só por nome, as variáveis configuradas na produção e o modo de build

- **Rastreio:** AG-13 · AG-14
- **Onda / ordem:** Onda 4 · depois de E007 · paralelizável com E078, E079
- **Objetivo de negócio:** saber de antemão qual integração vai falhar por falta de configuração.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** a documentação registra como `NÃO VERIFICADO` quais das 25 variáveis existem na produção e qual preset de build a Vercel usa de fato (`docs/agentes/deploy-lovable.md:28-32`).
- **Escopo — fazer:**
  1. Listar os **nomes** das variáveis do ambiente de produção do projeto na Vercel.
  2. Comparar com a lista de E075: presentes, ausentes, sobrando.
  3. Ler no log do último build de produção o preset/target usado.
- **Escopo — NÃO fazer:** não ler, copiar nem registrar valores; não criar variável.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-4-variaveis.md` (só nomes)
- **Checklist de conclusão:**
  - [ ] Tabela "nome × presente na produção?" com uma linha por nome de E075
  - [ ] Linha do log de build com o preset registrada
  - [ ] `rg -n "eyJ|sb_|sk_|=\S{12,}" docs/plano-execucao-2026-12-25/evidencias/onda-4-variaveis.md` → 0 ocorrências
  - [ ] PR mergeada na main; inventário atualizado: AG-13, AG-14 → verificados (E081)
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E082 — Documentar o contrato real do webhook do FUXICO

- **Rastreio:** ARQ-03 · GL-FUX
- **Onda / ordem:** Onda 4 · depois de E038
- **Objetivo de negócio:** o papel do FUXICO no rastreamento deixa de ser suposição.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** três documentos marcam o FUXICO como `[CONFIRMAR]` (escopo exato e campos do webhook): `01-visao-produto.md:18`, `04-glossario-dominio.md:13`, `05-contratos-api.md:31`. O código existe: `src/routes/api/public/webhooks/fuxico.ts` e `src/integrations/external/fuxico.server.ts`.
- **Escopo — fazer:**
  1. Ler os dois arquivos e escrever em `05-contratos-api.md` o contrato real: cabeçalho de assinatura, schema aceito, o que é gravado e onde.
  2. Trocar os três `[CONFIRMAR]` pelo que o código mostra; o que depender do dono (escopo de negócio do FUXICO) segue para D24.
- **Escopo — NÃO fazer:** não alterar código; não inventar campo que o schema não valida.
- **Arquivos/objetos esperados:** `02-arquitetura-engenharia/05-contratos-api.md`, `01-contexto-negocio/01-visao-produto.md`, `01-contexto-negocio/04-glossario-dominio.md`
- **Checklist de conclusão:**
  - [ ] `rg -n "FUXICO.*CONFIRMAR|CONFIRMAR.*FUXICO|CONFIRMAR campos exatos" 01-contexto-negocio 02-arquitetura-engenharia` → 0 ocorrências (ou só a que aponta para D24)
  - [ ] Cada afirmação nova cita `arquivo:linha`
  - [ ] PR mergeada na main; inventário atualizado: ARQ-03 → resolvido (E082)
- **Evidência a anexar no fechamento:** link da PR, saída do `rg`.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E083 — Verificação da Onda 4

- **Rastreio:** LP-02d · PC-04 · PC-05 · PC-06 · PC-07 · PC-13 · LP-06d · ARQ-02 · ARQ-03 · AG-13
- **Onda / ordem:** Onda 4 · última etapa da onda · depois de E072, E074, E075, E076, E077, E078, E080, E081 e E082
- **Objetivo de negócio:** fechar a onda com a lista do que ficou resolvido e do que virou decisão.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** etapas independentes; a verificação é uma conferência de existência e de CI.
- **Escopo — fazer:**
  1. Conferir no HEAD: `README.md` e `.env.example` existem, `package-lock.json` não existe, nome do pacote trocado.
  2. Reunir as evidências das etapas da onda numa tabela.
- **Escopo — NÃO fazer:** não corrigir nada aqui; falha vira reabertura da etapa de origem.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/evidencias/onda-4.md`
- **Checklist de conclusão:**
  - [ ] `test -e README.md && test -e .env.example && ! test -e package-lock.json` → sucesso (saída registrada)
  - [ ] CI da main verde no HEAD (id da execução registrado)
  - [ ] Tabela de evidências com uma linha por etapa da onda
  - [ ] PR do arquivo de evidências mergeada na main
- **Evidência a anexar no fechamento:** link da PR.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
