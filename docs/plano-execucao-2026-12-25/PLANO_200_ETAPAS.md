# Plano de execução — Sales Machine V1 (planejado × não executado)

| Campo | Valor |
|---|---|
| Sistema | Sales Machine V1 (`adm01-debug/Sales_Machine_V1`) |
| Pedido | 25/12/2026 — "Plano de 200 etapas a partir da auditoria Planejado × Não executado" |
| Plano escrito em | 31/12/2026, sobre o commit `b105445` da `main` (29/12/2026) |
| Fonte | **Não existe neste repositório uma auditoria com o nome "Planejado × Não executado".** Foi usada a fonte equivalente mais completa: a lista de pendências verificada em 08–09/11/2026 e mais nove documentos (lista abaixo) |
| Número de etapas | **143, não 200.** A fonte tem 164 itens, 123 em aberto; 143 etapas cobrem todos eles, e chegar a 200 exigiria inventar escopo ou fatiar etapas sem ganho. Verdade > número redondo |
| Ondas | Preparação + 8 ondas + Fechamento |
| Decisões do dono | 25 (D01–D25) |
| Etapas de risco alto (R3) | 42 — todas com aprovação humana e rollback; 49 etapas pedem o "sim" do dono no total |

**Este plano só descreve. Nada nele foi executado.** Quem escreveu leu o repositório, os workflows e os deployments; não alterou código, banco, funções, workflows, configuração nem produção.

## Fonte usada (e data de cada uma)

| # | Documento | Data | Prefixo dos IDs |
|---|---|---|---|
| 1 | `.contexto-compartilhado/pendencias-conhecidas.md` (principal) | verificada em 08–09/11/2026 | PC |
| 2 | `docs/qa-report-2026-07-22.md` (achados e recomendações "fase 11+") | 22/07/2026 | QA |
| 3 | `docs/benchmark-sales-machine.md` (10 itens, passos operacionais, ideias) | 21/07/2026 | BM |
| 4 | `.lovable/plan.md` (plano dos 10 itens, subitens) | 07/2026 | LP |
| 5 | `01-contexto-negocio/` (requisitos RF-01…RF-32, não funcionais, visão, personas, glossário) | 29/08/2026 | RF, RNF, VP, PJ, FL, GL |
| 6 | `02-arquitetura-engenharia/` (pontos `[CONFIRMAR]` e lacunas) | 29/08/2026 | ARQ |
| 7 | `AGENTS.md` e `docs/agentes/` (armadilhas, `NÃO VERIFICADO`, ações do dono) | 08–09/11/2026 | AG |
| 8 | `00-governanca/04-changelog-prompts.md` ("continua pendente") | até 11/2026 | CH |
| 9 | Branch `contexto`: auditoria de consistência e de acesso geradas pela rotina do repositório | 29/12/2026, commit `b105445` | CTX |
| 10 | Rotinas previstas no repositório que não estão executando (workflows do Actions, deploy) | estado de 31/12/2026 | CI, DEP |

Cada item foi reconferido contra o código de `b105445`. O que já estava resolvido saiu sem etapa (apêndice "Excluídos"). O banco de produção **não pôde ser lido** (nenhum conector alcança o projeto): tudo que depende do estado real do banco está marcado `⚠ não verificado` e começa por uma etapa de leitura.

## Resumo para o dono

