# Scaling from 0 to 1M Users / 从 0 到百万用户扩展

> A practical playbook for scaling your startup's infrastructure as you grow — knowing when to scale, what to scale, and how to avoid premature optimization.

## When to Use / 使用场景

Use this skill when you:

- Have product-market fit and need to handle growth / 已找到产品市场匹配，需要应对增长
- Are experiencing performance issues under load / 正在经历负载下的性能问题
- Want to proactively plan for scale before problems hit / 想要在问题出现前主动规划扩展
- Need to reduce infrastructure costs as you grow / 需要在增长过程中降低基础设施成本
- Are preparing for a traffic spike (launch, press, viral moment) / 正在为流量高峰做准备

**Do NOT use when:**
- You have fewer than 100 active users (optimize the product, not the infra) / 你不到100个活跃用户
- You haven't validated product-market fit yet / 你还没有验证产品市场匹配
- You're choosing your initial tech stack (see [MVP Tech Stack](./mvp-tech-stack.md)) / 你在选择初始技术栈

## Framework: The Scaling Maturity Model / 扩展成熟度模型

```
STAGE 1: FOUNDATION (0-1,000 users)
├── Single server or serverless
├── One database
├── Manual deployments
└── Focus: Product, not infrastructure

STAGE 2: OPTIMIZATION (1K-10K users)
├── Add caching layer
├── Database optimization (indexes, queries)
├── Automated deployments
├── Basic monitoring
└── Focus: Performance bottlenecks

STAGE 3: DISTRIBUTION (10K-100K users)
├── Horizontal scaling (multiple app instances)
├── Database replicas (read/write split)
├── CDN for static assets
├── Background job processing
├── Advanced monitoring & alerting
└── Focus: Reliability and throughput

STAGE 4: SCALE (100K-1M+ users)
├── Microservices (if needed)
├── Database sharding (if needed)
├── Global CDN and edge computing
├── Auto-scaling infrastructure
├── Comprehensive observability
└── Focus: Cost optimization and resilience
```

## Step-by-Step Guide / 步骤指南

### Stage 1: Foundation (0-1,000 users) / 基础阶段

**Architecture:**

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Client      │────▶│   App Server  │────▶│  Database     │
│  (Browser)    │     │  (Vercel/Rail)│     │  (PostgreSQL) │
└──────────────┘     └──────────────┘     └──────────────┘
```

**What to do:**
- Use serverless or a single application server
- One PostgreSQL database (managed: Neon, Supabase, Railway)
- Basic error tracking (Sentry free tier)
- Simple deployment (Vercel, Railway, or Render)
- Backups enabled on your database

**What NOT to do:**
- Set up Kubernetes
- Use microservices
- Add Redis caching
- Set up read replicas
- Use message queues

**Cost:** $0-50/month

**Metrics to watch:**
```
- Response time (p50, p95, p99): Should be < 200ms p50
- Error rate: Should be < 0.1%
- Database connections: Stay well below max
- Database query time: < 100ms for most queries
```

### Stage 2: Optimization (1K-10K users) / 优化阶段

**Architecture:**

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Client   │───▶│   CDN    │───▶│   App    │───▶│ Database  │
│           │    │ (Cloudflare)│  │  Server  │    │ (Primary) │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                     │                               │
                     │          ┌──────────┐         │
                     └─────────▶│  Cache   │◀────────┘
                                │ (Redis)  │
                                └──────────┘
```

**Key changes:**
1. **Add caching (Redis)**
```
What to cache:
- Session data
- Frequently accessed queries (user profiles, settings)
- API responses that don't change often
- Rate limiting counters

Cache strategy:
- Write-through: Write to cache and database simultaneously
- Cache-aside: Check cache first, fall back to database
- TTL-based: Set expiration times based on data freshness needs

Implementation:
- Upstash Redis (serverless, pay-per-request)
- Or Railway/Render Redis instance
```

2. **Add a CDN**
```
What goes on CDN:
- Static assets (JS, CSS, images, fonts)
- Public API responses (where appropriate)
- Landing pages (if static)

Options:
- Cloudflare (free tier is generous)
- Vercel Edge Network (included with Vercel)
- AWS CloudFront (if already on AWS)
```

3. **Optimize your database**
```
QUERY OPTIMIZATION:
- Add indexes for frequently queried columns
- Use EXPLAIN ANALYZE to identify slow queries
- Avoid N+1 queries (use JOINs or batch loading)
- Add pagination to list endpoints

CONNECTION MANAGEMENT:
- Use connection pooling (PgBouncer or application-level)
- Set appropriate pool size (typically 10-20 connections)
- Monitor connection usage

SCHEMA OPTIMIZATION:
- Denormalize read-heavy tables (add calculated columns)
- Use materialized views for complex reports
- Archive old data to separate tables
```

