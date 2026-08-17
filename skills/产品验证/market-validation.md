# Market Validation Frameworks / 市场验证框架

> Systematic approaches to prove your startup idea has real market demand before you build.

## When to Use / 使用场景

Use this skill when you:

- Have a startup idea and need to prove market demand / 有创业想法，需要证明市场需求
- Want to choose between multiple ideas / 想在多个想法间做选择
- Need data to convince co-founders or investors / 需要说服联合创始人或投资人的数据
- Are entering a new market or vertical / 正在进入新市场或垂直领域
- Want to estimate market size (TAM/SAM/SOM) / 想估算市场规模

**Do NOT use when:**
- You're building a personal project with no business goals / 你在做没有商业目标的个人项目
- The market is already well-established and you have paying customers / 市场已确立且有付费客户
- You're doing pure research with no product intent / 你在做没有产品意图的纯研究

## Framework: The Validation Pyramid / 验证金字塔

```
                    ┌───────────┐
                    │   PAY     │  Level 5: Will they pay?
                    │   $$$     │  (Pre-orders, LOIs)
                   ┌┴───────────┴┐
                   │  COMMIT     │  Level 4: Will they commit?
                   │  TIME       │  (Pilot, beta signup)
                  ┌┴─────────────┴┐
                  │  ACTION       │  Level 3: Do they act?
                  │  BEHAVIOR     │  (Clicks, signups, shares)
                 ┌┴───────────────┴┐
                 │  PROBLEM        │  Level 2: Do they have the problem?
                 │  AGREEMENT      │  (Interviews, surveys)
                ┌┴─────────────────┴┐
                │  MARKET            │  Level 1: Does the market exist?
                │  EXISTENCE         │  (Research, data)
                └────────────────────┘

RULE: Validate bottom-up. Never skip a level.
```

## Step-by-Step Guide / 步骤指南

### Level 1: Market Existence / 市场存在性验证

**Goal:** Prove that a market of sufficient size exists.

**TAM/SAM/SOM Framework:**

```
TAM (Total Addressable Market)
  └── The entire market for your category
  └── Example: "Global project management software = $7.2B"

SAM (Serviceable Addressable Market)
  └── The segment you can realistically reach
  └── Example: "SMB project management in English-speaking markets = $1.8B"

SOM (Serviceable Obtainable Market)
  └── What you can capture in 2-3 years
  └── Example: "Freelancer PM tools in the US = $45M"
```

**How to estimate market size:**

1. **Top-down:** Start with industry reports, narrow by segment
   - Sources: Gartner, Statista, IBISWorld, CB Insights
   - Example: "$7.2B PM market × 12% SMB share × 30% freelance subset = $259M"

2. **Bottom-up:** Count potential customers × price
   - Example: "2.5M freelance designers × $15/month × 12 months = $450M"

3. **Value theory:** Estimate the value your product creates
   - Example: "Save 5 hours/week × $50/hour × 50 weeks = $12,500/year value per user"

**Market research data sources:**

| Source | Type | Cost | Best For |
|--------|------|------|----------|
| Google Trends | Search interest | Free | Demand trends over time |
| Statista | Industry data | Freemium | Market size, growth rates |
| CB Insights | Startup data | Paid | Funding, market maps |
| SimilarWeb | Traffic analysis | Freemium | Competitor traffic |
| U.S. Census Bureau | Demographics | Free | US market sizing |
| Crunchbase | Company data | Freemium | Competitor landscape |
| Google Keyword Planner | Search volume | Free | Demand signals |

**Red flags that the market is too small:**
- TAM under $100M (hard to build a venture-scale business)
- Market is shrinking year-over-year
- Heavy regulation with high barriers to entry
- Dominated by 1-2 players with 80%+ market share

### Level 2: Problem Validation / 问题验证

**Goal:** Prove that your target users actually have the problem you think they have.

**Quantitative signals:**

| Signal | How to Find | Strong Signal |
|--------|-------------|---------------|
| Search volume | Google Keyword Planner, Ahrefs | 10K+ monthly searches for problem-related terms |
| Forum activity | Reddit, Quora, Stack Overflow | Active threads with frustration |
| Competitor complaints | G2, Capterra reviews | 1-2 star reviews mention your target problem |
| Social listening | Twitter, LinkedIn, Discord | Unsolicited complaints about the problem |
| Workarounds | User interviews | People building their own solutions |

