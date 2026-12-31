# UAGT — Unified AI Governance Taxonomy

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20823079.svg)](https://doi.org/10.5281/zenodo.20823079)

An open, machine-readable, citable, and continuously versioned crosswalk anchored on
**ISO/IEC 42001:2023**, the **NIST AI Risk Management Framework 1.0**, and the
**EU AI Act (Regulation (EU) 2024/1689, as amended by the Digital Omnibus, Regulation (EU) 2026/1744)**,
with optional cross-mappings to **ISO/IEC 27001**, **SOC 2 (Trust Services Criteria)**,
**COBIT 2019**, **ISO/IEC 27701**, the **Korea AI Basic Act**, **Colorado's ADMT law
(SB26-189)**, and **China's generative-AI measures** — ten frameworks in all.

Organizations adopting AI rarely get to pick a single governance regime — they are
pulled toward all three at once. UAGT publishes the reconciliation between them as a
single normalized control set, so practitioners stop re-deriving the same mapping and
the field gets a shared, maintained reference point.

> **Status:** v3.0.0. A reviewed crosswalk across eight frameworks and eight governance
> domains. Not compliance certification, not legal advice, and not a substitute for the
> source standards; references identifiers only.
>
> **Name vs. noun:** *UAGT* (Unified AI Governance Taxonomy) is the name — the analytical
> model, defined in the methodology paper. This repository is its concrete artifact: an open
> **crosswalk**. "Crosswalk" is the noun used throughout for what the repo *is*; "taxonomy"
> refers only to the named model and the paper.

## What makes this different

Existing comparisons are point-in-time blog tables or gated commercial tools. UAGT is,
all at once: **openly licensed**, **anchored on a transparent normalized control layer**,
**schema-validated and machine-readable**, **citable via DOI**, **version-controlled
against a pinned source manifest**, and **neutrally governed** for community contribution.

## Methodology

This repository is the open, machine-readable implementation of the **Unified AI
Governance Taxonomy (UAGT)** set out in the paper *Bridging AI Risk Frameworks: Reconciling
ISO/IEC 42001, the NIST AI Risk Management Framework, and the EU AI Act into a Unified
Governance Taxonomy* (Vinod Dhiman). The taxonomy's **5 analytical layers** and
**8 regulation-stable governance domains (D1–D8)**, bound by a **traceability spine**, are
the structure this repository encodes. See
[`docs/methodology.md`](docs/methodology.md).

## How it works

The spine is the **Master Control Set (MCS)** — a normalized catalog of governance
controls organised into the eight UAGT domains, each expressed once and mapped *outward* to
the source frameworks. Every control carries the traceability spine: an upward `principle`,
sideways framework `mappings`, and forward `evidence` artefacts.

The three anchor frameworks (ISO/IEC 42001, NIST AI RMF, EU AI Act) are **required** on
every control (FR1). Seven further frameworks attach *optionally* to the Master Control Set
without disturbing the anchor mappings, each across all 28 controls:

- **ISO/IEC 27001:2022**, **SOC 2 (Trust Services Criteria)**, and **COBIT 2019** — COBIT and
  SOC 2 are strong on governance, monitoring and vendor management; ISO/IEC 27001 is mostly
  `partial`, because most of its requirements are confined to information security (scope
  rule R2). All three are `none` on AI-specific concerns (bias, transparency, human oversight,
  GPAI). All three independently fill the
  security gap where ISO/IEC 42001 defers out (`MC-D6-03`: 42001 `none` → `superset` in each).
- **ISO/IEC 27701** — privacy-only; `superset` on the privacy control, `partial` where its
  privacy controls touch another control (supplier contracts, incidents, impact assessment),
  and `none` on most others.
- **Korea AI Basic Act** (Act No. 20676, in force 22 Jan 2026) — the first non-EU/US statute.
  It is strong on synthetic-content labelling, human oversight and high-impact risk management,
  and `none` on data quality, bias, privacy and security, which it leaves to other Korean law.
- **Colorado ADMT law** (SB26-189, C.R.S. 6-1-1701 to 6-1-1709, in force 1 Jan 2027) — the first
  US state statute. It is strong only on the developer-to-deployer handoff of limits and updates
  (`MC-D8-02`), with partial coverage of developer documentation, consumer notice, human review
  and personal-data correction, and `none` on risk management, impact assessment and bias, duties
  its predecessor SB24-205 had and SB26-189 repealed. Enforcement may be qualified by a federal stay
  order (para 1 refers to legislation replacing or amending SB24-205 enacted this session; it does
  not name SB26-189, and its reach to SB26-189 is unresolved) and an Attorney General
  enforcement-discretion statement (see the manifest notes).
- **China generative-AI measures** (Interim Measures for generative AI services, in force
  15 Aug 2023; Labeling Measures and mandatory standard GB 45438-2025, in force 1 Sep 2025) —
  one entry for three binding instruments. It is strong on synthetic-content labelling, partial
  on training-data quality and sourcing, bias, personal information and handling unlawful
  content, and `none` on AI policy, human oversight, impact assessment and testing.

Their coverage shape (see [`docs/coverage.md`](docs/coverage.md): anchors 61–64% strong vs.
the others 4–32%) is itself the analytical point — a security/governance/privacy framework
is not an AI-governance framework. The same mechanism extends to further frameworks.

For the statutes, a `none` or `partial` is a gap in that **instrument**, not in the
jurisdiction's law: personal data, for instance, sits in Korea's PIPA and the Colorado Privacy
Act, which are not mapped. The scope rules behind every rating are in
[`docs/methodology.md`](docs/methodology.md#rating-rules-for-scope), and the adjacent law for
each statute is listed in [`docs/coverage.md`](docs/coverage.md#reading-gaps-in-legal-instruments).

Each mapping records the **nature** of correspondence — `full` / `partial` / `superset`
/ `subset` / `none` — plus a rationale, confidence, and reviewer. The `none` flags are
deliberate: they are how genuine **gaps** surface (e.g. an EU AI Act obligation with no
clean ISO/NIST equivalent — see [`docs/gaps.md`](docs/gaps.md)). The
[`docs/coverage.md`](docs/coverage.md) report answers the recurring question directly — *how
much does each framework cover, and where are the gaps?* — with per-framework and per-domain
coverage and a hard-gap list. [`docs/reverse-coverage.md`](docs/reverse-coverage.md) goes the
other way — from each source element back to the Master Controls — proving coverage of the
anchor inventories and flagging orphans (source elements no control maps to yet). Per the
methodology, unification is *structural, not legal*, and the three risk verdicts are
preserved, not averaged.

```
data/controls/*.yaml   ──►  scripts/build_tables.py  ──►  docs/  (Markdown crosswalk + gaps)
data/source-manifest.yaml                                  build/ (JSON, CSV, XLSX)
schema/control.schema.json  (validation gate)
```

Everything derives from the canonical YAML — there are no hand-edited downstream tables
(NFR1). The build is the single source of truth.

## Quick start

```bash
pip install -r requirements.txt

# Validate the canonical data (this is the CI gate):
python scripts/build_tables.py --check

# Build tables/exports (docs/ + build/):
python scripts/build_tables.py

# Build the searchable static site (site/index.html — open it in any browser):
python scripts/build_site.py

# Build the OSCAL 1.1.2 catalog (build/oscal/uagt-catalog.json) for GRC tooling:
python scripts/build_oscal.py
```

## Repository layout

```
data/controls/         one YAML per Master Control (canonical source)
data/source-manifest.yaml  pinned versions of each framework
schema/control.schema.json JSON Schema for validation
scripts/build_tables.py    YAML -> Markdown / CSV / XLSX / JSON
scripts/build_site.py      YAML -> searchable static site (site/index.html)
scripts/build_oscal.py     YAML -> OSCAL 1.1.2 catalog (build/oscal/uagt-catalog.json)
scripts/collect_metrics.py organic adoption metrics -> /evidence/ (run on a schedule)
tests/                 pytest contract tests (validation, reproducibility, OSCAL)
docs/                  rendered crosswalk + methodology (committed)
site/                  built static site (regenerated; not committed)
evidence/              timestamped metric snapshots + dashboard (committed)
```

## Related work

UAGT occupies a space adjacent to several efforts but is deliberately distinct. NIST's
official AI RMF ↔ ISO/IEC 42001 crosswalk is authoritative but two-way and static.
Credo AI's **Unified Control Framework (UCF)** consolidates controls across regulations into
a product-oriented set. UAGT differs on what it *is*: an **open** (CC BY 4.0), **DOI-citable**,
**schema-validated** crosswalk anchored on a **published taxonomy** (the methodology paper),
with **typed relationships** (`full`/`partial`/`superset`/`subset`/`none`) and explicit
**gap flags** — not a vendor product or a login-walled tool. See [`docs/methodology.md`](docs/methodology.md).

## Licensing

- **Data + docs:** [CC BY 4.0](LICENSE-DATA) — attribution is a license condition.
- **Tooling (scripts):** [Apache-2.0](LICENSE).
- **Source standards are never reproduced.** UAGT references clause/article identifiers
  and short labels only; the standards themselves remain the copyright of ISO, NIST, and
  the EU and must be obtained from their issuers.

## Contributing

Corrections and additions are welcome via pull request — see
[CONTRIBUTING.md](CONTRIBUTING.md). Every mapping change needs a rationale and a reviewer,
and CI must pass (schema valid, references resolve, build clean) before merge.

## Citing

Cite via the **concept DOI [10.5281/zenodo.20823079](https://doi.org/10.5281/zenodo.20823079)**,
which always resolves to the latest version (v1.0.0 is
[10.5281/zenodo.20823080](https://doi.org/10.5281/zenodo.20823080)). Machine-readable
metadata is in [CITATION.cff](CITATION.cff). The crosswalk implements the UAGT taxonomy
from the methodology paper — see [docs/methodology.md](docs/methodology.md) — making the
paper and repo a reciprocal, traceable pair.
