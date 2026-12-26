# Publicações Profissionais — 13 Projetos

## Calendário Editorial (30 dias)

| Dia | Projeto | Tema do post |
|-----|---------|--------------|
| 1 | AUTO WORK | Plataforma multi-agente: descoberta e monetização de trabalho digital |
| 3 | Portfolio Hub | Hub de portfólio: roteamento por trilha (web vs games) |
| 5 | Senha Freeroll | Automação de scraping e publicação de senhas de freeroll |
| 7 | Portfolio Web | Portfólio web: sistemas completos do modelo de dados ao deploy |
| 9 | Portfolio Games | Portfólio de jogos: Unity, C#, C++ e port para console |
| 11 | RASTOR | ERP SaaS multi-tenant para rastreamento veicular |
| 13 | Recyclable Scroll View | Infinite scroll com object pooling em Unity |
| 15 | Poker Multiplayer | Guia educacional de multiplayer em Unity/C# |
| 17 | Discovery Engine | Infraestrutura de descoberta autônoma (DaaS) |
| 19 | Search Providers | Gateway de busca/crawl 100% gratuito com 53 providers |
| 21 | Kilocodesetup | Instalador nativo Windows para Kilo Code |
| 23 | Metal Slug | Remaster de Metal Slug para mobile e desktop |
| 25 | LinkedIn Auto Apply | Ferramental e registro de campanha de candidaturas |
| 28 | Recapitulação | Thread: "13 projetos que construí como Software Engineer" |
| 30 | CTA | Convite para conexão e oportunidades |

Regras: 1 post a cada 2 dias úteis; máximo 2 posts/semana; sem spam; variar formato (texto, carrossel, vídeo curto, demo). Cada post com 3-5 hashtags profissionais.

---

## Post 1 — AUTO WORK

**Problema:** A descoberta, qualificação e monetização de trabalho digital são fragmentadas e manuais.

**Minha contribuição:** Arquitetei e implementei a plataforma AUTO WORK — um monorepo pnpm/Turborepo com API Cloudflare Workers (Hono + Zod), dashboard Next.js, D1/KV/Queues e stack TypeScript strict. Orquestra registros de modelos/agentes/ferramentas, descoberta via busca nativa, execução e verificação, reconciliação de pagamentos (Asaas/Stripe). Entrega produtos comerciais (Jira SLA Toolkit, Agent Ops Playbook) com CI/CD via GitHub Actions.

**Tecnologias:** TypeScript, Next.js, Hono, Cloudflare Workers, D1, KV, Queues, Zod, GitHub Actions.

**Arquitetura:** monorepo com API edge, dashboard de controle, filas e storage distribuído; CI/CD automatizado.

**Link:** https://auto-work-dashboard.pages.dev

**Hashtags:** #SoftwareEngineering #FullStackDevelopment #AI #Automation #Cloudflare #TypeScript #NextJS

---

## Post 2 — Portfolio Hub

**Problema:** Visitantes não sabiam qual portfólio acessar (web ou games) sem navegar por várias páginas.

**Minha contribuição:** Criei o Portfolio Hub — página de entrada bilingual (PT/EN) que roteia visitantes para o portfólio de games ou web, com cores de destaque por trilha. Next.js 16 App Router com geração estática, React 19, Tailwind 4, TypeScript na Vercel. Parte de um conjunto de três sites (Hub, Web, Games).

**Tecnologias:** Next.js 16, React 19, Tailwind CSS 4, TypeScript, Vercel.

**Link:** https://portfolio-hub-alfredo.vercel.app

**Hashtags:** #Portfolio #NextJS #React #Frontend #TypeScript #Vercel #FullStackDeveloper

---

## Post 3 — Senha Freeroll

**Problema:** Jogadores de poker freeroll precisavam buscar senhas manualmente em múltiplas fontes.

**Minha contribuição:** Desenvolvi plataforma cloud-native que descobre, monitora e publica senhas de freerolls com cronogramas públicos e alertas no Telegram. PWA Next.js 16/React 19/TypeScript na Vercel, Supabase PostgreSQL, GitHub Actions cron (scraping Cheerio, coletor Python, ciclo Discovery Engine a cada 4h com BullMQ/Redis) e Bot API do Telegram. Inclui um Discovery Engine autônomo reutilizável.

**Tecnologias:** Next.js, React, TypeScript, Supabase, PostgreSQL, GitHub Actions, Cheerio, Python, BullMQ, Redis, Telegram Bot API.

**Link:** https://www.senhafreeroll.com

**Hashtags:** #FullStackDeveloper #Automation #WebScraping #NextJS #Supabase #SoftwareEngineering #PokerTech

---

## Post 4 — Portfolio Web

**Problema:** Apresentar sistemas web completos, SaaS multi-tenant, APIs e backend de forma profissional.