**Problem validation survey:**

```
1. How do you currently handle [problem area]?
   [Multiple choice + "Other"]

2. How much time do you spend on [problem area] per week?
   [ ] < 1 hour  [ ] 1-3 hours  [ ] 3-5 hours  [ ] 5-10 hours  [ ] 10+ hours

3. How would you rate your current solution? (1-10)
   [1-10 scale]

4. What's the biggest challenge with your current approach?
   [Open text]

5. Have you actively looked for better solutions?
   [ ] Yes, recently  [ ] Yes, in the past  [ ] No  [ ] Didn't know solutions existed

6. How much would you pay per month for a solution that [key benefit]?
   [ ] $0  [ ] $1-10  [ ] $11-25  [ ] $26-50  [ ] $51-100  [ ] $100+
```

**Minimum thresholds:**
- 60%+ of respondents confirm the problem is "important" or "very important"
- 40%+ have actively looked for solutions
- 30%+ are willing to pay something (even $1)

### Level 3: Demand Validation / 需求验证

**Goal:** Prove people will take action — sign up, click, share, or engage.

**Landing Page Test:**

```
Components:
1. Headline: State the outcome, not the feature
2. Subhead: Address the main objection
3. CTA: "Join Waitlist" or "Get Early Access"
4. Social proof: "Join 500+ people waiting"
5. Analytics: Track conversion rate

Target metrics:
- Visitor → Email signup: 5-15% is good
- Time on page: 30+ seconds
- Bounce rate: Under 70%
```

**Ad Validation Test:**

```
1. Create 3-5 ad variations on Facebook/Google
2. Target your ideal customer profile
3. Spend $50-100 total
4. Measure: Click-through rate, sign-up conversion

Budget: $50-100
Timeline: 3-5 days
Success: CTR > 2%, signup rate > 5%
```

**Smoke Test (Concierge MVP):**

```
1. Manually deliver the service that your product would automate
2. Charge for it (even at a loss)
3. Measure: Willingness to pay, satisfaction, repeat usage

Example:
- AI meeting notes tool → Manually transcribe and summarize meetings
- $50/meeting, 10 customers = $500 revenue + deep product insight
```

**Crowdfunding Test:**

```
Platforms: Kickstarter, Indiegogo, or your own pre-order page
Timeline: 30-day campaign
Success: Funded to at least 50% of goal

Advantages:
- Real money commitment validates demand
- Built-in audience and marketing
- Press coverage potential
```

### Level 4: Commitment Validation / 承诺验证

**Goal:** Prove users will commit time and effort to try your solution.

**Beta signup program:**

```
Requirements for beta signups:
1. Fill out a detailed application (filters for seriousness)
2. Provide their real email (not a throwaway)
3. Agree to a 15-minute onboarding call
4. Commit to using the product for 2 weeks

Target: 50-100 qualified beta users
Conversion from waitlist to beta: 20-40%
```

**Letter of Intent (B2B):**

```
For B2B products, get a letter of intent:

"We, [Company], are interested in evaluating [Product] for
our team of [X] people. If the product meets our requirements,
we anticipate a contract value of approximately $[Y]/year.

Signed: [Decision Maker Name, Title]"

This is NOT a contract. But it proves:
- A real company has this problem
- There's a budget for solving it
- A decision maker is engaged
```

**Pilot program (B2B):**

```
Structure:
- 30-60 day free pilot
- 5-20 users on the team
- Weekly check-in calls
- Clear success metrics defined upfront
- Agreement to convert to paid if metrics are met

Success metric: 60%+ pilot-to-paid conversion
```

### Level 5: Payment Validation / 付费验证

**Goal:** Prove people will actually pay real money.

**Pre-order page:**

```
Setup:
1. Product page with clear value proposition
2. Pricing (test 2-3 price points)
3. Stripe/payment integration for pre-orders
4. "Launch in 30 days or money back" guarantee

Success metrics:
- 3-5% of landing page visitors pre-order
- Average order value covers your costs
- Refund requests under 10%
```

**Price sensitivity testing (Van Westendorp):**

