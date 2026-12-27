# Sharif Al-Mahmodi

### Evidence-first giant systems for problems the world underserves — Arabic AI, water, energy, health, education, security and software trust. Every claim measured, every limit printed.

Code can be forked. Trust, publish rights, and clean data cannot. I build
Python tools that measure those invisible dependencies — and publish the
tests, the unknowns, and the failure cases alongside the results.

| 60-second evidence | Measured |
|---|---|
| [Tanawub](https://github.com/sharifalmahmodi/tanawub-water) — intermittent water supply zone-rotation platform, TANAWUB tank-aware schedule optimiser, Arabic console | worst-decile 237.9 vs 185.5 L/capita/week (+28.3%), schedule-only 192.5 · EPANET Net3 benchmark, modelled households, no utility pilot claimed · CI equity gate + GitHub Action (v0.6.0) · 42 tests · v0.6.0 |
| [Ihtiyat](https://github.com/sharifalmahmodi/ihtiyat-meds) — medicine-continuity buffer-stock platform, IHTIYAT optimiser | -31.6% interrupted patient-days vs uniform cover · fragility AUC 0.794 · 25 tests · v0.4.0 |
| [SarfWazn](https://github.com/sharifalmahmodi/sarfwazn) — Remittance total-cost planning platform — SARFWAZN schedule optimizer, 1.72% vs 2.64% monthly cheapest on 1,775 real-price windows, hidden FX-margin audit, SDG 10.c analytics, Arabic console. | 1.72% vs 2.64% monthly cheapest on 1,775 real-price windows · CI corridor-cost gate + Action · 37 tests · v0.6.0 |
| [LahjaFair](https://github.com/sharifalmahmodi/lahjafair) — dialect-fair Arabic LLM evaluation platform, DHABT budget allocation, sequential regression gate, leakage audit, Arabic console | DHABT gap RMSE 0.0410 vs 0.0437 · gate 67.3% detection at 2,005 items · CI dialect-regression gate + Action · 28 tests · v0.6.0 |
| [Jalid ColdChain](https://github.com/sharifalmahmodi/jalid-coldchain) — logistics platform — cold-chain dispatch, JALID algorithm | 90.7% usable doses / 80.3% worst-band coverage on held-out benchmark (real OSM facilities + temperatures, simulation) · CI dispatch-coverage gate + Action · 28 tests · v0.6.0 |
| [Rujoo Learn](https://github.com/sharifalmahmodi/rujoo-learn) — education platform for catch-up after interrupted schooling, RUJOO algorithm | AUC 0.734 on 283k real interactions · simulator +19.6% retained vs curriculum order (labelled simulation) · CI learning-equity gate + Action · 40 tests · v0.6.0 |
| [Siyaj سياج](https://github.com/sharifalmahmodi/siyaj-shield) — Arab brand-impersonation shield, TAQLID cross-script lookalike scoring | TAQLID AUC 0.998 vs 0.744 Levenshtein · CI link-scan gate (SARIF) + Action · 52 tests · v0.6.0 |
| [Munawaba](https://github.com/sharifalmahmodi/munawaba-grid) — fair operations platform for ampere-subscription microgrids — MUNAWABA dispatch | worst feeder 69.4% vs 63.5% load-following across six Arab cities · CI dispatch-equity gate + Action · 29 tests · v0.6.0 |
| [Silsila Aid](https://github.com/sharifalmahmodi/silsila-aid) — beneficiary deduplication across charities without sharing names | AUC 0.994, sibling false-link 0.23%, CLK privacy matching · CI sibling-safety gate + Action · 32 tests · v0.6.0 |
| [Jaryan](https://github.com/sharifalmahmodi/jaryan-sync) — giant offline-first sync system, JARYAN algorithm | 685 vs 379 FIFO measured value at 25% byte budget · CI sync-schedule gate + Action · 35 tests · v0.6.0 |
|[MawjGate](https://github.com/sharifalmahmodi/mawjgate)— last-mile cyclone decision gate for Arabian Sea coasts | segment damaging-impact probability (IBTrACS since 1980, grouped AUC 0.922, leave-North-Indian-out 0.890), boat-recall/shelter gate, MARSA allocation, Arabic sheet · CI cyclone-allocation gate + Action · 34 tests · v0.6.0 |
|[JaradGate](https://github.com/sharifalmahmodi/jaradgate) — desert-locust surge gate and QAFZA team/pesticide allocation before fledging | AUC 0.796 on 12,475 FAO obs; QAFZA backtest 0.145 vs 0.089 · CI locust-surge gate + Action · 35 tests · v0.6.0 |
| [BirGate](https://github.com/sharifalmahmodi/birgate) — which wells go dry in 180 days, and which village gets the crew first? | Leave-well-out AUC 0.883 on 1,609 real USGS wells (31,477 samples) · NAWBA crew allocation beats probability-only order in 48-snapshot backtest (0.276 vs 0.244) · Arabic well sheet · CI well-drying gate + Action · 27 tests · v0.6.0 |
| [Unforkable Audit](https://github.com/sharifalmahmodi/unforkable-audit) — who can actually ship a fix if a maintainer disappears? | 253 tests · v0.3.0 lockfile coverage (uv/poetry/yarn/pnpm, 5 real lockfiles recovered in full) · 222-package pre-registered benchmark · 71/78 critical findings human-validated, all true |
| [Wuduh](https://github.com/sharifalmahmodi/wuduh-arabic-plain-language) — Arabic plain-language release gate | BAREC test MAE 1.695 · QWK 0.711 · within-2 levels 76.5% · 19 tests, CI green |
| [HeatShift Guard](https://github.com/sharifalmahmodi/heatshift-guard) — plan shifts around measured heat, not a fixed clock | Held-out-city WBGT MAE 0.69 °C (0.26 with wind) · 960-day policy backtest: 19.7 vs 284.3 violation-min/day · CI heat-safety gate + Action · 40 tests · v0.6.0 |
| [WadiShield](https://github.com/sharifalmahmodi/wadishield) — should this dry wadi crossing close today? | Leave-one-basin-out AUC 0.949 on 24 real USGS arid gauges (182,602 days) · closure policy catches 74–83% of flash surges alerting 5.8–7.0% of days · CI crossing-safety gate + Action · 33 tests · v0.6.0 |
| [FajrGate](https://github.com/sharifalmahmodi/fajrgate) — dust, fog or rain tomorrow: close school, delay, or normal day? | Leave-one-station-out AUC dust 0.817 / fog 0.910 / rain 0.953 on 94,579 real METAR station-days · MAFRAQ triage beats single-threshold policy · CI dawn-triage gate + Action · 44 tests · v0.6.0 |
| [SakanGate](https://github.com/sharifalmahmodi/sakangate) — aftershock-window re-occupancy and inspection-crew gate | AUC 0.798 on 890 sequences; SAKAN backtest 0.550 vs 0.472 · CI re-occupancy gate + Action · 37 tests · v0.6.0 |
| [OpenAPI Impact Guardian](https://github.com/sharifalmahmodi/openapi-impact-guardian) — who does your API change break? | 101 rules · 116 tests · v1.2.0 incl. webhooks/callbacks/response-header schemas · GitHub REST snapshots: 1,961 findings, 211 breaking |
| [OSS Supply Chain Guardian](https://github.com/sharifalmahmodi/oss-supply-chain-guardian) | 5 ecosystems · OSV matching · SBOM/SARIF · 151 advisories on a real run · 35 tests · v1.2.0 strict policy contract (expiring allowlist exceptions enforced) |
| [Data Quality Guardian](https://github.com/sharifalmahmodi/data-quality-guardian) — dataset profiling and rules gate before the dashboard | real METAR runs (Riyadh 88,467 rows, Aden 17,597) · 32 tests · v0.4.0 |
| [Semantic Retrieval Lab](https://github.com/sharifalmahmodi/semantic-retrieval-lab) — hybrid TF-IDF+BM25 with abstention, English + Arabic | Arabic Recall@1 0.750 / MRR 0.812 (legacy 0.000) · 10 tests · v1.1.0 |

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
| Offline test suite | **253 tests**; CI matrix Python 3.10–3.12; v0.3.0 parses uv/poetry/yarn/pnpm lockfiles (81/81, 77/77, 2048/2048, 1867/1867, 2220/2220 pairs recovered on five real public lockfiles) |
| Pre-registered benchmark | **222 real packages** (110 npm, 112 PyPI), design frozen before collection |
| Registry records collected | **222 / 222**, 433 findings, byte-identical offline replay |
| Human validation | **71 of 78 critical findings checked by hand — all 71 true** |
| Honest status | Frozen proof gate **NOT YET**: census incomplete, bulk workflows/CODEOWNERS and served TLS unmeasured — stated in the repo, not buried |

No single continuity score, deliberately. A green number built on unknown
publish authority would be worse than no number.

## Selected work

**[JaradGate](https://github.com/sharifalmahmodi/jaradgate)**
— offline desert-locust surge gate and QAFZA team/pesticide allocation before fledging, Arabic control sheet.

**[BirGate](https://github.com/sharifalmahmodi/birgate)**
— well-drying gate and crew allocation for sparse tape-reading well
networks. Predicts 180-day critical-crossing probability (AUC 0.883
leave-well-out, 1,609 USGS wells), adapted Maillet recession measured
before/after, original NAWBA allocation with district equity floor,
Arabic well sheet, MEASURE_FIRST refusal for short histories. Offline,
zero dependencies.

**[Wuduh — Arabic Plain-Language Gate](https://github.com/sharifalmahmodi/wuduh-arabic-plain-language)**
— Arabic official text is written far above the reading level of the
people it governs. Wuduh scores Arabic documents against the BAREC
readability corpus and gates releases on a target level, with conformal
intervals and an Arabic RTL report. Test MAE 1.695, QWK 0.711, within-2
76.5% (majority baseline MAE 2.591); limits and failure cases in the repo.

**[HeatShift Guard](https://github.com/sharifalmahmodi/heatshift-guard)**
— 2.4 billion workers face excessive heat; Gulf midday bans are fixed-clock
rules that stop safe mornings and miss dangerous humid evenings. HeatShift
estimates WBGT from temperature/humidity/hour/latitude, plans against a
conformal upper bound under ACGIH screening and jurisdiction stop rules,
and prints an English + Arabic RTL supervisor sheet. Held-out cities
(Aden, Baghdad, Dhaka, Seville): MAE 0.69 °C cheap-input, 0.26 °C with
wind, vs 3.47 °C for the simplified formula; coverage shortfall and the
physics-estimated reference are disclosed, not hidden.

**[WadiShield](https://github.com/sharifalmahmodi/wadishield)**
— A dry wadi crossing can turn lethal from rain that fell upstream, out of
sight, and most arid basins have no gauge. WadiShield turns daily rain into a
calibrated flash-surge danger probability and a CLOSE / WATCH / OPEN decision,
offline, with an Arabic RTL crossing sheet. Proven leave-one-basin-out on 24
real USGS arid gauges (182,602 basin-days, instrument discharge labels):
AUC 0.949 vs 0.883 for a 3-day-rain rule and 0.621 for unmodified SCS-CN
runoff; its asymmetric-cost closure policy catches 74–83% of surges while
alerting on 5.8–7.0% of days. The failing basin (AUC 0.382) is printed in
the benchmark, not hidden; Arabian-wadi transfer is a pilot to validate, not
a claim.

**[FajrGate](https://github.com/sharifalmahmodi/fajrgate)**
— The same visibility number demands opposite actions by cause: dust keeps
children indoors all day, fog delays the start two hours, rain avoids wadis.
FajrGate predicts tomorrow's low-visibility *cause* probabilities from
forecast aggregates, routes them to school/road/outdoor-work actions with
MAFRAQ (my cause-conditional triage algorithm: declared cost matrices plus
odds-space safety inflation calibrated on held-out stations), and prints an
Arabic RTL dawn sheet, offline. Proven leave-one-station-out on 27
Arab/North-Africa stations (94,579 station-days, real METAR labels): dust
AUC 0.817, fog 0.910, rain 0.953; humidity-adapted emission flux beats the
fixed-threshold scheme (0.750 vs 0.740) after a sector-dryness variant was
measured and rejected in the open. ERA5 forecast proxy and Yemen-pilot
limits are printed in the README, not buried.

**[OSS Supply Chain Guardian](https://github.com/sharifalmahmodi/oss-supply-chain-guardian)**
— Inventories lockfiles across five ecosystems, matches pinned versions
against OSV.dev, and scores risk explainably: every point has a named
reason. CycloneDX SBOM, SARIF, HTML report, CI policy with expiring
exceptions. Standard library only, 35 offline tests; v1.2.0 refuses malformed policies by field name and enforces allowlist reason + expiry. Real run: 9 packages,
**151 de-duplicated advisories**, policy gate failed as it should.

**[OpenAPI Impact Guardian](https://github.com/sharifalmahmodi/openapi-impact-guardian)**
— Know who an API change breaks before you ship it. A direction-aware
semantic diff (**101 rules**, incl. webhooks, callbacks and response-header schemas since v1.2.0) joined with privacy-safe traffic aggregates,
declared consumers, and recorded-payload verification. **116 offline
tests.** Measured on two commit-pinned snapshots of GitHub's own REST API,
367 days apart: **1,301 operations, 1,961 findings, 211 breaking**.

**[Data Quality Guardian](https://github.com/sharifalmahmodi/data-quality-guardian)**
— `dqguard` profiles a dataset before it reaches a dashboard: missing
values, duplicates, text-typed numbers, outliers, category drift, and
version-to-version comparison, with a transparent score a pipeline can
gate on. v0.4.0, 32 tests; malformed rules documents are refused by field name instead of silently ignored. It caught 806 silently shifted rows in a public
Superstore mirror that a spreadsheet scroll would never show.

**[Semantic Retrieval Lab](https://github.com/sharifalmahmodi/semantic-retrieval-lab)**
— Hybrid TF-IDF + BM25 with reciprocal rank fusion, a coverage-based
abstention guardrail, and an offline evaluation harness. v1.1.0 adds Arabic retrieval (30 Arabic Wikipedia intros, 23 labelled paraphrase queries: Recall@1 0.750, MRR 0.812, where the legacy tokenizer scored 0.000 by deleting Arabic; 10 tests). Recall@3 and MRR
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

Piloting the strongest systems with real users (Siyaj brand shield, Silsila Aid charity dedup, Tanawub water rotation) — sixteen flagships now ship a CI policy gate + composite GitHub Action (v0.6.0) so a regression in equity, safety, or cost fails a pipeline by name — keeping every flagship's CI/tests/benchmarks green, and finishing my final year. I would rather ship one system that withstands engineers' questions than ten that only look finished.

**Contact:** sharriiff7155@gmail.com · Sanaa, Yemen (UTC+3)

<sub>Open to scholarships, research internships, and remote work in software
security, AI, and data — especially where evidence matters more than
adjectives.</sub>
