# Building MVPs Fast / 快速构建 MVP

> A systematic approach to shipping minimum viable products in days, not months.

## When to Use / 使用场景

Use this skill when you:

- Have a startup idea and need to validate it quickly / 有一个创业想法，需要快速验证
- Want to test market demand before committing significant resources / 想在投入大量资源前测试市场需求
- Need to get user feedback on a core value proposition / 需要获取用户对核心价值主张的反馈
- Are pivoting and need to build a new product version fast / 正在转型，需要快速构建新产品版本
- Want to launch a side project with limited time / 想在有限时间内启动副业项目

**Do NOT use when:**
- Building safety-critical systems (medical, aviation) / 构建安全关键系统
- The product requires regulatory approval before launch / 产品需要监管批准才能上线
- You already have validated demand and paying customers / 你已经验证了需求且有付费客户

## Framework: The 72-Hour MVP Framework / 72小时MVP框架

```
Day 1: Define & Design (12h)
  ├── Hour 1-2:  Problem statement (one sentence)
  ├── Hour 3-4:  User story map (max 5 stories)
  ├── Hour 5-8:  Wireframes (paper or Figma)
  └── Hour 9-12: Tech stack decision + repo setup

Day 2: Build Core (16h)
  ├── Hour 1-4:  Database schema + API skeleton
  ├── Hour 5-8:  Core feature (the ONE thing)
  ├── Hour 9-12: Basic UI that works
  └── Hour 13-16: Integration + first deploy

Day 3: Polish & Launch (8h)
  ├── Hour 1-2:  Bug fixes on critical path
  ├── Hour 3-4:  Landing page / waitlist
  ├── Hour 5-6:  Analytics setup
  └── Hour 7-8:  Launch on 1-2 channels
```

## Step-by-Step Guide / 步骤指南

### Step 1: Define Your One-Sentence Problem / 定义一句话问题

Your MVP solves exactly ONE problem. Write it as:

```
As a [specific user], I want to [action], so that [outcome].
```

**Examples:**
- "As a freelance designer, I want to send professional invoices in 2 clicks, so that I get paid faster."
- "As a content creator, I want to repurpose one blog post into 10 social media posts, so that I save 5 hours per week."

**Rule:** If you can't write this in one sentence, you're not ready to build.

### Step 2: User Story Mapping / 用户故事映射

Create a simple story map with maximum 5 user stories:

| Priority | Story | Effort | Include in MVP? |
|----------|-------|--------|-----------------|
| P0 | Core value delivery | 4h | Yes (must-have) |
| P1 | User onboarding | 2h | Yes |
| P2 | Basic account/profile | 1h | Maybe |
| P3 | Notifications | 2h | No (v2) |
| P4 | Social sharing | 1h | No (v2) |

**Only build P0 and P1.** Everything else is v2.

### Step 3: Choose Your Build Method / 选择构建方式

**Option A: No-Code (Fastest: 4-8 hours)**
Best for: Landing pages, forms, simple workflows, marketplaces

| Tool | Best For | Cost |
|------|----------|------|
| Bubble | Full web apps | Free tier available |
| Webflow | Landing pages + CMS | Free tier available |
| Carrd | Single-page sites | $19/year |
| Notion + Super | Content-driven MVPs | Free + $12/mo |
| Airtable + Softr | Data-driven apps | Free tier available |
| Zapier + Google Sheets | Automation MVPs | Free tier available |

**Option B: Low-Code (Fast: 1-3 days)**
Best for: SaaS tools, dashboards, CRUD apps

| Tool | Best For | Cost |
|------|----------|------|
| Retool | Internal tools | Free tier available |
| Glide | Mobile-first apps | Free tier available |
| Vercel + Next.js | Full-stack web apps | Free tier available |
| Supabase + Next.js | Apps with auth + database | Free tier available |

**Option C: Full Code (Standard: 3-7 days)**
Best for: Complex products, APIs, unique requirements

See the [MVP Tech Stack](../技术选型/mvp-tech-stack.md) skill for detailed guidance.

### Step 4: Ship the Core Feature / 发布核心功能