```
Ask 4 questions to 30+ potential users:

1. At what price would this be so cheap you'd question quality?
2. At what price is this a bargain?
3. At what price is this getting expensive but you'd still consider it?
4. At what price is this too expensive to consider?

Plot the responses. The intersection points reveal:
- Optimal price point
- Acceptable price range
- Price floor and ceiling
```

**Cohort-based validation:**

```
Track behavior by acquisition cohort:

Cohort 1 (Organic):  50 signups → 15 activated → 5 paid (10%)
Cohort 2 (Ads):       100 signups → 20 activated → 3 paid (3%)
Cohort 3 (Referral):  30 signups → 12 activated → 6 paid (20%)

Insights:
- Referrals convert best → double down on referral program
- Ads have low conversion → improve targeting or landing page
- Organic converts well → invest in content/SEO
```

## Templates / 模板

### Validation Scorecard

```
STARTUP IDEA VALIDATION SCORECARD

Idea: ___________________________
Date: ___________________________
Evaluator: ______________________

LEVEL 1: MARKET EXISTENCE (0-20 points)
[ ] TAM identified and > $100M (5 pts)
[ ] Market is growing > 10% YoY (5 pts)
[ ] Clear customer segment identified (5 pts)
[ ] Competitive landscape mapped (5 pts)
Score: ___/20

LEVEL 2: PROBLEM VALIDATION (0-20 points)
[ ] 5+ user interviews completed (5 pts)
[ ] Problem rated 7+ severity by users (5 pts)
[ ] Users have tried alternative solutions (5 pts)
[ ] Users can articulate the problem unprompted (5 pts)
Score: ___/20

LEVEL 3: DEMAND VALIDATION (0-20 points)
[ ] Landing page conversion > 5% (5 pts)
[ ] 100+ email signups from target users (5 pts)
[ ] Paid ad CTR > 2% (5 pts)
[ ] Organic sharing/virality observed (5 pts)
Score: ___/20

LEVEL 4: COMMITMENT (0-20 points)
[ ] 50+ beta applications received (5 pts)
[ ] Users completed onboarding process (5 pts)
[ ] Users returned without prompting (5 pts)
[ ] Users referred others (5 pts)
Score: ___/20

LEVEL 5: PAYMENT (0-20 points)
[ ] Pre-orders received (5 pts)
[ ] Willingness to pay > target price (5 pts)
[ ] Repeat purchases or renewals (5 pts)
[ ] Revenue covers unit economics (5 pts)
Score: ___/20

TOTAL SCORE: ___/100

INTERPRETATION:
0-20:  Problem-solution fit not yet achieved. Keep researching.
21-40: Promising signals. Continue validation.
41-60: Good validation. Ready to build MVP.
61-80: Strong validation. Ready to invest resources.
81-100: Exceptional. Move fast before competitors notice.
```

### Competitive Analysis Matrix

```
| Factor | Your Product | Competitor A | Competitor B | Competitor C |
|--------|-------------|--------------|--------------|--------------|
| Price | | | | |
| Core feature | | | | |
| Target user | | | | |
| Key differentiator | | | | |
| Weakness | | | | |
| Market share | | | | |
| Funding stage | | | | |
| Growth rate | | | | |
```

### Market Sizing Worksheet

```
MARKET SIZE ESTIMATION

Product: ___________________________

TAM CALCULATION (Top-down):
Total market value: $________
Sources: ___________________________

TAM CALCULATION (Bottom-up):
Total potential customers: _________
× Average revenue per customer: $___
= TAM: $________

SAM CALCULATION:
TAM: $________
× Reachable segment: ________%
= SAM: $________

SOM CALCULATION (Year 1-3):
SAM: $________
× Realistic market share: ________%
= SOM: $________

UNIT ECONOMICS:
Customer Acquisition Cost (CAC): $___
Lifetime Value (LTV): $________
LTV/CAC ratio: ___x  (target: > 3x)
Payback period: ___ months
```

## Case Studies / 案例研究

### Case Study 1: Figma — Validating Against Adobe

**Challenge:** Adobe dominated design tools. Why would anyone switch?