4. **Set up monitoring**
```
ESSENTIAL MONITORING:
- Application performance: Sentry, Better Stack
- Uptime monitoring: Better Stack, UptimeRobot (free)
- Database monitoring: PgHero, built-in dashboards
- Infrastructure: Grafana + Prometheus (or Datadog)

ALERTS TO SET UP:
- Error rate > 1% for 5 minutes
- Response time p95 > 1 second for 5 minutes
- Database CPU > 80% for 10 minutes
- Database connections > 80% of max
- Disk usage > 80%
```

**Cost:** $50-200/month

### Stage 3: Distribution (10K-100K users) / 分布式阶段

**Architecture:**

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  Client   │───▶│   CDN    │───▶│   Load   │───▶│  App     │
│           │    │          │    │ Balancer │    │ Server 1 │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                       │         ┌──────────┐
                                       └────────▶│  App     │
                                                 │ Server 2 │
                                                 └──────────┘
                                                  ┌──────────┐
                                                  │  App     │
                                                  │ Server N │
                                                  └──────────┘
                                                       │
                                ┌──────────────────────┼────────┐
                                ▼                      ▼        ▼
                          ┌──────────┐          ┌──────────┐  ┌────────┐
                          │  Redis   │          │ DB Primary│  │DB Replica│
                          │ (Cache)  │          │  (Write)  │  │ (Read)  │
                          └──────────┘          └──────────┘  └────────┘
                                │
                                ▼
                          ┌──────────┐
                          │  Queue   │
                          │(BullMQ)  │
                          └──────────┘
```

**Key changes:**

1. **Horizontal scaling**
```
WHEN: Single server CPU consistently > 70% or response times degrade

HOW:
- Run multiple instances of your application
- Use a load balancer (Nginx, AWS ALB, Railway replicas)
- Ensure your app is stateless (no in-memory sessions)
- Use sticky sessions only if absolutely necessary

IMPLEMENTATION:
- Railway: Increase replicas in dashboard
- Fly.io: fly scale count=3
- AWS: Auto Scaling Group + ALB
- Vercel: Automatic (serverless)
```

2. **Database read replicas**
```
WHEN: Database CPU > 60% or read queries are slow

HOW:
- Create read replicas (Neon, Supabase, or RDS)
- Route read queries to replicas
- Keep writes on primary
- Handle replication lag (usually < 100ms)

IMPLEMENTATION:
# Pseudo-code for read/write split
const db = {
  write: primaryConnection,
  read: replicaConnection,
};

// Use write for inserts/updates
await db.write.insert('users', userData);

// Use read for queries
const users = await db.read.query('SELECT * FROM users');
```

3. **Background job processing**
```
WHEN: API requests take > 5 seconds or involve external calls

WHAT TO OFFLOAD:
- Email sending
- Webhook delivery
- Report generation
- Image processing
- Data imports/exports
- Scheduled tasks (cron)

IMPLEMENTATION:
- BullMQ + Redis (Node.js)
- Celery + Redis (Python)
- Or managed: Inngest, Trigger.dev, QStash

EXAMPLE:
// Instead of sending email in the request handler
app.post('/api/signup', async (req, res) => {
  const user = await createUser(req.body);
  await emailQueue.add('welcome', { userId: user.id }); // Async!
  res.json({ user });
});
```

4. **Comprehensive observability**
```
THREE PILLARS OF OBSERVABILITY:

Logs:
- Structured JSON logs (pino, winston)
- Centralized logging (Better Stack, Datadog, Grafana Loki)
- Correlation IDs across requests

Metrics:
- Request rate, latency, error rate (RED metrics)
- Database query performance
- Cache hit rate
- Queue depth and processing time

Traces:
- Distributed tracing for complex flows
- See the full request path across services
- Tools: OpenTelemetry, Sentry, Datadog
```

**Cost:** $200-1,000/month

### Stage 4: Scale (100K-1M+ users) / 大规模阶段

**Key decisions at this stage:**

1. **Microservices (when and if needed)**
```
WHEN TO CONSIDER MICROSERVICES:
- Team size > 15-20 engineers
- Different components need different scaling profiles
- Deployment of one component blocks others
- Clear domain boundaries exist

WHEN NOT TO:
- Team size < 15 engineers
- You're still figuring out the product
- A monolith is performing fine
- You don't have the DevOps expertise

