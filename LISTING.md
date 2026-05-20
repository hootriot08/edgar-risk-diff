# ClawHub listing copy — edgar-risk-diff

## Slug
`edgar-risk-diff`

## Title (skill name field)
Edgar Risk Diff

## Tagline (≤140 chars, shown on tile)
Diff SEC 10-K Risk Factors between two filings for any US ticker. Surfaces new AI / cyber / geopolitics risks. No API key.

## Description (3 sentences — for the listing body)
What changed in this company's risk factors vs. last year? Edgar Risk Diff pulls the two most recent 10-Ks from SEC EDGAR for any US-listed ticker, slices out Item 1A (Risk Factors), and produces a structured diff with theme tags (AI/ML, cybersecurity, geopolitics, regulation, supply chain, climate, litigation, macro, workforce) and a churn percentage. Built for equity analysts, B-school students, and retail investors who need to spot meaningful disclosure changes in under a minute — not pay $1k/year for a terminal seat.

## Audience (one line)
Equity analysts, finance students, retail traders, and quant researchers who care about disclosure changes.

## What you'll get (bulleted, displayed under description)
- Churn percentage and added/removed/modified counts
- New themes auto-tagged (AI/ML, cyber, China, regulation, supply chain, …)
- Multi-ticker scan command for morning briefs
- (Premium) semantic novelty score that catches paraphrased risks the keyword diff misses
- Local-only — no API keys, no telemetry, no per-request cost

## Pricing
Free skill on ClawHub. Premium tier ($19 one-time) unlocks the `novelty` subcommand and priority email support.

Buy at: https://[YOUR-GUMROAD-OR-LEMONSQUEEZY-SLUG].gumroad.com/l/novelty
(operator: create this listing after publishing on ClawHub; replace placeholder in `scripts/risk_diff.py` `require_license` URL)

## Categories
finance, sec, research, analysis, quant

---

## X / Twitter post — paste from operator's account
Built a Claude skill that diffs any company's SEC 10-K Risk Factors year-over-year and tags new risks by theme (AI, cyber, China, supply chain, regulation, …).

Free. No API keys. Runs on EDGAR.

`openclaw skills install edgar-risk-diff`

AAPL 2024→2025: 90.5% churn, new themes were Litigation, Regulation, AI/ML. NVDA was [will fill]. TSLA was 80.9% churn, top new theme Supply chain.

[link to ClawHub listing]

---

## r/algotrading post
**Title:** I diff'd SEC 10-K Risk Factors across the Mag 7 — here's what changed, and the script's free

Hey — I'm a high school researcher who's been doing quant ML side projects. Got annoyed that the actually-interesting part of 10-Ks (Item 1A, Risk Factors) is where companies admit what they're newly worried about, and there's no free tool to diff it across filings.

So I built one. It's a Claude / OpenClaw skill: give it a ticker, it pulls the last two 10-Ks from EDGAR, slices out Item 1A, and produces:
- churn % (how much of the risk section changed)
- added / removed / modified paragraphs
- theme rollup (AI/ML, cyber, geopolitics, supply chain, regulation, climate, litigation, etc.)

Findings from a Mag 7 scan I ran tonight:
- [will fill from scan output]

Code is single-file Python + requests. No API keys, no telemetry, caches locally. Free on ClawHub.

Install: `openclaw skills install edgar-risk-diff`
Repo: [github link after pushing]

Not a sales pitch — there is a $19 premium tier for an embedding-based novelty score, but the diff itself is free and that's the most useful piece. Would love feedback on the theme dictionary; I'm sure I'm missing patterns that matter to actual analysts.

---

## r/learnmachinelearning post (different angle)
**Title:** Practical NLP project: I built a tool that diffs SEC 10-K risk sections year-over-year and tags new risks by theme

Wanted to share a small project that ended up being more useful than I expected.

Problem: equity analysts manually compare a company's 10-K Risk Factors section (Item 1A) to last year's filing to find what's newly disclosed. The signal is real — additions to Item 1A often precede formal guidance changes — but the work is tedious.

Approach (all local, no API):
1. Resolve ticker → CIK via SEC's public company-tickers JSON
2. Pull the filings list via the EDGAR submissions API
3. HTML strip + entity decode (the `&#160;` entity bit me — wrote about it [link])
4. Regex slice between "Item 1A. Risk Factors" and "Item 1B"/"Item 2"
5. Paragraph segmentation + matching: exact-key first, then SequenceMatcher fuzzy match
6. Keyword-dictionary theme tagging
7. Optional: hashed-bigram cosine for semantic novelty (no transformer needed)

The fuzzy paragraph matching was the most interesting part. Companies routinely rewrite the same risk in new language, and naive line-diff just shows the whole section as "changed." Greedy nearest-neighbor by similarity ratio gave me clean "modified" labels with a similarity number for free.

Code is up on ClawHub as a Claude skill — `openclaw skills install edgar-risk-diff`. Free. Source is one Python file (~350 lines).

Happy to talk through any of the design choices.