**Validation approach:**
- Dylan Field identified the insight: designers collaborate but tools were single-player
- Built a web-based prototype (very early, very rough)
- Showed it to 100+ designers at meetups
- Key question: "What if you could design together in the browser?"

**Signals collected:**
- 73% said collaboration was their biggest pain point
- 45% tried the rough prototype immediately
- 12 asked "when can I use this?"

**Result:** Raised $3.8M seed based on validation. Now valued at $10B+.

**Lesson:** Validate against the incumbent's WEAKNESS, not their strength.

### Case Study 2: Notion — Pivoting Based on Validation

**Challenge:** First product (a note-taking tool) failed to gain traction.

**Validation approach:**
- Noticed most power users were building databases and workflows, not notes
- Interviewed 50 heavy users: "What are you actually using Notion for?"
- Pattern: People wanted a modular "LEGO blocks" approach to productivity

**Signals collected:**
- Users were hacking Notion to do things it wasn't designed for
- 80% of power usage was database and relation features
- Users compared it to "Airtable + Google Docs + Confluence"

**Result:** Pivoted to an "all-in-one workspace" positioning. Now valued at $10B.

**Lesson:** Your users may tell you what your product ACTUALLY is — listen.

### Case Study 3: Stripe — Developer-First Validation

**Challenge:** Online payments were terrible for developers (PayPal, Authorize.net).

**Validation approach:**
- Patrick and John Collison were developers who hated the status quo
- Built the simplest possible integration (7 lines of code)
- Showed it to developer friends at YC
- Key validation: developers who tried it immediately integrated it into real projects

**Signals collected:**
- Time to first successful payment: under 10 minutes
- Developers showed other developers without being asked
- Organic spread through Hacker News and tech Twitter

**Result:** No formal market research needed. Developer adoption WAS the validation.

**Lesson:** For developer tools, the best validation is developers using your product in production.

## Pitfalls / 常见陷阱

### Pitfall 1: Validating the Solution, Not the Problem / 验证方案而非问题

**Symptom:** "80% of people said they'd use our app!" But they don't have the problem your app solves.

**Fix:** Always validate the problem first. Ask about their current behavior, not your future product.

### Pitfall 2: Survey Bias / 调查偏差

**Symptom:** Friends and family all say "great idea!"

**Fix:**
- Never survey friends/family about your startup idea
- Use screening questions to filter for your target user
- Ask behavioral questions, not opinion questions

### Pitfall 3: Confirmation Bias / 确认偏差

**Symptom:** You only listen to feedback that supports your idea.

**Fix:** Design your validation to TRY TO KILL your idea. If it survives, it's strong. Look specifically for reasons it won't work.

### Pitfall 4: Confusing Interest with Intent / 把兴趣当意图

**Symptom:** "Cool product!" ≠ "I'll buy it."

**Fix:** The validation pyramid exists for this reason. Always push to the next level. Interest → Action → Commitment → Payment.

### Pitfall 5: Static Market Assumption / 假设市场静止不变

**Symptom:** "The market is $10B" based on a 3-year-old report.

**Fix:** Always check growth rate and trends. A $1B market growing 50%/year is more attractive than a $10B market growing 2%/year.

### Pitfall 6: Ignoring Competitors / 忽视竞争对手

**Symptom:** "We have no competitors."

**Fix:** You always have competitors — they're just not always obvious. Your competitors include:
- Direct competitors (same solution, same market)
- Indirect competitors (different solution, same problem)
- The status quo (doing nothing, spreadsheets, manual work)

## Resources / 资源

- [The Lean Startup](https://theleanstartup.com/) by Eric Ries
- [Testing Business Ideas](https://www.strategyzer.com/books/testing-business-ideas) by David Bland
- [The Right It](https://www.therightit.com/) by Alberto Savoia
- [Demand-Side Sales 101](https://www.amazon.com/Demand-Side-Sales-101-Bob-Moesta/dp/1950656136) by Bob Moesta
- [Google Trends](https://trends.google.com/) — Search interest over time
- [Statista](https://www.statista.com/) — Market statistics
- [CB Insights](https://www.cbinsights.com/) — Startup and market data
- Related skill: [MVP Building](./mvp-building.md)
- Related skill: [User Research](./user-research.md)
- Related skill: [Pitch Deck](../融资谈判/pitch-deck.md)