**Minha contribuição:** Portfólio web bilingual (PT/EN) com Next.js 16 App Router, geração estática, React 19, Tailwind 4, TypeScript, deploy na Vercel. Conteúdo (perfil, serviços, processo, projetos, experiência, stack) centralizado em arquivo único. Parte do trio de sites com Portfolio Games e Portfolio Hub.

**Tecnologias:** Next.js, React, Tailwind CSS, TypeScript, Vercel.

**Link:** https://portfolio-web-alfredo.vercel.app

**Hashtags:** #Portfolio #FullStackDevelopment #NextJS #React #TypeScript #SoftwareEngineer #Vercel

---

## Post 5 — Portfolio Games

**Problema:** Apresentar jogos Unity/C#/C++ publicados em lojas e portados para console de forma profissional.

**Minha contribuição:** Portfólio de jogos bilingual com Next.js 16 App Router, geração estática, React 19, Tailwind 4, TypeScript na Vercel. Filtro por categoria (studio vs indie), links para portfólios web e hub. Jogos publicados em Switch, PS4/PS5, Xbox.

**Tecnologias:** Next.js, React, Tailwind CSS, TypeScript, Unity, C#, C++, Vercel.

**Link:** https://portfolio-games-alfredo.vercel.app

**Hashtags:** #GameDeveloper #Unity #CSharp #Portfolio #NextJS #React #SoftwareEngineer

---

## Post 6 — RASTOR

**Problema:** Empresas de rastreamento veicular precisavam de um ERP multi-tenant completo.

**Minha contribuição:** Desenvolvi RASTOR — ERP SaaS multi-tenant para empresas de rastreamento: clientes, veículos, rastreadores, SIMs, contratos, faturas, ordens de serviço, regras de cobrança e relatórios. Integra via API com a plataforma de rastreamento (Traccar/TrackMax) sem receber GPS diretamente. Node 22 + TypeScript strict + Express 5 + Prisma em PostgreSQL 16 (migrado de MariaDB), dashboard React 19/Vite 7, app mobile React Native/Expo, Docker Compose em VPS Ubuntu, com scoping manual multi-tenant e testes de segurança.

**Tecnologias:** Node.js, TypeScript, Express.js, Prisma, PostgreSQL, React, Vite, React Native, Expo, Docker, MariaDB.

**Link:** https://painel.rastor.com.br

**Hashtags:** #BackendDevelopment #SaaS #MultiTenant #NodeJS #TypeScript #Prisma #PostgreSQL #SoftwareEngineer #FullStackDevelopment

---

## Post 7 — Recyclable Scroll View

**Problema:** ScrollView em apps Unity mobile/desktop WebGL tinha alto overhead de GC com listas longas.

**Minha contribuição:** Implementei infinite/recyclable ScrollView com object pooling (ScrollRectPool, Item, CheckVisibility), lista de itens via ScriptableObject (ItemList) e infinite scroll (InfiniteScroll), ativando/desativando itens nas bordas da viewport para reduzir GC. Gerenciamento de pool via Singleton e visibility culling. Unity 2022.3.27.

**Tecnologias:** Unity, C#, Object Pooling, ScriptableObject, WebGL.

**Link:** https://github.com/alfredo1995/recyclable-scroll-view-infinite

**Hashtags:** #Unity #CSharp #GameDevelopment #Performance #ObjectPooling #SoftwareEngineer #OpenSource

---

## Post 8 — Poker Multiplayer

**Problema:** Falta de recurso educacional para desenvolvimento de jogos multiplayer online com Unity.

**Minha contribuição:** Criei guia educacional para construção de jogos multiplayer online com Unity e C#, do básico à estratégia por turnos. Cobre desenvolvimento Unity/C# e conceitos de multiplayer em rede usando a plataforma PlayerIO, incluindo setup e configuração de game id.

**Tecnologias:** Unity, C#, Multiplayer, PlayerIO, Networking.

**Link:** https://github.com/alfredo1995/poker-multiplayer

**Hashtags:** #Unity #CSharp #GameDevelopment #Multiplayer #Networking #SoftwareEngineer #Educational

---

## Post 9 — Discovery Engine

**Problema:** Sistemas precisavam de descoberta de informações de forma declarativa e autônoma, sem criar plugins especializados para cada caso.

**Minha contribuição:** Desenvolvi o Universal Autonomous Discovery Infrastructure (DaaS): o consumidor declara uma missão (objetivo + schema + modos) e um plugin genérico resolve — planeja buscas, reutiliza conhecimento, coleta, extrai, valida, deduplica, indexa, ranqueia e entrega com evidências. Modos: SEARCH, EXPLORE, MONITOR, ENRICH, RETRIEVE. Monorepo TypeScript/Node 22 (pnpm/Turborepo) com API Hono + Cloudflare Workers, dashboard Next.js, D1/SQLite/FTS5, KV, Queues/Cron, contratos Zod, Vitest e GitHub Actions. 31 pacotes.

