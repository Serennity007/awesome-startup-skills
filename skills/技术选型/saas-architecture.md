# SaaS Architecture Patterns / SaaS 架构模式

> Tried-and-true architecture patterns for building multi-tenant SaaS applications that scale from day one.

## When to Use / 使用场景

Use this skill when you:

- Are building a SaaS product from scratch / 从零构建SaaS产品
- Need to choose between single-tenant and multi-tenant architecture / 需要在单租户和多租户架构间做选择
- Want to implement authentication, billing, and tenant isolation / 想要实现认证、计费和租户隔离
- Are designing your API and data model for a B2B product / 正在为B2B产品设计API和数据模型
- Need to plan for enterprise features (SSO, audit logs, SLAs) / 需要规划企业级功能

**Do NOT use when:**
- Building a consumer app with no multi-tenancy needs / 构建不需要多租户的消费者应用
- Building a one-off internal tool / 构建一次性内部工具
- You're still validating the problem (use [MVP Tech Stack](./mvp-tech-stack.md) first) / 你还在验证问题阶段

## Framework: The SaaS Architecture Stack / SaaS架构栈

```
┌─────────────────────────────────────────────────────┐
│                    CLIENT LAYER                      │
│  React/Next.js · Vue/Nuxt · Mobile (React Native)   │
├─────────────────────────────────────────────────────┤
│                    API LAYER                         │
│  REST / GraphQL · Rate Limiting · Auth Middleware    │
├─────────────────────────────────────────────────────┤
│                  APPLICATION LAYER                   │
│  Business Logic · Multi-tenancy · Background Jobs    │
├─────────────────────────────────────────────────────┤
│                    DATA LAYER                        │
│  PostgreSQL · Redis · S3 · Search (Elasticsearch)    │
├─────────────────────────────────────────────────────┤
│                 INFRASTRUCTURE LAYER                 │
│  AWS/GCP/Azure · Docker · Kubernetes · CI/CD         │
└─────────────────────────────────────────────────────┘
```

## Step-by-Step Guide / 步骤指南

### Step 1: Choose Your Multi-Tenancy Model / 选择多租户模型

**Option A: Shared Database, Shared Schema (Most Common)**

```
Architecture:
- All tenants in one database
- Every table has a `tenant_id` column
- Row-level security enforces isolation

Pros:
✅ Simple to manage
✅ Cost-effective (one database)
✅ Easy to onboard new tenants
✅ Shared resources = better utilization

Cons:
❌ Noisy neighbor problem (one tenant can affect others)
❌ Harder to offer dedicated resources per tenant
❌ Backup/restore per tenant is complex
❌ Compliance challenges for some industries

Best for: SMB SaaS, freemium products, most startups
```

**Option B: Database-per-Tenant**

```
Architecture:
- Each tenant gets their own database
- Shared application layer
- Connection pooling manages database connections

Pros:
✅ Strong data isolation
✅ Easy per-tenant backup/restore
✅ Can offer different database tiers
✅ Meets strict compliance requirements

Cons:
❌ More complex to manage
❌ Higher infrastructure costs
❌ Schema migrations must run across all databases
❌ Connection pooling becomes critical

Best for: Enterprise SaaS, regulated industries (finance, healthcare)
```

**Option C: Schema-per-Tenant**

```
Architecture:
- One database, separate schema per tenant
- Shared connection pool
- Each schema has identical tables

Pros:
✅ Better isolation than shared schema
✅ Easier per-tenant operations than database-per-tenant
✅ Good balance of isolation and cost

Cons:
❌ Schema migrations must run across all schemas
❌ PostgreSQL has practical limits (~10,000 schemas)
❌ More complex application logic

Best for: Mid-market SaaS with moderate isolation needs
```

**Decision Matrix:**

```
                 │ Low Cost │ Medium │ High Isolation
─────────────────┼──────────┼────────┼──────────────
< 100 tenants    │  Shared  │ Schema │  DB-per-tenant
100-10,000       │  Shared  │ Shared │  Schema
> 10,000         │  Shared  │ Shared │  Shared + VPC
```

