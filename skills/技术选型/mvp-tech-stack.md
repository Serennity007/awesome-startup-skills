# Choosing MVP Tech Stack / MVP 技术栈选择

> A practical guide to choosing the right technology for your MVP — optimized for speed, cost, and future growth.

## When to Use / 使用场景

Use this skill when you:

- Are starting a new project and need to choose technologies / 正在开始新项目，需要选择技术
- Want to build an MVP as fast as possible / 想要尽快构建MVP
- Need to balance speed of development with future scalability / 需要在开发速度和未来可扩展性间取得平衡
- Are a non-technical founder hiring developers / 是非技术创始人在招聘开发者
- Want to minimize infrastructure costs in the early stage / 想要在早期阶段最小化基础设施成本

**Do NOT use when:**
- You're evaluating enterprise architecture (use [SaaS Architecture](./saas-architecture.md)) / 你在评估企业架构
- You're scaling an existing product (use [Scaling Strategy](./scaling-strategy.md)) / 你在扩展现有产品
- The tech stack is already decided / 技术栈已经确定

## Framework: The MVP Tech Decision Matrix / MVP技术决策矩阵

```
                   │ Solo Dev  │ Small Team │ Non-Technical
───────────────────┼───────────┼────────────┼──────────────
Speed (Days)       │ 7-14 days │ 5-10 days  │ 2-7 days
───────────────────┼───────────┼────────────┼──────────────
Recommended Stack  │ Full-code │ Full-code  │ No-code
                   │ (Next.js) │ (T3 Stack) │ (Bubble/Retool)
───────────────────┼───────────┼────────────┼──────────────
Cost to Launch     │ $0-50/mo  │ $0-100/mo  │ $0-200/mo
───────────────────┼───────────┼────────────┼──────────────
Scalability        │ High      │ High       │ Medium
───────────────────┼───────────┼────────────┼──────────────
Hiring Difficulty   │ Medium    │ Easy       │ Easy
```

## Step-by-Step Guide / 步骤指南

### Step 1: Assess Your Constraints / 评估你的约束条件

**The Constraint Checklist:**

```markdown
TEAM:
[ ] Solo developer (technical)
[ ] 2-3 developers
[ ] Non-technical (hiring/outsource)
[ ] CTO-level technical leadership

TIMELINE:
[ ] Weekend MVP (1-3 days)
[ ] Sprint MVP (1-2 weeks)
[ ] Standard MVP (2-4 weeks)
[ ] Full product (1-3 months)

BUDGET:
[ ] $0 (free tiers only)
[ ] $0-50/month
[ ] $50-200/month
[ ] $200-1,000/month

PRODUCT TYPE:
[ ] Landing page / waitlist
[ ] Content / blog / directory
[ ] SaaS web application
[ ] Mobile app
[ ] API / developer tool
[ ] Marketplace / platform
[ ] AI / ML product

EXISTING SKILLS:
[ ] JavaScript/TypeScript
[ ] Python
[ ] No coding skills
[ ] Design skills
[ ] DevOps experience
```

### Step 2: Choose Your Stack by Product Type / 按产品类型选择技术栈

**Option A: SaaS Web Application (Most Common)**

```
THE T3 STACK (TypeScript, Next.js, tRPC):
├── Frontend: Next.js 14+ (App Router)
├── UI: Tailwind CSS + shadcn/ui
├── Backend: tRPC or Next.js API Routes
├── Database: PostgreSQL (via Drizzle ORM or Prisma)
├── Auth: NextAuth.js (Auth.js) or Clerk
├── Payments: Stripe
├── Hosting: Vercel
└── Cost: Free tier available → $20-50/month

WHY: Best developer experience, type safety end-to-end,
     massive community, production-proven at scale.

ALTERNATIVES:
- Supabase + Next.js (if you want a BaaS)
- Remix + Fly.io (if you prefer Remix)
- SvelteKit + Vercel (if you prefer Svelte)
```

**Option B: API / Developer Tool**

