# Building and operating a quant trading system, solo

**Nathan Avery** &nbsp;·&nbsp; [GitHub](https://github.com/nwavery) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/nathan-avery-009697283/)

> Read it as a formatted page: **https://nwavery.github.io/quant-trading-system/**

---

I'm a senior Java developer. Over about five months (through July 2026) I built a systematic equity
trading system, deployed it, and have been running it live on paper since May, along with a complete
record of everything that turned out to be wrong. That includes several things I'd already shipped
and written up.

This is a writeup of the engineering and the research discipline. It isn't a pitch. The edge is
small, but it is not imaginary: it survives survivorship correction, transaction costs, and deflation
for search, which is where most apparent edges disappear. What I think is most useful here, though,
is the discipline that let me tell the difference.

---

## What the system does

A daily long-only US large-cap equity book plus a rule-based cross-asset trend overlay.

A gradient-boosted ranker scores the universe each morning. The book holds a small concentrated
slice under sector and position-level constraints, on a multi-week hold, entered in overlapping
daily tranches so only a fraction turns over on any day. The trend sleeve is volatility-targeted and
rebalanced on a fixed cadence. Both execute against a broker REST API. Specific parameters, features
and thresholds are omitted deliberately; see the note at the end.

## Scale and shape

| | |
|---|---|
| Feature panel | ~500 symbols over ~27 years, **2.9M rows**, 61 engineered features, 1.7 GB on disk |
| Survivorship-corrected panel | 779 symbols (current plus delisted), **4.1M rows** |
| Morning critical path | fetch, rebuild, rescore, signals in **~9 minutes** wall clock |
| Data ingest | ~543 rate-limited API calls/day against a 72/min ceiling, with backoff and resume |
| Concurrent state | ~137 open position tranches across ~17 distinct symbols at any time |
| Execution | Two independent executors, idempotent per trading day, `flock`-guarded |
| Retrain | Monthly walk-forward against a pinned artifact; scoring is daily against that artifact |

It runs unattended on a deliberately single-node VM. Single-node is a choice, not an oversight:
recovery *is* the redundancy, and I've drilled it. Full rebuild from a bare VM takes ~20 minutes.

## What the Java background contributed

This is a systems problem more than a modelling one, and most of what made it work is ordinary
production engineering.

The parts that came directly from writing backend Java for a living: treating the broker as the
system of record and everything local as cache; idempotency, because a cron job *will* run twice;
fail-closed defaults, because the expensive failure is trading on stale or unconfirmed state rather
than missing a day; locking around jobs that must not overlap; and reconciliation as a standing
process rather than something you do when a number looks off.

The trading-specific parts, meaning survivorship correction, deflated significance testing and
factor attribution, I taught myself for this project. The engineering discipline is the part I
already had, and it's the part that mattered more.

## The engineering

**Testing.** 184 tests, in CI on every push to main and every pull request. They pin the things that
silently rot: config values, dashboard labels, scorer behaviour. Worth being precise about what they
did *not* do. None of the failures below was caught by a test. They were caught by audits,
re-measurement, and adversarial review. Tests stop known-good behaviour regressing; they don't find
what you didn't think to check.

**Fail-closed operation.** If the system can't confirm what it holds, it doesn't trade. Staleness
gates so a stalled feed can't cause trading on old prices. Market-holiday handling. An 11-check
watchdog with paging escalation.

**Reproducibility.** Every headline number regenerates from one documented command against shipped
derived data, no API keys required. When I superseded a set of numbers I kept the old basis runnable
behind an environment flag, so anyone can reproduce the thing I retracted and see the difference.

**Provenance.** Model artifacts are pinned by filename. The daily scoring dump stamps model, mode
and git SHA into every row, and downstream consumers refuse to run on a mismatch. I added this after
realising a derived file carried no provenance at all and could have come from any of four models.

**Track integrity.** Daily equity archive, weekly reconciliation of live fills against backtest
expectation, and a hash-chained attestation record anchored to external storage, so the track can't
be retroactively edited, including by me.

## A bug worth showing

A review of a prediction-export pipeline found that a single non-numeric value anywhere in the score
column would make pandas type the whole column as a string, after which the ranking sorted
**lexicographically**. Because most scores were negative, and `'-0.1' > '-0.09'` as text, that
silently produced a **near-inverted** output: rank correlation **-0.87** against correct, with 484
of 496 names mis-ranked.

The failure was at a type boundary. A column the rest of the pipeline treats as numeric arrived as
text, and nothing downstream was in a position to notice. Sorting is defined on both types, so there
was no error to raise. The program did exactly what it was told, to the wrong type.

It passed every validation check I'd written, because those checks tested values and the problem was
the type. It also defeated the human sanity check I'd added as a backstop: the positive scores were
uniformly formatted and happened to sort correctly either way, so the top of the list looked right
while the rest was upside down.

Found by adversarial review, not by testing. The fix is a hard dtype assertion at the boundary with an
explicit refusal path, so the pipeline stops instead of emitting a plausible answer. That is the part
I actually took away. A check downstream can only catch the cases it thought to look for. A constraint
at the boundary makes the bad state unrepresentable.

## How I try to avoid fooling myself

**A written kill ledger.** 47 numbered entries: the idea, the mechanism it was meant to exploit, the
exact test, the statistic that killed it, and a command to reproduce. Mostly negative results,
recorded because a negative result you didn't write down is one you'll pay to rediscover.

**Testing against the right null.** The book is long-only in a rising market, so it wins most trades
by construction. The honest benchmark isn't a coin flip. It's what an arbitrary stock did over the
same holding window. Measured that way, a 71% trade win rate is a **+9.35 percentage point**
selection edge, not a 21-point one.

**Counting the sample honestly.** Those 140 trades span 22 symbols over 21 exit days. They're
overlapping positions in one market regime, nowhere near independent. Clustering by symbol, the 95%
confidence interval is **[40%, 78%]** and still contains 50%. A binomial interval on n=140 would
have looked far more convincing and been wrong.

**Correcting for survivorship.** Backtesting today's index members over history quietly assumes you
knew which firms would survive. Headline numbers run on a panel that adds delisted names back. It
costs a lot of apparent performance, which is the point.

**Deflating for search.** Probabilistic and Deflated Sharpe, minimum track record length, purged
cross-validation, block-bootstrap confidence intervals on every Sharpe difference, paired year-level
tests. After a year of searching, a new "improvement" is noise until proven otherwise.

## Things I got wrong, and what each one changed

**A paper account drew down -46.6% while the index returned +27.4%.** Risk management was
effectively disabled in production, with stops off and an unreachable take-profit, while the entry
price in local state had drifted up to 5x from what the broker actually filled. One position was
recorded at $419 against a fill near $80, so every percentage-based exit was computing against
fiction.
→ *Produced the fail-closed state handling and the weekly broker reconciliation. The bug wasn't in
the model. It was in trusting local state over the broker as the system of record.*

**I retired a model I'd already deployed and written up.** It cleared a weaker validation gate at
deploy time. Run through the survivorship-corrected gate, it fell below benchmark.
→ *Produced a single canonical gate that every candidate model must pass, and a published reversal
of the earlier claim.*

**I restated my own headline numbers twice.** Once after finding they'd been computed on a
configuration that hadn't run in three weeks, and once after finding a series labelled "live" was
built on a universe including an instrument I'd removed two months earlier. The second changed no
published figure at the precision I quote, but the pipeline was still wrong.
→ *Produced the provenance stamping above, and a habit of reproducing the old number on the old
basis before replacing it.*

**I was wrong by ~8x on a capacity estimate**, from reading a single trailing-median value during a
volume spike instead of a percentile over history. Everything downstream inherited it.
→ *Produced a standing rule: any metric from a single point-in-time reading is suspect until it's a
distribution.*

**Two of my own evaluation criteria turned out to be statistically powerless.** I'd been citing
"combined Sharpe unchanged" as evidence a change was safe. Then I checked: deleting the *entire*
overlay sleeve moves combined Sharpe by only 0.07, because it's volatility-targeted down to ~0.6% of
total portfolio variance. The metric couldn't distinguish a good sleeve from no sleeve at all.
→ *Produced a check on the power of a criterion before using it. "The number didn't move" is only
informative if the number could have moved.*

## What the performance actually is

Survivorship-corrected, net of ~30bps round-trip costs:

| | 2018-2026 | 2008-2026 |
|---|---|---|
| Sharpe | +1.27 | +1.27 |
| 95% CI | [+0.5, +2.0] | [+0.8, +1.8] |
| max drawdown | -34.7% | -40.8% |
| edge over benchmark total return | +0.46 | +0.63 |

And the reasons not to take that at face value, which I weigh just as heavily:

- **Naive backtests in this domain overstate live results by roughly 2 to 3x.** The figure above is
  already survivorship-corrected so carries a smaller haircut, but a haircut nonetheless. I plan
  against the low end of the interval, not the point estimate.
- The live track is **44 trading days**, only **15** of them on the current configuration. That's
  about half a standard deviation from zero at the realized volatility. Not evidence yet.
- The recent-window predictive signal is **statistically borderline**: rank information coefficient
  t ≈ 1.9, confidence interval includes zero.
- Deep drawdowns are inherent to the design, not a tail scenario.
- **Capacity is a config knob, not a strategy limit, and the deployed book had it switched off.**
  The exact deployed book has near-zero capacity, but only because one nano-cap at $64k/day of dollar
  volume bound it on two-thirds of days while the liquidity floor in the executor defaulted to zero.
  Switch it on and the same book carries about $40M in the equity sleeve at no measurable Sharpe cost
  (give-up -0.08, confidence interval includes zero), and roughly $70M at the account level, where
  the binding constraint moves to the trend sleeve's commodity ETFs rather than the stock book. The
  honest other side: a floored book is materially different from the unfiltered one the live track
  ran on. I found all of this by re-measuring a number I'd quoted for two months, and it moved the
  answer in both directions.
- **A factor regression showed realized exposures weren't what I'd named them.** Regressing returns
  on standard factor proxies gave loadings of the opposite sign to what the feature families
  implied. (Those proxies were ETF-based long/short spreads rather than the academic factor series,
  so treat them as indicative, not a full attribution.) The label was wrong and the regression was
  right, which is the reason to run one instead of trusting feature names.

## What I'd want to work on

Trading systems and the infrastructure around them: execution paths, market-data pipelines,
reconciliation, and the correctness and observability problems that show up when a system moves
money without a human watching. I'd be useful on day one owning production trading infrastructure in
Java, and I'd want to keep working near the research side rather than purely on plumbing.

Happy to walk through any of the above, including the mistakes, in more detail than this document
has room for.

## Stack

Java professionally; Python for research and execution here. Gradient-boosted ranking models, pandas
data pipeline, FastAPI monitoring service, Docker, cloud VM with cron orchestration, broker REST
integration, GitHub Actions CI, hash-chained attestation with external anchoring.

## Companion writeups

Three deeper writeups on the parts of this that are pure engineering and research discipline, at the
same altitude as this page (methodology and process, no strategy specifics):

- **[The kill ledger](docs/kill-ledger.md)** how I record the experiments that failed, why the
  negatives are the point, and a curated abstracted sample of what did not survive the gate.
- **[The validation harness](docs/validation-harness.md)** the single canonical gate a candidate
  model has to pass: pre-registration, purged cross-validation, deflated significance, and checking a
  criterion for power before trusting it.
- **[Disaster recovery](docs/disaster-recovery.md)** why the system runs single-node on purpose,
  what is backed up, and the restore drill measured end to end.

---

*Strategy source, model artifacts, feature engineering, parameters and thresholds are not published.
This covers engineering and methodology only. Nothing here is investment advice, and the performance
figures are backtests carrying the caveats stated above.*
