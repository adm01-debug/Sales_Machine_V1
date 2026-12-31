# Preparação — E001 a E005

> Parte do plano em `../PLANO_200_ETAPAS.md`. Leia antes as "Regras globais de execução" daquele arquivo.
> Nada aqui muda o sistema: são leituras e um pedido de acesso. As ondas só começam depois de E001–E003; tudo que depende do banco espera E004–E005.

### E001 — Revalidar o HEAD da main e as PRs abertas contra este plano

- **Rastreio:** todos os itens marcados `🔄` na matriz · PC-27 · DEP-01
- **Onda / ordem:** Preparação · primeira etapa · paralelizável com E002, E003
- **Objetivo de negócio:** ninguém trabalha em cima de um retrato vencido do sistema.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o plano foi escrito sobre o commit `b105445` da `main` (29/12/2026). Em 31/12 havia uma PR aberta (#57, dependabot, só `bun.lock`/`package.json`).
- **Escopo — fazer:**
  1. Rodar `git log b105445..origin/main --stat` e listar os arquivos tocados desde então.
  2. Listar as PRs abertas com os arquivos de cada uma.
  3. Para cada etapa cujo "Arquivos/objetos esperados" aparece nessas listas, anotar `🔄 revalidar` no rastreador (`plano_200_etapas.csv`, coluna `status`).
- **Escopo — NÃO fazer:** não reauditar o sistema inteiro; não corrigir nada encontrado.
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/plano_200_etapas.csv`
- **Checklist de conclusão:**
  - [ ] Saída de `git log b105445..origin/main --stat` colada na evidência (ou "sem commits novos")
  - [ ] Lista de PRs abertas com arquivos registrada
  - [ ] Toda etapa afetada está com `🔄 revalidar` no CSV (ou registro "nenhuma etapa afetada")
  - [ ] PR desta atualização do CSV mergeada na main
- **Evidência a anexar no fechamento:** saída do `git log`, lista de PRs, link da PR.
- **Rollback:** reverter a PR do CSV.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E002 — Confirmar o que cada executor alcança: GitHub, Vercel e banco

- **Rastreio:** PC-03 · AG-10 · AG-11
- **Onda / ordem:** Preparação · paralelizável com E001, E003
- **Objetivo de negócio:** saber desde o início quais etapas o agente consegue provar e quais dependem do dono.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** em 31/12 o conector de escrita do GitHub funcionava; o conector da Vercel listava os deployments do projeto `sales-machine-v1` (time `promo-brindes-2027`); nenhum conector alcançava o banco oficial (ref em `supabase/config.toml:1`) — a lista de projetos do conector Supabase veio vazia.
- **Escopo — fazer:**
  1. Testar leitura e escrita no GitHub (criar e apagar uma branch vazia própria).
  2. Listar os 3 deployments mais recentes do projeto na Vercel e tentar abrir o log de build de um deles.
  3. Tentar uma leitura no banco oficial e conferir o ref contra a tabela `campaign_targets`.
  4. Registrar a tabela "ferramenta × alcança? × evidência" na seção de evidências desta etapa.
- **Escopo — NÃO fazer:** não pedir nem registrar credenciais; não usar conector de outro sistema como se fosse o deste.
- **Arquivos/objetos esperados:** nenhum arquivo do sistema; só o registro da etapa.
- **Checklist de conclusão:**
  - [ ] Branch de teste criada e apagada (nome registrado)
  - [ ] 3 deployments listados com `state` e SHA
  - [ ] Resultado da tentativa de ler o banco registrado (alcança / não alcança + mensagem exata)
  - [ ] Tabela de acessos registrada no plano + decisão de fluxo (se o banco não é alcançado: seguir para E004)
- **Evidência a anexar no fechamento:** saídas das três tentativas.
- **Rollback:** não se aplica (somente leitura).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E003 — Registrar no topo do plano o que mudou nas regras desde que a documentação foi escrita

- **Rastreio:** AG-01 · AG-02 · AG-03 · AG-04 · AG-09
- **Onda / ordem:** Preparação · paralelizável com E001, E002
- **Objetivo de negócio:** o executor não segue uma regra vencida (por exemplo, "não existe CI") nem ignora uma regra que vale.
- **Tipo:** documentação · **Risco:** R0 · **Esforço:** P · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** `AGENTS.md` e `docs/agentes/*.md` (escritos em 08–09/11) dizem que o repositório é privado, que só existe um workflow, que lint e testes estão vermelhos e que `.env` está versionado. Em 31/12: o repositório é público; há 7 workflows e a CI da main (`ci.yml`: lint, tipos, testes, build) está verde em `b105445`; `.env` saiu do Git na PR #16.
- **Escopo — fazer:**
  1. Reconfirmar cada uma das 5 afirmações contra o estado do dia (API do GitHub, `.github/workflows/`, `git ls-files .env`).
  2. Atualizar no `PLANO_200_ETAPAS.md`, logo abaixo das regras globais, o quadro "Regras da documentação que já não valem" com data e evidência.
- **Escopo — NÃO fazer:** não editar `AGENTS.md` nem `docs/agentes/` aqui (isso é E134 e E135).
- **Arquivos/objetos esperados:** `docs/plano-execucao-2026-12-25/PLANO_200_ETAPAS.md`
- **Checklist de conclusão:**
  - [ ] Quadro com as 5 afirmações, estado real e evidência (comando + saída) publicado no plano
  - [ ] PR mergeada na main
- **Evidência a anexar no fechamento:** link da PR e saídas dos comandos.
- **Rollback:** reverter a PR.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E004 — Obter acesso de leitura ao banco oficial e provar que é o banco certo

- **Rastreio:** PC-03 · AG-10
- **Onda / ordem:** Preparação · depois de E002
- **Objetivo de negócio:** destravar todas as verificações marcadas "não verificado" — hoje ninguém consegue dizer o que está de fato rodando em produção.
- **Tipo:** acesso/credencial · **Risco:** R3 · **Esforço:** P · **Aprovação humana:** sim
- **Decisão pendente:** D01
- **Contexto mínimo:** a pendência registra que o conector de banco disponível apontava para outro banco. Sem leitura do banco oficial, 103 das 143 etapas deste plano ficam esperando, direta ou indiretamente, por esta.
- **Escopo — fazer:**
  1. Com a resposta de D01, o dono liga um conector de leitura para o projeto oficial (mesmo padrão dos outros sistemas da casa).
  2. Conferir o ref do projeto e a existência de `campaign_targets` (tabela que só existe aqui).
  3. Registrar o nome do conector e a data.
- **Escopo — NÃO fazer:** não usar a chave mestra em arquivo, commit ou resposta; não pedir permissão de escrita.
- **Arquivos/objetos esperados:** nenhum arquivo do repositório.
- **Checklist de conclusão:**
  - [ ] Aprovação humana registrada (quem/quando) para o acesso de leitura
  - [ ] `select count(*) from public.campaign_targets` devolve número (não erro)
  - [ ] Ref do projeto consultado = ref de `supabase/config.toml:1`
  - [ ] Inventário atualizado: PC-03 → resolvido (E004)
- **Evidência a anexar no fechamento:** saída das duas consultas (sem dados pessoais).
- **Rollback:** o dono desliga o conector.
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.

### E005 — Tirar o retrato estrutural do banco em modo leitura

- **Rastreio:** PC-08 · PC-15 · PC-25 · PC-26 · AG-16 · QA-CRON
- **Onda / ordem:** Preparação · depois de E004
- **Objetivo de negócio:** trocar "não verificado" por fato em todos os itens que dependem do estado real do banco.
- **Tipo:** verificação (somente leitura) · **Risco:** R0 · **Esforço:** M · **Aprovação humana:** não
- **Decisão pendente:** nenhuma
- **Contexto mínimo:** o repositório já traz a consulta pronta em `scripts/inventario/banco.sql` e o gerador `scripts/inventario/gerar-banco.mjs --entrada <arquivo>`, que recusa saída com cara de credencial. Dúvidas abertas: quais jobs existem em `cron.job`; se algum objeto das migrations `009`, `010` e `012` (gravadas em base64) existe no banco; qual definição de `check_consent` está vigente; se há triggers duplicados em `campaign_targets`; se o registro de migrations bate com os 45 arquivos.
- **Escopo — fazer:**
  1. Rodar `scripts/inventario/banco.sql` pelo conector de leitura e gerar `inventario/estado/banco.json` com o script do repositório.
  2. Consultar e registrar: nomes e agenda dos jobs (sem o comando), lista de funções e triggers do schema `public`, `pg_get_functiondef` de `check_consent`, versões em `supabase_migrations.schema_migrations`.
  3. Escrever em `docs/plano-execucao-2026-12-25/evidencias/E005-banco.md` a tabela "objeto esperado × existe?".
- **Escopo — NÃO fazer:** nenhuma escrita no banco; não copiar comando de job, cabeçalho ou chave; não exportar linha de tabela com dado pessoal.
- **Arquivos/objetos esperados:** `inventario/estado/banco.json`, `docs/plano-execucao-2026-12-25/evidencias/E005-banco.md`
- **Checklist de conclusão:**
  - [ ] `inventario/estado/banco.json` gerado pelo script e versionado por PR
  - [ ] Tabela "objeto × existe?" cobre: 4 jobs das migrations em texto, `sm-tick-cadence`, 4 tabelas e 9 funções citadas em PC-15, trigger de validação de transição, triggers de `campaign_targets`
  - [ ] Definição vigente de `check_consent` registrada (INVOKER ou DEFINER)
  - [ ] Resultado registrado no plano + decisão de fluxo para E010, E046, E084–E086 e E092
  - [ ] Inventário atualizado: PC-08 → resolvido (E005)
- **Evidência a anexar no fechamento:** link da PR e o arquivo de evidências.
- **Rollback:** reverter a PR (não há efeito no banco).
- **Se travar:** registrar o bloqueio na etapa, não pular para outra etapa, não ampliar escopo.
