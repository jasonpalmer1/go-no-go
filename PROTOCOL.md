# Go/No-Go Viability Protocol

A reference protocol for evaluating product/project ideas before sinking build time.
The [workflow script](go-no-go.js) is the fast, parallel, schema-enforced implementation;
this document is the protocol itself, usable as plain instructions for any capable AI
assistant (or a disciplined human).

---

## The 5 Stages

| # | Stage | What happens |
|---|-------|-------------|
| 1 | **Forge** | Write the idea as a concrete, falsifiable one-page plan: thesis · buyer/user · data/inputs · build state · distribution · monetization or purpose · builder+effort. If evaluating an existing project, read its docs first. |
| 2 | **Proof** | Fan out one skeptical, web-researching analysis **per lens**. Each returns severity-tagged findings (`kills` / `major` / `minor` / `supports`) + lens score 0–100 + verdict + "what must be true." |
| 3 | **Stress** | Adversarially try to **REFUTE** every `kills`/`major` finding. Only survivors count. This is the step that separates scary-sounding noise from real killers. |
| 4 | **Synthesize** | Compact digest: per-lens {score, risksHeld, refuted, whatMustBeTrue} · weighted composite · realKillers · falseAlarms · strongestUpside · ICP/wedge consensus. |
| 5 | **Decide** | 3 things that must be true + cheapest next test + the call (GO / CONDITIONAL-GO / NO-GO). |

---

## Lens Modes

### COMMERCIAL (default) — 6 lenses

| Lens | Weight | What it asks |
|------|--------|-------------|
| Buyer & willingness-to-pay | **25** | Does the buyer exist in meaningful numbers? Do they actually pay for software vs. hiring consultants? Comparable price comps. |
| Competition & moat | **20** | Who already serves this? Is the gap real or covered by free data + cheap consultant? How durable is the moat? |
| Effort / time-to-revenue / opportunity cost | **20** | Real scope, real time-to-first-dollar, ongoing maintenance burden, the builder's opportunity cost. |
| Distribution / GTM | **15** | Is the primary channel realistic for this buyer? Search volume, channel saturation, conversion path. |
| Data/inputs + legal/ToS | **10** | Can public/available data produce a credible output? Any redistribution/commercial-use restrictions? |
| Methodology/credibility | **10** | Would the target buyer rate the approach as rigorous? What inputs does real due diligence require that the model can't provide? |

Verdict thresholds: **GO ≥ 70 · CONDITIONAL-GO 50–69 · NO-GO < 50**

### PURPOSE — 5 lenses (gift apps, personal sites, non-commercial)

| Lens | Weight | What it asks |
|------|--------|-------------|
| Purpose-fit / achieves its actual goal | **30** | Does it do the one thing it's supposed to do? |
| Recipient/user value & actual use | **25** | Will the intended user actually use it? Friction, context, habit. |
| Reliability & quality bar | **20** | Is the quality bar achievable? Where does it break? |
| Maintenance burden & sustainability | **15** | What keeps it alive? How much ongoing effort? |
| Represents-well / credibility or discoverability | **10** | If public-facing: does it reflect well? |

Verdict framing: **KEEP-INVESTING · GOOD-ENOUGH · WIND-DOWN**

---

## Scoring Rule: SCORED + VETO

```
weightedComposite = Σ (lensScore × weight) / 100

GO             composite ≥ 70
CONDITIONAL-GO composite 50–69
NO-GO          composite < 50

VETO: any single VERIFIED deal-killer (a "kills" finding that survived Stage 3)
      caps the verdict to NO-GO (or at most CONDITIONAL-GO if a repositioning
      path exists) — regardless of composite score.
```

This mirrors real-estate underwriting: synthesize the signals, but one severe verified
deal-killer caps the deal. Weights are tunable per idea like a `scoring.config`.

**Implementation note:** the workflow script asks the synthesis model to apply this rule,
but doesn't stop there — after synthesis it recomputes `vetoTriggered` directly from the
raw per-lens verification records (any `holdsUp=true` + `revisedSeverity="kills"`) and, in
commercial mode, forcibly caps `finalVerdict.call` to match (never raises it). This keeps
the veto trustworthy even if the model mis-scores or drops it. Only successful verification
calls count — a verification that failed/errored out is dropped rather than treated as
either "held" or "refuted."

---

## Worked Example — "StockX for used cars" (2026-07-03)

**The plan:** A consumer bid/ask marketplace for used cars — sellers post asks, buyers
post standing spec bids ("2018–2021 Tacoma, <60K miles, under $28K"), the platform
matches the two sides without ever taking title. Wedge: standing-bid alerts. Monetization:
fee on matched intros, referral fallback to close/escrow services.

### Lens outcome

**Weighted composite ≈ 37.3/100 → NO-GO threshold.** Competition lens scored 18
(fatal-risk) on its own.

### Verified killers (survived Stage 3)

1. **The standing-bid-alert wedge is already a live paid commodity.** CarSnipe
   ($9.99–24.99/mo, individual buyers) and Swoopa ($47–352/mo, flippers/dealers) run
   spec-based alerts on Facebook Marketplace today, and CarGurus/Autotrader give native
   saved-search alerts away free. The "unserved" gap was already a priced market.
2. **The reverse-marketplace graveyard is real and on-point.** Carwoo, Bidzuku, TrueCar's
   original broker model, and Beepi (~$150M raised, dead) all attacked buyer-side demand
   aggregation in used cars and died on the same liquidity chicken-and-egg.
3. **Monetization unvalidated.** No consumer analog charges before a completed sale —
   PrivateAuto, KeySavvy, and Caramel all charge only on close. Pre-close intro fees had
   zero comparable evidence.

### What survived as upside

Exactly one unclaimed angle: **pre-listing demand aggregation** — surfacing buyer demand
to owners who haven't listed yet. No live competitor... which is also exactly where the
graveyard companies died. Cheapest next test if ever revisited: trial CarSnipe/Swoopa to
map their gaps + email the close-services about referral economics. Days of work, ~$0.

### Why Stage 3 matters

In this run, Stage 3 confirmed the killers. In other runs it has done the opposite — one
earlier evaluation had **seven** scary-sounding findings refuted on verification (misread
ToS clauses, competitors that turned out to serve a different tier, "blocked" data that was
actually public domain). Skipping the refutation pass produces confident wrong verdicts
in both directions.

---

## Notes

- Weights are defaults; tune per idea (e.g. a regulated product might weight legal/ToS higher).
- Stage 3 adversarial refutation is mandatory — do not skip it to save tokens.
- The VETO logic is the whole point. A high composite with one verified methodology kill
  is still a NO-GO.