IF YOU SPLIT:
- Start with the most independent domain
- Use API contracts between services
- Implement service mesh if needed (Istio, Linkerd)
- Invest in distributed tracing early
```

2. **Database sharding (if needed)**
```
WHEN TO SHARD:
- Single database can't handle the write load
- Data size exceeds what one machine can store
- Query performance degrades despite optimization

SHARDING STRATEGIES:
- Tenant-based: Shard by tenant/organization ID
- Geographic: Shard by user region
- Hash-based: Consistent hashing on a key

BEFORE SHARDING:
- Try read replicas first
- Optimize queries and indexes
- Consider caching more aggressively
- Archive old data
- Consider upgrading the database instance

SHARDING IS A LAST RESORT. Many successful companies
(Canonical, GitLab) serve millions of users on a single
PostgreSQL instance with proper optimization.
```

3. **Cost optimization**
```
COST OPTIMIZATION CHECKLIST:

Compute:
- [ ] Right-size instances (monitor CPU/memory usage)
- [ ] Use spot instances for non-critical workloads
- [ ] Implement auto-scaling (scale down during off-peak)
- [ ] Consider reserved instances for predictable loads

Database:
- [ ] Clean up unused indexes
- [ ] Archive old data to cold storage
- [ ] Optimize expensive queries
- [ ] Consider partitioning large tables

Storage:
- [ ] Set lifecycle policies (move old files to cheaper tiers)
- [ ] Compress images and assets
- [ ] Use CDN to reduce origin requests

Third-party Services:
- [ ] Audit SaaS subscriptions quarterly
- [ ] Negotiate annual contracts for better rates
- [ ] Self-host where it makes economic sense
```

**Cost:** $1,000-10,000+/month

## Templates / 模板

### Scaling Readiness Checklist

```
SCALING READINESS ASSESSMENT

Current Scale: ___ monthly active users
Growth Rate: ___% month-over-month
Peak Concurrent Users: ___
Current Monthly Infrastructure Cost: $___

PERFORMANCE:
[ ] p50 response time < 200ms
[ ] p95 response time < 500ms
[ ] p99 response time < 1000ms
[ ] Error rate < 0.1%
[ ] Uptime > 99.9%

DATABASE:
[ ] Connection pool utilization < 70%
[ ] No queries > 1 second
[ ] Indexes cover all frequent queries
[ ] Replication lag < 100ms (if using replicas)
[ ] Backup and restore tested

CACHING:
[ ] Cache hit rate > 80%
[ ] Cache invalidation strategy documented
[ ] Cache memory utilization < 70%

OBSERVABILITY:
[ ] All errors tracked and alerted
[ ] Performance metrics dashboard exists
[ ] Uptime monitoring in place
[ ] Log aggregation configured
[ ] On-call rotation established

BOTTLENECK ANALYSIS:
Current bottleneck: ___
Planned resolution: ___
Timeline: ___
Estimated cost: $___/month
```

### Incident Response Playbook

```
INCIDENT RESPONSE PLAYBOOK

SEVERITY LEVELS:
P0 (Critical): Service completely down
P1 (High): Major feature broken, many users affected
P2 (Medium): Minor feature broken, workaround exists
P3 (Low): Cosmetic issue, no user impact

RESPONSE PROCESS:

1. DETECT (< 5 minutes)
   - Automated alerts fire
   - On-call engineer acknowledges

2. TRIAGE (< 15 minutes)
   - Assess severity level
   - Determine scope of impact
   - Create incident channel/thread

3. COMMUNICATE (< 30 minutes)
   - Internal: Notify team and stakeholders
   - External: Update status page

4. MITIGATE (ASAP)
   - Apply temporary fix (rollback, feature flag, scale up)
   - Verify mitigation worked

5. RESOLVE (Within SLA)
   - Implement permanent fix
   - Verify fix in production
   - Monitor for recurrence

6. RETROSPECTIVE (Within 48 hours)
   - Blameless post-mortem
   - Document root cause
   - Identify preventive measures
   - Share learnings with team

