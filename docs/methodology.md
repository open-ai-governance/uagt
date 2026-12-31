# UAGT methodology

**UAGT — the Unified AI Governance Taxonomy** — is set out in:

> Vinod Dhiman, *Bridging AI Risk Frameworks: Reconciling ISO/IEC 42001, the NIST AI Risk
> Management Framework, and the EU AI Act into a Unified Governance Taxonomy.*

The paper is the cited methodology; **this repository is its open, machine-readable
implementation** — the maintained, versioned crosswalk that operationalises the taxonomy,
realising the paper's own "future work" item of expressing the atomic-obligation crosswalk
in a machine-readable, version-controlled schema.

## Five analytical layers

The taxonomy is a comparative lens with five layers. Each is a dimension along which all
three instruments can be compared — a layer is *not* equated with a single framework.

| Layer | ISO/IEC 42001 | NIST AI RMF | EU AI Act |
| --- | --- | --- | --- |
| Normative purpose | Responsible AI management | Trustworthy AI characteristics | Health, safety, fundamental rights; internal market |
| Governance subject | The organisation's AIMS | The AI system in socio-technical context | AI systems by risk; provider/deployer roles |
| Risk logic | Org risk + AI impact assessment (PDCA) | Dynamic, contextual, socio-technical risk | Ex ante legal risk tiers tied to intended purpose |
| Control architecture | Annex A: 38 controls / 9 objectives | Govern–Map–Measure–Manage | Prohibitions; high-risk reqs (Arts 9–15); Art 50; conformity |
| Evidence & assurance | Certification, SoA, audit trail | Risk registers, metrics, evaluations | Technical docs, logs, conformity declarations, FRIA |

## Eight regulation-stable governance domains

Where layers describe the architecture, **domains are the operative content** — the
substantive control surface the instruments share. They are chosen to stay intact as
specific deadlines, annexes, and profiles change. Each Master Control belongs to exactly
one domain (encoded in its id, `MC-D<n>-<NN>`).

| Domain | Principal expression |
| --- | --- |
| **D1** Accountability & organisational governance | EU Art 17 / QMS · NIST Govern · ISO Clauses 4–5, Annex A governance |
| **D2** Risk & impact assessment | EU Art 9 · NIST Map & Measure · ISO Clause 6.1, ISO/IEC 42005 |
| **D3** Data governance & quality | EU Art 10 · NIST Map/Measure (data) · ISO Annex A data-for-AI |
| **D4** Transparency, documentation & records | EU Arts 11–13, 50 · NIST accountable-and-transparent · ISO documented info / SoA |
| **D5** Human oversight & autonomy | EU Art 14 · NIST human-AI configuration / Govern · ISO Annex A oversight |
| **D6** Robustness, accuracy & security | EU Art 15 · NIST safe / secure-and-resilient / valid-and-reliable · ISO Annex A lifecycle & security |
| **D7** Lifecycle monitoring & post-market surveillance | EU Arts 72–73 · NIST Manage · ISO Clauses 9–10 |
| **D8** Value-chain, third-party & GPAI governance | EU GPAI (Arts 53–55) & value chain (Art 25) · NIST Govern 6 / GenAI Profile · ISO Annex A third-party |

## The traceability spine

Every Master Control carries explicit links in both directions, so a domain's controls
connect upward to a principle and outward to evidence:

- **Upward (`principle`)** — the normative principle the control descends from
  (normative-purpose layer).
- **Sideways (`mappings`)** — typed back-links into each source framework
  (control-architecture layer), with relationship, rationale, confidence, and reviewer.
- **Forward (`evidence`)** — the assurance artefacts that demonstrate the control
  (evidence-&-assurance layer).

Read downward the spine gives design guidance; read upward it gives an audit trail.

## Design principles (and where unification stops)

1. **Layer separation** — a change in one layer (e.g. a deferred AI Act deadline) does not
   force a redesign of the others.
