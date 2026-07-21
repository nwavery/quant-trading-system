# The kill ledger: writing down what did not work

This is a companion to my main writeup on building and operating a systematic equity
trading system solo. That page describes the engineering. This one describes a single
research habit that did more than anything else to keep me honest: a written ledger of
experiments that failed.

It has 47 numbered entries. Most of them are negative results. I keep them because a
negative result you did not write down is one you will pay to rediscover, usually by
running the same dead-end again six weeks later and being briefly excited a second time.

As with the rest of my public material, the specifics are abstracted out. Strategy
source, features, parameters, model versions and instrument names are not published. What
follows is the discipline and the format, plus a curated sample of entries lifted to the
methodology level. You should come away with a clear picture of how I try not to fool
myself, and no ability to reconstruct a signal. That is the intended trade.

---

## Why a written ledger, and why mostly negatives

Three things go wrong in solo research, and a ledger is my defence against each.

**Motivated reasoning.** When I have spent a week on an idea, I want it to work, and I am
the only reviewer. Writing down the exact test and the exact statistic that killed it,
before I have talked myself into a softer reading, is the cheapest available check on my
own bias. The verdict is whatever the number said at the time. I do not re-grade old rows
to make the story cleaner.

**Search inflation.** After a year of looking, a new apparent improvement is noise until
proven otherwise. The base rate of real edges among things that pass a single test is
low, because I have run so many tests. The ledger makes that base rate visible: it is a
long list of plausible ideas that did not survive contact with a deflated gate. Any new
winner has to be understood against that backdrop, not in isolation.

**Rediscovery cost.** Ideas recur. Someone suggests time-series momentum, or leverage, or
conviction sizing, and instead of a fresh multi-day study I can open the row, re-read the
mechanism and the killing statistic, and re-run the command. The ledger turns a research
question into a lookup.

The negatives are the point. A file full of wins would be a marketing document. A file
full of honestly recorded losses, each reproducible, is closer to a lab notebook, and it
is the more useful artifact for anyone trying to judge whether the process is real.

---

## The entry format

Every row has the same fixed shape. The uniformity matters: it forces me to state the
falsifiable claim and the thing that falsified it, in that order, every time.

1. **Idea.** The change under test, in one line.
2. **Mechanism.** The economic or statistical reason it was supposed to work. If I cannot
   name a mechanism, that is itself a finding, and usually the idea dies here.
3. **Exact test.** The specific evaluation: the data basis, the windows, the resampling,
   the null it was measured against.
4. **Killing statistic.** The number that ended it. Not a narrative, a number: a t
   statistic, a confidence interval that includes zero, a Sharpe delta, a sign flip on
   out-of-sample data.
5. **Gate.** Which of my standing gates the test belongs to. There is no single uniform
   gate, and I say more about that below.
6. **Verdict.** Kill, hold, null, restated, or method correction. Most are kills.
7. **Log and reproduction.** A path to the dated research log and, where one exists, a
   single command that regenerates the result from shipped derived data.

Here is one entry rendered at the altitude this document uses, so the format is concrete:

> **Idea.** Trade a union of two separately trained ranking models instead of one.
> **Mechanism.** Two models should diversify each other and add information.
> **Exact test.** A breadth-matched paired year-level t-test over 13 independent years,
> holding the number of names traded constant so the comparison is model-versus-model,
> not wide-book-versus-narrow-book.
> **Killing statistic.** The paired t was about -1. Once breadth was held constant, the
> union lost.
> **Verdict.** Kill. The apparent benefit had been breadth all along, not the second
> model.

That last line is the whole value of the format. The naive version of this experiment
looks like a clear win, because a two-model book holds more names than a one-model book,
and more names is less variance. The control removes the confound, and the edge
evaporates. If I had not written down the control, I would have shipped a second model and
credited it with a gain it did not produce.

---

## Why there is no single gate

Different ideas are killed by different tests, because the right test depends on what the
idea claims. Reading the verdict without reading which gate produced it would be a
mistake, so the gate is named on every row. The families, at the methodology level:

- **An alpha idea for the stock book** is judged on a survivorship-corrected panel (current
  plus delisted names), through a dollar-volume liquidity screen, benchmarked to the index
  on a total-return basis. This is the strict gate. It is where most apparent edges die,
  because backtesting only the survivors quietly assumes you knew which firms would live.
