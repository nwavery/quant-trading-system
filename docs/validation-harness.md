# The validation harness: one gate every candidate has to pass

This document describes the statistical validation harness for the trading system: the single
canonical gate that every candidate model or change has to clear before it can be deployed. It is
about method, not about the strategy. Nothing here reveals the signal, the features, the model
parameters, or the holdings. It describes how I decide whether a change is real, and why the gate is
built the way it is.

If you only read one paragraph: the harness exists because I already made the mistake it prevents. I
deployed a model and wrote it up. It had cleared a weaker validation pass at deploy time. Run
through a stricter, survivorship-corrected gate later, it fell below its benchmark and I retired it.
That episode is what produced a single canonical gate that every candidate has to pass, and it is
why the default answer here is no.

---

## Philosophy: guilty until proven innocent

Two beliefs are wired into the harness.

**A candidate is guilty until proven innocent.** The default decision is REJECT. The incumbent, the
model already deployed, stands unless a candidate clears every part of the gate. A tie is not a win.
"Looks better" is not a win. The burden of proof is entirely on the new thing, and the harness is
designed so that the easy, flattering ways to clear it are exactly the ways that were closed off
first.

**After a long search, a new improvement is noise by default.** When you have spent a year trying
variations, the base rate of a genuine new edge appearing on any given afternoon is low, and the
base rate of a lucky-looking result is not. Every additional configuration you try raises the bar
the next apparent winner has to clear, because you have had more chances to fool yourself. The
harness treats a fresh "improvement" as a draw from a search that has already had many draws, and it
prices that in explicitly rather than trusting the raw number.

Both beliefs point the same way: the interesting output of validation is usually a clean negative
result, recorded so I do not pay to rediscover it. Most candidates that reach the gate do not clear
it, and that is the harness working, not failing.

---

## Pre-registration: write the test before you run it

Every candidate is pre-registered before it is run. That means, in a committed document, before any
result exists:

- The exact candidate and the specific mechanism it is supposed to exploit. Not "try this and see,"
  but a written hypothesis about why this change should add information that the deployed model does
  not already have.
- The exact metric, the exact estimator for its significance, and the exact evaluation windows.
- The decision rule, stated as a threshold, with the default being rejection.
- A commitment to no new search beyond the registered candidates in that pass. If the candidate
  fails, the answer is that it failed, not that I go looking for a slice of the data where it did
  not.

Pre-registration is the single cheapest defense against fooling yourself, because it removes the
degree of freedom that does most of the damage: choosing the test after seeing the data. The test
scripts encode this directly. The candidate, the metric, the significance estimator, and the
pass or fail bar are all fixed in the file's header before the run, and the run either prints PASS
or prints "REJECT, deployed model stands."

---

## The components of the gate

The gate is a stack. A candidate has to clear all of it, not any of it. Each layer closes a
specific, named way that a false positive gets through.

### 1. Purged, embargoed walk-forward cross-validation

The model is refit walk-forward: train on the past, evaluate on a later, unseen period, roll
forward, repeat. The subtlety that matters is the purge. Because the label is a forward return
measured over a holding horizon, a training row near the boundary would otherwise carry a label that
reaches into the evaluation period. That is leakage, and it is the single most common way a backtest
flatters itself.

So the last stretch of every training window is dropped, and the length of that purge is set to the
label horizon, so that no training label can overlap the period the model is then scored on. The
purge length is a direct function of how long positions are held; I am not publishing that value,
but the rule is that purge equals horizon, not less. This is the layer I refer to internally as "the
gate" because it is the one that quietly separates honest walk-forward results from leaky ones.

### 2. Out-of-sample first on recent data, then across the full history

Evaluation runs on recent out-of-sample folds first. A candidate has to earn the right to be tested
further by clearing the recent window, which is the window where any decayed or crowded edge would
show its decay. Only a candidate that clearly wins recent, out-of-sample, is then expanded to a
both-halves check across the earlier history. This ordering is deliberate: it spends compute on
promising candidates and refuses to let a strong early-history result paper over a weak recent one.