2. **Traceability** — every control is decomposed into traceable units, not a flat table.
3. **Risk-verdict preservation** — the three instruments constitute risk differently
   (ex ante legal tiers vs. contextual measured risk vs. organisational risk). A control
   crosswalk does **not** average these verdicts. A system can be legally high-risk under
   the EU AI Act even where a contextual NIST measurement returns modest residual risk;
   both verdicts must be recorded against the system, not collapsed.
4. **Regulation stability** — the eight domains hold steady while the control-architecture
   and evidence layers are re-mapped as standards move (tracked via the source manifest and
   changelog).

**Unification is structural, not legal.** This crosswalk helps reuse effort and evidence;
it does **not** convert ISO/IEC 42001 certification or NIST alignment into EU AI Act
conformity. Only the Article 40 harmonised standards, once adopted, confer that presumption.
The `none` and `partial` relationships in the data are where these non-equivalences surface.

## Rating rules for scope

A rating compares what the referenced provision requires with the Master Control's objective.
Scope can be limited in three different ways, and each is treated differently.

**R1. Applicability does not lower a rating.** Every instrument reaches a defined class of
systems or organisations: the EU AI Act's high-risk systems and general-purpose AI models,
the Korean Act's high-impact and high-compute AI, Colorado's covered ADMT in consequential
decisions, China's generative AI services offered to the public, or the scope an organisation sets for an ISO management system. A mapping is
rated on what the provision requires of the systems it does reach. Whether a particular
system is reached is an applicability question; it is recorded once per framework in the
source manifest (`applicability`) and repeated in [coverage.md](coverage.md), not in each
rating. If applicability lowered ratings, almost every statutory mapping would be `partial`
and the rating would say nothing about substance.

**R2. A subject-matter limit lowers a rating to `partial`.** When the referenced requirement
is itself confined to a subject narrower than the control, and its own wording names that
subject (information security, security incidents, PII), the mapping is `partial` even where
the mechanism matches. ISO/IEC 27001 A.5.19 governs *information security* in supplier
relationships, so it is `partial` for AI supplier governance; ISO/IEC 27701 7.2.6 governs
contracts with *PII* processors and is rated the same way. The exception is a control whose
objective lies wholly inside that subject (MC-D6-03 for security, MC-D3-04 for privacy),
where `full` or `superset` is possible. Requirements whose wording names no subject
(logging, reporting lines, vendor risk, asset inventory) can be `full`.

**R3. An addressee limit lowers a rating to `partial`.** When the control names more than
one audience or actor ("deployers and users") and the provision addresses only some of them,
the mapping is `partial`. Another mapping in the same framework may cover the rest: EU AI Act
Art.13 informs deployers, while Art.50 and Art.86 inform affected persons.

**R4. Ratings describe instruments, not jurisdictions.** Each legal framework is a single
instrument. `none` or `partial` means that instrument does not cover the control; it does not
mean the jurisdiction's law is silent. Duties often sit in adjacent law that is not mapped:
personal data falls under Korea's Personal Information Protection Act alongside the AI Basic
Act, and under the Colorado Privacy Act alongside the ADMT law. The same would hold for any
jurisdiction added later; in Australia, for example, the Privacy Act 1988 (Cth) applies to AI
systems that handle personal information. The manifest lists known adjacent law for each legal
framework (`adjacent_instruments`), and [coverage.md](coverage.md#reading-gaps-in-legal-instruments)
shows it beside the coverage figures.

Rationales revised under these rules name the rule they rely on (for example "rule R2");
older rationales give the same reasons in words.

## Review status

Each mapping records a first `reviewer`. To date the first reviewer for every signed-off
mapping is the maintainer, and mappings awaiting sign-off are marked `PENDING REVIEW` (a
release cannot be tagged while any remain). That is a single-reviewer process. An optional
`second_reviewer` field records an independent second review by someone with standards,
audit or legal experience; [coverage.md](coverage.md#review-status) reports how many mappings
have one. Independent second review, not general endorsement, is what would most strengthen
the crosswalk's validation.
