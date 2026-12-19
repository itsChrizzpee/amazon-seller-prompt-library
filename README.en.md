# Amazon Seller Prompt Library

[Deutsche Version](README.md)

70 prompts in 7 areas: Margin calculator, Product optimization, Negotiation, Product research, Ads optimization, Saving money, Keyword tracking.

> **How to use them:** Copy the prompt, replace everything in [square brackets] with your numbers, paste your data below it. If something is missing, the prompt asks instead of guessing. The badges show which rule the prompt follows.

## Contents

- [Margin calculator](#margin-calculator)
- [Product optimization](#product-optimization)
- [Negotiation](#negotiation)
- [Product research](#product-research)
- [Ads optimization](#ads-optimization)
- [Saving money](#saving-money)
- [Keyword tracking](#keyword-tracking)
- [Rules](#rules)

## Legend (badges)

| Badge | Meaning |
|---|---|
| `basis` | State ACoS and price basis |
| `approval` | suggestion only, approval needed |
| `placeholder` | placeholders, no invented numbers |
| `expert` | expert question, no ruling |
| `data` | only your pasted data |
| `reviews` | Amazon review rules |
| `privacy` | anonymize customer data first |

## Margin calculator

### 1. Calculate break-even ACoS

**When:** Before every advertising decision

**Rules:** `State ACoS and price basis` · `placeholders, no invented numbers`

```text
You are an analyst for Amazon FBA margins. Calculate my break-even ACoS.
Inputs (if something is missing, ask instead of estimating):
- Selling price gross: [ ] €
- VAT rate: [ ] %
- Amazon referral fee per unit: [ ] €
- FBA / fulfillment fee per unit: [ ] €
- Cost of goods incl. freight and customs: [ ] €
- Other variable costs: [ ] €

Steps:
1. Calculate the net selling price.
2. Margin before advertising in € and as a % of the net price.
3. Break-even ACoS = the ad spend at which profit is exactly 0 €, as a share of revenue.
4. Show the break-even ACoS twice: on net revenue and on gross revenue. Label every number with its basis.
5. List all assumptions at the end.
```

### 2. VAT check of the net price

**When:** For every new product and when changing category

**Rules:** `expert question, no ruling` · `placeholders, no invented numbers`

```text
Check whether my net price was calculated correctly from the gross price.
Gross: [ ] € · Rate used in my calculation: [ ] %
Show the calculation: net = gross ÷ (1 + rate). Then the difference to my calculation in €.
You cannot make a final judgment on whether the rate is correct for [product type]. Instead, write 2 specific questions for my tax advisor.
```

### 3. Completeness check of the costs

**When:** When the margin looks "too good"

**Rules:** `placeholders, no invented numbers`

```text
Check which cost items might be missing from my margin calculator. Go through this list:
Subscription fee, storage fees (monthly and long-term), inbound shipping, returns (loss and disposal), packaging, customs duty and import VAT, advertising, reserves for complaints, payment fees.

Output as a table:
Item | in my calculation? (yes / no / unclear) | which number I need for it
```

### 4. Price scenarios

**When:** Before a price change or promotion

**Rules:** `placeholders, no invented numbers`

```text
Calculate five price scenarios for [product]: selling price gross -10 %, -5 %, current, +5 %, +10 %. Costs stay the same.
Table:
Price gross | Net | Margin € | Margin % | Break-even ACoS (state basis)

Add one row: the price at which the margin falls below my minimum margin of [ ] %.
```

### 5. Discount check for promotions

**When:** Before a coupon or lightning deal

**Rules:** `placeholders, no invented numbers`

```text
I am planning a promotion with [ ] % discount on a gross selling price of [ ] €.
Calculate:
1. Margin € and % after the discount (using the net price, show the calculation)
2. Break-even ACoS after the discount (state basis)
3. The highest discount level at which the margin does not fall below my limit of [ ] %

This is a calculation. Whether the promotion is allowed under Amazon's rules, I will check myself.
```

### 6. Factor returns into the margin

**When:** When the return rate rises

**Rules:** `placeholders, no invented numbers`

```text
My data:
- Return rate: [ ] %
- Cost per return (shipping, loss, disposal): [ ] €
- Resale rate of returned items: [ ] %

Calculate the effective margin per unit sold after returns. Show how the break-even ACoS shifts as a result (state basis). Name every assumption I need to confirm.
```

### 7. Landed cost for imports

**When:** When buying from Asia or another non-EU country

**Rules:** `expert question, no ruling` · `placeholders, no invented numbers`

```text
Calculate the landed cost per unit for [product].
Inputs:
- Purchase price per unit: [ ] €
- Total freight cost: [ ] €
- Number of units: [ ]
- Customs duty rate per tariff: [ ] %
- Import VAT: [ ] %
- Additional costs (customs clearance, transport to the warehouse): [ ] €

Order: customs value (goods value + freight up to the EU border) → customs duty → import VAT on customs value + duty. Show every step.
You check the duty rate in the official customs tariff. You do not take it over unchecked.
```

### 8. Break-even units with fixed costs

**When:** Before an order or ad budget

**Rules:** `placeholders, no invented numbers`

```text
My numbers:
- Fixed costs per month (tool subscriptions, fixed storage costs): [ ] €
- Margin before advertising per unit: [ ] €
- Planned ad budget per month: [ ] €

Calculate:
1. Units per month at which the fixed costs are covered without advertising.
2. Units per month with the planned ad budget.
3. The revenue required for this (gross and net).
```

### 9. Plausibility check of my calculation

**When:** Before you base decisions on it

**Rules:** `placeholders, no invented numbers`

```text
Check my calculation for typical mistakes before I base decisions on it. My inputs: [paste]
Checklist, per item "ok" or "check" with one sentence of reasoning:
- Net and gross mixed up?
- Fee calculated on the wrong basis?
- Ad costs counted twice?
- Cost of goods per unit or per carton?
- Weight and dimensions match the stated shipping class?
```

### 10. Margin calculation explained simply

**When:** When you want to explain it to a team member or beginner

**Rules:** `placeholders, no invented numbers`

```text
Explain my margin calculation to a beginner in five steps.
Each step: one sentence plus one number from my calculation: [paste]
No technical terms without an explanation. At the end: ask me which step is still unclear.
```

## Product optimization

### 1. Improve the title

**When:** With weak visibility or a low click-through rate

**Rules:** `placeholders, no invented numbers` · `only your pasted data`

```text
Improve the title of my product.
- Current title: [ ]
- Keyword list from my tool export: [paste]
- Product features I can prove: [ ]
- Character limit per Amazon's category rules: [ ] (please check yourself)

Deliver 3 title suggestions: readable first, then keywords. Do not invent features that are not in my information. State the character count for each title.
```

### 2. Bullet points from customer reviews

**When:** When the listing does not match customer language

**Rules:** `anonymize customer data first` · `only your pasted data` · `Amazon review rules`

```text
Here are [number] customer reviews, text only, anonymized:
[paste]

Find the five topics customers praise most often and the three they criticize most often.
Turn them into 5 bullet points: benefit first, feature second. Only statements that appear in the reviews.
```

### 3. Cluster the reasons for returns

**When:** Monthly, when the return rate rises

**Rules:** `anonymize customer data first` · `placeholders, no invented numbers`

```text
Here is my returns export (reason as free text, quantity, SKU):
[paste]

1. Group the reasons into at most 6 clusters.
2. Assign each cluster to a cause: listing (wrong expectation), product (quality, fit) or shipping.
3. For listing reasons: which sentence or image would prevent this?
4. Prioritize by quantity × cost per return [ ] €.
```

### 4. Analyze 1–3-star reviews

**When:** Once a month

**Rules:** `anonymize customer data first` · `Amazon review rules`

```text
Analyze the 1–3-star reviews:
[paste, anonymized]

Output:
- Recurring problems with approximate frequency
- Which of them I can change in the product, packaging or instructions
- Which I only need to explain more clearly in the listing

No suggestions to have reviews removed or to persuade customers to change them.
```

### 5. FAQ draft

**When:** Before launch or after new customer questions

**Rules:** `placeholders, no invented numbers`

```text
Create 15 questions buyers are likely to ask before purchasing. The only basis is this product data:
[paste]

Answer each question only with facts from my information. If an answer needs data I have not provided, write "Please add: ..." instead of guessing.
```

### 6. Image brief

**When:** Before the photo shoot or a graphics order

**Rules:** `expert question, no ruling`

```text
Create an image brief for [product] with 7 image slots: main image, benefit image 1–3, dimensions, scope of delivery, use.
Per slot:
- Message in one sentence
- Overlay text (at most [ ] words)
- Background and setting
- Props

The main image must meet Amazon's current image guidelines for the category. Check this against the guidelines themselves.
```

### 7. A+ Content modules

**When:** When the brand page is missing or weak

**Rules:** `placeholders, no invented numbers`

```text
Write copy for four A+ Content modules for [product]:
1. Problem and solution
2. Features with dimensions
3. Comparison to [alternative], without naming other brands
4. Use in three steps

Use only information from: [paste]
Short sentences, at most [ ] characters per module.
```

### 8. Find keyword gaps in the listing

**When:** After a keyword export

**Rules:** `placeholders, no invented numbers` · `only your pasted data`

```text
Compare title, bullets and description:
[paste]
with my keyword list:
[paste]

Show:
- Relevant keywords that are missing
- Keywords that appear twice without adding value
- Keywords that do not fit the product

No keyword stuffing: each term only where it makes a sentence better.
```

### 9. Review variants

**When:** When variants tie up stock or scatter reviews

**Rules:** `suggestion only, approval needed`

```text
Review the variants of [product]:
[list: color, size, sales, reviews, stock]

Recommend per variant: keep, merge or phase out. Justify each with the numbers.
Suggestions only. I decide what gets implemented.
```

### 10. Own listing against three competitors

**When:** Before a listing revision

**Rules:** `only your pasted data`

```text
Compare my listing:
[paste]
with three listings I pasted below:
[paste]

Use only the pasted texts. Nothing from the web.
Output: table with title, number of images, bullets, price, number of reviews (provided by me). Mark where I clearly lag behind and name the 3 easiest improvements.
```

## Negotiation

### 1. Prepare a price negotiation

**When:** Before the call or video call with the supplier

**Rules:** `placeholders, no invented numbers`

```text
Prepare me for a price negotiation with my supplier.
- Offer: [ ] € per unit at [ ] units
- My target: [ ] €
- My walk-away price (from my margin calculation): [ ] €
- What I can offer: [e.g. order quantity, prepayment, long-term commitment]

Create:
1. Target and fallback price
2. Three arguments with evidence
3. Three counter-questions from the supplier with my answers
4. Concessions only in exchange for something in return

I never tell the supplier my walk-away price.
```

### 2. Price inquiry by email (English)

**When:** For suppliers in China or Asia

**Rules:** `placeholders, no invented numbers`

```text
Write a polite price inquiry in English to a supplier for [product].
Content:
- Reference to my inquiry of [date]
- Quantity: [ ] units
- Target price per unit: [ ] (EXW or FOB, please specify)
- Ask about tiered pricing for [ ] and [ ] units
- Ask about sample cost and lead time

Tone: professional and friendly. At most 120 words.
No promises of future large orders that I have not made.
```

### 3. Weighing the MOQ

**When:** When the supplier demands a high minimum order

**Rules:** `placeholders, no invented numbers`

```text
My supplier requires a minimum order quantity (MOQ) of [ ] units at [ ] € per unit. I want to order [ ] units.

Calculate for three scenarios:
- Unit price that would be needed at my quantity
- Capital tied up in €
- Storage costs over [ ] months
- Impact on my margin (state basis)

Table with three scenarios. Recommend one negotiation demand.
```

### 4. Negotiate a sample order

**When:** Before the first large order

**Rules:** `placeholders, no invented numbers`

```text
Negotiate samples for [product]:
- Sample cost: [ ] €
- Shipping cost: [ ] €
- My wish: sample costs are credited against the main order

Write me:
1. One demand
2. One offer I can make
3. A checklist for the sample: dimensions, material, packaging, function
```

### 5. Review payment terms

**When:** When the supplier demands a high prepayment

**Rules:** `expert question, no ruling` · `placeholders, no invented numbers`

```text
The supplier demands [ ] % deposit and [ ] % before shipment.
Create:
1. A proposal for a more balanced payment model
2. A list of safeguard options (e.g. payment protection through the bank, quality inspection before shipment)
3. Five questions I must clarify before paying

This is not legal advice. I have contract drafts reviewed by professionals before signing.
```

### 6. Compare logistics quotes

**When:** With new shipping providers

**Rules:** `placeholders, no invented numbers`

```text
Compare these quotes for [route / quantity]:
[paste]

Table with: total cost incl. all extra items (customs clearance, warehouse receiving, fuel surcharge, minimum quantity), delivery time, liability, notice period.
Mark items that appear only in the small print. List the questions I must ask each provider.
```

### 7. Role play: tough supplier

**When:** For practice before real conversations

**Rules:** `placeholders, no invented numbers`

```text
Play my supplier in a negotiation. You are tough but fair, and you always bring up new objections.
I start with: [my offer]

After each round: two sentences of feedback (what went well, what I can do better).
After 6 rounds: an evaluation and a suggestion for my best closing statement.
My goal: [price].
```

### 8. Evaluate an agency fee

**When:** With ads or listing agencies

**Rules:** `State ACoS and price basis` · `placeholders, no invented numbers`

```text
I am negotiating with an agency. Offer: [fixed price / percentage of revenue / percentage of profit].
Calculate three scenarios (revenue low, medium, high) with my margin of [ ] % (state basis):
- What I pay the agency
- How that affects my margin

Suggest a contract structure that keeps my risk limited, even with weak results.
```

### 9. Renegotiate logistics terms

**When:** When the parcel volume has grown

**Rules:** `placeholders, no invented numbers`

```text
I want to renegotiate the costs with my logistics provider.
- Current cost per parcel: [ ] €
- Volume: [ ] parcels per month
- Return rate: [ ] %

Create:
1. A target price
2. Arguments based on my volume
3. A counter-offer with volume tiers or a minimum amount
4. The question of which additional fees they must disclose first
```

### 10. Fee discrepancy to Amazon support

**When:** When a settlement does not add up

**Rules:** `expert question, no ruling`

```text
Write a factual message to Amazon Seller Support about a discrepancy in the settlement.
Facts:
- Settlement ID: [ ]
- Period: [ ]
- Expected fee: [ ] €
- Charged fee: [ ] €
- Evidence: [list]

No accusations, only facts and a request for review and, if necessary, correction. End with the specific question of which fee should be reviewed.
I review and send the message myself.
```

## Product research

### 1. Score product ideas

**When:** When you evaluate several ideas in parallel

**Rules:** `placeholders, no invented numbers` · `only your pasted data`

```text
Evaluate these product ideas: [list]
Criteria and weighting (suggestion, please adjust):
- Margin before advertising (30 %)
- Competition density (20 %)
- Weight, size, shipping costs (15 %)
- Seasonality (10 %)
- Sourcing risk and certificates (15 %)
- Review quality of competitors (10 %)

Per idea: 1–5 points per criterion with reasoning from my data: [paste]
If a data value is missing, write "open" instead of estimating.
```

### 2. Minimum margin filter

**When:** With a long list of candidates

**Rules:** `State ACoS and price basis` · `placeholders, no invented numbers` · `only your pasted data`

```text
Filter my candidate list:
[paste: product, selling price gross, fees, cost of goods]
Minimum margin before advertising: [ ] % (basis: net)

Output in three groups:
- Above the limit
- Just below (up to [3] percentage points)
- Far below

No assumptions about fees that are not in the list.
```

### 3. Assess competition density

**When:** Before deciding on a niche

**Rules:** `placeholders, no invented numbers`

```text
Assess the competition density for [keyword / product] with this data:
- Number of relevant offers: [ ]
- Share of top-10 offers with more than [ ] reviews: [ ] %
- Number of brands: [ ]
- Price range: [ ] to [ ] €

Result: low, medium or high, with reasoning.
Which assumption carries the greatest uncertainty? Which additional data should I get?
```

### 4. Check season and trend

**When:** Before a first order

**Rules:** `placeholders, no invented numbers` · `only your pasted data`

```text
Analyze seasonality and trend for [product] based on this export: [paste trend or history data]

Output:
- Peaks and lows per month
- By when the stock must arrive before the season starts (supplier lead time [ ] weeks + transport [ ] weeks)
- Whether the trend looks stable or like a one-off wave
```

### 5. Compliance checklist

**When:** Before launching in Germany or the EU

**Rules:** `expert question, no ruling`

```text
Create a checklist for [product, category] for sale in Germany and the EU.
Check for each whether it applies:
- CE marking
- Batteries (battery law, registration requirement)
- Packaging register (VerpackG)
- Rules for food or cosmetics
- Safety data sheet
- General product safety

Per item: the question I address to the responsible authority or the seller documentation. No binding statements.
```

### 6. Supplier scoring matrix

**When:** On Alibaba or other platforms

**Rules:** `placeholders, no invented numbers`

```text
Create a scoring matrix for suppliers of [product].
Criteria: type of business (manufacturer or trader), certificates, sample quality, response time, minimum order quantity, documentation (data sheet, test reports).

Per supplier: 1–5 points per criterion, reasoning and red flags.
Also: 5 questions I ask every supplier before samples.
```

### 7. Product gaps from competitors' reviews

**When:** For a better version of a competing product

**Rules:** `anonymize customer data first` · `only your pasted data` · `Amazon review rules`

```text
Analyze the 1–3-star reviews of [number] competing products:
[paste, anonymized]

Output as a table:
Problem | how often mentioned | possible product improvement | feasibility (low / medium / high)

Do not take over any user data. Topics only, not people.
```

### 8. Check shipping class and weight

**When:** Before the product decision and packaging planning

**Rules:** `expert question, no ruling` · `placeholders, no invented numbers`

```text
Estimate the shipping cost situation for [product]:
- Dimensions: [L × W × H cm]
- Weight: [ ] g
- Selling price gross: [ ] €

Show which size and weight class it falls into under Amazon's rules. Please confirm the fee yourself on the current fee pages.
What would a packaging change to [ ] cm achieve? The result is a hypothesis, not a binding fee.
```

### 9. Go/no-go memo

**When:** Before you spend money on the first order

**Rules:** `placeholders, no invented numbers`

```text
Write a go/no-go memo for [product], one page at most.
Sections:
1. Idea in one sentence
2. Numbers: margin, break-even ACoS (state basis), capital needed for the first order
3. Biggest unknown
4. Kill criteria with numbers: when I stop
5. Test budget and test duration

Recommendation only from my information. If data is missing, name "postpone the decision" as an option.
```

### 10. Spec sheet for suppliers

**When:** For the first inquiry or a quote

**Rules:** `placeholders, no invented numbers`

```text
From my information, create a product spec sheet for a supplier inquiry:
Dimensions, material, weight, colors, packaging, logo requests, certificates, quantity, target price.
Mark missing items with [MISSING].
Format: a table I can copy into an email.
My information: [paste]
```

## Ads optimization

### 1. Weekly report (Monday)

**When:** Every Monday for the last 7 days

**Rules:** `State ACoS and price basis` · `suggestion only, approval needed`

```text
Create my ads weekly report for the last 7 days (Mon to Sun) from this export:
[campaign, search term or placement, spend, sales, clicks, impressions, orders]

Basis: ACoS in both variants, gross and net, until the basis question is settled. Label every number with its basis and time window.
Output:
1. Top 3 winners with numbers
2. Top 3 losers with numbers
3. Suggestions with reasoning
4. Open questions

Do not carry out any change. Suggestions only, for my approval.
```

### 2. Sort search terms

**When:** After the search term report

**Rules:** `State ACoS and price basis` · `suggestion only, approval needed`

```text
Sort these search terms into four groups: add as negative (suggestion), lower bid, keep bid, scale up.
[paste export]

Per term one sentence of reasoning with a number (clicks, spend, orders, ACoS with basis).
Minimum clicks for a decision: [ ]. Below that: "not enough data".
```

### 3. Suggest negative keywords

**When:** When spend runs without orders

**Rules:** `suggestion only, approval needed` · `State ACoS and price basis`

```text
Create negative keyword suggestions from this search term report:
[paste]

Only terms that clearly do not fit the product or have [ ] clicks without an order.
Format: term | match type (negative exact or phrase) | reasoning | clicks | spend

Do not create any of them. I do that after approval.
```

### 4. Bid suggestions at break-even

**When:** When the target ACoS is not reached

**Rules:** `State ACoS and price basis` · `suggestion only, approval needed` · `placeholders, no invented numbers`

```text
Suggest bid adjustments for these keywords.
Basis: break-even ACoS of [ ] % (basis: [net or gross]) and target ACoS of [ ] % (same basis).
Draft rules:
- Lower the bid if ACoS is above target and enough data is available
- Keep the bid if ACoS is between target and break-even
- Never bid above break-even

Per keyword: suggestion, reasoning and the number it is based on. Compare only values with the same basis. You change nothing.
Keywords: [paste]
```

### 5. Daily alert check

**When:** Daily, only when something deviates

**Rules:** `State ACoS and price basis`

```text
Check this daily data for deviations only:
[paste]

Check:
- Daily spend above [ ] times the 7-day average
- Budget used up before [ ] o'clock
- Sales of 0 on campaigns that had orders the previous week

Output only hits, with numbers. If there are none: "no alerts". You change nothing.
```

### 6. Compare placements

**When:** When Top of Search performs differently from the rest

**Rules:** `State ACoS and price basis`

```text
Compare the placements of my campaign (Top of Search, product pages, rest):
[paste export]

Output per placement: ACoS (state basis), clicks, orders.
Suggestion for bid adjustments with reasoning. Say explicitly if the data basis is too thin.
```

### 7. Review campaign structure

**When:** When campaigns take clicks from each other

**Rules:** `suggestion only, approval needed`

```text
Review the structure of my campaigns:
[list: name, type (automatic or manual), match types, budget, bidding strategy]

Recommend where campaigns should be merged, separated or paused. Justify with my goal (break-even, enough learning data).
Suggestions only.
```

### 8. Creative test plan

**When:** Before you test two ads against each other

**Rules:** `placeholders, no invented numbers`

```text
Draft a test plan for two ad creatives (A: [ ], B: [ ]) for [product].
Include:
- Hypothesis in one sentence
- Metric (e.g. CTR or ACoS, with basis)
- Test duration and minimum impressions per variant
- Stop rule
- What I decide after the test

Do not invent results. Without data, only the plan. No changes to campaigns.
```

### 9. Explain ACoS and TACoS

**When:** When the metrics get mixed up

**Rules:** `State ACoS and price basis`

```text
Explain ACoS and TACoS simply, using my numbers:
- Ad spend: [ ] €
- Sales from advertising: [ ] €
- Total sales: [ ] €
- Period: [ ]

Calculate both. State the basis and the time window.
Say which metric I should use for which decision and why the two answer different questions.
No changes to campaigns.
```

### 10. Approval message for Slack

**When:** After the weekly report, before every change

**Rules:** `suggestion only, approval needed` · `State ACoS and price basis`

```text
Write an approval message for Slack. One line per suggestion:
Action | campaign or keyword | reason in one sentence | expected effect | risk | basis (gross or net, time window)

At the end: "Approval needed: yes / no" per line.
I confirm each action individually. Do not implement anything.
```

## Saving money

### 1. Settlement fee audit

**When:** Every two weeks at the settlement

**Rules:** `only your pasted data` · `expert question, no ruling`

```text
Check these settlement lines for unexpected or duplicate fees:
[paste]

Group: referral fees, FBA fees, storage, advertising, refunds, other.
Output:
- Anomalies with amount and line
- For each anomaly, one factual question for Amazon support

No conclusions about intent. Only what the numbers show.
```

### 2. Subscription and tool check

**When:** Once a quarter

**Rules:** `suggestion only, approval needed`

```text
List my subscriptions and tools:
[name | cost per month | benefit in one sentence | last use]

Recommend per entry: keep, review or cancel.
Calculate the annual cost and the share of monthly revenue [ ] €.
I decide. You cancel nothing.
```

### 3. Analyze storage costs

**When:** When storage fees rise

**Rules:** `suggestion only, approval needed`

```text
Analyze my storage costs:
[export: SKU, stock, days in storage, fees, sales rate]

Output:
- SKUs with high storage fees or at risk of long-term storage
- Stock coverage in days (stock ÷ daily sales)
- Options per SKU: sell off, remove or dispose (as options, not as orders)
```

### 4. Compare shipping options

**When:** Before switching the shipping route

**Rules:** `placeholders, no invented numbers`

```text
Compare these shipping options for [product]:
- Parcel weight: [ ] kg
- Dimensions: [ ]
- Destination: [ ]
[paste quotes]

Table: total cost per parcel, delivery time, tracking, liability, minimum volume.
Calculate the effect on the margin in €.
```

### 5. Reduce return costs

**When:** When the return rate is above your limit

**Rules:** `placeholders, no invented numbers`

```text
My return rate is [ ] %, cost per return [ ] €, returns per month [ ].
Name 8 levers, sorted by expected effect and effort: listing expectations, size chart, packaging, product quality, returns handling.
Per lever: approximate savings in € per month, with the calculation.
```

### 6. Optimize packaging and weight

**When:** When shipping costs are too high

**Rules:** `expert question, no ruling` · `placeholders, no invented numbers`

```text
Analyze my packaging:
[dimensions, weight, material, filler]

Find savings in weight or size class without reducing product protection.
List variants with cost and risk of damage.
I check the obligations under the packaging law with a specialist. This is not a ruling.
```

### 7. Questions for the tax advisor

**When:** Before the quarterly meeting

**Rules:** `expert question, no ruling`

```text
Prepare a list of questions for my tax advisor.
Topics: [e.g. VAT on sales from non-EU countries, import VAT, operating expenses, stock in another EU country]

Ask questions, do not give answers. Per question: which document I bring.
No tax advice from you.
```

### 8. Find ad spend without return

**When:** Monthly or when ACoS rises

**Rules:** `State ACoS and price basis` · `suggestion only, approval needed` · `only your pasted data`

```text
Find ad spend that brings no sales.
Data: [export: campaign or keyword, spend, sales, orders, period]

Output:
- Total spend without an order in the period
- Top 10 causes
- Per cause one suggestion (review, lower or add as negative) as a list for approval

No changes.
```

### 9. Stock coverage and tied-up capital

**When:** Before a reorder

**Rules:** `placeholders, no invented numbers`

```text
Calculate for [SKUs]:
- Stock coverage in days (stock ÷ daily sales)
- Tied-up capital in € (stock × purchase price)
- Cost of capital at [ ] % interest per year

Recommend a reorder quantity at which the stock lasts no longer than [ ] days, plus safety stock for a lead time of [ ] weeks.
```

### 10. Monthly cost check

**When:** At month end

**Rules:** `placeholders, no invented numbers`

```text
Create a template for my monthly cost check.
Items: fixed costs, variable costs, fees, advertising, storage, shipping, returns, bank and payment.
Per item: current amount, previous month's amount, deviation in €, open question for me.
Do not invent numbers. Leave the fields empty where I have given nothing.
```

## Keyword tracking

### 1. Build a tracking list

**When:** At the start for every ASIN

**Rules:** `placeholders, no invented numbers`

```text
Build a keyword tracking list for ASIN [ ].
Input: keyword list with a search volume hint: [paste]
Current listing position per keyword: [paste]

Output as a table:
Keyword | priority (1–3) | target field (title, bullets, backend) | tracking frequency

At most 30 keywords with priority 1. Reasoning in one sentence per keyword.
```

### 2. Evaluate ranking changes

**When:** Weekly

**Rules:** `placeholders, no invented numbers`

```text
Here is my ranking export for the last 14 days:
[keyword, position per day]

1. All keywords with a loss of more than [ ] positions in 7 days
2. All keywords with a gain
3. For every major loss: questions to check possible causes (price, stock, reviews, ads change, competition)

I have no data on causes. Phrase causes as questions I can check.
```

### 3. Cluster keywords by search intent

**When:** When the list gets unwieldy

**Rules:** `placeholders, no invented numbers` · `only your pasted data`

```text
Group these keywords by search intent:
[paste]

Clusters: purchase (e.g. buy, cheap), comparison, problem and solution, information, brand.
Per cluster: count, top keywords, which listing element it should strengthen.
Do not invent keywords.
```

### 4. Keyword gap to a competitor

**When:** Before a listing revision

**Rules:** `only your pasted data`

```text
Compare my rankings:
[list]
with a competitor's list that I pasted below:
[list]

Show:
- Keywords where the competitor is ahead and I am missing
- Keywords where I am ahead
- 5 gaps with the best ratio of relevance to feasibility

Work only with the pasted data.
```

### 5. Map keywords to the listing

**When:** Before writing the copy

**Rules:** `placeholders, no invented numbers`

```text
Assign these keywords to the listing fields:
[paste]
Fields: title, bullets 1 to 5, description, backend search terms.

Rules: each keyword once, in the most sensible place. No stuffing. The title stays readable.
Output: table, plus a list of the keywords that no longer fit into the listing.
```

### 6. Define alert rules

**When:** Set up once, then refine

**Rules:** `placeholders, no invented numbers`

```text
Define 6 alert rules for my keyword tracking. Format:
"If [keyword] drops by more than [ ] positions within [period], then check: [ ]"

Topics: ranking loss, dropping out of the top 3, new competition, stock risk, price deviation, loss of reviews.
Every threshold as a placeholder.
```

### 7. Create long-tail variants

**When:** When seed keywords are too general

**Rules:** `placeholders, no invented numbers`

```text
Create 30 long-tail variants from this seed keyword: [ ]
My product features that I can prove: [ ]

Mark per variant which feature it matches. No variants that do not describe the product.
Sort by relevance, not by estimated volume.
```

### 8. Seasonal calendar for keywords

**When:** Plan once a year

**Rules:** `placeholders, no invented numbers`

```text
Create a keyword seasonal calendar for [product] for the next 12 months.
Input: my sales data [paste], trend export [paste].
Per month: which keywords need to be prepared, supplier lead time [ ] weeks, ads start.
If prior-year data is missing, mark the month as "open".
```

### 9. Put search volume in context

**When:** Before you adopt numbers from a tool

**Rules:** `placeholders, no invented numbers`

```text
I have search volume from [tool] for these keywords: [paste]. As of: [date], period: [ ].

Explain:
- How reliable these numbers are
- Which numbers are estimates
- How I cross-check them with my own sales and click numbers

Do not invent any number of your own.
```

### 10. Keyword monthly report

**When:** At month end

**Rules:** `placeholders, no invented numbers`

```text
Create my keyword monthly report from this data:
[keyword, position at start of month, position at end of month, search volume hint]

KPIs:
- Number of keywords in the top 10 (before and after)
- Number in the top 3
- Gained and lost
- Biggest winner and biggest loser

Three actions for next month, each with reasoning and a way to measure success.
```

## Rules

**No invented numbers**  
Fees, thresholds and benchmarks appear as [placeholders] or come from you. No generic benchmarks (such as “ROAS above 4”) are included.

**ACoS always with a basis**  
Every ACoS or margin figure states net or gross and the time window. The break-even ACoS follows this definition: the ad spend at which profit is exactly 0 €. Whether Amazon calculates on gross or net is an open question. That is why the prompts show both variants.

**Ads as suggestions only**  
No ads prompt changes anything. Every action needs its own approval, as your ads workflow intends.

**No scraping prompts**  
Competitor and product data only as far as you paste or export it. No prompt asks for Amazon pages to be fetched or works around access restrictions.

**Reviews under Amazon's rules**  
No requests for positive reviews, no incentives, no attempts to have reviews removed. Customer communication stays factual.

**Taxes, customs, law, product safety**  
The prompts deliver checklists and questions, not binding rulings. One open example is the VAT rate for tea products (7 % or 19 %). Your tax advisor settles that.

**No financial or investment advice**  
The prompts cover business costs and advertising. No recommendation on investments.

**No credentials, anonymize customer data**  
No prompt asks for passwords, API keys or account data. Please remove names and addresses from review and returns lists beforehand.

**No statements about N42 features**  
The prompts say “your margin calculator” and do not describe any features of the N42 MCP.

**Language and market**  
English, informal “you”. The prompts are written for sellers in Germany and the EU (euros, VAT, German packaging law). The price inquiry prompt produces an email in English for suppliers abroad.

**Neutral wording**  
No gendered pronouns are used for the reader or the author, because none are specified.

## Share

If the prompts help you and you are happy with them, feel free to share them and tag **@listingschmiede**. We would love that. 🙂

## License

This work is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.en) (CC BY 4.0). You may use, share and adapt it, including commercially, as long as you credit the author: **CKnauz**.