### Step 2: Implement Authentication & Authorization / 实现认证和授权

**Authentication Stack:**

| Solution | Best For | Cost | Complexity |
|----------|----------|------|------------|
| Auth0 | Most SaaS, enterprise SSO | Freemium | Low |
| Clerk | B2B SaaS, great DX | Freemium | Low |
| Supabase Auth | Supabase-based apps | Free (included) | Low |
| NextAuth.js (Auth.js) | Next.js apps | Free (open source) | Medium |
| Firebase Auth | Firebase-based apps | Free tier | Low |
| Custom (JWT + OAuth) | Full control needed | Free (DIY) | High |

**Authorization model (RBAC):**

```
ROLES:
- Owner: Full access, billing, delete workspace
- Admin: Manage members, settings, all features
- Member: Use features, view data
- Viewer: Read-only access
- Guest: Limited access to specific resources

PERMISSIONS:
- permissions: ['read:projects', 'write:projects', 'delete:projects']
- Each role maps to a set of permissions
- Permissions checked at API layer, not just UI

IMPLEMENTATION:
1. Define roles and permissions in code/database
2. Add middleware that checks permissions on every API call
3. Include tenant_id in JWT claims
4. Use database policies as second layer of defense
```

**Multi-tenant auth flow:**

```
1. User logs in → receives JWT with:
   {
     "sub": "user_123",
     "tenant_id": "org_456",
     "role": "admin",
     "permissions": ["read:projects", "write:projects"]
   }

2. Every API request:
   a. Validate JWT signature
   b. Extract tenant_id from claims
   c. Add tenant_id filter to all database queries
   d. Check required permission for the endpoint

3. Never trust tenant_id from the client — always from the JWT
```

### Step 3: Design the Billing System / 设计计费系统

**Billing Integration Options:**

| Solution | Best For | Complexity |
|----------|----------|------------|
| Stripe Billing | Most SaaS products | Medium |
| LemonSqueezy | Simple SaaS, digital products | Low |
| Paddle | EU-focused, MoR model | Medium |
| Chargebee | Complex billing, enterprise | High |
| Recurly | Subscription-heavy businesses | Medium |

**Subscription model patterns:**

```
FLAT RATE:
  Pro: $29/month (unlimited features)
  Best for: Simple products with one tier

PER-SEAT:
  $15/user/month
  Best for: Team collaboration tools

USAGE-BASED:
  $0.01 per API call, $0.10 per GB stored
  Best for: Infrastructure, APIs, developer tools

TIERED:
  Free (up to 3 users)
  Pro ($29/mo, up to 10 users)
  Business ($99/mo, up to 50 users)
  Enterprise (custom)

HYBRID:
  Base $29/month + $5/seat + usage overages
  Best for: Complex products with multiple value metrics
```

**Billing data model:**

```sql
-- Organizations (tenants)
CREATE TABLE organizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  stripe_customer_id TEXT UNIQUE,
  plan TEXT DEFAULT 'free' CHECK (plan IN ('free', 'pro', 'business', 'enterprise')),
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Subscriptions
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id),
  stripe_subscription_id TEXT UNIQUE NOT NULL,
  plan TEXT NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('active', 'canceled', 'past_due', 'trialing')),
  current_period_start TIMESTAMPTZ NOT NULL,
  current_period_end TIMESTAMPTZ NOT NULL,
  cancel_at_period_end BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Usage tracking (for usage-based billing)
CREATE TABLE usage_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organizations(id),
  metric TEXT NOT NULL,       -- e.g., 'api_calls', 'storage_gb'
  quantity NUMERIC NOT NULL,
  recorded_at TIMESTAMPTZ DEFAULT now()
);
```

### Step 4: Build the Core SaaS Features / 构建核心SaaS功能

**Essential SaaS features checklist:**