1. A produção na Vercel está **bloqueada desde 29/12**: a última versão no ar é a de 27/12 (E006–E007).
2. Nada no código marca que um lead **respondeu**, para a cadência ou passa o lead para o Champions. Antes de ligar o robô, isso precisa existir (E010–E015, E105–E109).
3. O **aviso de IA** na primeira mensagem não existe no código (E021–E030).
4. O robô principal (cadência 1:1) **não tem agendamento** nos arquivos do repositório; se roda em produção, ninguém conseguiu conferir (E046, E054–E056).
5. O formulário público guarda o cadastro, mas **não envia o e-mail de confirmação** (E018–E020).
6. Os robôs que existem chamam um endereço de pré-visualização e se autenticam com uma chave pública (PC-21, PC-22 — E047–E053).
7. Pedidos de LGPD (exportar/apagar dados de uma pessoa) estão documentados como prontos, mas não existem no banco (E098–E104).
8. A chave mestra do banco, pendente de troca desde 09/11, continua sem registro de troca (E110–E111).
9. Nenhuma etapa que mexe em banco, segredo, CI ou produção anda sem o seu "sim": são 49 etapas com aprovação humana.
10. As cinco decisões que mais destravam: **D01** (leitura do banco), **D03** (endereço oficial), **D08** (o que é "respondeu"), **D10** (migrations antigas), **D04** (ligar a cadência).

## Como este plano está organizado

| Arquivo | Conteúdo |
|---|---|
| `PLANO_200_ETAPAS.md` (este) | cabeçalho, resumo, decisões, regras, mapa de ondas, excluídos, autoverificação |
| `etapas/00-preparacao.md` … `etapas/09-fechamento.md` | as 143 etapas, no formato completo |
| `MATRIZ_RASTREABILIDADE.md` | os 164 itens da fonte: situação em 31/12 e destino (etapas, decisão ou exclusão) |
| `plano_200_etapas.csv` | rastreador: uma linha por etapa, com colunas de status, agente, PR, deploy e data |
| `DIAGRAMAS.md` | dependências de cada onda (Mermaid) |
| `evidencias/` | criada na execução; cada etapa diz o arquivo que produz |

**Legenda da situação:** ✅ feito · 🟨 parcial · ❌ não feito · 🟦 depende de decisão do dono · ⬛ aceito ou fora de escopo · ⚠ não verificável hoje · 🔄 mudou desde que a fonte foi escrita.
**Risco:** R0 só leitura ou documento · R1 código de baixo impacto · R2 código que muda comportamento em produção · R3 banco, segredo, CI, deploy, envio real ou dado pessoal.
**Paralelismo:** "paralelizável com" é uma relação de mão dupla; a planilha traz a lista completa (união do que as duas etapas declaram). Etapas paralelas não tocam o mesmo arquivo.

## Decisões pendentes do dono

| ID | Decisão | Recomendação do plano | Etapas que esperam |
|---|---|---|---|
| D01 | Dar a um agente acesso de **leitura** ao banco oficial | Sim: conector só de leitura, como nos outros sistemas | E004 (e, por dependência, 103 etapas) |
| D02 | O repositório continua público? | Tornar privado até fecharem as Ondas 3 e 5 | E134, E139; informa E061, E063, E117 |
| D03 | Qual é o endereço oficial que os robôs chamam (Vercel ou Lovable) | Vercel, domínio de produção | E009, E047, E048 |
| D04 | Ligar a cadência 1:1 e a realocação de verba | Só depois da Onda 1 e da conferência da fila (E055); realocação diária | E054–E058 |
| D05 | Lista oficial de palavras de descadastro | A do código, mais os termos da lista antiga que o dono aprovar | E016, E017 |
| D06 | Texto e regra do aviso de IA | Uma frase curta na 1ª mensagem de cada contato, em todo canal | E021–E024, E028 |
| D07 | Como o e-mail de confirmação do formulário é enviado | Agora: tela para o operador (E019). Depois: provedor de e-mail transacional | E019, E020 |
| D08 | O que conta como "respondeu" e como "resposta qualificada" | Qualquer resposta humana para a cadência; qualificada = classificação "quente" ou marcação do operador | E011–E013, E107 |
| D09 | Para onde e com quais campos o lead quente vai ao Champions | Definir com quem recebe no Champions | E105–E107 |
| D10 | O que fazer com as três migrations antigas em base64 | Não reaplicar; recriar em texto só o que ainda faz falta, peça por peça | E021, E084–E087, E089–E093, E098–E101, E112 |
| D11 | Tabela de quotas por canal: remover ou popular | Remover | E129, E130 |
| D12 | Contratar provedor para LinkedIn/Instagram | Não agora; só sinalizar na tela | E031 |
| D13 | Remover o `package-lock.json` | Remover | E073 |
| D14 | Avaliação do agente em rotina automática | Manual + semanal, sem bloquear merge no início | E116, E117 |
| D15 | Credenciais de leitura do banco no GitHub Actions | Inventário semanal: sim. Conexão direta do banco (`SUPABASE_DB_URL`): não, enquanto o repositório for público | E061, E063 |
| D16 | Permitir que o Actions abra PR neste repositório | Permitir | E059 |
| D17 | Recalcular o risco de churn todo dia | Ligar | E043, E044 |
| D18 | Jornadas começarem sozinhas a partir de eventos | Ligar | E068 |
| D19 | O papel de leitura enxerga dados pessoais de contato? | Não | E094, E095 |
| D20 | Trocar a chave mestra do banco | Já, em horário de baixo uso | E110, E111 |
| D21 | Robôs com segredo próprio no lugar da chave pública | Sim | E049–E053 |
| D22 | Pausa automática por provedor e rodízio de remetentes | Pausa: sim (5 erros, 10 minutos). Rodízio: não agora | E121–E125, E127 |
| D23 | Itens de futuro sem etapa (lista no apêndice) | Não agora | nenhuma |
| D24 | Metas e regras que só o dono sabe: indicadores, SLA, se 10 alvos por rodada é teto, o que o administrador gerencia, papel do FUXICO, revisão semanal dos remetentes, histórias de usuário | Responder numa conversa única; nenhuma etapa trava | nenhuma (informa E055, E082) |
| D25 | Documento de schema antigo | Aposentar | E077 |

