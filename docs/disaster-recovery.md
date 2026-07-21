# Disaster recovery: single-node by design

The live system runs unattended on one cloud VM. That is a deliberate choice, not
an oversight. I did not build a hot standby, a multi-zone failover, or a
replicated database. Instead I made the whole node reproducible and I drill the
rebuild. Recovery is the redundancy.

This document describes that design: the tradeoff I accepted, what state is
backed up and how often, where it goes, the restore procedure at a conceptual
level, the off-node liveness monitoring that catches a dead node, and the
quarterly drill that keeps the runbook honest. Strategy internals, credentials,
hostnames, addresses, and infrastructure secrets are omitted deliberately; this
is the reliability engineering, not the operational secrets.

## Why single-node, and the tradeoff I took

A hot standby buys you seconds-to-minutes of continuity at the cost of standing
infrastructure that has to be paid for, patched, and reconciled every day. For a
daily-cadence book that acts once each morning and archives once each afternoon,
that continuity is worth very little. The failure I actually care about is not
"the node was down for twenty minutes," it is "the node came back in a subtly
wrong state and traded on it." A second node does nothing for that failure mode
and adds a new one: two copies of local state that can silently diverge.

So the redundancy I invested in is a fast, tested rebuild rather than a live
replica. The explicit tradeoff: if the node dies mid-session I can miss a trading
day. I decided a missed day is an acceptable, bounded, fail-closed outcome, and
that trading a day on corrupted state is not. The whole system is built to treat
the broker as the system of record and everything local as cache, which is what
makes a clean rebuild safe: after a restore, position reality comes from the
broker, and local state is reconciled against it rather than trusted over it.

The claim only means something if I can back it. Full rebuild from a bare VM is
estimated at 15 to 25 minutes end to end, and I have measured it (see the drill
section).

## The single point of failure, stated plainly

Losing the node, with no backup, would lose the following, none of which lives in
version control:

- The environment and credentials file: broker and data-vendor API keys, the
  alerting credential, the monitoring-API key, and dashboard auth.
- The deployed model artifact. It is committed to the repo, but a from-scratch
  retrain (roughly half an hour of compute) would not be byte-identical, which
  breaks the reproducibility chain that lets me regenerate a published number
  exactly. I would rather restore the exact artifact than re-derive an
  almost-identical one.
- Position-tracking state files. These hold the continuity the broker cannot give
  back on its own: entry dates, holding-period timers, and per-position audit
  trail. Without them the executor can rediscover open positions from the broker,
  but it loses the timing history that governs the book.
- The issued-key store for the monitoring API. Any client keys would otherwise
  have to be reissued.
- The scheduled-job table. It lives in the user crontab, not in git.

What is *not* at risk, and why the backup can stay tiny:

- All code, configs, and documentation. A single pull from the private repo
  restores every line of it.
- The historical price dataset. The morning refresh re-fetches it from the data
  vendor under an API-quota budget; a full re-fetch is minutes, a delta is
  faster.
- The runtime environment. The dependency set is frozen to a committed manifest
  and rebuilt from it, so the venv is reproduced, not backed up.

The design goal falls out of that split: back up only the irreproducible state,
and make everything else a rebuild step.

## What is backed up, and how often

A scheduled job runs every weekday evening, after the book has acted and
archived for the day. It tars the irreproducible state listed above (the
credentials file, the deployed model artifact, the position-state files, the
API-key store, the latest signal outputs, the reverse-proxy config, and a
snapshot of the crontab) and uploads the archive to external object storage. The
compressed archive is on the order of tens of kilobytes.

Two properties make the backups trustworthy rather than just present:

- **Every archive carries a manifest.** Git HEAD at backup time, the file list,
  and per-file sizes are embedded inside the tarball. A restore prints the
  manifest before it touches anything, so the operator sees exactly what state
  and which code revision they are about to bring back.
- **Retention is bounded and cheap.** The last 90 weekday archives are kept,
  roughly four and a half months of history. At that size the entire retained
  history is a few megabytes and the storage bill rounds to sub-cent per month.

Listing recent backups and inspecting a manifest without extracting anything are
first-class operations, not afterthoughts, because the first thing you do in a
real incident is confirm you have a good, recent, correctly-stamped restore point
before you commit to it.

## The restore procedure, conceptually

The runbook is a numbered sequence. At the altitude that matters here it is these
ordered steps:

1. **Provision a fresh node** matched to production: the same instance class,
   disk size, and pinned OS LTS. Specs are matched deliberately, because a drill
   once passed on a mismatched OS image and machine type that would not have
   matched production under load.
2. **Install system dependencies and a pinned interpreter.** The virtualenv is
   built on an explicitly pinned interpreter version, not the system default. A
   drill caught this: the two differed, and "it is Python 3, it will be fine" was
   wrong.
