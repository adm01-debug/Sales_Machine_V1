# Matriz de rastreabilidade — inventário da fonte × etapas

> Parte do plano em `PLANO_200_ETAPAS.md`. Uma linha por item da fonte (164). Situação conferida contra o commit `b105445` em 31/12/2026; o que depende do banco de produção está como ⚠.
> Legenda: ✅ feito · 🟨 parcial · ❌ não feito · 🟦 decisão do dono · ⬛ aceito/fora · ⚠ não verificável hoje · 🔄 mudou desde a fonte.
> Destino: etapas que tratam o item; "excluído" = sem etapa de execução (motivo na linha); "só decisão" = espera o dono, sem etapa.

## PC — `.contexto-compartilhado/pendencias-conhecidas.md` (08–09/11/2026)

| ID | Item | Situação | Destino |
|---|---|---|---|
| PC-01 | Lint vermelho (2.639 problemas) | ✅🔄 CI da main verde | excluído (resolvido); baixa em E136 |
| PC-02 | 61 testes falhando em 478 | ✅🔄 CI da main verde | excluído (resolvido); baixa em E136 |
| PC-03 | Conector de banco aponta para outro banco | ⚠ nenhum conector alcança o projeto | E002, E004, E136 |
| PC-04 | Dois arquivos de travas de dependências | ❌ | E073, E083 |
| PC-05 | Sem `.env.example` | ❌ | E075, E083 |
| PC-06 | Sem `README.md` | ❌ | E076, E083 |
| PC-07 | Nome genérico no `package.json` | ❌ | E074, E083 |
| PC-08 | Confirmar agendamentos em produção | ⚠ | E005, E046, E070 |
| PC-09 | Funções Deno duplicadas | ✅ pasta ausente | excluído (resolvido); baixa em E136 |
| PC-10 | Tabela de quotas por canal vazia | ❌ sem leitor no código | E129–E133 |
| PC-11 | Canais sociais são stub | 🟨 por projeto; falta sinalizar | E031, E032 (contratação: D12) |
| PC-12 | Avaliação do agente não roda em rotina | ❌ | E116–E118, E120 |
| PC-13 | `docs/SCHEMA_REFERENCE.md` desatualizado | ❌ | E077, E083 |
| PC-14 | Função auxiliar antiga no painel e troca da chave mestra | ⚠ ação do dono sem registro | E110, E111, E114 |
| PC-15 | Três migrations em base64, nunca aplicadas | ❌ | E005, E084–E086, E094, E112–E114 |
| PC-16 | Envio manual sem checar consentimento | ✅ corrigido em 08/11 | excluído (resolvido); baixa em E136 |
| PC-17 | Marketing falhava aberto no consentimento | ✅ corrigido em 08/11 | excluído (resolvido); baixa em E136 |
| PC-18 | Aviso de IA não existe no código | ❌ busca em `src/` = 0 | E021–E030, E032 |
| PC-19 | Sem agendamento para cadência e realocação de verba | ❌ nos arquivos; ⚠ no banco | E046, E054–E058, E070 |
| PC-20 | `.env` versionado | ✅🔄 saiu na PR #16 | excluído (resolvido); baixa em E136 |
| PC-21 | Autenticação dos robôs — reconfirmar antes de mexer | ❌ | E049–E053, E070 |
| PC-22 | Agendamentos com endereço de pré-visualização e chave no texto — reconfirmar antes de mexer | ❌ | E047, E048, E051, E052, E070 |
| PC-23 | Rastreamento de abertura e clique — reconfirmar antes de mexer | ❌ | E037–E041, E045 |
| PC-24 | Três listas divergentes de palavras de descadastro | ❌ | E016, E017, E032 |
| PC-25 | Validação de mudança de estado ausente; `check_consent` com 3 definições | ❌ | E005, E090, E091, E113, E114 |
| PC-26 | Triggers de alvo de campanha recriados (possível duplicidade) | ⚠ | E005, E086, E092, E093, E114 |
| PC-27 | Pré-visualização da Vercel falha em qualquer branch | 🔄⚠ hoje a produção também está bloqueada | E001, E006, E136 |
| PC-28 | Extensões no schema público | ⬛ aceito na fonte | excluído (aceito) |
| PC-29 | Função de papel executável por usuário logado | ⬛ aceito na fonte | excluído (aceito) |