### 3. Significance that respects autocorrelation

Daily performance and daily rank-information-coefficient series are serially correlated, especially
in a book with overlapping multi-week holds. A naive t-statistic on such a series overstates
significance badly, because it treats correlated observations as independent and undercounts the
real standard error. Significance is therefore computed with autocorrelation-robust (Newey-West)
standard errors, with the lag set to the label horizon rather than to one. The candidate has to
clear a robust t comfortably above the conventional bar, not a fragile one.

### 4. Block-bootstrap confidence intervals on every Sharpe, and every Sharpe difference

Every Sharpe figure carries a confidence interval, and so does every difference between two Sharpes.
The intervals are produced by block bootstrap, resampling in contiguous blocks rather than
individual days so that the serial dependence in the series is preserved in every resample. A
point-estimate Sharpe with no interval is close to meaningless in this domain, and a difference of
Sharpes with no interval is worse, because the difference of two noisy quantities is noisier than
either. The rule I hold to is that I do not compare two Sharpes without bootstrapping the gap
between them.

### 5. Probabilistic Sharpe Ratio and Deflated Sharpe Ratio

Two related statistics, computed clean-room from the Bailey and Lopez de Prado definitions:

- The **Probabilistic Sharpe Ratio (PSR)** answers: given this track's length, skew, and kurtosis,
  what is the probability the true Sharpe exceeds a stated benchmark? It is evaluated both against
  zero and against the relevant total-return benchmark. Fat tails and short samples lower it, which
  is the point.
- The **Deflated Sharpe Ratio (DSR)** is PSR with the benchmark raised to account for how many
  comparable configurations were tried. This is the layer that directly answers "you searched a lot,
  so is this the lucky max?" It converts the size and spread of the search into a higher bar the
  candidate has to clear.

### 6. Minimum Track Record Length

The **Minimum Track Record Length (MinTRL)** turns the question around: given the estimated Sharpe
and the moments of the series, how long a live track would it take to establish significance at a
stated confidence? This is the honest counterweight to a good backtest. It states, in years, how
much live evidence is still owed before the backtest can be retired as the basis for the claim. When
that number is larger than the live track I actually have, and it is, the harness says so plainly
rather than leaning on the backtest.

### 7. Paired, year-level tests

For head-to-head comparisons of a candidate against the incumbent, I use paired tests at the
year level: pair the two models within each year, so the comparison is insulated from the fact that
some years were simply good or bad for the whole book. A candidate that wins the pooled number but
loses the paired year-level test has usually won on the strength of one or two favorable regimes,
not on a repeatable edge. Several candidates that looked like upgrades on a pooled Sharpe were
statistical ties on the paired year-level test, and a tie is a rejection.

### 8. The decision rule is two-sided: significance and effect size

The registered bar has two parts, and both must hold. The candidate has to be statistically
significant, on the autocorrelation-robust estimator, and its mean improvement has to exceed the
incumbent's own bootstrap noise band. Significance without a meaningful effect is not enough,
because with a large enough sample a trivial and useless difference can be statistically
significant. Effect without significance is not enough either. Requiring both is what keeps the gate
from being cleared by results that are real but too small to matter, or large but indistinguishable
from noise.

---

## Deflation, done honestly

Deflation is the most powerful layer and the easiest to get subtly wrong, so it earns its own
section.

The Deflated Sharpe depends on the variance of the trials you deflate against, and those trials have
to be comparable. Pooling incomparable runs, results from a different evaluation basis, a different
label, or a different exit logic, inflates that variance and produces a deflation that is spuriously
harsh: it can crush a genuine edge by pretending it competed against experiments it never competed
against. The first cut of my own deflation did exactly this. It pooled a family of unrelated,
higher-variance simulations into the trial set, and the Deflated Sharpe collapsed to a tiny number.
That was a bug in the deflation, not a verdict on the strategy. It was caught and corrected by
curating the comparison to the same-basis family of configurations that were actually searched, and
by reporting the over-broad pooled figure separately and explicitly as a conservative floor rather
than as the headline.