```
PYTHON STACK:
├── Framework: FastAPI
├── Database: PostgreSQL + SQLAlchemy
├── Auth: Supabase Auth or custom JWT
├── Docs: Auto-generated (Swagger/Redoc)
├── Hosting: Railway or Fly.io
└── Cost: Free tier → $5-20/month

NODE.JS STACK:
├── Framework: Hono or Express
├── Database: PostgreSQL + Drizzle
├── Auth: Custom JWT or Supabase Auth
├── Docs: OpenAPI auto-generation
├── Hosting: Cloudflare Workers or Fly.io
└── Cost: Free tier → $5-20/month

WHY: Fast APIs, auto-generated docs, easy to test,
     clear separation from frontend.
```

**Option C: Content / Directory Site**

```
CONTENT-FOCUSED STACK:
├── CMS: WordPress, Ghost, or Sanity
├── Framework: Next.js + MDX (for custom)
├── Styling: Tailwind CSS
├── Hosting: Vercel or Netlify
├── Analytics: Plausible or PostHog
└── Cost: Free tier → $15-30/month

SIMPLE OPTION:
├── Platform: Webflow, Framer, or Carrd
├── Blog: Ghost or Substack
├── Hosting: Included
└── Cost: $10-30/month

WHY: Content sites need great SEO, fast loading,
     and easy content management.
```

**Option D: AI / ML Product**

```
AI APPLICATION STACK:
├── Frontend: Next.js + Tailwind CSS
├── AI/ML: OpenAI API, Anthropic API, or open-source models
├── Orchestration: LangChain, Vercel AI SDK, or LlamaIndex
├── Database: PostgreSQL + pgvector (for embeddings)
├── Vector DB: Pinecone, Weaviate, or pgvector
├── Hosting: Vercel + serverless functions
├── Streaming: Server-Sent Events (SSE) or WebSockets
└── Cost: $20-100/month + API costs

WHY: AI products need streaming responses, vector search,
     and careful cost management on API calls.
```

**Option E: Mobile App**

```
CROSS-PLATFORM:
├── Framework: React Native + Expo
├── UI: NativeWind (Tailwind for RN)
├── Backend: Supabase or Firebase
├── State: Zustand or Jotai
├── Navigation: Expo Router
└── Cost: Free (Expo) → App Store fees ($99/year iOS, $25 Android)

SIMPLER OPTION:
├── Framework: Flutter
├── Backend: Supabase or Firebase
├── State: Riverpod
└── Cost: Free → App Store fees

WEB APP OPTION (if mobile isn't critical):
├── Framework: Next.js (PWA)
├── UI: Tailwind + shadcn/ui
└── Cost: Free tier → $20/month

WHY: React Native + Expo gives you iOS + Android from one
     codebase with near-native performance.
```

### Step 3: Choose Your Infrastructure / 选择基础设施

**Database Options:**

| Database | Type | Free Tier | Best For |
|----------|------|-----------|----------|
| PostgreSQL (Neon) | SQL | 0.5 GB | Most SaaS apps |
| PostgreSQL (Supabase) | SQL | 500 MB | Apps needing auth + storage |
| PostgreSQL (Railway) | SQL | $5 credit | Simple deployment |
| PlanetScale | SQL (MySQL) | 5 GB | Serverless SQL |
| MongoDB Atlas | NoSQL | 512 MB | Document-heavy apps |
| Firebase Firestore | NoSQL | 1 GB | Real-time apps |
| Redis (Upstash) | Cache | 10K cmd/day | Caching, queues |
| Turso (SQLite) | SQL | 9 GB | Edge databases |

**Hosting Options:**

| Platform | Best For | Free Tier | Cold Start |
|----------|----------|-----------|------------|
| Vercel | Next.js apps | Generous | None |
| Netlify | Static + serverless | Generous | Minimal |
| Railway | Full-stack apps | $5 credit | None |
| Fly.io | Global apps, Docker | 3 free VMs | None |
| Render | Full-stack apps | Free tier | Yes (free) |
| Cloudflare Pages | Static + edge | Unlimited | None |
| AWS Amplify | AWS ecosystem | Free tier (12mo) | Varies |

**Storage & CDN:**

| Service | Purpose | Free Tier |
|---------|---------|-----------|
| Cloudflare R2 | File storage (S3-compatible) | 10 GB |
| AWS S3 | File storage | 5 GB (12 months) |
| Uploadthing | File uploads for Next.js | 2 GB |
| ImageKit | Image optimization + CDN | 20 GB |

### Step 4: Set Up the Project / 设置项目

**Recommended project structure (Next.js):**