## QA — `docs/qa-report-2026-07-22.md`

| ID | Item | Situação | Destino |
|---|---|---|---|
| QA-F1 | Restrição de status sem `completed` | ✅ segundo o relatório; ⚠ no banco | E086 (conferência) |
| QA-F2 | Triggers duplicados em alvo de campanha | ⚠ relatório diz corrigido; fonte diz recriados | E086, E092, E093 |
| QA-F3 | Extensões no schema público | ⬛ aceito | excluído (aceito) |
| QA-F5 | Peças de LGPD e consentimento ausentes | 🟨 consentimento feito; aviso de IA e exportação/apagamento não | E021, E084, E098, E100, E104 |
| QA-F8 | Lote quebrava em duplicata | ✅ | excluído (resolvido) |
| QA-F9 | Funções Deno duplicam as rotas | ✅ removidas | excluído (resolvido) |
| QA-F10 | Canal de e-mail não enviava | ✅ | excluído (resolvido) |
| QA-F11 | Tabela de quotas vazia | ❌ | E129, E130, E133 |
| QA-F12 | Função com privilégio executável por usuário logado | ⬛ parcial, aceito | excluído (aceito) |
| QA-R1 | Remover funções Deno duplicadas | ✅ | excluído (resolvido) |
| QA-R2 | Construir as peças de LGPD | 🟨 falta exportar/apagar | E098–E101, E104 |
| QA-R3 | Popular quotas por usuário | 🟦 D11 (recomendação: remover a tabela) | E129, E133 |
| QA-R4 | Pausa automática por provedor | ❌ | E121–E126, E128 |
| QA-R5 | Rodízio de remetentes por saúde | 🟦 D22 (recomendação: não agora) | E127, E128 |
| QA-CRON | Relatório afirma agendamento da cadência ativo | ⚠ nenhum arquivo o cria | E005, E046, E054, E139 |

## BM — `docs/benchmark-sales-machine.md`

| ID | Item | Situação | Destino |
|---|---|---|---|
| BM-01 | Máquina de estados e auditoria | ✅ | excluído (resolvido); nota datada em E139 |
| BM-02 | Presets de cadência | 🟨 campanha não grava o preset | E071 |
| BM-03 | Novas tentativas e fila morta | ✅ | excluído (resolvido); nota datada em E139 |
| BM-04 | Aprovação humana por campanha | ✅ | excluído (resolvido); nota datada em E139 |
| BM-05 | Intervalo por conta | ✅ | excluído (resolvido); nota datada em E139 |
| BM-06 | Aquecimento de remetente | 🟨 teto diário existe; origem do bounce ⚠ | E078, E131 |
| BM-07 | Adaptador de canais sociais | ✅ como stub | excluído (resolvido); nota datada em E139 |
| BM-08 | Score com decaimento | ✅ função existe | excluído (resolvido); nota datada em E139 |
| BM-09 | Avaliação do agente "em CI" | 🟨 só pela tela | E116, E118 |
| BM-10 | Conversa de e-mail | 🟨 colunas existem; envio não usa | E119 |
| BM-OP1 | Configurar provedor social | 🟦 D12 | E031 (sinalização) |
| BM-OP2 | Popular casos e rodar a suíte de avaliação | ⚠ | E115, E118, E120 |
| BM-OP3 | Revisão semanal da saúde dos remetentes | 🟦 D24 | E127 (dado para a decisão) |
| BM-ID1 | Enriquecimento em cascata com teto de custo | 🟦 ideia | só decisão (D23) |
| BM-ID2 | Resumo diário no Slack | 🟦 ideia | só decisão (D23) |
| BM-FR | "Fora do radar" (trocar orquestrador, CRM próprio, copiar código) | ⬛ | excluído (aceito) |

## LP — `.lovable/plan.md`

| ID | Item | Situação | Destino |
|---|---|---|---|
| LP-02d | Seletor de preset na tela de campanhas | 🟨 seletor de regra existe; preset não é gravado | E071, E072, E083 |
| LP-03d | Endpoint para reprocessar fila morta | ✅ equivalente como ação na tela | excluído (resolvido) |
| LP-06d | Endpoint de saúde da caixa de e-mail | ❌ não existe; necessidade ⚠ | E078, E083 |
| LP-08d | Visão materializada de score | ❌ | só decisão (D23) |
| LP-08e | Fila priorizada por score | ❌ ordena por data | só decisão (D23) |
| LP-10b | Envio de e-mail com cabeçalhos de conversa | ❌ | E119, E120 |
| LP-10c | Resposta ligada ao toque de origem | ❌ | E010–E012, E015 |