```
AUTHENTICATION & TENANCY:
[ ] User registration and login
[ ] Organization/workspace creation
[ ] Invite members to organization
[ ] Role-based access control (RBAC)
[ ] SSO/SAML (for enterprise tier)
[ ] API key management

BILLING:
[ ] Subscription management (upgrade, downgrade, cancel)
[ ] Usage tracking and limits
[ ] Invoice history
[ ] Stripe webhooks for subscription events
[ ] Plan-based feature gating
[ ] Free trial management

USER EXPERIENCE:
[ ] Onboarding flow (guided setup)
[ ] Settings (profile, organization, notifications)
[ ] Activity log / audit trail
[ ] Search across tenant data
[ ] Data export

OPERATIONS:
[ ] Health check endpoints
[ ] Error tracking (Sentry)
[ ] Logging (structured JSON)
[ ] Monitoring and alerting
[ ] Database backups
[ ] Rate limiting

ENTERPRISE (Premium):
[ ] SAML/SSO
[ ] Audit logs
[ ] Custom roles
[ ] Data residency options
[ ] SLA guarantees
[ ] Dedicated support
```

### Step 5: API Design Proven Patterns / API设计最佳实践

**REST API conventions:**

```
ENDPOINT NAMING:
GET    /api/v1/projects          # List projects
POST   /api/v1/projects          # Create project
GET    /api/v1/projects/:id      # Get project
PUT    /api/v1/projects/:id      # Update project
DELETE /api/v1/projects/:id      # Delete project

MULTI-TENANT ROUTING:
Option A (URL):    /api/v1/orgs/:orgId/projects
Option B (Header): X-Tenant-ID: org_123
Option C (JWT):    Extract tenant_id from JWT claims (recommended)

VERSIONING:
/api/v1/...  →  /api/v2/... (URL path versioning)
Accept: application/vnd.api.v2+json (header versioning)

RESPONSE FORMAT:
{
  "data": { ... },           // Single resource
  "meta": {                  // Pagination
    "total": 150,
    "page": 1,
    "per_page": 20
  },
  "error": null              // Error details if applicable
}

ERROR FORMAT:
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email is required",
    "details": [
      { "field": "email", "message": "This field is required" }
    ]
  }
}
```

## Templates / 模板

### SaaS Starter Tech Stack

```
FRONTEND:
- Framework: Next.js 14+ (App Router)
- UI: Tailwind CSS + shadcn/ui
- State: Zustand or React Context
- Forms: React Hook Form + Zod validation

BACKEND:
- Runtime: Node.js (TypeScript)
- Framework: Next.js API Routes or Hono
- ORM: Drizzle ORM or Prisma
- Validation: Zod

DATABASE:
- Primary: PostgreSQL (Neon, Supabase, or PlanetScale)
- Cache: Redis (Upstash for serverless)
- Search: Meilisearch or Typesense
- File storage: S3 (Cloudflare R2 or AWS)

AUTH:
- Auth.js (NextAuth) or Clerk
- JWT with tenant_id claims

BILLING:
- Stripe Billing
- Webhook handler for subscription events

INFRASTRUCTURE:
- Hosting: Vercel (frontend + API) + Railway (workers)
- CI/CD: GitHub Actions
- Monitoring: Sentry + Better Stack
- Analytics: PostHog or Mixpanel

COST (estimated monthly):
- $0-50/month for < 1,000 users
- $50-200/month for 1,000-10,000 users
- $200-1,000/month for 10,000-100,000 users
```

### Feature Flag Pattern

```typescript
// Feature flags for plan-based access
const FEATURE_FLAGS = {
  free: ['basic_analytics', 'email_support'],
  pro: ['basic_analytics', 'email_support', 'advanced_analytics', 
        'api_access', 'custom_branding'],
  business: ['basic_analytics', 'email_support', 'advanced_analytics',
             'api_access', 'custom_branding', 'sso', 'audit_logs',
             'priority_support'],
  enterprise: ['*'] // All features
};

function hasFeature(plan: string, feature: string): boolean {
  if (plan === 'enterprise') return true;
  return FEATURE_FLAGS[plan]?.includes(feature) ?? false;
}

// Middleware
function requireFeature(feature: string) {
  return (req, res, next) => {
    const { plan } = req.tenant;
    if (!hasFeature(plan, feature)) {
      return res.status(403).json({
        error: {
          code: 'UPGRADE_REQUIRED',
          message: `This feature requires a ${getRequiredPlan(feature)} plan`
        }
      });
    }
    next();
  };
}
```