3. **Clone the private repo** using a stored access token kept in a password
   manager. (The token handling is itself a documented weakness; see the drill
   findings.)
4. **Rebuild the environment** from the frozen dependency manifest. This
   reproduces the runtime rather than restoring it, and completes in about a
   minute.
5. **Restore state from the latest archive.** One command pulls the most recent
   tarball from object storage, prints its manifest, and extracts the
   irreproducible state into place.
6. **Reinstall the scheduled jobs** from the crontab snapshot captured inside the
   backup, so the schedule is an exact reproduction of what was running rather
   than a hand-reconstruction. A documented fallback reconstructs it from the
   operations handoff notes if the snapshot is ever unavailable.
7. **Bring the services up**: the dashboard service, the monitoring-API service,
   and the TLS reverse proxy that fronts them. External access goes through the
   reverse proxy; the application port itself is not exposed at the firewall.
8. **Repoint the off-node liveness probe** at the new host (covered below). This
   step exists because forgetting it leaves a monitor that pages forever while
   watching nothing.
9. **Verify before trusting.** A fast pre-flight, placing no orders, confirms the
   model artifact loads, the credentials are valid, the broker is reachable, and
   both service apps import cleanly. A slower verify, only after services are up,
   re-scores signals against the deployed artifact, runs the executor in a
   dry-run that reaches the broker but places nothing, checks the dashboard
   health endpoint, and runs the dashboard regression suite. That suite exists
   because a smoke test that only imports modules and curls a health URL cannot
   catch a front-end regression that renders every panel as a silent zero.
10. **Cut over and decommission** the old node, but only after the verify block
    fully passes.

The ordering is the load-bearing part. Verification gates the cutover, and the
liveness-probe repoint is a named step rather than a thing you remember to do,
because both are exactly what gets skipped under pressure.

## Off-node liveness: the dead-man switch

A single node cannot reliably tell you it has died, because the thing that would
send the alert is the thing that is down. So the liveness check lives off the
node. An external uptime probe hits the system's health endpoint every few
minutes. If the endpoint stops answering, an alert policy pages by email. Because
the probe and the alerting both run off the node, they keep working precisely
when the node does not, which is the guarantee a self-hosted monitor cannot make
about its own host.

This is the piece that makes single-node defensible operationally. The bet is not
"the node never fails," it is "when the node fails I find out in minutes from
something that does not depend on the node, and I can rebuild it inside the
window I have drilled."

## The drill

A runbook you have not executed is a hypothesis. I exercise this one about once a
quarter against a parallel, disposable node built from the latest backup.

The drill runs the core of the procedure: provision, install, clone, rebuild the
environment, restore state, and run the no-orders pre-flight that proves the
restore, the credentials, and the model-load chain all work together. It
deliberately stops short of installing the schedule or starting the live trading
services, for a specific reason: the drill node and production share the same
broker paper account, so bringing executors up on both would double-act against
one account. Proving the restore-and-authenticate-and-load core is sufficient to
validate DR; proving it by accidentally trading twice is not.

The core drill completes in a few minutes. The full end-to-end rebuild, including
bringing services up and repointing liveness, is the 15-to-25-minute figure. The
drill node is then torn down. The whole exercise costs about ten cents of compute
plus a sub-cent object-storage retrieval, so cost is never a reason to skip it,
and skipping it would mean I do not actually have DR, only a document claiming I
do.

## What the drill has caught

The reason to drill is that the failures are never the ones you would have
guessed. Every gap below was found by running the procedure, not by reading it,
and every one was folded back into the runbook:

- The base OS image and the instance class did not match production. Fixed to
  match, with a cheaper class allowed for drills only.
- The virtualenv had to be built on a specific pinned interpreter, not the system
  default. The two versions differed.
- There was no frozen dependency manifest at all. The drill could not reproduce
  the environment, so I froze and committed one.
- An environment-variable name in the verify script was wrong, so the smoke test
  would have failed a clean restore for the wrong reason.
- The repo access token was plaintext-visible in a stored remote URL to anyone
  with shell access on the node. Flagged for rotation, with a move to key-based
  auth recommended as the durable fix.
- The scheduled-job table lived only in the crontab and was not captured
  anywhere. The daily backup now snapshots it, turning a hand-reconstruction step
  into an exact restore.

None of these would have surfaced from re-reading the document. They surfaced
because the drill actually failed on them, which is the entire point of drilling:
the value is in the gaps, not the pass.

## Closing note

This is an engineering and reliability writeup. Strategy source, model artifacts,
feature engineering, parameters, thresholds, hostnames, addresses, bucket names,
and credentials are not published here, by design. Nothing above depends on those
details to make its point.