```
my-saas-app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── public/
│   └── images/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (auth)/             # Auth pages (login, signup)
│   │   │   ├── login/
│   │   │   └── signup/
│   │   ├── (dashboard)/        # Protected dashboard
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx
│   │   │   └── settings/
│   │   ├── (marketing)/        # Public pages
│   │   │   ├── page.tsx
│   │   │   ├── pricing/
│   │   │   └── blog/
│   │   ├── api/                # API routes
│   │   │   ├── webhooks/
│   │   │   └── trpc/
│   │   ├── layout.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/                 # shadcn/ui components
│   │   ├── forms/
│   │   └── layout/
│   ├── lib/
│   │   ├── db.ts               # Database connection
│   │   ├── auth.ts             # Auth configuration
│   │   ├── stripe.ts           # Stripe configuration
│   │   └── utils.ts            # Shared utilities
│   ├── server/
│   │   ├── api/                # tRPC routers
│   │   └── db/
│   │       ├── schema.ts       # Database schema
│   │       └── migrations/
│   └── types/
│       └── index.ts
├── .env.example
├── .env.local                  # (git-ignored)
├── docker-compose.yml          # Local development
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

### Step 5: Minimize Costs / 最小化成本

**$0 MVP Stack (Free Tier Only):**

```
Frontend: Vercel (free) — Next.js hosting
Database: Neon (free) — 0.5 GB PostgreSQL
Auth: Clerk (free) — 10K monthly active users
Payments: Stripe (2.9% per transaction, no monthly fee)
File Storage: Cloudflare R2 (free) — 10 GB
Email: Resend (free) — 3,000 emails/month
Analytics: PostHog (free) — 1M events/month
Error Tracking: Sentry (free) — 5K errors/month
Domain: $10-15/year (only non-free item)

TOTAL: ~$10-15/year
```

**$50/month MVP Stack:**

```
Everything from $0 stack PLUS:
Database: Neon Pro ($19/month) — 10 GB + branching
Auth: Clerk Pro ($25/month) — advanced features
Monitoring: Better Stack ($29/month) — uptime + logging
Email: Resend Pro ($20/month) — 50K emails

TOTAL: ~$93/month (choose selectively based on needs)
```

## Templates / 模板

### Tech Stack Decision Worksheet

```
TECH STACK DECISION WORKSHEET

Product: ___________________________
Team Size: ___
Timeline: ___
Budget: $___/month

LAYER 1: FRONTEND
Framework: [ ] Next.js  [ ] Remix  [ ] SvelteKit  [ ] Other: ___
UI Library: [ ] shadcn/ui  [ ] Radix  [ ] Chakra  [ ] MUI  [ ] Other: ___
Styling:    [ ] Tailwind  [ ] CSS Modules  [ ] Styled Components

LAYER 2: BACKEND
Runtime:  [ ] Node.js  [ ] Python  [ ] Go  [ ] Other: ___
Framework: [ ] Next.js API  [ ] tRPC  [ ] Hono  [ ] FastAPI  [ ] Express
API Style: [ ] REST  [ ] GraphQL  [ ] tRPC

LAYER 3: DATABASE
Primary:   [ ] PostgreSQL  [ ] MySQL  [ ] MongoDB  [ ] Firebase
Provider:  [ ] Neon  [ ] Supabase  [ ] PlanetScale  [ ] Railway
ORM:       [ ] Drizzle  [ ] Prisma  [ ] SQLAlchemy  [ ] None

LAYER 4: SERVICES
Auth:      [ ] NextAuth  [ ] Clerk  [ ] Supabase Auth  [ ] Auth0
Payments:  [ ] Stripe  [ ] LemonSqueezy  [ ] Paddle
Email:     [ ] Resend  [ ] SendGrid  [ ] Postmark
Storage:   [ ] S3  [ ] R2  [ ] Supabase Storage  [ ] Uploadthing

LAYER 5: HOSTING
Frontend:  [ ] Vercel  [ ] Netlify  [ ] Cloudflare Pages
Backend:   [ ] Vercel  [ ] Railway  [ ] Fly.io  [ ] Render
CI/CD:     [ ] GitHub Actions  [ ] Vercel  [ ] Railway