## RF — `01-contexto-negocio/02-requisitos-funcionais.md`

| ID | Item | Situação | Destino |
|---|---|---|---|
| RF-01 | Eventos por webhook assinado, com anti-replay | 🟨 assinatura sim; anti-replay não | E087–E089, E113, E114 |
| RF-02 | Identidade única entre sistemas | ❌ webhook só guarda o evento | E066, E069, E070 |
| RF-03 | Cadência multicanal com lote e trava | 🟨 código pronto; sem agendamento | E054, E056 |
| RF-04 | Novas tentativas e fila morta | ✅ | excluído (resolvido) |
| RF-05 | Aprovação humana opcional | ✅ | excluído (resolvido) |
| RF-06 | Intervalo por conta | ✅ | excluído (resolvido) |
| RF-07 | Presets de cadência | 🟨 | E071, E072 |
| RF-08 | Fallback de canal social `[CONFIRMAR]` | ⚠ documento | E137 |
| RF-09 | Passagem do lead quente ao PROMO CHAMPIONS | ❌ | E105–E109, E114 |
| RF-10 | Envio manual pelo agente | ✅ | excluído (resolvido) |
| RF-11 | Jornadas com gatilho | 🟨 gatilhos sem chamador | E065, E068–E070 |
| RF-12 | Campanhas de marketing com variantes | ✅ | excluído (resolvido) |
| RF-13 | Audiências por regras | ✅ | excluído (resolvido) |
| RF-14 | Biblioteca de modelos com variáveis validadas | 🟨 função citada não existe no banco | E084, E137 |
| RF-15 | Conferência prévia de mensagem | ✅ | excluído (resolvido) |
| RF-16 | Formulário público com dupla confirmação | 🟨 e-mail de confirmação não é enviado | E018–E020, E032 |
| RF-17 | Descadastro em um clique | ✅ | excluído (resolvido) |
| RF-18 | Verba por canal com realocação automática | 🟨 realocação sem agendamento | E057, E058 |
| RF-19 | Alertas operacionais | ✅ (ganha regra nova na Onda 7) | E126 |
| RF-20 | Painéis | 🟨 três contadores errados | E033, E034 |
| RF-21 | Consentimento antes de todo envio | ✅ | excluído (resolvido) |
| RF-22 | Descadastro por palavra na resposta | ✅ (lista divergente é PC-24) | excluído (resolvido) |
| RF-23 | Registro de violações | ✅ | excluído (resolvido) |
| RF-24 | Exportar e apagar dados pessoais | ❌ | E098–E104, E113, E114 |
| RF-25 | Aviso de IA na 1ª mensagem | ❌ | E021–E028, E030 |
| RF-26 | Aquecimento com teto diário e congelamento por bounce | 🟨⚠ | E078 |
| RF-27 | Rastreamento de abertura e clique | 🟨 ver PC-23 | E037–E039, E041 |
| RF-28 | Entrada de bounce e reclamação | ✅ | excluído (resolvido) |
| RF-29 | Score de sinais com decaimento | ✅ | excluído (resolvido) |
| RF-30 | Score de churn | 🟨 nunca calculado | E042–E045 |
| RF-31 | Avaliação do agente com casos rotulados | 🟨⚠ | E115 |
| RF-32 | Análise de sentimento das respostas | ✅ | excluído (resolvido) |
| RF-US | Histórias de usuário "quando o dono priorizar" | 🟦 | só decisão (D24) |

## RNF, VP, PJ, FL, GL — demais documentos de `01-contexto-negocio/`