- **A diversifier sleeve** (a new asset class, a risk-premium harvest, a trend variant) is
  judged on a residual-alpha regression against the return streams I already run, with
  heteroskedasticity-robust standard errors, plus a blend-lift check and a crash-correlation
  check. The question is not "does it make money," it is "does it make money I do not
  already have."
- **An overlay** (an exit rule, a volatility target, a hedge) is judged on a paired
  block-bootstrap confidence interval on the Sharpe difference, which must exclude zero,
  with no deeper crash drawdown. Overlays are cheap to propose and usually just relabel
  risk, so the bar is a clean interval, not a point estimate that happens to be positive.
- **A timing signal** for splitting exposure is judged on a forward-spread significance
  screen with a fixed t threshold and a volatility control, so I do not credit a signal
  that is really just a volatility proxy.
- **An experimental, never-commingled sleeve** is judged on a deliberately weaker
  survivor-universe relative basis, with both-halves robustness and trial-count deflation.
  I mark it explicitly as not the gate my main claims rest on, so a reader never confuses
  the two.

Across all of them, the deflation machinery is the same in spirit: probabilistic and
deflated Sharpe, minimum track-record length, purged cross-validation, block-bootstrap
intervals on every Sharpe difference, and paired year-level tests. The gate exists to make
"it looked good" survive contact with "it looked good after correcting for the fact that I
went looking."

---

## A representative sample, abstracted

Twelve entries, chosen to span the failure modes rather than to flatter the process. Each
is lifted off its specific features, parameters, model version and instruments. The
general idea, the general mechanism, and the statistic that ended it are preserved.

**1. A model I had already deployed and described.** Idea: keep running it. Mechanism: it
had cleared a lighter integrity and parity check when it went live. Killed: re-scored
through the strict survivorship-corrected, liquidity-aware, total-return gate, its
risk-adjusted return fell below the benchmark, where the model it had replaced sat above.
I retired it and published the reversal. This is the entry I am least comfortable with and
the one I most want a reader to see: the gate caught a model I had shipped and written up.

**2. Neutralizing a score dependence I disliked.** Idea: regress a gameable dependence out
of the model's scores before ranking. Mechanism: treat it as a removable bias. Killed: on
truly unseen out-of-sample windows, the top-slice excess return flipped from clearly
positive to clearly negative. The dependence was the alpha, not a bias. A load-bearing
negative: the thing I wanted to remove was holding the result up.

**3. A second, breadth-matched model.** The worked example above. Breadth-matched paired
t of about -1. The gain was breadth, not a second model.

**4. Conviction-based position sizing.** Idea: size positions by the model's conviction
rather than a flat rule. Mechanism: stronger scores should earn larger allocations.
Killed: every scheme I tried landed below the flat-weight baseline on pooled and
worst-year Sharpe, and every block-bootstrap interval on the difference straddled zero.
Conviction was not monotone in return at the resolution that would have paid.

**5. A meta-labeling abstention overlay.** Idea: train a second classifier to abstain on
the least confident picks. Mechanism: skip the trades the model is least sure about.
Killed: none of the configurations beat a cheap fragility filter's bar, and the more
complex learner was strictly worse than a simple linear baseline everywhere, which is
the classic overfitting tell. Added complexity, subtracted performance.

**6. Exit overlays on the book.** Idea: exit on adverse moves (stop-loss, trailing stop,
take-profit, break-even, rank decay) instead of on plain maturity. Mechanism: cut losers
early and protect gains. Killed: no overlay survived both test windows. Every
block-bootstrap Sharpe-delta interval included zero, and the stops reduced drawdown only by
scaling the entire book down, so risk-adjusted return came out flat to negative. Reducing
drawdown by reducing exposure is not an edge, it is a smaller position.

**7. Leverage for a higher growth rate.** Idea: lever the book. Mechanism: more exposure,
more compounding. Killed: Sharpe was flat across leverage, essentially scale-invariant,
while maximum drawdown scaled roughly linearly and the deepest historical tail scaled with
it. No risk-adjusted edge, only proportional return bought with proportional pain. This one
is now a standing rule rather than a repeated experiment.

**8. A risk-premium harvest as a diversifier.** Idea: add a short-volatility style sleeve
for orthogonal return. Mechanism: collect a known premium that should be uncorrelated with
a long equity book. Killed: residual alpha against my existing streams was negative and
insignificant for every variant, crash-day correlation stayed high, so it offered no
protection exactly when protection was the point, and one instrument in the family lost
most of its value in a single day. Negative carry wearing a diversification costume.

