# Go/No-Go — adversarial viability proofing for product ideas

**Kill bad ideas before you spend a month building them.**

Go/No-Go is a Claude Code workflow that stress-tests a product or project idea the way a
real-estate underwriter stress-tests a deal: score every dimension, but let one verified
deal-killer cap the whole verdict. It fans out skeptical research agents across six viability
lenses, then — and this is the part that matters — **adversarially tries to refute its own
damaging findings** before they're allowed to count. Scary-sounding noise gets cleared;
only verified killers survive.

I work in real estate finance and build software on the side. I built this because I kept
falling in love with ideas, and I needed a process meaner than I am. It has killed several
of my own ideas for a fraction of what even one wasted week costs — ideas that would have
eaten months.

## How it works

Five stages, mostly parallel:

| # | Stage | What happens |
|---|-------|-------------|
| 1 | **Forge** | Rewrites the idea as a concrete, falsifiable one-page plan: thesis, buyer, data/inputs, build state, distribution, monetization, builder + effort. Vague ideas get pinned down so they can be tested. |
| 2 | **Proof** | One skeptical, web-researching agent per lens. Each returns severity-tagged findings (`kills` / `major` / `minor` / `supports`), a 0–100 lens score, and "what must be true." |
| 3 | **Stress** | Independent adversarial verifiers try to **REFUTE** every damaging finding. Only survivors count. This is the step that separates real killers from plausible-sounding noise. |
| 4 | **Synthesize** | Weighted composite score, verified killers vs. false alarms, strongest upside, ICP consensus. |
| 5 | **Decide** | The call — **GO / CONDITIONAL-GO / NO-GO** — plus the 3 things that must be true and the cheapest next test. |

### The six commercial lenses

| Lens | Weight |
|------|--------|
| Buyer & willingness-to-pay | 25 |
| Competition & moat durability | 20 |
| Effort / time-to-revenue / opportunity cost | 20 |
| Distribution / GTM | 15 |
| Data/inputs + legal/ToS | 10 |
| Methodology / credibility | 10 |

There's also a **purpose mode** (5 lenses) for non-commercial projects — gift apps, personal
sites — where the verdict is KEEP-INVESTING / GOOD-ENOUGH / WIND-DOWN.

### Scored + veto

```
weightedComposite = Σ (lensScore × weight) / 100

GO             composite ≥ 70
CONDITIONAL-GO composite 50–69
NO-GO          composite < 50

VETO: any single VERIFIED deal-killer caps the verdict to NO-GO
      (or at most CONDITIONAL-GO if a repositioning path exists),
      regardless of composite score.
```

This is the underwriting brain: synthesize the signals, but one severe verified problem
caps the deal. A high composite with one verified methodology kill is still a NO-GO.
The veto isn't just a prompt instruction — the script recomputes it deterministically
from the raw verification data after synthesis and enforces the cap on the final call,
so it can't be silently dropped by the model.

## Real example: "StockX for used cars"

My idea: a consumer bid/ask marketplace for used cars — sellers post asks, buyers post
standing spec bids, the platform matches without taking title. Sounds clever, right?

**Verdict: NO-GO — composite 37.3/100, competition lens scored 18 (fatal-risk).**

Verified killers that survived Stage 3:
- The "standing bid alert" wedge is already a live paid commodity — CarSnipe ($9.99–24.99/mo)
  and Swoopa ($47–352/mo) do spec-based alerts on Facebook Marketplace today, and
  CarGurus/Autotrader give saved-search alerts away free.
- The reverse-marketplace graveyard is real: Carwoo, Bidzuku, TrueCar's original broker
  model, Beepi ($150M burned).
- No consumer analog charges before a completed sale — the monetization model was unvalidated.

What survived as upside: exactly one unclaimed angle (pre-listing demand aggregation),
plus a days-long, roughly free next test if I ever revisit it. Total cost of learning all
this: one workflow run, instead of 4–6 months of manual marketplace bootstrapping.

Stage 3 matters in both directions — in another run it refuted seven scary-but-wrong
findings (misread ToS, misjudged competitors) that would have wrongly killed the idea.

## Install

Requires [Claude Code](https://claude.com/claude-code).

```bash
mkdir -p ~/.claude/workflows
curl -o ~/.claude/workflows/go-no-go.js \
  https://raw.githubusercontent.com/jasonpalmer1/go-no-go/main/go-no-go.js
```

Then in any Claude Code session:

> Run the go-no-go workflow on this idea: [describe your idea in a paragraph]

or point it at an existing project:

> Run go-no-go on /absolute/path/to/my-project

(Pass absolute paths — the workflow sandbox can't expand `~`. If the project has a
`CLAUDE.md` or `README.md`, the Forge stage reads it to ground the plan in reality.)

For purpose mode: "run go-no-go in purpose mode on …"

You can also use [`PROTOCOL.md`](PROTOCOL.md) directly as instructions for any capable
AI assistant — the workflow script is the fast, parallel, schema-enforced version, but the
protocol works as plain prompting too.

## Cost & tuning

A full commercial run spawns ~20–30 sub-agents (6 lens researchers + up to 4 verifiers
each + forge + synthesis), most doing live web research. Expect roughly $10–20 of API
usage on Sonnet-class models depending on how deep the research goes — cheap insurance
against a dead-end month. Weights are tunable per idea (a regulated
product might weight legal/ToS higher); edit the lens tables at the top of the script.

Do not skip Stage 3 to save tokens. Unverified findings are leads, not truths — in every
run so far, the refutation pass changed the verdict's shape.

## License

MIT