## Case Studies / 案例研究

### Case Study 1: Notion — Simple Architecture, Massive Scale

**Architecture choices:**
- Started with PostgreSQL (shared schema, tenant_id based)
- Used a monolithic architecture initially (simpler deployment)
- Moved to microservices only when specific components needed independent scaling
- Client-side rendering for the editor (WebAssembly)

**Key insight:** Notion ran a monolith serving millions of users before considering microservices. The architecture evolved with the business.

### Case Study 2: Figma — Custom Real-Time Architecture

**Architecture choices:**
- Built a custom real-time collaboration engine (Operational Transforms)
- Used C++ for the core editor engine (performance)
- WebAssembly for browser rendering
- Custom multiplayer protocol (not WebSockets initially)

**Key insight:** When your core value proposition requires specialized technology, invest in it. Figma's competitive moat IS the architecture.

### Case Study 3: Linear — Opinionated Architecture

**Architecture choices:**
- PostgreSQL with careful indexing for fast queries
- GraphQL API (flexible client queries)
- Optimistic UI updates (feels instant)
- Custom sync engine for offline-first experience

**Key insight:** Architecture decisions that improve user experience (speed, reliability) create competitive advantage.

## Pitfalls / 常见陷阱

### Pitfall 1: Over-Engineering from Day One / 从第一天就过度设计

**Symptom:** Kubernetes, microservices, event sourcing, CQRS — for a product with 10 users.

**Fix:** Start with a monolith. Use a well-structured monorepo. Split into services only when you have a specific scaling need. Complexity has a cost.

### Pitfall 2: No Tenant Isolation / 没有租户隔离

**Symptom:** User A sees User B's data because of a missing `WHERE tenant_id = ?` clause.

**Fix:** 
1. Always include `tenant_id` in database queries (use middleware/ORM scopes)
2. Add database-level row security policies as a safety net
3. Write integration tests that verify cross-tenant data access is blocked
4. Use database views with tenant filtering

### Pitfall 3: Building Auth from Scratch / 从零构建认证系统

**Symptom:** Months spent on SSO, OAuth, password reset, MFA — and it's still buggy.

**Fix:** Use Auth0, Clerk, or Supabase Auth. Authentication is not your differentiator. Invest your engineering time in your core product.

### Pitfall 4: Ignoring Billing Edge Cases / 忽视计费边界情况

**Symptom:** Customers get double-charged, free trials don't expire correctly, mid-month upgrades don't prorate.

**Fix:** Use Stripe Billing or a similar managed service. Handle webhook events properly (use idempotency keys). Test billing flows end-to-end.

### Pitfall 5: No API Versioning / 没有API版本管理

**Symptom:** You need to change an API endpoint but breaking it would break all your customers' integrations.

**Fix:** Version your API from day one (`/api/v1/`). When you need breaking changes, create `/api/v2/`. Deprecate old versions with a 6-12 month notice period.

### Pitfall 6: Choosing Trendy Over Proven / 追新弃稳

**Symptom:** Using the latest framework/database that has 500 GitHub stars and no production track record.

**Fix:** Choose boring technology for your foundation. PostgreSQL, Redis, and Next.js aren't exciting, but they work at scale with great tooling and community support. Save the experiments for non-critical components.

## Resources / 资源

- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann
- [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) by Sam Newman
- [The SaaS CTO's Checklist](https://www.scto.co/) — Technical due diligence checklist
- [Stripe Billing Docs](https://stripe.com/billing) — Billing implementation guide
- [Auth0 Docs](https://auth0.com/docs) — Authentication implementation
- [shadcn/ui](https://ui.shadcn.com/) — UI component library
- Related skill: [MVP Tech Stack](./mvp-tech-stack.md)
- Related skill: [Scaling Strategy](./scaling-strategy.md)
