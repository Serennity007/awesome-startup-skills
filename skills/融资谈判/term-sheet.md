# Understanding Term Sheets / 理解投资条款

> A practical guide to reading, evaluating, and negotiating term sheets so you can close your round on favorable terms.

## When to Use / 使用场景

Use this skill when you:

- Have received a term sheet from an investor / 收到了投资人的投资条款书
- Need to compare multiple term sheets / 需要比较多个投资条款
- Want to understand key terms before negotiations / 想在谈判前了解关键条款
- Are preparing to negotiate valuation and control provisions / 正在准备谈判估值和控制权条款
- Want to avoid common fundraising legal mistakes / 想要避免常见的融资法律错误

**Do NOT use when:**
- You haven't received a term sheet yet (see [Investor Outreach](./investor-outreach.md)) / 你还没有收到条款书
- You're raising a friends-and-family round with a SAFE (simpler structure) / 你在进行亲友轮使用SAFE
- You need detailed legal advice (consult a startup attorney) / 你需要详细法律建议

## Framework: The Term Sheet Anatomy / 条款书解剖

```
TERM SHEET STRUCTURE:

ECONOMIC TERMS (Valuation & Money)
├── Pre-money valuation
├── Investment amount
├── Option pool
├── Liquidation preference
├── Anti-dilution
├── Dividends
└── Pro-rata rights

CONTROL TERMS (Power & Decision-Making)
├── Board composition
├── Protective provisions (veto rights)
├── Drag-along rights
├── Information rights
├── Voting rights
└── Founder vesting

OTHER TERMS
├── Exclusivity / no-shop
├── Founder commitments
├── Expenses
├── Governing law
└── Expiration date
```

## Step-by-Step Guide / 步骤指南

### Step 1: Understand Economic Terms / 理解经济条款

**Pre-Money Valuation (投资前估值):**

```
WHAT IT IS:
The value of your company BEFORE the investment.

HOW IT WORKS:
Pre-money: $8M
Investment: $2M
Post-money: $10M
Investor gets: $2M / $10M = 20% ownership

WHAT TO WATCH FOR:
- Option pool shuffle (see below)
- Post-money vs. pre-money SAFE notes
- Valuation relative to traction and comparables
```

**Option Pool Shuffle (期权池陷阱):**

```
THE TRICK:
Investor wants a 20% option pool included in the pre-money valuation.

EXAMPLE:
Pre-money valuation: $8M
But they want 20% option pool ($1.6M) carved out of pre-money
Effective pre-money for founders: $8M - $1.6M = $6.4M
Investor puts in $2M for 20% → but founders get diluted MORE

WHY IT MATTERS:
The option pool reduces YOUR effective valuation, not theirs.

HOW TO NEGOTIATE:
- Push for a smaller pool (10-15% is typical for seed)
- Argue the pool should come from post-money
- Show you have specific hires planned that justify the pool size
```

**Liquidation Preference (清算优先权):**

```
WHAT IT IS:
Who gets paid first when the company is sold.

TYPES:
1x Non-Participating Preferred:
  Investor gets 1x their investment back first, THEN converts to common
  Example: Invested $2M. Company sells for $20M.
  Investor gets: $2M (preference) OR 20% of $20M = $4M
  Investor chooses: $4M (converts to common)

1x Participating Preferred:
  Investor gets 1x their investment back, THEN participates in the remainder
  Example: Invested $2M. Company sells for $20M.
  Investor gets: $2M + 20% of ($20M - $2M) = $2M + $3.6M = $5.6M
  This is double-dipping and BAD for founders

1x Participating with Cap:
  Investor participates up to a cap (e.g., 3x return)
  After cap, converts to common
  This is a reasonable compromise

WHAT TO NEGOTIATE:
- 1x non-participating is the market standard
- Push back hard on participating preferred
- If participating, negotiate a cap (2-3x is typical)
- Multiple liquidation preferences (2x, 3x) are very founder-unfriendly
```

**Anti-Dilution Protection (反稀释保护):**

```
WHAT IT IS:
Protection for investors if you raise a future round at a lower
valuation ("down round").

TYPES:
Full Ratchet:
  Investor's price is adjusted to the new (lower) price
  Example: Investor bought at $10/share. Down round at $5/share.
  Investor's shares are repriced to $5/share.
  THIS IS TERRIBLE FOR FOUNDERS. Avoid if possible.

Broad-Based Weighted Average:
  Investor's price is adjusted proportionally
  Considers all shares outstanding (including options)
  Example: Modest adjustment based on dilution
  THIS IS THE MARKET STANDARD. Accept this.

Narrow-Based Weighted Average:
  Like broad-based but excludes options from calculation
  Slightly more favorable to investors than broad-based
  Push for broad-based instead.

WHAT TO NEGOTIATE:
- Always push for broad-based weighted average
- Reject full ratchet unless desperate
- Understand the math: run scenarios with your lawyer
```

