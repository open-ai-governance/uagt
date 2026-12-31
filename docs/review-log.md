# Mapping review log

A record of deliberate reviews of the relationship calls (the crosswalk's most
analytically valuable and most drift-prone output). Each mapping also carries a per-mapping
`confidence` (`high`/`medium`/`low`) in the canonical data — the in-band drift signal.

## 2026-06-26 — `partial` relationship audit

**Scope:** all 72 `partial` mappings, with priority on the 27 anchor-framework partials
(ISO/IEC 42001, NIST AI RMF, EU AI Act) — the analytically critical calls.

**Method:** (1) each of the 27 anchor partials individually re-assessed against the source
framework, asking whether it is actually `full` (reference substantially covers the control)
or `none` (no genuine equivalent); (2) a rationale-language scan across all 72 for phrases
implying a mis-type ("comprehensively/directly/fully" → `full`; "no equivalent/has no" →
`none`).

**Result:** no mis-types. All 72 partials confirmed correctly typed. The most `none`-leaning
cases are NIST AI RMF on data provenance (`MC-D3-01`) and on technical documentation
(`MC-D4-02`): both retain a weak-but-real overlap (NIST documents data/system characteristics
cross-cuttingly), so they stay `partial` with `confidence: low` rather than `none`. The most
`full`-leaning case is NIST on GPAI (`MC-D8-03`), where the Generative AI Profile is
substantial but does not cover systemic-risk obligations; it stays `partial`.

**Standing rule:** re-run this audit whenever mappings change or a source standard moves
(e.g. the Digital Omnibus — see [omnibus-tracking.md](omnibus-tracking.md)).

## 2026-12-31 — scope-rule audit

**Prompt:** informal comments from a reader with regulatory expertise on three points:
inconsistent treatment of scope between statutes (EU AI Act Art.13 `full` on `MC-D4-01`
while Colorado's developer documentation was `partial` partly for its limited reach);
ISO/IEC 27701 rated `none` on supplier governance and incident reporting despite clauses
7.2.6 and 6.13, while ISO/IEC 27001 was `full` there despite its security scope; and `none`
ratings on statutes that could be misread as gaps in a jurisdiction's law. The comments are
not a review or endorsement of UAGT.

**Method:** wrote the scope rules R1-R4 (see
[methodology.md](methodology.md#rating-rules-for-scope)); scanned every rationale that cites
scope, reach, "limited to", high-risk, high-impact or covered ADMT; and checked every `full`
or `superset` rating from ISO/IEC 27001, SOC 2, COBIT 2019 and ISO/IEC 27701 against R2 (does
the referenced requirement's own wording name a narrower subject?).

**Result:** 13 mappings changed (8 relationship changes, 5 rationale-only changes), all listed
in the changelog and all marked `PENDING REVIEW`. Ratings kept after the check: EU AI Act
Art.9, 11, 14 and 15 and the Korean Art.34 entries stay `full` under R1; COBIT 2019 (scope is
enterprise I&T as a whole) and the subject-neutral references ISO/IEC 27001 A.8.15 and SOC 2
CC1.3, CC4.2 and CC9.2 stay `full` under R2; the security and privacy supersets on `MC-D6-03`
and `MC-D3-04` stay, because those controls lie inside the standard's subject.

**Open:** every signed-off mapping still has one reviewer. Independent second review is the
standing gap (see [CONTRIBUTING.md](../CONTRIBUTING.md#second-review)).