The lesson generalizes: deflation is only as honest as the trial set you feed it, and defining that
trial set is a judgment call that has to be made in the open, not buried in a default.

---

## The meta-lesson: check a criterion for power before you trust it

The most useful thing the harness taught me is not one of its layers. It is a habit that sits above
all of them: before you trust a criterion, check that it could have failed.

I had been citing a stable combined-portfolio Sharpe as evidence that a change was safe. The number
did not move, so the change looked harmless. Then I checked what the number could do. Deleting the
entire cross-asset overlay sleeve, removing it completely, moved the combined Sharpe by only about
0.07, because that sleeve is volatility-targeted down to roughly 0.6% of total portfolio variance.
The metric could not tell the difference between a good sleeve and no sleeve at all. It had no power
to detect what I was using it to rule out.

"The number did not move" is only informative if the number could have moved. A criterion with no
power to reject is not evidence of safety; it is silence dressed up as reassurance. Every "no change"
result in the harness is now paired with a sensitivity check that establishes the metric had the
resolution to detect the effect in question. Two of my own evaluation criteria failed that check and
were retired.

---

## Restate on the old basis before you replace it

One more discipline, adjacent to the gate. When a headline number is going to be superseded, I first
reproduce the old number on the old basis, then change one variable at a time. Comparing a new
configuration on a new basis against an old configuration on an old basis moves two axes at once, and
a two-axis comparison once produced a false alarm that reversed the moment I isolated the variables.
Every headline number regenerates from one documented command, and when I supersede a set of
numbers I keep the old basis runnable behind a flag, so the retracted figure and the correction can
be reproduced side by side.

---

## What the gate does not yet do

An honest description of a gate has to include its holes.

- **Probability of Backtest Overfitting via combinatorial cross-validation is not yet computed.** It
  requires an aligned matrix of per-configuration daily return paths, and my earlier sweeps cached
  only summary statistics and final equity, not the daily paths. The fix is mechanical, have the
  sweep loops emit each configuration's daily series, and it is deferred rather than done. Until it
  is, this class of overfitting is addressed by the Deflated Sharpe and by pre-registration, not by a
  direct combinatorial estimate.
- **The strongest deflated figures still borrow the biased series' higher moments.** The
  survivorship-corrected daily path exists, but some of the probabilistic statistics are still
  computed using skew and kurtosis from the survivor-biased series as a proxy. The corrected tails
  are fatter, so the true figures sit a little lower than the proxy, and the definitive version
  reruns the statistics on the corrected path's own moments. This is written down as an open item,
  not smoothed over.
- **The live track is short.** MinTRL says the case cannot rest on the live record yet, and it does
  not. It rests on a bias-adjusted backtest that this repository documents as historically running
  hot relative to live, which is the reason the whole harness exists and the reason I plan against
  the low end of the interval rather than the point estimate.

---

## The contract, in one line

A candidate is rejected by default. To be deployed it has to be pre-registered before it is run,
survive purged and embargoed walk-forward cross-validation with the purge set to the holding
horizon, clear an autocorrelation-robust significance bar and an effect-size bar above the
incumbent's noise band, carry block-bootstrap intervals on every Sharpe and every Sharpe difference,
clear a Probabilistic and Deflated Sharpe deflated against the comparable trials actually searched,
report the live track length still owed, and win a paired year-level test against the incumbent. If
any layer says no, the answer is no, and the deployed model stands.

That is the whole idea. The gate is not there to bless the strategy. It is there to make it as hard
as I can to fool myself, and to leave a written record when it works and when it does not.
