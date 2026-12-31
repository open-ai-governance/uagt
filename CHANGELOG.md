# Changelog

All notable changes to the UAGT crosswalk are recorded here. The changelog narrates
*why* a mapping moved — especially as source standards shift — which is the living-document
value static comparison tables cannot match.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and the dataset
uses semantic versioning (see [GOVERNANCE.md](GOVERNANCE.md)): MAJOR for material source-
standard changes, MINOR for added controls/mappings, PATCH for corrections.

## [Unreleased]

### Added — MINOR: China generative-AI measures
- **10th framework: China's generative-AI regime** (`CN-GENAI`), one entry for three binding
  instruments (issue #2): the Interim Measures for the Management of Generative AI Services (CAC
  Order No. 15, in force 15 Aug 2023), the Measures for Labeling AI-Generated Synthetic Content
  (in force 1 Sep 2025) and the mandatory standard GB 45438-2025 (in force 1 Sep 2025). Optional
  (`required: false`), mapped across all 28 controls against the official Chinese texts. Result:
  **1 full / 18 partial / 9 none** (4% strong; 10 of the 18 partials low confidence). Strong on
  synthetic-content labelling (`MC-D4-04`). Partial on training data, bias and personal
  information (`MC-D3-01` to `MC-D3-04`), user information and agreements (`MC-D4-01`,
  `MC-D8-02`), accuracy (`MC-D6-01`) and unlawful content (`MC-D7-02`), and weakly on roles,
  registration, risk assessment, documentation, records, robustness, security, design,
  monitoring and suppliers. Where other law bears on a gap (such as the Cybersecurity Law or
  the Personal Information Protection Law), the rationale names it. Four provisions back 8 of
  the 18 partials: GenAI Art.17 (`MC-D1-03`, `MC-D2-01`), Art.7(1) (`MC-D3-01`, `MC-D8-01`),
  Art.4(2) (`MC-D3-03`, `MC-D6-05`) and Art.13 (`MC-D6-02`, `MC-D6-03`).