**9. A real anomaly that costs eat.** Idea: capture a session-based return premium.
Mechanism: hold only the part of the day that historically paid. Killed: the anomaly was
real in gross terms, but the breakeven cost was on the order of a basis point per leg, and
at realistic costs the net alpha turned significantly negative. A useful reminder that
"real" and "tradeable" are different claims, and that a gross backtest answers the first
one only.

**10. A broad next-idea sweep, screened before building.** Idea: a slate of candidate
new-alpha directions. Mechanism: widen the search for the next edge. Killed: none survived
the strict gate plus an adversarial prior-art and overfitting screen. Each was already
tried and killed, or could not clear a deflated win, or proposed no mechanism at all. The
one genuinely untested frontier needed data I do not have. The honest conclusion was that
the highest-value direction was defensive rigor and platform work, not a better picker.
Logging a null on an entire research direction is as valuable as logging one on a single
idea, and much rarer to see written down.

**11. Deleting features to force a different signal.** Idea: an attribution method showed
that one questionable top pick was being scored almost entirely by a particular set of
features, so remove them to push the model onto a more robust signal. Mechanism: strip the
apparently fragile driver and keep the rest. Killed: a strongly negative paired year-level
t, and the resulting book fell below the benchmark while the baseline stayed above. The
flagged features were load-bearing alpha, not a removable artifact. The gameability was
real, and it was still the wrong thing to remove, which is a genuinely uncomfortable pair
of facts to hold at once.

**12. Auditing my own criterion for power.** Idea: I had been citing "the combined number
did not move" as evidence that a change was safe. Mechanism: stability implies safety.
Killed: I replaced an entire sleeve with cash and the combined Sharpe moved by less than
0.08, because that sleeve is volatility-targeted down to under one percent of total
portfolio variance. A metric that cannot distinguish a good sleeve from no sleeve at all
certainly cannot certify a small change to it. This produced a standing rule: check that a
criterion could have moved before treating the fact that it did not move as information.

---

## What the aggregate honestly looks like

Forty-seven entries is a real number, so here is the honest texture of it rather than a
tidy "47 things we killed."

Most entries are kills. Several are not. Some are **holds**: an idea that was a defensible
regime trade but not a demonstrated free upgrade, kept as a forward-only shadow rather than
swapped in, because my rule is to replace a deployed model only on a head-to-head
out-of-sample win, not on taste. Some are **nulls** on whole directions, including a
capacity re-score and a set of strategic questions that resolved to "nothing here," which I
record because a negative answer to an expensive question is worth keeping.

Two entries are self-audits I ran against my own published headline, and they are the ones
I point to when someone asks whether the ledger only ever catches things that flatter me
less. One caught a set of numbers computed on a configuration I had stopped running, and
correcting the basis moved the figures **in my favour**. The other is the powerless-criterion
finding in the sample above. A process that only ever revises downward is not a process, it
is a conscience with a bias. A process that revises in both directions, with the command to
reproduce each revision, is closer to the thing I want to be able to defend in a room.

I am also careful about what the ledger does not prove. It does not prove the surviving
system is good. It proves that a long list of specific alternatives were tested and did not
clear their gates. The kept-and-live set is deliberately short, and the standing caveats on
the main writeup, that naive backtests in this domain overstate live results by roughly two
to three times, that the live track is still short, and that deep drawdowns are inherent to
the design, all apply to it undiminished. The ledger is the record of the search, not a
warranty on the result.

---

## How to read it, if you ever have it in front of you

Pick a row. Read the mechanism, then the killing statistic, then the gate. Ask whether the
gate is the right test for that claim, which is why the gate is named on every row. Where a
reproduction command exists, run it against the shipped derived data and confirm the number
matches what the row says. If a figure anywhere in my materials ever disagrees with this
ledger, the ledger is the reconciled source and it wins.

That is the entire discipline: state the falsifiable claim, name the test that could
falsify it, record the number that did, and keep the command that regenerates it. It is
ordinary lab hygiene applied to trading research, and applying it consistently, alone, with
no one else checking my work, is most of what I would claim to have learned building this.

---

*This document covers research methodology only. Strategy source, model artifacts, feature
engineering, parameters and thresholds are not published. Nothing here is investment advice,
and any performance figures referenced are backtests carrying the caveats stated in the main
writeup.*