Follow the "Walking Skeleton" approach:

1. **Start with the output** — what does the user see when it works?
2. **Work backwards** — what's the minimum data/processing to produce that output?
3. **Strip everything else** — auth, settings, profiles can all be hardcoded

```
Example: Invoice Generator MVP

Output:  A PDF invoice with logo, items, and total
Minimum: A form → JSON data → PDF template → Download link

What you DON'T need yet:
  ✗ User accounts (hardcode one user)
  ✗ Database (use localStorage)
  ✗ Email (user downloads manually)
  ✗ Payment integration
  ✗ Multiple templates
```

### Step 5: Deploy & Get Feedback / 部署并获取反馈

**Deployment checklist:**
- [ ] App is accessible via public URL
- [ ] Analytics tracking is live (Plausible, Umami, or PostHog)
- [ ] Feedback mechanism exists (Typeform, email, or in-app)
- [ ] You can describe the product in one sentence
- [ ] You have 3 people who said they'd try it

**First 10 users strategy:**
1. Share in relevant communities (Reddit, Discord, Twitter/X)
2. DM 20 people who have the problem you solve
3. Post in Indie Hackers, Product Hunt (coming soon page)
4. Ask for 15-minute feedback calls

## Templates / 模板

### MVP Canvas Template

```
MVP Name: _______________
Date: _______________

PROBLEM (one sentence):
_________________________________

TARGET USER (be specific):
_________________________________

CORE FEATURE (the ONE thing):
_________________________________

SUCCESS METRIC:
[ ] 10 people tried it
[ ] 3 people would pay for it
[ ] 1 person actually paid

BUILD METHOD: [ ] No-code  [ ] Low-code  [ ] Full code
TIME BUDGET:  [ ] 8 hours  [ ] 3 days    [ ] 1 week

LAUNCH CHANNELS:
1. _______________
2. _______________
3. _______________
```

### User Feedback Interview Script

```
1. What problem were you trying to solve when you found [product]?
2. Walk me through how you currently solve this problem.
3. What was your first impression of [product]?
4. Were you able to [core action]? What happened?
5. What, if anything, surprised you?
6. What would make you use this again?
7. What would you change?
8. Would you pay $X/month for this? (Don't ask too early)
```

### Landing Page Copy Template

```
HEADLINE: [Outcome] for [Audience] — without [Pain Point]
SUBHEAD: [Product] helps you [benefit] in [timeframe], even if [common objection].

[Hero screenshot or demo video]

How it works:
1. [Step 1] — [One sentence]
2. [Step 2] — [One sentence]
3. [Step 3] — [One sentence]

[CTA Button: "Get Started Free" or "Join Waitlist"]

Social proof: [Logos, testimonials, or numbers]
```

## Case Studies / 案例研究

### Case Study 1: Dropbox — The MVP Video

**Problem:** Explaining cloud storage was hard in 2007.

**MVP approach:**
- Instead of building the product, Drew Houston made a 3-minute demo video
- Posted on Hacker News, Digg, and Reddit
- Waitlist went from 5,000 to 75,000 overnight

**Lesson:** You don't need a product to validate demand. A video or landing page can be your MVP.

**Key metrics:**
- 75,000 signups from one video
- Zero lines of production code
- Validation time: 1 weekend

### Case Study 2: Airbnb — The Concierge MVP

**Problem:** Hotels were expensive; people had spare rooms.

**MVP approach:**
- Founders rented out air mattresses in their own apartment
- Manually photographed listings
- Handled all bookings via email and spreadsheets
- No website features beyond basic listing display

**Lesson:** Do things that don't scale first. Manual processes validate the idea before you automate.

**Key metrics:**
- First revenue within 1 week
- Validated that strangers would pay to stay in someone's home
- Scaled to a platform only after demand was proven

### Case Study 3: Zappos — The Wizard of Oz MVP

**Problem:** People wouldn't buy shoes online without trying them on.

**MVP approach:**
- Nick Swinmurn photographed shoes in stores
- Posted them on a simple website
- When someone ordered, he bought the shoes from the store and shipped them
- No inventory, no warehouse, no logistics system

