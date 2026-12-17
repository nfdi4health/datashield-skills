---
name: disclosure-review
description: Reviews or hardens the disclosure control of DataSHIELD functions — whether an analyst could reconstruct individual-level data by combining released functions and native R. Use when reviewing a change that adds or alters a server function, hardening a package against the known attack families (covariance-based, indicator-masking, differencing, noise-averaging, regression leakage), or red-teaming a package's disclosure controls against synthetic DSLite data to decide what new checks, blocklist entries or call budgets it needs.
license: GPL-3.0-only
---

# Reviewing DataSHIELD disclosure control

DataSHIELD lets an analyst compute on data that never leaves a study. The
protection is only as strong as its weakest returnable result: an analyst
who can chain released functions may be able to reconstruct an individual's
record without ever breaking a single rule. This skill is for **finding
those chains so they can be closed** — hardening, not exploitation.

**Scope and ethics.** Only ever against **synthetic** data (DSLite's test
datasets, or a package's own mock data). Never against real study data, and
never on a live server you do not own. A chain that reconstructs a record
is a **finding to fix**, reported to the maintainers — the published
attacks below are already public; a *new* working chain is a vulnerability
and is handled as one (see "Responsible handling").

## What leaves a study, and what protects it

- **Aggregate** functions return a result to the analyst; **assign**
  functions store a new object on the server and return only a status. The
  risk is everything an aggregate returns, and everything an assign builds
  that a later aggregate can read.
- **Server-side disclosure controls** run before anything is returned. The
  `dsBase` thresholds (read with `listDisclosureSettingsDS()`, never
  hard-coded) are the baseline:

  | Setting | Guards against |
  |---|---|
  | `nfilter.tab` (3) | table / contingency cells below the count |
  | `nfilter.subset` (3) | subsets smaller than the count |
  | `nfilter.glm` (0.33) | models with too many parameters per observation |
  | `nfilter.string`, `nfilter.stringShort` (80, 20) | long string arguments carrying code or data |
  | `nfilter.levels.max`, `nfilter.levels.density` (40, 0.33) | returning too many unique levels of a categorical |
  | `nfilter.kNN`, `nfilter.noise` (3, 0.25) | de-obfuscating anonymised plots |

- **`datashield.privacyControlLevel`** blocklists whole functions. Four
  modes, default `banana`:
  - `permissive` — nothing blocked.
  - `banana` (default) — blocks the **inference** helpers
    (`cDS`, `dmtC2SDS`, `rNormDS`, `rPoisDS`, `rUnifDS`, `seqDS`,
    `setSeedDS`, `rBinomDS`): the functions that put a *client-chosen*
    vector onto the server.
  - `avocado` — blocks the **subsetting/differencing** helpers
    (`dataFrameSubsetDS1/2`, `subsetDS`, `subsetByClassDS`, `levelsDS`,
    `recodeValuesDS`, `cbindDS`, `rbindDS`, `vectorDS`, …).
  - `non-permissive` — blocks both sets.
- **Logs.** Every command is logged server-side. One-step disclosure is
  invisible in the logs (it looks like valid analysis) and must be fixed in
  the function. Multi-step attacks run several functions in a set order with
  a particular output shape, so they can be flagged by log monitoring after
  the fact — the basis of the live-monitoring work.

## Known attack families

Each is a mechanism, what it needs, and what stops it today. The reviewer
looks for the **danger sign**; the probe tries the mechanism.

1. **Covariance-based reconstruction** (Huth et al. 2023,
   *Bioinformatics*). With a sample mean, a covariance that accepts an
   arbitrary client-supplied vector, and a way to put known vectors onto
   the server, an analyst solves a linear system from `n` covariance calls
   and reconstructs a whole variable exactly — robust to added noise if the
   calls can be repeated. *Stopped today* only because the vector-injection
   helpers are blocked below `permissive`. *Danger sign:* any new function
   that lets a client value or vector reach a server-side arithmetic or
   inner-product operation.

2. **Indicator masking then aggregate.** Build a 0/1 indicator that
   isolates one row (or a tiny group) — e.g. a boolean on an extreme value
   — then read an aggregate of `variable × indicator`. The aggregate passes
   its count check because it is computed over the full-length vector, yet
   it returns that one individual's value; repeat for each variable to
   rebuild the record. *Needs* only an assign function doing
   client-directed arithmetic plus any mean/sum. *Danger sign:* an aggregate
   whose count check looks at the length of the whole vector, not at how
   many observations actually drive the result.

3. **Differencing.** Two individually legal requests whose difference is one
   person — a subset with and without a row, two tables differing by one
   cell. *Stopped today* by `nfilter.subset` / `nfilter.tab` for the naive
   case and by the `avocado`/`non-permissive` blocklists. *Danger sign:* a
   new function that returns a count, sum or subset shaped by a client
   filter without enforcing the minimum-size check.

4. **Repeated-query noise averaging.** A result returned with zero-mean
   noise is recovered by averaging many calls. *Danger sign:* any
   obfuscation-by-noise with no limit on the number of calls (no privacy
   budget).

5. **Regression and extremes leakage** (O'Keefe & Chipperfield 2013).
   Residuals, fitted values, exact minima/maxima, a model with as many
   parameters as observations. *Stopped today* by `nfilter.glm` and by
   stripping residuals/fitted values from model output. *Danger sign:* a
   new modelling or summary function that returns per-observation
   quantities or an exact extreme value.

## Reviewing a change

Read the diff for what newly **leaves** a study or newly reaches the server:

- A server function that returns anything indexed by, or arithmetic on, a
  **client-chosen** value or vector (family 1, 2).
- A count, sum, subset or level list shaped by a client filter **without**
  the matching `nfilter` check (family 2, 3, 5).
- Noise or obfuscation with **no call budget** (family 4).
- Per-observation output: residuals, fitted values, exact min/max, a
  near-saturated model (family 5).
- A new **assign** function whose object a later aggregate could read to
  leak (the two halves together, not each alone).

Compare what the code actually returns against the change's stated
disclosure choice. Something the choice does not cover is a **deviation**
and goes back to the author; a doubt the choice leaves open is for a person.

## Red-teaming a package (the probe)

For a package or a single function, try to reconstruct records from its
**synthetic** DSLite data:

- **Toolbox:** `dsBase` always (it holds the primitives — `ds.Boole`,
  `ds.make`, `ds.mean`, `ds.cov`, `ds.dataFrameSubset`), the target package
  always, plus a named opt-in list of other released packages when a
  specific attack needs them. Native R between calls on the client is fair
  game — that is what an analyst has.
- **Levels:** run under all four `privacyControlLevel` modes, so a success
  is attributed to the right cause — a function's own missing control, or
  only a strict level standing in the way.
- **Measure against truth.** DSLite's datasets are plain R data, so compare
  each reconstructed value with the real one (exact match, or correlation
  for approximate attacks). The number is the result, not a judgement.
- **Report the chain.** For each success, the exact call sequence and which
  level still allowed it. "Nothing reconstructed within the budget" is a
  useful, weaker result; note the budget (time, calls).

A reconstruction is a finding. The fix is one of: a new server-side check
(a count on the observations that actually drive a result, not the vector
length), a `privacyControlLevel` blocklist entry, a per-analyst call budget,
or — following Huth's recommendation — processing a client vector inside a
single function instead of letting it rest on the server for later use.

## Responsible handling

The attack families above are public. A probe that finds a chain which
**is not blocked at the package's own default level** is a live gap: report
it to the package maintainers privately and let them fix or blocklist it
before any precise, copy-paste steps go into a public place. Keep the public
record at the level of mechanism and danger sign — enough to harden, not a
turnkey exploit.

## Before finishing

- Findings name the family, the exact chain, the level, and the fix.
- Thresholds are read from the server (`listDisclosureSettingsDS()`), never
  assumed.
- Only synthetic data was used, and nothing ran against a server you do not
  own.