**Pro-Rata Rights (按比例跟投权):**

```
WHAT IT IS:
The right for investors to invest in future rounds to maintain
their ownership percentage.

TYPES:
Standard Pro-Rata:
  Investor can invest their pro-rata share in the next round
  Example: Owns 10% → can invest 10% of next round

Super Pro-Rata:
  Investor can invest MORE than their current share
  Example: Owns 10% → can invest up to 20% in next round
  This is aggressive and limits your ability to bring in new investors

WHAT TO NEGOTIATE:
- Standard pro-rata is reasonable and expected
- Push back on super pro-rata rights
- Consider limiting pro-rata to the next 1-2 rounds
- Large investors may insist — this is a negotiation point
```

### Step 2: Understand Control Terms / 理解控制权条款

**Board Composition (董事会构成):**

```
WHAT IT IS:
Who sits on your board and how voting works.

COMMON STRUCTURES (Seed Round):
- 2 founders + 1 investor = 3 seats (founder-friendly)
- 2 founders + 1 investor + 1 independent = 4 seats (balanced)
- 2 founders + 1 investor + 1 independent + 1 observer = 5 seats

WHAT TO NEGOTIATE:
- Keep founder majority on the board
- 3 seats is standard for seed (2 founders + 1 investor)
- Adding independent seats is fine (they're often founder-friendly)
- Avoid giving investors board majority at early stages

RED FLAGS:
- Investor demands 2 board seats for a seed investment
- Investor wants to appoint the majority of the board
- Board seat with no corresponding investment
```

**Protective Provisions (保护性条款):**

```
WHAT IT IS:
Veto rights that investors have over certain company decisions.

STANDARD PROTECTIVE PROVISIONS:
✓ Issuing new shares or securities
✓ Amending the certificate of incorporation
✓ Changing the size of the board
✓ Creating new classes of stock
✓ Paying dividends
✓ Selling or merging the company
✓ Taking on debt above a threshold
✓ Changing the company's line of business

REASONABLE ADDITIONS:
✓ Spending above a threshold (e.g., $100K single expenditure)
✓ Related-party transactions
✓ Hiring/firing C-level executives (debatable)

PUSH BACK ON:
✗ Hiring/firing employees below C-level
✗ Entering into contracts below a threshold
✗ Changing compensation of founders
✗ Any single investor having veto power over operations

NEGOTIATION TIP:
- Group protective provisions — all preferred stockholders vote together
- Don't let individual investors have personal veto rights
- Thresholds should be reasonable (revenue-based, not absolute)
```

**Drag-Along Rights (拖带权):**

```
WHAT IT IS:
The ability for a majority of shareholders to force all shareholders
to approve a sale of the company.

WHY IT EXISTS:
Prevents minority shareholders from blocking a sale that the
majority wants to proceed with.

WHAT TO NEGOTIATE:
- Ensure drag-along applies equally to ALL shareholders
- Threshold should be reasonable (majority of preferred + common)
- Include a minimum return threshold (e.g., 2x return minimum)
- Make sure founders aren't forced to sell at a loss

TYPICAL THRESHOLD:
- Approval of majority of preferred stockholders
- PLUS approval of majority of common stockholders
- OR approval of board + majority of all stockholders
```

### Step 3: Negotiate Effectively / 有效谈判

**The negotiation framework:**

```
PRIORITIES (Ranked):

MUST PROTECT:
1. Founding team control (board, voting)
2. Reasonable valuation
3. 1x non-participating liquidation preference
4. Broad-based weighted average anti-dilution

NICE TO HAVE:
5. Smaller option pool
6. Standard pro-rata (not super pro-rata)
7. Reasonable protective provisions
8. Founder-friendly vesting terms

CAN GIVE ON:
9. Information rights
10. Registration rights
11. Observer seats
12. Expense coverage
```

**Negotiation tactics:**