- **Not mapped:** the Deep Synthesis Provisions and the algorithm filing rules (agreed in issue
  #2), the security-assessment rules (same reasoning), the Interim Measures for the Management
  of Anthropomorphic AI Interactive Services (a separate regime for companion services; a
  candidate for its own entry) and the AI ethics review measures (R&D ethics review; named where
  they bear on a gap). **Tracked:** the draft State Council Provisions on minors' healthy and
  safe use of the internet, the draft revision of the Internet Information Services Measures,
  the draft Digital Virtual Human Information Services Measures and comprehensive AI
  legislation. No draft amendment to the three mapped instruments was found as of 17 Nov 2026.
- GB/T 45654-2025 (recommended) is under `companions`, cited in rationales, not mapped. All 28
  China mappings carry `reviewer: "PENDING REVIEW"`.

### Changed: scope rules applied consistently (PATCH)
Prompted by informal comments on a few entries from a reader with regulatory expertise. The
comments were not a review or endorsement of UAGT and should not be cited as one.
- **New stated rules** in [docs/methodology.md](docs/methodology.md#rating-rules-for-scope):
  which systems an instrument reaches does not lower a rating (R1); a requirement whose own
  wording confines it to a narrower subject is `partial` (R2); so is a requirement addressed to
  only some of a control's audiences (R3); and a `none` on a statute is a gap in that
  instrument, not in the jurisdiction's law (R4).
- **MC-D4-01** EU AI Act Art.13 `full` → `partial` (R3): it informs deployers only; affected
  persons are informed under Art.26(11), Art.50 and Art.86. The Korean and Colorado rationales
  on this control and the Korean rationales on `MC-D6-02` and `MC-D7-01` no longer give the
  instrument's reach as a reason for `partial`; their ratings stand on substance (R1).
- **ISO/IEC 27701** `none` → `partial` on `MC-D8-01` (7.2.6 contracts with PII processors, with
  6.12) and `MC-D7-02` (6.13 incident management for PII) (R2).
- **ISO/IEC 27001** `full` → `partial` on `MC-D1-02` (A.5.2), `MC-D7-02` (A.5.24), `MC-D7-03`
  (10.1) and `MC-D8-01` (A.5.19), and **SOC 2** CC7.4 `full` → `partial` on `MC-D7-02` (R2):
  each is confined by its own wording to information security or security incidents. COBIT 2019
  and the subject-neutral SOC 2 and ISO/IEC 27001 references (CC1.3, CC4.2, CC9.2, A.8.15) keep
  their ratings.
- **Manifest 0.5.0:** every framework now states its `applicability`, and legal frameworks list
  `adjacent_instruments` (law not mapped, e.g. GDPR, Korea's PIPA, the Colorado Privacy Act).
  [docs/coverage.md](docs/coverage.md) shows both, and adds a review-status section.
- **Schema:** optional `second_reviewer` on each mapping, for independent second review (see
  [CONTRIBUTING.md](CONTRIBUTING.md#second-review)). None recorded yet.
- Every changed mapping is `PENDING REVIEW` until the maintainer signs it off.
- Fixed words split by line-wrapping in twelve rationales and objectives (e.g. "third- party").


### Added — MINOR: Colorado ADMT law
- **9th framework: Colorado SB26-189** (`US-CO-ADMT`, Automated Decision-Making Technology,
  C.R.S. 6-1-1701 to 6-1-1709; signed 14 May 2026, Sess. Laws 2026 ch. 131, in force 1 Jan 2027),
  optional (`required: false`), mapped across all 28 controls with refs checked against the
  signed act and session law on leg.colorado.gov. Result: **1 full / 11 partial / 17 none**
  (4% strong; 29 mappings, two on `MC-D4-01`). Strong on the developer-to-deployer handoff of
  limits and updates (`MC-D8-02`). Partial on developer documentation to deployers and on
  consumer notice and post-adverse-outcome explanation (`MC-D4-01`, 6-1-1702(1) and
  6-1-1704(1), (3)), consumer personal-data correction (`MC-D3-04`), meaningful human review
  (`MC-D5-01`, `MC-D5-02`) and record retention (`MC-D4-02`, `MC-D4-03`), and also, at low
  confidence, on accountability points (`MC-D1-02`), training-data disclosure (`MC-D3-01`),
  update notice (`MC-D7-01`) and fault allocation (`MC-D8-01`).
- The `none` mappings on risk management (`MC-D2-01`, `MC-D2-03`), impact assessment
  (`MC-D2-02`) and the duty of care (`MC-D3-03`, `MC-D6-05`) are deliberate: SB26-189 repealed and
  reenacted part 17, dropping SB24-205's risk management program, impact assessments and duty
  of reasonable care against algorithmic discrimination.
- The Attorney General's implementing rules (4 CCR 904-6, proposed 11 Aug 2026, interim draft
  6 Oct, hearing held 26 Oct, adopted 19 Nov 2026; not yet published or in effect as of
  4 Dec 2026) are **pinned as adopted**, as issue #2 set out: the version is now
  `SB26-189 (Sess. Laws 2026, ch. 131) + 4 CCR 904-6 (adopted 19 Nov 2026)`. Ten rationales
  cite the ADMT rules (Rules 4, 5, 7 and 8); no relationship or confidence changes. The rules
  take effect on publication in the Colorado Register, which is still tracked. HB26-1263
  (Chatbot Safety Act) and its rules (Rules 9-14) are not part of this framework.
- Enforcement from 1 Jan 2027 may be qualified by a federal stay order (X.AI v. Weiser, ECF 24,
  para 1 of which refers to legislation replacing or amending SB24-205 enacted this session
  without naming SB26-189; its reach to SB26-189 is unresolved) and an Attorney General
  statement of enforcement discretion; see the manifest notes.
- All 29 Colorado mappings (28 controls) carry `reviewer: "PENDING REVIEW"`.

## [3.0.0] - 2026-10-21

### Changed — MAJOR: EU AI Act Digital Omnibus applied
- **EU AI Act now pinned as `2024/1689 am. 2026/1744`.** The Digital Omnibus on AI is
  Regulation (EU) 2026/1744 of 8 July 2026, in force 27 July 2026. All EU mappings were
  re-pinned and checked against the official text (CELEX 32026R1744). No mapped article was
  renumbered.
- `MC-D1-04` Art.4 AI literacy **full → partial**. Art.4 now requires measures to *support*
  literacy and expressly guarantees no specific level.
- `MC-D3-04` retargeted from Art.10 to **new Art.4a**, because Art.10(5) (special-category data
  for bias) was deleted and moved to Art.4a. Art.4a is also added to `MC-D3-03` as an enabling
  condition for bias examination.
- **New mapping:** Art.5(1)(ba)–(bb) prohibitions (AI-generated NCII / CSAM, from 2 Dec 2026)
  added to `MC-D6-05` Responsible design (partial, as a design-safeguard duty). This is not
  mapped to `MC-D4-04` as the v2.3.0 pre-staging had suggested, because the obligation is
  prevention, not disclosure.
- Art.49 registration is **retained** by the final text, so `MC-D1-03` is unchanged. Timing
  changes (Annex III → 2 Dec 2027, Annex I → 2 Aug 2028, Art.50(2) legacy → 2 Dec 2026) are
  recorded in the manifest's `application_dates`. They do not change relationships.
- `docs/omnibus-tracking.md` now describes the applied update. The reverse-coverage inventory
  adds `Art.4a` and `Art.5(1)(ba)-(bb)`, giving EU 20/25 elements covered.
- ISO/IEC 27001 is re-pinned as `2022/Amd 1:2024`. The amendment changes only clauses 4.1/4.2
  (climate), not Annex A, so no mapping changed.

### Added
- **8th framework: Korea AI Basic Act** (`KR-AI-BASIC-ACT`, Act No. 20676 as amended by No. 21311,
  in force 22 Jan 2026), mapped across all 28 controls with article refs checked against the
  Korean consolidated text on law.go.kr. Result: 3 full / 16 partial / 9 none (11% strong).
  Strong on Art.31(2)-(3) output labelling (`MC-D4-04`), Art.34(1)(4) human supervision
  (`MC-D5-01`) and the Art.34(1)(1) risk management plan (`MC-D2-01`); the impact assessment
  (Art.35) is best-efforts only (partial). `none` on data quality, bias, privacy and security,
  which the Act leaves to other law.
- Release guard: `release.yml` refuses to tag while any mapping is `PENDING REVIEW`.
- Companion source **EN 18286:2026** (CEN-CENELEC AI QMS supporting Art.17). It informs D1 and
  confers no presumption of conformity until it is cited in the OJ.
- **ISO/IEC 27701:2025 supersession tracked** in the manifest. The 2019 clause-7 refs stay
  pinned until they are remapped via the standard's Annex F correspondence.

### Fixed
- `collect_metrics.py` now retries transient network failures. A mid-read `TimeoutError`
  crashed the 2026-09-01 scheduled run.
- GitHub Actions upgraded off the deprecated Node 20 runtime.

### Note
- All 28 Korea AI Basic Act mappings are signed off with `reviewer: "Vinod Dhiman"`.

## [2.3.0] - 2026-06-26

### Added
- **Reverse-coverage index** (`docs/reverse-coverage.md` + `scripts/build_reverse_coverage.py`,
  with `data/source-inventory.yaml`): from each source element back to the Master Controls,
  proving coverage of the anchor inventories and flagging orphans. Currently ISO/IEC 42001
  20/38, NIST AI RMF 24/72, EU AI Act 18/23 — 71 orphans (source elements no control maps to
  yet), a real source-side gap list for future controls.
- **GitHub Pages workflow** (`.github/workflows/pages.yml`) publishing the searchable site
  from canonical source; repository topics, homepage, and Discussions enabled.
- **Community health & governance enforcement**: `SECURITY.md`, `.github/CODEOWNERS`, branch
  protection requiring the CI check on `main`, and Apache-2.0 SPDX headers on all scripts.
- **Zenodo metrics channel implemented** (`collect_metrics.py`): real `zenodo_views` /
  `downloads` from the concept record; `metrics.yml` now sets `ZENODO_RECORD_ID` (resolving
  the earlier "once a DOI is minted" contradiction).
- README **Related work** note distinguishing UAGT from Credo AI's Unified Control Framework.
- **Omnibus pre-staging** (`docs/omnibus-tracking.md`): the EU AI Act Digital Omnibus update
  is pre-staged with the affected references, a release checklist, an article-renumbering
  check step, and a pre-drafted MAJOR-bump changelog stub, so OJ publication (~July 2026)
  fires cleanly.
- **Mapping review log** (`docs/review-log.md`): audited all 72 `partial` relationship calls
  (27 anchor partials individually) — no mis-types; the audit method and borderline cases are
  recorded, and per-mapping `confidence` remains the in-band drift signal.

### Fixed
- Version drift: README status now matches `CITATION.cff` / `CHANGELOG` (v2.2.0).
- Citation integrity: `CITATION.cff` now lists the real version DOIs that exist (v1.0.0,
  v1.1.0) and documents that v2.0.1–v2.2.0 are **not yet archived** — the Zenodo webhook did
  not follow the org transfer (needs re-enabling under the new owner).
- Name/noun consistency: a README note fixes *UAGT* as the name (the taxonomy / paper) and
  *crosswalk* as the noun for the artifact; no "UAGC" remains anywhere.

### Added (frameworks)
- **COBIT 2019 and ISO/IEC 27701 attached as the 6th and 7th frameworks, across all 28
  controls** — the crosswalk now spans **seven frameworks, 196 mappings** (71 full, 4
  superset, 72 partial, 49 none). COBIT 2019 (EDM/APO/BAI/DSS/MEA) maps broadly across
  governance, risk, lifecycle, monitoring, and vendor management (32% strong); ISO/IEC 27701
  is privacy-only (`superset` on the privacy control, `none` almost everywhere — 4% strong).
  Both add a 3rd/4th independent `superset` fill of the `MC-D6-03` security gap (COBIT) and
  give privacy its own column (27701).
- Descriptions updated to reflect the full framework set (README, CITATION abstract/keywords,
  `.zenodo.json`, and the GitHub repository description).

## [2.2.0] - 2026-06-26

### Added
- **Coverage report** (`docs/coverage.md`, generated by `build_tables.py`): per-framework
  spread (full/superset/partial/subset/none + not-mapped + strong %), a domain × framework
  strong-coverage matrix, and the hard-gap list (anchor framework with no equivalent). This
  is the persona job-to-be-done — *how much do I cover, and where are the gaps?* — answered
  from the canonical data. Surfaces that the AI-governance anchors run 61–68% strong vs. the
  security frameworks (ISO 27001 / SOC 2) at ~18–21%, with a shared management-system
  backbone (D7) but security blind spots on AI-specific domains (D2/D3/D5).

## [2.1.0] - 2026-06-26

### Added
- **SOC 2 (AICPA Trust Services Criteria) attached as a 5th, optional framework, across all
  28 controls** — a second demonstration of cheap framework attachment. Mapped to the Common
  Criteria (CC1–CC9), Processing Integrity, and Privacy where they align (governance, vendor
  risk, incidents, change management, monitoring, privacy) and `none` where SOC 2 doesn't
  reach AI-specific concerns. Independently fills `MC-D6-03` security (`CC6.1` `superset`),
  alongside ISO/IEC 27001. **140 mappings total** (63 full, 2 superset, 51 partial, 24 none).
  The two security frameworks' `none`-heavy shape vs. the AI-governance anchors is itself an
  analytical result surfaced by the crosswalk.

## [2.0.1] - 2026-06-26

### Added
- **ISO/IEC 27001:2022 attached as a 4th, optional framework, across all 28 controls** —
  demonstrating that the normalized Master Control Set lets a new framework map in cheaply
  without touching the anchor mappings. Mapped where a genuine ISMS equivalent exists
  (governance, lifecycle/continual improvement, logging, security, incidents, suppliers,
  secure development, testing) and flagged `none` where 27001 does not reach AI-specific
  concerns (impact/rights assessment, data quality, bias, transparency, human oversight,
  GPAI). Fills `MC-D6-03` (security), where ISO/IEC 42001 is `none` because it defers
  security to ISO/IEC 27001 — now a `superset` mapping. **112 mappings total**
  (59 full, 1 superset, 37 partial, 15 none).
- The three anchors (ISO 42001 / NIST AI RMF / EU AI Act) remain **required** on every
  control (FR1); optional frameworks attach only where an equivalent exists. New
  `REQUIRED_FRAMEWORKS` vs display `FRAMEWORK_ORDER` distinction, enforced and tested.
- `tests/` — pytest contract suite locking the validation guarantees (schema, FR1 three-way
  coverage, manifest version pins, relationship/`none` rules), reproducibility (deterministic
  JSON + OSCAL UUIDs), and OSCAL catalog shape. Run in CI before every merge.
- Contribution scaffolding: PR template (rationale/reviewer + CI checklist) and issue forms
  for mapping corrections and new controls.

## [1.1.0] - 2026-06-24

### Added
- **OSCAL export** (`scripts/build_oscal.py` → `build/oscal/uagt-catalog.json`): an
  OSCAL 1.1.2 catalog of the Master Control Set, grouped by the 8 governance domains, with
  the three-way crosswalk encoded as structured control props (class = framework id) and
  links to back-matter framework resources. Structurally validated against the official
  OSCAL 1.1.2 schema; deterministic UUIDs for reproducible builds. Wired into CI and the
  release bundle. (Realises FR5's OSCAL representation and the design's v1.1 milestone.)

### Changed
- DOIs minted via Zenodo and wired in: concept DOI `10.5281/zenodo.20823079` (all versions)
  and `10.5281/zenodo.20823080` (v1.0.0) in `CITATION.cff`, README badge, and citing section.
- Repository URLs in `CITATION.cff` and the schema `$id` corrected to the live repo.

## [1.0.0] - 2026-06-24

First public release. The repository is the open, machine-readable implementation of the
Unified AI Governance Taxonomy (UAGT): the 8 governance domains, the traceability spine,
and the three-way crosswalk all build from one canonical source.

### Added
- Initial repository scaffolding: JSON Schema, source manifest, build pipeline
  (`scripts/build_tables.py`), governance/contribution/license files, and CI.
- Master Control Set reconciled to the **UAGT taxonomy** from the methodology paper:
  re-architected into the paper's **8 regulation-stable governance domains (D1–D8)** with
  controls re-keyed `MC-D<n>-<NN>`. Now **28 controls, 84 mappings** (54 full, 27 partial,
  3 none), including the previously-missing **D8 value-chain / third-party / GPAI** domain.
  Framework identifiers verified against ISO/IEC 42001 Annex A, NIST AI RMF 1.0
  (72 subcategories), and the EU AI Act; D2 references ISO/IEC 42005 and D8 the NIST
  Generative AI Profile.
- **Traceability spine** added to the schema and every control: an upward `principle`
  (normative-purpose link) and forward `evidence` artefacts (assurance link), alongside the
  sideways framework `mappings` — implementing the paper's central design principle.
- `docs/methodology.md` documents the 5 analytical layers, 8 domains, the spine, and the
  "structural not legal / preserve all three risk verdicts" boundary conditions, and links
  the repo to the paper (reciprocal citation).
- Documented gaps (`relationship: none`): EU AI Act Art.50 synthetic-content disclosure
  and Art.15 cybersecurity have no clean ISO/IEC 42001 equivalent (ISO defers security to
  ISO/IEC 27001).
- Searchable static site (`scripts/build_site.py` → `site/index.html`): a single
  self-contained HTML file (no CDN, no login) with full-text search and filtering by
  domain, framework, relationship, and a gaps-only toggle. XLSX export enabled.
- Metrics pipeline (`scripts/collect_metrics.py` + `.github/workflows/metrics.yml`):
  captures organic, third-party-sourced, UTC-timestamped GitHub signals (stars, forks,
  watchers, 14-day traffic, release downloads) into append-only `evidence/` snapshots +
  `metrics.csv` + `dashboard.html`. Scheduled biweekly (1st & 15th) for the rolling
  traffic window. Zenodo/PyPI channels stubbed for launch. Verified live against the API.
- Release tooling: `.zenodo.json` (DOI metadata), `.github/workflows/release.yml`
  (tag → rebuild + bundle + GitHub Release, which triggers Zenodo DOI minting once
  connected), and `RELEASE.md` go-live checklist for the gated public-launch steps.

### Note
- All mappings are signed off with `reviewer: "Vinod Dhiman"`.

### Tracking
- **EU AI Act — Digital Omnibus on AI:** provisional political agreement reached
  7 May 2026; formal adoption expected ~June–July 2026. The source manifest currently
  reflects Regulation (EU) 2024/1689 as enacted. Official Journal publication of the
  Omnibus will trigger a MAJOR version bump and re-review of affected mappings.