## Regras globais de execução

1. **Uma etapa por vez, uma branch, uma PR.** Branch nova a partir da `main` atualizada, no padrão `claude/<fix|feat|chore|infra>-<slug>-<AAMMDD-HHMM>`. Nunca commit na `main`. Só escreva em branch que você criou na sessão.
2. **Antes de começar:** liste as PRs abertas; PR aberta nos mesmos arquivos → pare e avise o dono.
3. **Histórico publicado nunca é reescrito** (o Lovable sincroniza este repositório): sem force-push, rebase ou amend em commits enviados.
4. **Escopo:** faça o que está em "Escopo — fazer". Achou outro problema → anote em "Achados fora de escopo" e siga.
5. **Banco:** arquivo de migration → PR → merge → aplicar em produção **com o dono**. Nunca DDL de branch aberta. Nunca editar migration já aplicada. Conferir o ref do projeto antes de qualquer consulta ou aplicação.
6. **Etapa R3** só começa com o "sim" do dono registrado na etapa (quem e quando) e com o rollback escrito antes.
7. **Segredos** nunca entram em código, commit, log, PR, evidência ou resposta; evidência de configuração traz só nomes.
8. **Dado pessoal** de lead não entra em evidência; testes usam o contato do próprio dono.
9. **Pronto** = PR mergeada + deploy de produção confirmado + comportamento verificado (log, consulta ou requisição real). Faltou um dos três → a etapa não fecha.
10. **Evidência** é saída de comando, consulta ou link; nome de branch, título de PR e comentário não provam nada.
11. **Se travar:** registre o bloqueio na etapa, não pule para outra, não amplie o escopo, não contorne regra.
12. **Ao fechar a etapa:** atualize a linha no `plano_200_etapas.csv` (status, agente, PR, deploy, data).
13. O repositório é público: não descreva falha de segurança aberta além do que a fonte já publica; cite o ID e "reconfirmar antes de mexer".

### Regras da documentação que já não valem (conferido em 31/12/2026; E003 reconfirma)

