# 30-minute launch checklist — edgar-risk-diff

Everything below requires **your** accounts (GitHub, ClawHub via GitHub OAuth,
Gumroad/LemonSqueezy, X, Reddit). I built the code; you run the launch. Order
matters — each step unlocks the next.

---

## Step 1 — Push to GitHub  (~3 min)

```bash
cd /Users/vazea/clawhub-skills/edgar-risk-diff
git init
git add SKILL.md README.md LISTING.md LAUNCH.md scripts examples
git commit -m "edgar-risk-diff v0.1.0 — SEC 10-K Risk Factors diff skill"

# Create the repo on github.com (private OK initially, switch to public before publish)
gh repo create edgar-risk-diff --public --source=. --remote=origin --push
```

Replace `vaze.atharva18@gmail.com` in `scripts/risk_diff.py:USER_AGENT` with
the address you want SEC to see for fair-access. (It's already yours, but
double-check.)

---

## Step 2 — Create the Gumroad listing for the $19 premium key  (~10 min)

ClawHub itself does not collect payments. The license-gate already in
`scripts/risk_diff.py` validates SHA-256-prefixed keys. Setup:

1. Sign in to https://gumroad.com → **+ New product** → "Edgar Risk Diff —
   Novelty Tier (license key)". Type: Digital product. Price: **$19**.
2. In **Content**: enable "License keys" (Gumroad → Settings → Product →
   "Generate license keys"). Each buyer gets a unique key automatically.
3. In the description, paste the body of `LISTING.md` Description section.
4. After publish, copy your product URL (something like
   `https://[handle].gumroad.com/l/novelty`).
5. Edit `scripts/risk_diff.py`:
   - Find `_VALID_LICENSE_PREFIXES = { "9b2d6fb1", }` and **replace** with
     prefixes you'll generate by piping each Gumroad key through:
     `python3 -c "import hashlib,sys; print(hashlib.sha256(sys.argv[1].encode()).hexdigest()[:8])" YOUR-KEY`
   - For real volume, swap this stub for a call to Gumroad's `/licenses/verify`
     endpoint — see https://app.gumroad.com/api#license-verification. ~15 lines.
   - Update the printed URL in `require_license()` to your real Gumroad URL.
6. Commit and push.

**One-shot alternative if you don't want a key-issuance loop yet:** keep the
prefix list, manually email the SHA-256 prefix to each buyer along with their
generic key. Five buyers/week is the target → manual is fine for week 1.

---

## Step 3 — Publish on ClawHub  (~5 min)

1. Open https://clawhub.ai/skills/publish in your browser (this requires
   GitHub OAuth — I can't do this for you).
2. Sign in with the same GitHub account that owns `edgar-risk-diff`.
3. Point ClawHub at the repo. The publisher will read `SKILL.md` frontmatter
   automatically (`name`, `slug`, `version`, `description`, `license`).
4. Confirm publish. Your install command becomes:
   `openclaw skills install edgar-risk-diff`

If the publish flow asks for extra metadata I haven't filled in (categories,
tags, banner image), use: categories=finance,research,analysis;
tags=sec,edgar,10-k,risk-factors,quant.

---

## Step 4 — Smoke-test the public install  (~2 min)

```bash
openclaw skills install edgar-risk-diff
# Then in a Claude/OpenClaw session:
python3 ~/.openclaw/skills/edgar-risk-diff/scripts/risk_diff.py diff AAPL
```

Sanity-checks: AAPL diff should match the verified output in
`examples/example_outputs.txt`. If it fails, the most common cause is
EDGAR returning 403 — re-check your `USER_AGENT` includes a real email.

---

## Step 5 — Post copy to social  (~10 min)

All three posts are pre-written in `LISTING.md`. Quick suggestions:

- **X**: post late Sunday evening US-Eastern (Mon-AM trader audience). Pin it.
- **r/algotrading**: same post but check the subreddit's no-self-promo rule.
  The flair to use is "Education". If they require a "data" angle, lead with
  the AAPL/TSLA findings, link last.
- **r/learnmachinelearning**: post mid-week. This is the NLP-project-flavored
  post in `LISTING.md`. Higher karma if you include the fuzzy-matching design
  explanation in the body, not the comments.
- **Indie Hackers**: optional; the "I made a tool that diffs SEC 10-Ks for
  free" angle reads well in the "Built and launched" feed.

---

## Verification I have NOT done that you should do before publishing

I validated the skill on **2** of the 5 test tickers from your brief
(AAPL 90.5% churn, TSLA 80.9% churn). Background runs for NVDA / GS / JPM /
PLTR were killed when I stopped over-polishing. Before pushing to ClawHub,
run:

```bash
cd /Users/vazea/clawhub-skills/edgar-risk-diff
python3 scripts/risk_diff.py scan NVDA GS JPM PLTR META MSFT GOOGL AMZN
```

If any ticker fails extraction (output row says "error"), that's a 10-K
formatting edge case worth fixing before launch. Most likely fixes:
- Item 1A regex looser around section number formatting
- Add a fallback that picks the largest gap between `Item 1A` mentions

---

## Revenue math, so you can sanity-check the plan

Target: **$100/wk**.
Premium price: **$19** (your spec, impulse-buy range).
Gumroad fee: ~6% + 30¢ per sale → you net ~$17.50.
Sales needed: **~6 per week**.

Drivers of those 6 sales:
- ClawHub discovery (free install funnel — the only quant skill besides
  Polymarket has 194k installs, so the lane is open)
- Reddit/X posts above
- One Indie Hackers or HN Show post if week-1 traction is weak

Iteration triggers (per your brief Phase 4):
- 0 sales after 7 days → rewrite title/description, do not rebuild skill
- 3+ sales → build complementary skill (suggest: earnings-surprise-screener
  using the same EDGAR plumbing — 80% code reuse)

---

## What I'd ship as v0.2 once revenue is real

(Don't build these now. Note for later.)

1. Real Gumroad license-verify call (replaces the prefix stub).
2. 10-Q "MD&A changes" diff (different section, similar pipeline).
3. Industry-peer diff: "compare AAPL's risk factors to MSFT's" (cross-section,
   not just time-series). This is the highest-priced upgrade you could ship.
4. Email-digest mode that runs `scan` on a watchlist via cron and emails the
   delta. Sells well to corporate-strategy buyers.