| ID | Item | Situação | Destino |
|---|---|---|---|
| RNF-01 | Segurança: autenticação dos robôs e anti-replay como descritos | 🟨 documento adiante do sistema | E049, E053, E087, E089, E137 |
| RNF-03 | Recuperação de travas órfãs `[CONFIRMAR]` | ⚠ função só na migration não aplicada | E084, E137 |
| RNF-04 | Lote de 10 por rodada `[CONFIRMAR]` | 🟦 D24 | E055 |
| RNF-05 | Disponibilidade e SLA `[CONFIRMAR]` | 🟦 D24; proteção técnica na Onda 7 | E121, E124 |
| RNF-07 | Linha de base "478 testes, 61 falhas" | 🔄 vencido | E137 |
| VP-KPI | Indicadores `[CONFIRMAR]` | 🟦 | só decisão (D24) |
| PJ-ADM | O que o administrador gerencia `[CONFIRMAR]` | 🟦 | só decisão (D24) |
| PJ-VIEW | O que o papel de leitura enxerga `[CONFIRMAR]` — reconfirmar antes de mexer | 🟦⚠ D19 | E094, E095, E114 |
| FL-A1 | Jornada A, passo 1: evento do LUX vira identidade | ❌ | E065, E066, E069, E137 |
| FL-A4 | Jornada A, passo 4: resposta → estado → handoff | ❌ | E010–E013, E015, E032, E105, E107, E109, E137 |
| FL-C | Jornada C: formulário → e-mail → confirmação | 🟨 | E018–E020, E137 |
| GL-FUX | Papel do FUXICO `[CONFIRMAR]` | ⚠ | E038, E082 |

## ARQ — `02-arquitetura-engenharia/`

| ID | Item | Situação | Destino |
|---|---|---|---|
| ARQ-01 | Consentimento falha fechado `[CONFIRMAR]` | ⚠ documento | E138 |
| ARQ-02 | Guarda contra instrução vinda do lead `[CONFIRMAR]` | ⚠ | E079, E080, E083 |
| ARQ-03 | Campos do webhook do FUXICO `[CONFIRMAR]` | ⚠ documento | E082, E083 |
| ARQ-04 | OpenAPI formal `[CONFIRMAR necessidade]` | 🟦 | só decisão (D23) |
| ARQ-05 | Sem rastreamento ponta a ponta | 🟦 | só decisão (D23) |
| ARQ-06 | Métricas de negócio por consultas manuais | 🟦 | só decisão (D23) |
| ARQ-07 | Avaliação do agente não alimenta CI | ❌ | E116, E118 |
| ARQ-08 | Contrato marca a cadência como agendada | ❌ nos arquivos | E054, E138 |
| ARQ-09 | Validação de transição de estado | ❌ | E090, E091, E138 |
| ARQ-10 | Webhook do SINGU "trata resposta e status" | ❌ só guarda | E010, E011, E014, E015, E036, E065, E067, E138 |
| ARQ-11 | Webhook do FATOR X "decisões e callbacks" | ❌ só guarda | E108, E109, E114 |
| ARQ-12 | Data do ADR-0001 `[CONFIRMAR]` | ⚠ documento | E138 |

## AG — `AGENTS.md` e `docs/agentes/`

| ID | Item | Situação | Destino |
|---|---|---|---|
| AG-01 | "Repositório privado" | 🔄 é público | E003, E134 |
| AG-02 | "Único workflow" | 🔄 são 7 | E003, E134, E140 |
| AG-03 | "Linha de base vermelha" | 🔄 CI verde | E003, E134 |
| AG-04 | "`.env` versionado" | 🔄 fora do Git | E003, E134 |
| AG-05 | `github-ci.md` desatualizado | 🔄 | E135 |
| AG-06 | `banco.md`: "40 tabelas"; estado ao vivo não verificado | 🔄⚠ | E135 |
| AG-07 | `deploy-lovable.md`: domínio e aliases não verificados | ⚠ | E135 |
| AG-08 | `integracoes.md`: "`.env` versionado" | 🔄 | E135 |
| AG-09 | "Nunca escreva CI verde" | 🔄 há CI | E003, E134 |
| AG-10 | Nenhum conector alcança o banco | ⚠ continua | E002, E004, E061, E135 |
| AG-11 | Domínio de produção não verificado | ⚠ | E002, E008, E135 |
| AG-12 | Endereço usado nos links (`PUBLIC_SITE_URL`) | ⚠ | E008, E009, E032 |
| AG-13 | Variáveis presentes na produção não verificadas | ⚠ | E081, E083 |
| AG-14 | Preset de build na Vercel não verificado | ⚠ | E081 |
| AG-15 | Triggers ao vivo não verificados | ⚠ | E086, E092, E135 |
| AG-16 | Agendamentos ao vivo não verificados | ⚠ | E005, E046, E135 |
| AG-17 | `mapa-repo.md` e `regras-dominio.md` com pendências antigas | 🔄 | E135 |
| AG-18 | `.hermes.md`: "Visibilidade: privado" | 🔄 | E139 |