```
DO:
- Get a startup-experienced lawyer (this is non-negotiable)
- Negotiate the 3-4 terms that matter most, concede the rest
- Use data: "Market standard for seed is [X]"
- Create competition: "We're evaluating multiple term sheets"
- Build relationships: "I want this to be a partnership"
- Be transparent about your priorities

DON'T:
- Negotiate every line item (it signals inexperience)
- Accept the first offer without discussion
- Be adversarial (you'll work with this person for years)
- Forget that the relationship matters more than the terms
- Sign without legal review
- Let urgency pressure you into bad terms
```

### Step 4: Evaluate a Term Sheet / 评估条款书

**Term Sheet Evaluation Scorecard:**

```
ECONOMIC TERMS (50 points total):
Valuation (10 pts):
  [ ] Reasonable for your stage and traction
  [ ] No excessive option pool shuffle
  Score: ___/10

Liquidation Preference (10 pts):
  [ ] 1x non-participating preferred
  [ ] No multiple preferences
  Score: ___/10

Anti-Dilution (10 pts):
  [ ] Broad-based weighted average
  [ ] No full ratchet
  Score: ___/10

Pro-Rata Rights (10 pts):
  [ ] Standard pro-rata (not super)
  [ ] Limited to next 1-2 rounds
  Score: ___/10

Option Pool (10 pts):
  [ ] 10-15% (reasonable for stage)
  [ ] Post-money allocation
  Score: ___/10

CONTROL TERMS (30 points total):
Board Composition (10 pts):
  [ ] Founder majority maintained
  [ ] Reasonable number of seats
  Score: ___/10

Protective Provisions (10 pts):
  [ ] Standard provisions only
  [ ] No operational micromanagement
  Score: ___/10

Drag-Along (10 pts):
  [ ] Fair to all shareholders
  [ ] Minimum return threshold
  Score: ___/10

OTHER TERMS (20 points total):
No-Shop Period (10 pts):
  [ ] 30 days or less
  Score: ___/10

Founder Vesting (10 pts):
  [ ] Credit for time served
  [ ] Acceleration on change of control
  Score: ___/10

TOTAL SCORE: ___/100

INTERPRETATION:
80-100: Excellent terms — sign with minor tweaks
60-79:  Acceptable — negotiate the weak areas
40-59:  Below market — significant negotiation needed
< 40:   Walk away — these terms are founder-unfriendly
```

## Templates / 模板

### Key Terms Comparison Table

```
| Term | Investor A | Investor B | Investor C | Market Standard |
|------|-----------|-----------|-----------|----------------|
| Valuation (pre) | $X | $X | $X | — |
| Investment | $X | $X | $X | — |
| Liquidation Pref | 1x NP | 1x P | 1x NP | 1x NP |
| Anti-Dilution | BBWA | Full Ratchet | BBWA | BBWA |
| Board Seats | 1 of 3 | 1 of 3 | 2 of 4 | 1 of 3 |
| Pro-Rata | Standard | Super | Standard | Standard |
| Option Pool | 15% | 20% | 15% | 10-15% |
| No-Shop | 30 days | 45 days | 30 days | 30 days |
| Protective Prov | Standard | Heavy | Standard | Standard |

NP = Non-Participating  |  P = Participating
BBWA = Broad-Based Weighted Average
```

### SAFE Note Quick Reference

```
SAFE (Simple Agreement for Future Equity):

WHAT IT IS:
A simple investment contract that converts to equity in a
future priced round. No interest, no maturity date.

KEY TERMS:
- Valuation Cap: $[X] (sets maximum price for conversion)
- Discount: [X]% (discount on future round price)
- MFN (Most Favored Nation): Gets the best terms of any SAFE holder

TYPES:
1. SAFE with Valuation Cap Only
2. SAFE with Discount Only
3. SAFE with Valuation Cap + Discount
4. SAFE with MFN

WHEN TO USE:
Pre-seed / angel rounds ($50K-$500K)
When you want to avoid the complexity of a priced round
When you want to close quickly (days, not weeks)

WHEN NOT TO USE:
Rounds larger than $1M (consider a priced round)
When investors demand board seats or protective provisions
When you have multiple investors with different terms

CONVERSION EXAMPLE:
SAFE: $500K at $8M cap
Series A: $10M pre-money valuation
SAFE converts at: $8M cap (better than $10M for SAFE holder)
SAFE holder gets: $500K / $8M = 6.25% (vs. 5% without cap)
```

## Case Studies / 案例研究

### Case Study 1: Buffer — Transparent Fundraising

**Approach:**
- Buffer published their entire term sheet publicly
- Joel Gascoigne shared every term and the negotiation process
- This radical transparency attracted investors who valued openness