| O que os guias dizem | Estado em 31/12 | Evidência |
|---|---|---|
| Repositório privado | Público | API do GitHub (`private: false`) |
| Só existe um workflow | 7 workflows em `.github/workflows/` | listagem da pasta |
| Lint com 2.639 problemas e 61 testes falhando | CI da `main` verde em `b105445` (lint, tipos, testes, build) | check "Lint, tipos, testes e build": `success` |
| `.env` versionado | Fora do Git desde a PR #16 | `git ls-files .env` vazio |
| "Nunca escreva CI verde" | Há CI; verde é condição necessária, não suficiente | `.github/workflows/ci.yml` |

## Mapa de ondas

| Onda | Etapas | Arquivo | O que entrega | Nº | R3 |
|---|---|---|---|---|---|
| Preparação | E001–E005 | `etapas/00-preparacao.md` | retrato atualizado, acessos, leitura do banco | 5 | 1 |
| 1 — O que o lead e o operador sentem | E006–E032 | `etapas/01-onda-1-a.md`, `01-onda-1-b.md` | produção no ar, resposta para a cadência, descadastro único, confirmação de cadastro, aviso de IA | 27 | 5 |
| 2 — Números e dados errados | E033–E045 | `etapas/02-onda-2.md` | painéis corretos, rastreamento confiável, churn calculado | 13 | 2 |
| 3 — Robôs e rotinas | E046–E070 | `etapas/03-onda-3-a.md`, `03-onda-3-b.md` | robôs no endereço certo e com segredo próprio, cadência ligada, rotinas do Actions, eventos tratados | 25 | 11 |
| 4 — Peças prontas não ligadas | E071–E083 | `etapas/04-onda-4.md` | preset de cadência, README, modelo de variáveis, verificações pendentes | 13 | 0 |
| 5 — Banco e contratos | E084–E114 | `etapas/05-onda-5-a.md`, `05-onda-5-b.md` | migrations antigas resolvidas, evento repetido, LGPD, handoff, chave mestra | 31 | 17 |
| 6 — Qualidade do agente e e-mail | E115–E120 | `etapas/06-onda-6.md` | avaliação semanal do agente, conversa de e-mail | 6 | 2 |
| 7 — Proteção contra queda de vizinho | E121–E128 | `etapas/07-onda-7.md` | pausa automática por provedor | 8 | 2 |
| 8 — Limpeza | E129–E133 | `etapas/08-onda-8.md` | remoção da tabela de quotas sem uso | 5 | 2 |
| Fechamento | E134–E143 | `etapas/09-fechamento.md` | documentos corrigidos, inventário reconciliado, relatório e mini-auditoria | 10 | 0 |

Ordem entre ondas: Preparação → Onda 1 → Onda 3 (a cadência só liga depois da verificação da Onda 1). A Onda 2 e a Onda 4 podem andar junto com a Onda 1. A Onda 5 depende das Ondas 1 e 3 só nos pontos indicados em cada etapa. As Ondas 6, 7 e 8 vêm depois da cadência ligada. As correções de documento do Fechamento (E134–E139) podem começar logo depois da Preparação. Dependências etapa a etapa: `DIAGRAMAS.md`.

## Números

| Medida | Valor |
|---|---|
| Itens no inventário | 164 |
| Em aberto | 123 |
| — cobertos por etapa | 112 |
| — só decisão do dono (sem etapa) | 11 |
| Excluídos | 41 (31 já resolvidos, 5 aceitos com justificativa, 5 falsos positivos da auditoria automática) |
| Etapas | 143 (R0: 55 · R1: 21 · R2: 25 · R3: 42) |
| Etapas com aprovação humana | 49 |
| Decisões do dono | 25 |

## Apêndice — Excluídos (sem etapa de execução)

**Já resolvidos no código de `b105445` (31):**
- Da lista de pendências: PC-01 (lint), PC-02 (testes), PC-09 (funções Deno duplicadas), PC-16 (envio manual sem checar consentimento), PC-17 (marketing falhando aberto no consentimento), PC-20 (`.env` versionado). A baixa na lista é feita em E136.
- Do QA de julho: QA-F8 (lote duplicado), QA-F9 e QA-R1 (funções Deno), QA-F10 (canal de e-mail sem envio).
- Do benchmark: BM-01, BM-03, BM-04, BM-05, BM-07, BM-08 (itens entregues; recebem nota datada em E139).
- Do plano do Lovable: LP-03d (reprocessar fila morta: existe como ação equivalente na tela).
- Requisitos conferidos como implementados: RF-04, RF-05, RF-06, RF-10, RF-12, RF-13, RF-15, RF-17, RF-21, RF-22, RF-23, RF-28, RF-29, RF-32.

