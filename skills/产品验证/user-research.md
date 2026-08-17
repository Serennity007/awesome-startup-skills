# User Research and Interviews / 用户研究与访谈

> A practical guide to understanding your users deeply — before, during, and after building.

## When to Use / 使用场景

Use this skill when you:

- Have a startup idea and need to validate the problem / 有创业想法，需要验证问题是否真实存在
- Are building an MVP and need to define features / 正在构建MVP，需要确定功能
- Want to improve an existing product based on user feedback / 想基于用户反馈改进现有产品
- Need to understand why users churn or don't convert / 需要理解用户流失或不转化的原因
- Are deciding between multiple product directions / 正在多个产品方向间做决策

**Do NOT use when:**
- You have sufficient quantitative data already (use analytics) / 你已经有足够的定量数据
- The change is purely technical (refactoring, migration) / 变更是纯技术性的
- You're optimizing a well-understood conversion funnel / 你在优化一个已充分理解的转化漏斗

## Framework: The Continuous Discovery Framework / 持续发现框架

```
        ┌─────────────────────────────┐
        │   1. RECRUIT (每周持续)       │
        │   Find the right people     │
        └─────────────┬───────────────┘
                      ▼
        ┌─────────────────────────────┐
        │   2. INTERVIEW (每周1-3次)    │
        │   Structured conversations  │
        └─────────────┬───────────────┘
                      ▼
        ┌─────────────────────────────┐
        │   3. SYNTHESIZE (每次访谈后)   │
        │   Extract patterns          │
        └─────────────┬───────────────┘
                      ▼
        ┌─────────────────────────────┐
        │   4. ACT (每周更新)           │
        │   Update product decisions  │
        └─────────────┬───────────────┘
                      │
                      └─────► Back to Step 1
```

## Step-by-Step Guide / 步骤指南

### Step 1: Define Your Research Goal / 定义研究目标

Before recruiting anyone, answer these questions:

```markdown
RESEARCH BRIEF

What decision will this research inform?
[e.g., "Should we build feature A or feature B first?"]

What do we believe today? (Assumptions)
1. [e.g., "Users want automated invoicing"]
2. [e.g., "Users are willing to pay $20/month"]
3. [e.g., "Current solutions are too complex"]

What evidence would change our minds?
[e.g., "If 3+ users say they don't mind manual invoicing, we pivot"]

Who are we talking to? (Be specific)
[e.g., "Freelance designers in the US, 2-5 years experience, earning $50-150k/year"]
```

### Step 2: Recruit Participants / 招募参与者

**Where to find participants:**

| Channel | Best For | Response Rate |
|---------|----------|---------------|
| Your existing users | Product improvement | 20-40% |
| Twitter/X DMs | Early-stage validation | 5-15% |
| Reddit communities | Niche audiences | 3-10% |
| LinkedIn outreach | B2B / professional | 10-20% |
| Slack/Discord groups | Developer & creator tools | 15-25% |
| Indie Hackers | SaaS & consumer apps | 10-20% |
| Your personal network | Initial validation | 50-80% |
| UserTesting.com | Fast paid recruitment | 90%+ (paid) |

**Recruitment message template:**

```
Subject: Quick question about how you handle [problem]

Hi [Name],

I noticed you [specific observation about their work/situation].
I'm building something to help with [specific problem], and I'd
love to learn about your experience.

Would you have 20 minutes this week for a quick chat? No pitch,
just trying to understand the problem better.

Happy to [offer: share early access / donate to a charity of
your choice / send a $25 Amazon gift card].

[Your name]
```

**Recruitment targets:**
- 5 interviews: Find major themes and patterns
- 8-10 interviews: Confirm patterns, discover edge cases
- 15-20 interviews: Statistical confidence for key decisions

### Step 3: Conduct the Interview / 执行访谈

**The Mom Test Rules (from Rob Fitzpatrick):**

1. **Talk about their life, not your idea**
   - Bad: "Would you use a tool that automates invoicing?"
   - Good: "Tell me about the last time you sent an invoice."

2. **Ask about specifics, not generics**
   - Bad: "Do you usually send invoices on time?"
   - Good: "Walk me through what happened last month with your invoicing."

3. **Talk less, listen more**
   - Your talking should be under 20% of the conversation
   - If you're explaining your product, you're doing it wrong

4. **Look for commitment, not compliments**
   - "That's a cool idea!" = Nothing
   - "Can I try it right now?" = Signal
   - "Here's my credit card" = Validation

**Interview Structure (45 minutes):**