SLAS:
P0: 15 min response, 1 hour resolution
P1: 30 min response, 4 hour resolution
P2: 2 hour response, 24 hour resolution
P3: 24 hour response, 1 week resolution
```

## Case Studies / 案例研究

### Case Study 1: Notion — Scaling a Monolith

**Challenge:** Scale a single PostgreSQL database to serve millions of users.

**Key decisions:**
- Kept a monolithic architecture longer than most
- Used PostgreSQL partitioning to manage data growth
- Added Redis caching for frequently accessed pages
- Moved to a custom real-time sync protocol for collaboration

**Scaling milestones:**
- 0-100K: Single server, single database
- 100K-1M: Read replicas, caching, CDN
- 1M-10M: Database partitioning, microservices for specific features

**Lesson:** A well-optimized monolith can serve millions of users. Don't split into microservices until you have a specific reason.

### Case Study 2: Discord — Scaling Real-Time Systems

**Challenge:** Handle millions of concurrent WebSocket connections for real-time chat.

**Key decisions:**
- Custom Elixir-based gateway servers for WebSocket handling
- Cassandra for message storage (write-heavy workload)
- PostgreSQL for user/account data (read-heavy workload)
- Custom pub/sub system for message fan-out

**Scaling milestones:**
- 0-1K: Single server, PostgreSQL
- 1K-100K: Multiple servers, Redis pub/sub
- 100K-10M: Custom infrastructure, Cassandra, Elixir clusters

**Lesson:** Match your database to your workload. PostgreSQL for transactions, Cassandra for write-heavy message storage, Redis for real-time pub/sub.

### Case Study 3: Vercel — Scaling Serverless

**Challenge:** Handle unpredictable traffic spikes from customer deployments (e.g., product launches).

**Key decisions:**
- Built on serverless (AWS Lambda) for automatic scaling
- Edge network (Cloudflare) for global distribution
- Smart routing to minimize cold starts
- Aggressive caching at multiple layers

**Result:** Handles millions of requests per second during major product launches with zero customer intervention.

**Lesson:** Serverless architecture removes the scaling problem entirely for most web applications. You pay for what you use, and it scales to zero.

## Pitfalls / 常见陷阱

### Pitfall 1: Scaling Too Early / 过早扩展

**Symptom:** Kubernetes cluster with auto-scaling for a product with 50 users.

**Fix:** Follow the stages. Each level of infrastructure complexity has an ongoing operational cost. Don't add complexity until you have a specific problem to solve.

### Pitfall 2: Scaling Without Measuring / 不测量就扩展

**Symptom:** "The database must be the bottleneck" — so you add replicas. But the real issue was N+1 queries.

**Fix:** Always measure before scaling. Use profiling, APM tools, and database query analysis. The bottleneck is rarely where you think it is.

### Pitfall 3: Ignoring Database Optimization / 忽视数据库优化

**Symptom:** Adding more servers when the real issue is slow queries.

**Fix:** Before horizontal scaling, optimize:
1. Add missing indexes (most common fix)
2. Fix N+1 queries
3. Add query caching
4. Denormalize where appropriate
5. Then consider read replicas

### Pitfall 4: No Disaster Recovery Plan / 没有灾难恢复计划

**Symptom:** Database goes down and you lose data because backups were never tested.

**Fix:**
- Automated daily backups
- Test restore monthly
- Document recovery procedures
- Set up replication for critical data
- Know your RPO (Recovery Point Objective) and RTO (Recovery Time Objective)

### Pitfall 5: Over-Reliance on One Provider / 过度依赖单一供应商

**Symptom:** AWS us-east-1 goes down and your entire product is offline.

**Fix:**
- Multi-region deployment for critical services
- Use provider-agnostic tools where possible
- Have a failover plan
- At minimum, know your blast radius

### Pitfall 6: Ignoring Cost / 忽视成本

**Symptom:** Infrastructure costs grow faster than revenue.

**Fix:**
- Set up cost alerts (AWS Budgets, GCP Billing)
- Review costs monthly
- Right-size instances regularly
- Use reserved/spot instances where appropriate
- Consider simpler architectures that cost less

## Scaling Decision Framework / 扩展决策框架

```
ASK THESE QUESTIONS IN ORDER:

1. Is the current system actually the bottleneck?
   → Measure first. Use APM tools.

2. Can we optimize what we have?
   → Add indexes, fix queries, add caching.

3. Can we scale vertically (bigger server)?
   → Often the simplest and cheapest option.

4. Can we scale horizontally (more servers)?
   → Load balancer + stateless application.

5. Can we offload work?
   → CDN, background jobs, edge computing.

6. Do we need to change the architecture?
   → Microservices, sharding, specialized databases.

RULE: Never skip to step 6 when steps 1-5 would solve the problem.
```

## Resources / 资源

- [Designing Data-Intensive Applications](https://dataintensive.net/) by Martin Kleppmann
- [The System Design Primer](https://github.com/donnemartin/system-design-primer) — GitHub
- [High Scalability](http://highscalability.com/) — Architecture case studies
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) — Best practices
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/) — CDN and networking
- [Better Stack](https://betterstack.com/) — Monitoring and observability
- [Grafana](https://grafana.com/) — Monitoring dashboards
- Related skill: [MVP Tech Stack](./mvp-tech-stack.md)
- Related skill: [SaaS Architecture](./saas-architecture.md)