**Tecnologias:** TypeScript, Node.js, Hono, Cloudflare Workers, Next.js, React, Tailwind, D1, SQLite, KV, Queues, Zod, Vitest, Turborepo.

**Link:** https://github.com/alfredo1995/discovery-engine

**Hashtags:** #SoftwareArchitecture #TypeScript #NodeJS #CloudflareWorkers #AIAgents #Automation #SoftwareEngineer #OpenSource

---

## Post 10 — Search Providers

**Problema:** Desenvolvedores precisavam de um gateway de busca/crawl gratuito, plug-and-play, com fallback e resiliência.

**Minha contribuição:** Criei o Free Search and Crawl Gateway com roteamento estritamente free-only para search, crawl, scrape, extract e map. Cadastro de projeto e API key (20 buscas/dia), BYOK, catálogo de 53 providers com fallback, circuit breaker, dedup single-flight, cache, quotas, telemetria, proteção SSRF e recuperação operacional. API Fastify + Cloudflare Workers e Durable Objects (SQLite), TypeScript, discovery RSS/sitemap, SDKs TypeScript e Python, OpenAPI 3.1. Licença MIT.

**Tecnologias:** TypeScript, Fastify, Cloudflare Workers, Durable Objects, SQLite, OpenAPI, Python SDK.

**Link:** https://search-providers.ag7.workers.dev

**Hashtags:** #BackendDevelopment #APIGateway #TypeScript #Cloudflare #OpenSource #SoftwareEngineer #FreeAPI

---

## Post 11 — Kilocodesetup

**Problema:** Configurar o ambiente Kilo Code manualmente em Windows é trabalhoso e propenso a erros.

**Minha contribuição:** Desenvolvi instalador nativo Windows 10/11 x64 para Kilo Code: GUI WinForms (C#/.NET Framework 4.x) que detecta toolchain (Node, npm, npx, git, gh, python, wrangler, docker, code), instala faltantes via WinGet e configura VS Code. Idempotente com backup/rollback, 20 agentes especializados, 6 comandos globais, 10 servidores MCP e gerenciador de credenciais local (AES-256-CBC + HMAC-SHA256, PBKDF2-SHA256). Compila com csc.exe nativo (custo R$ 0).

**Tecnologias:** C#, .NET Framework, WinForms, WinGet, PowerShell, AES-256, PBKDF2.

**Link:** https://github.com/alfredo1995/kilocodesetup

**Hashtags:** #CSharp #DotNet #Windows #DevTools #SoftwareEngineer #OpenSource #Automation

---

## Post 12 — Metal Slug

**Problema:** Trazer a experiência clássica do Metal Slug para plataformas modernas (mobile e desktop).

**Minha contribuição:** Remaster de três fases do clássico run-and-gun arcade, disponível para mobile e desktop. Reconstruído para jogabilidade moderna mantendo a ação arcade original.

**Tecnologias:** Unity, C#, WebGL, Mobile.

**Link:** https://github.com/alfredo1995/metal-slug

**Hashtags:** #GameDevelopment #Unity #CSharp #Arcade #GameRemaster #SoftwareEngineer

---

## Post 13 — LinkedIn Auto Apply

**Problema:** Processo de candidatura no LinkedIn é manual, repetitivo e difícil de rastrear.

**Minha contribuição:** Documentação e ferramental de uma campanha de candidaturas via Easy Apply em 14/09/2026: 57 vagas varridas, 25 selecionadas, 15 candidaturas enviadas (1 falhou, 3 bloqueadas, 4 descartadas na leitura, 1 fechada). Inclui scripts de scraping, abertura de modal Easy Apply, notas de comportamento do modal e CSV por candidatura com respostas padronizadas (sem dados pessoais inventados). Não é um bot autônomo.

**Tecnologias:** JavaScript, Node.js, LinkedIn Easy Apply, CSV, Web Scraping.

**Link:** https://github.com/alfredo1995/linkedin-auto-apply

**Hashtags:** #Automation #JavaScript #NodeJS #LinkedIn #JobSearch #SoftwareEngineer #OpenSource

---

## Post 14 (Dia 28) — Recapitulação

**Título:** "13 projetos que construí como Software Engineer"

Thread resumindo todos os projetos, tecnologias e arquiteturas. Link para cada repositório/portfólio. CTA para conexão.

**Hashtags:** #SoftwareEngineer #FullStackDeveloper #Unity #AIAgents #Portfolio #OpenToWork

---

## Post 15 (Dia 30) — CTA Final

Convite para recrutadores e profissionais interessados em colaboração. Link para portfólio hub e LinkedIn.

**Hashtags:** #OpenToWork #SoftwareEngineer #FullStackDeveloper #Hiring #RemoteWork #TechCareers