```
[5 min] Warm-up
  - "Tell me about what you do day-to-day."
  - "How did you get into [their field]?"

[10 min] Problem exploration
  - "What's the most frustrating part of [their workflow]?"
  - "How do you currently handle [the problem]?"
  - "What have you tried in the past?"
  - "How much time/money does this cost you?"

[15 min] Deep dive on specifics
  - "Tell me about the last time this happened."
  - "What did you do? What happened?"
  - "What was the outcome?"
  - "If you could wave a magic wand, what would you change?"

[10 min] Solution space (ONLY if they bring it up)
  - "Have you looked for solutions to this?"
  - "What did you find? Why didn't it work?"
  - "What would the ideal solution look like?"

[5 min] Wrap-up
  - "Is there anything I should have asked but didn't?"
  - "Do you know anyone else who deals with this?"
  - "Would it be okay if I follow up with a prototype later?"
```

**Key questions by research type:**

| Research Type | Key Questions |
|---------------|---------------|
| Problem validation | "How do you currently solve X?" / "What's the worst part about X?" |
| Willingness to pay | "What are you paying now for solutions?" / "What budget do you have?" |
| Feature prioritization | "If you could only fix one thing, what would it be?" |
| Churn investigation | "What made you stop using [product]?" / "What are you using now instead?" |
| Competitive research | "What tools do you use for X?" / "What do you love/hate about them?" |

### Step 4: Synthesize Findings / 整合发现

**After each interview, fill out this template:**

```markdown
## Interview #[N] — [Date]
Participant: [Description, not name]
Duration: [X] minutes

### Top 3 Insights
1. [Most surprising finding]
2. [Strongest pain point]
3. [Unexpected behavior or workaround]

### Quotes (Verbatim)
- "[Exact quote about the problem]"
- "[Exact quote about current solution]"

### Assumptions Validated/Invalidated
- [ ] Assumption 1: [Validated / Invalidated / Inconclusive] — Evidence: ...
- [ ] Assumption 2: [Validated / Invalidated / Inconclusive] — Evidence: ...

### Action Items
- [ ] [What to investigate next]
- [ ] [What to build/prototype]
- [ ] [What to stop pursuing]
```

**Affinity Mapping Process:**

1. Write each insight on a sticky note (physical or digital in Miro/FigJam)
2. Group similar insights together
3. Name each group (these become themes)
4. Rank themes by frequency (how many interviews mentioned it)
5. Rank themes by intensity (how strong the emotion was)

```
Example Affinity Map Result:

Theme: "Manual work is killing me" (8/10 interviews)
  - "I spend 3 hours a week on invoices" — Designer #3
  - "I keep forgetting to send them" — Developer #7
  - "I use a spreadsheet but it's a mess" — Designer #1

Theme: "Existing tools are too complex" (6/10 interviews)
  - "QuickBooks is overkill for freelancers" — Designer #2
  - "I just need something simple" — Developer #5
```

### Step 5: Turn Insights into Decisions / 将洞察转化为决策

**Opportunity Solution Tree:**

```
Outcome: Increase freelancer revenue by reducing admin time
│
├── Opportunity: "Invoicing takes too long"
│   ├── Solution: One-click invoice generation
│   ├── Solution: Recurring invoice automation
│   └── Solution: Invoice templates by industry
│
├── Opportunity: "Forget to follow up on unpaid invoices"
│   ├── Solution: Automatic payment reminders
│   ├── Solution: Payment status dashboard
│   └── Solution: Integration with payment processors
│
└── Opportunity: "Don't know what to charge"
    ├── Solution: Industry rate benchmarks
    ├── Solution: Pricing calculator
    └── Solution: Peer pricing comparison
```

## Templates / 模板

### Screening Survey Template

```
1. What is your primary role?
   [ ] Freelancer  [ ] Small business owner  [ ] Employee  [ ] Other

2. How often do you [perform the relevant activity]?
   [ ] Daily  [ ] Weekly  [ ] Monthly  [ ] Rarely  [ ] Never

3. What tools do you currently use for [the problem area]?
   [Free text]

4. On a scale of 1-10, how frustrated are you with [the problem]?
   [1-10 scale]

5. How much do you currently spend monthly on [solutions]?
   [ ] $0  [ ] $1-25  [ ] $26-50  [ ] $51-100  [ ] $100+

6. Would you be willing to participate in a 30-minute interview?
   [ ] Yes (enter email)  [ ] No
```

### Research Repository Template

```
research/
├── README.md              # Research goals and timeline
├── participants/
│   ├── recruitment-tracker.csv
│   └── screening-surveys/
├── interviews/
│   ├── 2026-01-15_interview-01.md
│   ├── 2026-01-18_interview-02.md
│   └── ...
├── synthesis/
│   ├── affinity-map.md
│   ├── themes.md
│   └── opportunity-solution-tree.md
└── decisions/
    └── product-decisions.md  # What we decided and why
```

### Competitive Interview Questions

