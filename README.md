# Sharif Al-Mahmodi

### Evidence-first tools for software supply-chain security, APIs, and data quality.

Code can be forked. Trust, publish rights, and clean data cannot. I build
Python tools that measure those invisible dependencies — and publish the
tests, the unknowns, and the failure cases alongside the results.

Final-year Information Technology student at Saba University, based in Sanaa,
Yemen. I am building toward software security, AI, and data engineering,
one verifiable system at a time.

---

## Flagship — [Unforkable Audit](https://github.com/sharifalmahmodi/unforkable-audit)

**Who could actually ship a fix to your users if a maintainer, account, or
domain disappeared?**

A correct patch in a fork reaches nobody if no one can publish it under the
package name users already depend on. Unforkable Audit is a read-only,
standard-library-only Python CLI that joins the public signals about package
names, publish rights, repository ownership, release workflows, domains,
DNS, and TLS into one dated, replayable piece of evidence — with a removal
drill, and with *unknown* shown explicitly instead of hidden inside a score.

| Evidence, not adjectives | Measured |
|---|---|
| Offline test suite | **239 tests**; CI matrix Python 3.10–3.12 |
| Pre-registered benchmark | **222 real packages** (110 npm, 112 PyPI), design frozen before collection |
| Registry records collected | **222 / 222**, 433 findings, byte-identical offline replay |
| Human validation | **71 of 78 critical findings checked by hand — all 71 true** |
| Honest status | Frozen proof gate **NOT YET**: census incomplete, bulk workflows/CODEOWNERS and served TLS unmeasured — stated in the repo, not buried |

No single continuity score, deliberately. A green number built on unknown
publish authority would be worse than no number.

## Selected work

**[OSS Supply Chain Guardian](https://github.com/sharifalmahmodi/oss-supply-chain-guardian)**
— Inventories lockfiles across five ecosystems, matches pinned versions
against OSV.dev, and scores risk explainably: every point has a named
reason. CycloneDX SBOM, SARIF, HTML report, CI policy with expiring
exceptions. Standard library only, 22 offline tests. Real run: 9 packages,
**151 de-duplicated advisories**, policy gate failed as it should.

**[OpenAPI Impact Guardian](https://github.com/sharifalmahmodi/openapi-impact-guardian)**
— Know who an API change breaks before you ship it. A direction-aware
semantic diff (**84 rules**) joined with privacy-safe traffic aggregates,
declared consumers, and recorded-payload verification. **103 offline
tests.** Measured on two commit-pinned snapshots of GitHub's own REST API,
367 days apart: **1,301 operations, 1,961 findings, 211 breaking**.

**[Data Quality Guardian](https://github.com/sharifalmahmodi/data-quality-guardian)**
— `dqguard` profiles a dataset before it reaches a dashboard: missing
values, duplicates, text-typed numbers, outliers, category drift, and
version-to-version comparison, with a transparent score a pipeline can
gate on. v0.2.0, 17 tests. It caught 806 silently shifted rows in a public
Superstore mirror that a spreadsheet scroll would never show.

**[Semantic Retrieval Lab](https://github.com/sharifalmahmodi/semantic-retrieval-lab)**
— Hybrid TF-IDF + BM25 with reciprocal rank fusion, a coverage-based
abstention guardrail, and an offline evaluation harness. Recall@3 and MRR
1.000 on its small labelled set — scoped in the README as proof of harness
behaviour, not production quality.

**[FocusGuard AI](https://github.com/sharifalmahmodi/focusguard-ai)**
— MediaPipe eye-aspect-ratio attention states with personal calibration,
blink rejection, and session analytics. 23 logic tests; camera layer
limitations disclosed.

Earlier data work: [layoffs-data-analysis](https://github.com/sharifalmahmodi/layoffs-data-analysis)
(SQL cleaning and EDA, 2,361 raw rows to 1,995 clean) and
[sales-dashboard-powerbi](https://github.com/sharifalmahmodi/sales-dashboard-powerbi)
(star schema and DAX; preview labelled as Python-drawn, not a Power BI
screenshot).

## How I work

- **Real inputs first.** Live registries, OSV.dev, GitHub's own API contract —
  synthetic data only for edge-case tests.
- **Unknown is a result.** Missing evidence is reported as missing, never
  averaged away or counted as a win.
- **Claims must survive re-running.** Offline tests, CI across Python
  versions, dated snapshots, published failure cases.
- **Smaller and auditable beats bigger and vague.** Standard library where
  possible; no telemetry, no account, no source code leaving the machine.
- **AI assistance, disclosed.** These projects are built with substantial AI
  assistance, directed, reviewed, and human-validated by me. The tests and
  proof gates exist so no claim here has to be taken on trust — run them.

## Stack

Python · Git and GitHub Actions · REST APIs · SQL / SQLite · SARIF / SBOM ·
data analysis · software supply-chain security · PHP / Laravel

## Current focus

A real-user pilot of Unforkable Audit, open-source software security, and
finishing my final year. I would rather ship one tool that withstands
engineers' questions than ten that only look finished.

**Contact:** sharriiff7155@gmail.com · Sanaa, Yemen (UTC+3)

<sub>Open to scholarships, research internships, and remote work in software
security, AI, and data — especially where evidence matters more than
adjectives.</sub>
