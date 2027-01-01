# Finance track syllabus (45 days)

The learner already knows the basics (compounding, EMIs, credit card mechanics, how money, inflation, interest rates, stock markets, mutual funds, insurance and taxes work; see lessons/008 to 014). Don't teach basics. Start each lesson at the level of someone who knows the terms and wants to understand how things really work.

## How every lesson works

- One real case per day: a real document, decision or event, India first.
- Questions before explanations. The learner answers first; the explanation covers why the right answer is right.
- At least one real-world event with its date, checked against a source, and the sources linked at the bottom.
- One harder question, a short checklist or takeaway, and 2 review questions from earlier finance days.
- Pictures and sliders over text. About 15 minutes. Plain words, no em dashes.
- Use only made-up numbers for worked examples and say so. No personal figures of any kind.
- Check every rate, rule and date at a source before using it. Rules change every year.

## Files

- Each day is `finance/NNN-slug.html`, one self-contained page, in the style of 001 and 002.
- On `index.html`, add the new day at the top of the Finance track section (`id="finance"`), which sits after `<!-- LESSONS:END -->`. Use `class="flesson"`, never `class="lesson"`, so the daily lesson counter ignores it. Update the "Days 1 to N of 45" label.
- Never put finance files in `lessons/` and never edit between the LESSONS markers.

## Done

1. The minimum due, plus placement check: `finance/001-minimum-due.html` (Supreme Court strikes down the 30% card interest cap, Dec 2024)
2. When a bank fails: `finance/002-bank-fails.html` (Yes Bank, March 2020; Supreme Court AT1 ruling, Oct 2026). Moved up from the industry block.

## Next, in this order

Your money decisions
3. Credit score internals: what bureaus see, and why enquiries and utilisation move it (skip the basics)
4. Personal loan, card EMI or BNPL: the true cost of each. Real case: RBI raises risk weights on unsecured loans, Nov 2023
5. Prepay a loan or invest? A break-even you can work out yourself
6. Floating home loans: how repo-linked resets stretch your tenure. Real case: the 2022 to 2023 rate hikes
7. Endowment, ULIP or term? Working out the real return (IRR)
8. Health insurance fine print: room rent caps, co-pay, proportionate deduction
9. Old vs new tax regime: finding your break-even. Real case: new regime becomes the default, Budget 2023
10. Capital gains: holding periods, harvesting and set-off
11. Reading a fund factsheet: every line on one real factsheet
12. Active funds vs index funds: what the data shows. Real case: SPIVA India scorecards
13. Debt funds and rate risk: duration, credit risk and liquidity. Real case: Franklin Templeton shuts six debt funds, April 2020
14. EPF, PPF and NPS: returns, lock-ins and tax side by side
15. Asset allocation: choosing a mix and rebalancing it. Real case: what different mixes did in the March 2020 crash
16. Traps: Ponzi schemes, tip groups and F&O losses. Real case: SEBI's studies of F&O trader losses

Markets with real data
17. How a trade settles: exchange, broker, clearing corporation, T+1
18. Reading an annual report: P&L, balance sheet and cash flow of a real listed company
19. Ratios that matter: ROE, ROCE, debt to equity, margins
20. Valuation: P/E, EV/EBITDA and a first DCF
21. Accounting red flags. Real case: Satyam, 2009
22. IPOs: pricing, anchor investors, listing day. Real case: LIC's IPO, 2022
23. Bonds: yield, price and duration
24. The yield curve and the RBI. Real case: repo hikes, 2022 to 2023
25. Futures and options: how they work and why most traders lose. Real case: SEBI's F&O rule changes, 2024
26. Short sellers and market integrity. Real case: Hindenburg and Adani, 2023
27. Foreign money, the rupee and oil
28. Crashes: 1992, 2008 and March 2020

How the industry makes money
29. A bank's P&L: NIM, CASA and bad loans in a real bank's results
30. Bank runs abroad. Real case: Silicon Valley Bank, March 2023
31. NBFCs: lending outside banks. Real case: IL&FS default, 2018, and DHFL
32. Card and UPI economics: MDR, interchange and who earns what
33. Payments regulation. Real case: RBI action on Paytm Payments Bank, 2024
34. Insurers: underwriting, float and combined ratio
35. Fund houses and brokers: how AMCs and discount brokers earn
36. Investment banking, PE and VC: who funds companies at each stage
37. Regulators at work: RBI, SEBI, IRDAI and PFRDA through real orders
38. Account Aggregator and digital lending rules
39. Crypto and the digital rupee: how India taxes and regulates them

AI in finance
40. Credit underwriting with ML: alternative data and the fairness problem
41. Fraud detection: imbalanced data, precision and real-time scoring
42. Algorithmic trading: how machines trade and what can go wrong
43. LLMs in banking: KYC, documents and support, and where they fail
44. Model risk: what regulators expect you to explain
45. Capstone: build a small tool that answers questions from a real annual report

If a placement score arrives (money, markets, industry, AI, each out of 3), skip or speed through blocks scored 3/3 and spend longer on blocks scored 0 or 1.