**Key terms:**
- $3.5M seed round at $15M pre-money valuation
- 1x non-participating preferred
- Broad-based weighted average anti-dilution
- Standard protective provisions

**Lesson:** Transparency in fundraising can be a competitive advantage. It attracts aligned investors and builds trust.

### Case Study 2: Clubhouse — High Valuation, Founder-Friendly

**Approach:**
- Clubhouse raised at a $4B valuation during peak hype
- Despite high valuation, negotiated strong founder protections
- Kept board control and standard economic terms

**Key terms:**
- 1x non-participating preferred (despite massive valuation)
- Founder-majority board
- Standard anti-dilution
- 4-year founder vesting with 1-year cliff

**Lesson:** High valuation doesn't mean you should accept bad terms. Economic and control terms are separate negotiations.

### Case Study 3: A Cautionary Tale — Participating Preferred Trap

**The situation:**
- Startup raised $5M seed with 2x participating preferred
- Company grew but was sold for $30M after 3 years

**The math:**
```
Without participating preferred:
  Investor: 20% of $30M = $6M
  Founders: 80% of $30M = $24M

With 2x participating preferred:
  Investor: 2x $5M = $10M first, THEN 20% of remaining $20M = $4M
  Investor total: $14M
  Founders: $16M

  Difference: Founders lost $8M due to participating preference
```

**Lesson:** Liquidation preferences matter enormously in exits that aren't unicorn-scale. Always negotiate for 1x non-participating.

## Pitfalls / 常见陷阱

### Pitfall 1: Not Using a Startup Lawyer / 没有创业律师

**Symptom:** Using a general business lawyer or, worse, no lawyer at all.

**Fix:** Use a lawyer who has done 50+ startup financings. They know market terms, common tricks, and can close the deal in days, not weeks. Budget $5K-15K for a seed round. It's worth every penny.

**Recommended firms:**
- Cooley, Wilson Sonsini, Fenwick & West, Gunderson Dettmer (US)
- Orrick, Goodwin Procter, Latham & Watkins (US)
- Local startup-specialized firms in your market

### Pitfall 2: Focusing Only on Valuation / 只关注估值

**Symptom:** "They offered the highest valuation so we'll go with them."

**Fix:** A $10M valuation with 2x participating preferred, a 25% option pool, and full ratchet anti-dilution is WORSE than an $8M valuation with clean terms. Always evaluate the full package.

### Pitfall 3: Ignoring the Option Pool Shuffle / 忽视期权池陷阱

**Symptom:** Investor requires a 20% option pool "for future hires" that comes out of the pre-money valuation.

**Fix:** Negotiate the pool size based on actual hiring plans. 10-15% is typical for seed. Show a specific hiring plan that justifies the pool size.

### Pitfall 4: Accepting Aggressive No-Shop Provisions / 接受过长的排他期

**Symptom:** 90-day no-shop period locks you out of talking to other investors.

**Fix:** 30 days is standard. 45 days is acceptable. Anything beyond 60 days is unreasonable. You need the ability to explore other options if negotiations fail.

### Pitfall 5: Not Understanding Down-Side Scenarios / 不理解下行场景

**Symptom:** You focus on the happy path (unicorn exit) and ignore what happens if the company sells for less than expected.

**Fix:** Model out scenarios with your lawyer:
- Best case: Company worth $100M+
- Base case: Company worth $10-30M
- Worst case: Company acqui-hired for $1-5M
- Failure: Company shuts down

### Pitfall 6: Negotiating Against Yourself / 自己和自己谈判

**Symptom:** Investor gives you a term sheet and you immediately start lowering your own expectations.

**Fix:** A term sheet means they want to invest. That's leverage. Respond with a counter on your 3-4 priority terms and let them respond. Don't preemptively concede.

## Resources / 资源

- [Venture Deals](https://www.amazon.com/Venture-Deals-Smarter-Lawyer-Capitalist/dp/1119594820) by Brad Feld — THE essential book on term sheets
- [Term Sheet Series](https://www.coleyip.com/) by Cooley GO
- [Series Seed Documents](https://www.seriesseed.com/) — Standard open-source term sheet templates
- [Y Combinator SAFE](https://www.ycombinator.com/documents/) — Standard SAFE documents
- [Cooley GO](https://www.cooleygo.com/) — Free startup legal resources
- [Carta](https://carta.com/) — Cap table management
- Related skill: [Pitch Deck](./pitch-deck.md)
- Related skill: [Investor Outreach](./investor-outreach.md)
