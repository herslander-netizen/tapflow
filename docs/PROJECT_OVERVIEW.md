# TapFlow — cardápio digital
**Nome técnico:** tapflow. **Categoria:** produto independente de alimentação. **Estado:** kit de planejamento; README não comprova aplicação executável ou deploy.
## O que é
Cardápio em formato Reels para restaurantes, acessível por QR/NFC, catálogo, personalização, carrinho, pedidos e acompanhamento. Identidade Lime Noir em avaliação.
## Estrutura prevista
apps/web, apps/api, packages/ui, domain, contracts, Supabase próprio e testes; consulte PRD, ADR, backlog e pesquisa em docs. Essas pastas são arquitetura prevista, não evidência de implementação.
## Prioridade proposta
Preservar PRD e pesquisas; manter em incubação enquanto FlowBot e Hub são estabilizados. Antes de retomar, validar demanda, escopo do piloto, custo e operação. Não contratar serviços ou conectar pagamento sem decisão específica.
## Limites para agentes
Não reutilizar infraestrutura ou dados de Flow/Alvo OS/Evolution. Não confundir com Nexus ou FlowBot. Usar dados fictícios em protótipos.

---
Inventário documental de 08/12/2026. Nome sugerido e prioridades não são decisões executadas; evidências de código não substituem testes de produção.

## Estado complementar — desenvolvimento fora da main
Há 10 PRs anteriores abertos, todos em rascunho. PR #11 (https://github.com/herslander-netizen/tapflow/pull/11) relata consolidação de API, demo, cadastro, temas, 139 testes locais e D1 local. PR #13 (https://github.com/herslander-netizen/tapflow/pull/13) relata 7 migrações, 36 tabelas, 168 testes locais e ausência de Supabase próprio na data do PR. Testes não reexecutados. Isso é mais do que planejamento, mas não comprova produção. Resolver relação entre D1 e Supabase e preservar trabalho antes de escolher arquitetura; não aplicar migrações ou criar banco. Incubação é sugestão de prioridade, não descarte.