## CH — `00-governanca/04-changelog-prompts.md`

| ID | Item | Situação | Destino |
|---|---|---|---|
| CH-01 | "Ação ainda pendente do dono": função auxiliar e chave mestra | ⚠ | E110, E111, E136 |
| CH-02 | "Continua pendente": achados de segurança e CI | 🟨 CI feita; achados nas Ondas 1–3 e 5 | E136 |

## CTX — branch `contexto` (gerada em 29/12/2026 sobre `b105445`)

| ID | Item | Situação | Destino |
|---|---|---|---|
| CTX-01 | Retrato do banco real nunca gerado | ❌ | E062, E063, E140 |
| CTX-02 | Evento de lote gravado sem permissão de escrita | ❌ | E035, E045 |
| CTX-03 | Valor `pending_provider` "inexistente" | ⬛ falso positivo | excluído (falso positivo) |
| CTX-04 | Duas funções sem caminho de busca fixo — reconfirmar antes de mexer | ❌ | E096, E097, E114 |
| CTX-05 | Painel compara valores de status que não existem | ❌ | E033, E034, E045 |
| CTX-06 | Valor `fulfilled` "inexistente" | ⬛ falso positivo | excluído (falso positivo) |
| CTX-07 | Visão de perfis "sem RLS" | ⬛ falso positivo | excluído (falso positivo) |
| CTX-08 | Tabelas sem comentário de significado | 🟦 | só decisão (D23) |
| CTX-09 | Eventos nunca saem de "recebido" | ❌ | E036, E045, E065, E067, E069, E070 |
| CTX-10 | Rótulos de tela apontados como status | ⬛ falso positivo | excluído (falso positivo) |
| CTX-11 | Tabelas e funções fictícias dos testes dos scripts | ⬛ falso positivo | excluído (falso positivo) |
| CTX-12 | Políticas de leitura de tabelas com dado pessoal — reconfirmar antes de mexer | ⚠ D19 | E094, E095 |

## CI e DEP — rotinas previstas no repositório que não executam (estado de 31/12/2026)

| ID | Item | Situação | Destino |
|---|---|---|---|
| CI-01 | Grafo diário falha todo dia (Actions não pode abrir PR) | ❌ | E059, E060, E070 |
| CI-02 | Inventário semanal falha (credencial ausente) | ❌ | E061, E062, E070 |
| CI-03 | Rotina de contexto pula o retrato do banco | 🟦 D15 | E063, E070 |
| CI-04 | Check "Supabase Preview" vermelho na main | ⚠ causa não lida | E064, E070, E112 |
| CI-05 | PR automática de dependências aberta com CI vermelha | ⚠ causa não lida | E073 |
| DEP-01 | Deploy de produção bloqueado desde 29/12 | ❌ | E001, E006, E007, E032 |
| DEP-02 | Dois destinos de publicação sem definição do oficial | 🟦 D03 | E047 |
| DEP-03 | Robôs apontam para endereço de pré-visualização | ❌ | E047, E048 |

## Totais

| Grupo | Itens | Com etapa | Só decisão | Excluídos sem etapa |
|---|---|---|---|---|
| PC | 29 | 27 | 0 | 2 |
| QA | 15 | 9 | 0 | 6 |
| BM | 16 | 13 | 2 | 1 |
| LP | 7 | 4 | 2 | 1 |
| RF | 33 | 18 | 1 | 14 |
| RNF, VP, PJ, FL, GL | 12 | 10 | 2 | 0 |
| ARQ | 12 | 9 | 3 | 0 |
| AG | 18 | 18 | 0 | 0 |
| CH | 2 | 2 | 0 | 0 |
| CTX | 12 | 6 | 1 | 5 |
| CI, DEP | 8 | 8 | 0 | 0 |
| **Total** | **164** | **124** | **11** | **29** |

Dos 124 itens com etapa, 12 já estão resolvidos e aparecem só para a baixa documental (PC-01, PC-02, PC-09, PC-16, PC-17, PC-20 em E136; BM-01, BM-03, BM-04, BM-05, BM-07, BM-08 em E139). Por isso: **112 itens em aberto cobertos por etapa, 11 só decisão, 41 excluídos**.