**Lesson:** Fake the backend. If users can't tell the difference between your MVP and a polished product, the idea is validated.

**Key metrics:**
- $0 inventory investment
- Validated demand for online shoe shopping
- Acquired by Amazon for $1.2 billion

### Case Study 4: Buffer — Landing Page MVP

**Problem:** Social media scheduling was tedious.

**MVP approach:**
- Joel Gascoigne created a 3-page landing page
- Page 1: What it does
- Page 2: Pricing (to test willingness to pay)
- Page 3: Email signup
- Only built the product after getting enough signups with pricing interest

**Lesson:** Test pricing before building. If people click "Plans & Pricing" and don't bounce, you have a business.

**Key metrics:**
- 0 → 100 paying customers with a landing page
- Validated pricing model before writing code
- Now powers social media for 140,000+ businesses

## Pitfalls / 常见陷阱

### Pitfall 1: Building Too Much / 做得太多

**Symptom:** Your MVP has user settings, dark mode, multiple integrations, and an admin panel — but no users.

**Fix:** Apply the "one feature" rule. If your MVP does more than one thing, cut features until it does exactly one thing well.

**Test:** Can you describe your product in one sentence that doesn't include the word "and"?

### Pitfall 2: Perfectionism Before Launch / 上线前追求完美

**Symptom:** "I'll launch after I fix this one more bug" for 6 months.

**Fix:** Set a hard deadline. Ship on Day 3 regardless of polish. Reid Hoffman: "If you're not embarrassed by the first version of your product, you've launched too late."

### Pitfall 3: Building Without Talking to Users / 不和用户交流就开干

**Symptom:** You've spent 3 months building based on your own assumptions.

**Fix:** Talk to 5 potential users BEFORE you write a single line of code. See [User Research](./user-research.md) for a structured approach.

### Pitfall 4: Choosing the Wrong MVP Type / 选择错误的MVP类型

**Not every idea needs a coded product.** Choose the right MVP type:

| Idea Complexity | Best MVP Type | Time |
|----------------|---------------|------|
| Simple service | Landing page + email | 1 day |
| Content/community | Newsletter or Slack group | 1 day |
| Tool/utility | No-code prototype | 1 week |
| SaaS platform | Coded MVP with core feature | 2-4 weeks |
| Hardware | 3D render + video demo | 1 week |

### Pitfall 5: Ignoring Distribution / 忽视分发渠道

**Symptom:** "If I build it, they will come." They won't.

**Fix:** Before building, answer: "Where will my first 100 users come from?" If you don't have a specific answer, figure that out first.

### Pitfall 6: Measuring the Wrong Things / 衡量错误的指标

**Vanity metrics** (signups, page views, downloads) feel good but don't tell you if your MVP works.

**Action metrics** (activation rate, retention, willingness to pay) tell you the truth.

| Vanity Metric | Better Metric |
|---------------|---------------|
| 1,000 signups | 100 activated users |
| 50,000 page views | 500 people who completed core action |
| 500 app downloads | 50 daily active users |

## Checklist: MVP Launch Ready / MVP上线清单

- [ ] Problem is defined in one sentence
- [ ] Target user is specific (not "everyone")
- [ ] Core feature does exactly ONE thing
- [ ] You've talked to at least 5 potential users
- [ ] You know where your first 100 users will come from
- [ ] You have a success metric defined
- [ ] You've set a hard launch deadline
- [ ] Analytics are in place
- [ ] Feedback mechanism exists
- [ ] You can ship in your chosen timeframe

## Resources / 资源

- [The Lean Startup](https://theleanstartup.com/) by Eric Ries
- [Sprint](https://www.thesprintbook.com/) by Jake Knapp
- [The Mom Test](http://momtestbook.com/) by Rob Fitzpatrick
- [Indie Hackers](https://www.indiehackers.com/) community
- [Product Hunt](https://www.producthunt.com/) for launch inspiration
- Related skill: [User Research](./user-research.md)
- Related skill: [Market Validation](./market-validation.md)
- Related skill: [MVP Tech Stack](../技术选型/mvp-tech-stack.md)