ESTIMATED MONTHLY COST: $___
```

## Case Studies / 案例研究

### Case Study 1: Chatwoot — Choosing the Right Foundation

**Challenge:** Build an open-source customer support platform.

**Stack choices:**
- Ruby on Rails (mature, fast development)
- PostgreSQL (reliable, feature-rich)
- Vue.js for frontend (good Rails integration)
- Redis for caching and queues
- Deployed on Heroku initially, then Kubernetes

**Result:** Built a production-ready product in 3 months. Now serves 5,000+ companies.

**Lesson:** Boring, well-established technologies let you focus on the product, not fighting the stack.

### Case Study 2: PostHog — Scaling a Data-Intensive App

**Challenge:** Build a product analytics platform that processes billions of events.

**Stack choices:**
- Python/Django for the application layer
- ClickHouse for analytics queries (fast columnar database)
- PostgreSQL for transactional data
- Redis for caching
- Kafka for event ingestion

**Result:** Built an analytics product that competes with Amplitude/Mixpanel. Open source, self-hostable.

**Lesson:** Choose databases based on your data access patterns. ClickHouse was the right choice for analytical queries, even though PostgreSQL could have worked initially.

### Case Study 3: Dub.co — Modern Full-Stack MVP

**Challenge:** Build a link management and analytics platform.

**Stack choices:**
- Next.js 14 (App Router, Server Components)
- Tailwind CSS + shadcn/ui
- Prisma + PostgreSQL (PlanetScale)
- Upstash Redis (serverless caching)
- Vercel for hosting
- Open source from day one

**Result:** Built and launched in weeks. 100K+ users. The open-source nature drove adoption.

**Lesson:** A modern, opinionated stack with excellent developer experience can be both fast to build AND production-ready.

## Pitfalls / 常见陷阱

### Pitfall 1: Resume-Driven Development / 简历驱动开发

**Symptom:** Choosing technologies because they're interesting to learn, not because they're right for the project.

**Fix:** Choose boring technology for your core stack. PostgreSQL, Next.js, and Stripe aren't exciting, but they have the best tooling, community, and reliability. Save experiments for non-critical features.

### Pitfall 2: Premature Optimization / 过早优化

**Symptom:** "What if we get 1M users on day one?" — so you set up Kubernetes for a product with 0 users.

**Fix:** Design for 100 users, not 1M. If you get to 10,000 users, you'll have revenue and time to optimize. See [Scaling Strategy](./scaling-strategy.md) for when and how to scale.

### Pitfall 3: No-Code Ceiling / 无代码天花板

**Symptom:** You started with Bubble but now need custom logic that the platform can't handle.

**Fix:** No-code is great for validation. Plan your escape route: once validated, rebuild with code. Or choose platforms with code escape hatches (Bubble has plugins, Retool has custom JS).

### Pitfall 4: Vendor Lock-In / 供应商锁定

**Symptom:** Your entire product depends on one service that raises prices or shuts down.

**Fix:**
- Use standard protocols (SQL, REST, OAuth)
- Abstract vendor-specific code behind interfaces
- Keep your data exportable
- Prefer open-source alternatives when available

### Pitfall 5: Choosing by Popularity / 跟风选择

**Symptom:** "Everyone uses React, so we should too" — but your team knows Vue.

**Fix:** Choose based on your team's skills and the product's needs. A team that knows Vue well will ship faster with Vue than learning React from scratch. The best technology is the one your team can be productive with.

### Pitfall 6: Ignoring Operational Complexity / 忽视运维复杂度

**Symptom:** You chose a microservices architecture and now spend 80% of your time on DevOps.

**Fix:** For an MVP, operational simplicity is a feature. A monolith deployed on Vercel or Railway requires near-zero ops. Every infrastructure decision has an ongoing cost — in time, money, and cognitive load.

## Resources / 资源

- [T3 Stack](https://create.t3.gg/) — Full-stack TypeScript starter
- [Supabase](https://supabase.com/) — Open-source Firebase alternative
- [shadcn/ui](https://ui.shadcn.com/) — Beautifully designed components
- [Vercel Templates](https://vercel.com/templates) — Production-ready starters
- [Railway](https://railway.app/) — Infrastructure made simple
- [Neon](https://neon.tech/) — Serverless PostgreSQL
- [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar) — Technology trends
- Related skill: [MVP Building](../产品验证/mvp-building.md)
- Related skill: [SaaS Architecture](./saas-architecture.md)
- Related skill: [Scaling Strategy](./scaling-strategy.md)