**Aceitos com justificativa na própria fonte (5):** PC-28 e QA-F3 (extensões no schema público), PC-29 e QA-F12 (função de papel executável por usuário logado, exigida pelas políticas), BM-FR ("fora do radar": trocar o orquestrador, CRM próprio, copiar código de terceiros).

**Falsos positivos da auditoria automática de consistência (5):** CTX-03 (`pending_provider` existe no enum), CTX-06 (`fulfilled` é estado de promessa do JavaScript), CTX-07 (a visão de perfis herda as políticas das tabelas), CTX-10 (rótulos de tela), CTX-11 (tabelas e funções fictícias dos testes dos scripts).

**Só decisão do dono, sem etapa (11) — D23 e D24:** BM-ID1 (enriquecimento em cascata com teto de custo), BM-ID2 (resumo diário no Slack), LP-08d (visão materializada de score), LP-08e (fila priorizada por score), ARQ-04 (OpenAPI), ARQ-05 (rastreamento ponta a ponta), ARQ-06 (métricas por visões), CTX-08 (comentários nas tabelas), RF-US (histórias de usuário), VP-KPI (indicadores), PJ-ADM (o que o administrador gerencia).

## Achados fora de escopo

_(vazio — preenchido durante a execução; cada linha: data, etapa em que apareceu, o que foi visto, evidência. Nada daqui é corrigido sem virar etapa aprovada pelo dono.)_

## Autoverificação (31/12/2026)

| # | Verificação | Resultado |
|---|---|---|
| 1 | Número de etapas e justificativa no cabeçalho | 143, numeradas E001–E143 sem salto; justificativa no cabeçalho |
| 2 | Todo item em aberto tem etapa ou decisão | 112 com etapa + 11 só decisão = 123 |
| 3 | Toda etapa tem ao menos um ID de rastreio | 140 com IDs; E141–E143 cobrem a matriz inteira por definição |
| 4 | Nenhum campo do formato vazio | 143 etapas com as 13 linhas do formato (16 campos) |
| 5 | Nenhuma etapa depende de etapa posterior; sem ciclo | 0 ocorrências |
| 6 | Etapas paralelas não dependem uma da outra nem tocam o mesmo arquivo | 0 ocorrências |
| 7 | Toda etapa R3 tem aprovação humana e rollback | 42 de 42 |
| 8 | Checklists binários | mínimo de 2 itens verificáveis por etapa |
| 9 | Toda decisão tem recomendação e etapas | 25 de 25 (D23 e D24 não travam etapa) |
| 10 | Planilha igual aos cabeçalhos das etapas | gerada dos arquivos de etapas e conferida por script |
| 11 | Nada inventado fora da fonte | "Achados fora de escopo" vazio; todo ID aponta para um dos 10 documentos |
| 12 | Sem segredo nem dado pessoal no texto | busca por padrões de chave, endereço de projeto e e-mail: 0 ocorrências |

## O que não pôde ser verificado

- **Banco de produção** (agendamentos reais, triggers, políticas vigentes, contagens): nenhum conector alcança o projeto. Resolve com D01/E004.
- **Causa do bloqueio do deploy** de 29/12 na Vercel: só o estado `BLOCKED` foi lido. É a E006.
- **Causa do check "Supabase Preview" vermelho** na `main`: detalhe não lido. É a E064.
- **Contratos dos sistemas vizinhos** (formato dos eventos do SINGU e do LUX, entrada do Champions): dependem do dono ou dos outros repositórios. São E011, E066 e E105.