```
1. What tools do you use for [problem area]?
2. How long have you been using [competitor]?
3. What do you like most about [competitor]?
4. If you could change one thing about [competitor], what would it be?
5. Have you ever tried switching? What happened?
6. What would make you switch to a new solution?
7. How much are you paying [competitor]? Is it worth it?
```

## Case Studies / 案例研究

### Case Study 1: Superhuman — Product-Market Fit Survey

**Approach:** Rahul Vohra (Superhuman founder) used a specific 4-question survey to measure and improve product-market fit:

```
Q1: How would you feel if you could no longer use Superhuman?
    a) Very disappointed
    b) Somewhat disappointed
    c) Not disappointed

Q2: What type of people do you think would benefit most?

Q3: What is the main benefit you receive?

Q4: How can we improve Superhuman for you?
```

**Result:**
- If 40%+ say "very disappointed," you have PMF
- Started at 22%, improved to 58% by iterating on responses
- Built features specifically for users who said "very disappointed"

**Lesson:** You can measure product-market fit quantitatively and improve it systematically.

### Case Study 2: Slack — Dogfooding with User Research

**Approach:**
- Used their own product internally first (6-person team)
- Expanded to small companies, watching behavior closely
- Held daily feedback sessions during early beta
- Tracked every message, every search, every integration use

**Key finding:** Users who sent 2,000+ messages almost never churned.
**Decision:** Optimize for time-to-2000-messages, not signups.

**Lesson:** Find your "magic number" — the action that predicts long-term retention.

### Case Study 3: Duolingo — A/B Testing + User Research

**Approach:**
- Combined quantitative A/B tests with qualitative interviews
- When streaks increased retention by 20% in A/B tests, interviewed users to understand WHY
- Discovered it wasn't the streak itself — it was the fear of losing progress
- This led to the "streak freeze" feature and social streak sharing

**Lesson:** Numbers tell you WHAT is happening. Interviews tell you WHY.

## Pitfalls / 常见陷阱

### Pitfall 1: Leading Questions / 引导性问题

**Bad:** "Don't you think automated invoicing would be great?"
**Why:** You're suggesting the answer. The user will agree to be polite.

**Good:** "Tell me about the last time you sent an invoice."
**Why:** You're asking about their experience, not validating your idea.

### Pitfall 2: Talking to the Wrong People / 找错人

**Symptom:** Everyone loves your idea but nobody buys.

**Fix:** Talk to people who ACTUALLY have the problem, not your friends and family. Use the screening survey to filter.

**Rule of thumb:** If someone hasn't tried to solve this problem on their own, they're not your target user.

### Pitfall 3: Analysis Paralysis / 分析瘫痪

**Symptom:** You've done 50 interviews but haven't made any product decisions.

**Fix:** Set a research deadline. After 8-10 interviews with similar users, patterns emerge. More interviews have diminishing returns.

### Pitfall 4: Ignoring Negative Feedback / 忽视负面反馈

**Symptom:** You dismiss criticism as "they don't get it" or "edge case."

**Fix:** When 3+ people independently raise the same concern, it's a pattern, not an edge case. Lean into the discomfort.

### Pitfall 5: One-and-Done Research / 一次性研究

**Symptom:** You do one round of research, build the product, and never talk to users again.

**Fix:** Schedule recurring research. Talk to 2-3 users every week, even after launch. Make it a habit, not an event.

### Pitfall 6: Confusing What Users Say with What They Do / 言行不一

**Symptom:** Users say they want feature X, but when you build it, nobody uses it.

**Fix:** Always validate words with actions. "Would you pay for this?" is less reliable than "Here's a Stripe checkout — want to pre-order?"

## Metrics to Track / 需要跟踪的指标

| Metric | How to Measure | Target |
|--------|----------------|--------|
| Problem severity | "How frustrated are you (1-10)?" | Avg 7+ |
| Current solution cost | Time + money spent on alternatives | Quantifiable |
| Willingness to pay | Pre-order / letter of intent | 30%+ of interviewees |
| PMF score | "How disappointed if unavailable?" | 40%+ "very disappointed" |
| Research velocity | Interviews per week | 2-3 minimum |

## Resources / 资源

- [The Mom Test](http://momtestbook.com/) by Rob Fitzpatrick — The essential guide to customer interviews
- [Continuous Discovery Habits](https://www.producttalk.org/book/) by Teresa Torres
- [Talking to Humans](http://www.talkingtohumans.com/) by Giff Constable
- [Just Enough Research](https://abookapart.com/products/just-enough-research) by Erika Hall
- [Sprig](https://sprig.com/) — In-product user research
- [Calendly](https://calendly.com/) — Interview scheduling
- [Dovetail](https://dovetail.com/) — Research repository
- Related skill: [MVP Building](./mvp-building.md)
- Related skill: [Market Validation](./market-validation.md)
