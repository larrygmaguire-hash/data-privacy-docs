---
name: drafting-data-privacy-docs
description: Drafts data privacy, GDPR, AI Act, ePrivacy, and information security documents for Irish, EU, and UK businesses. Use when asked to draft, write, generate, amend, or create a Privacy Policy, Cookie Policy, Employee Privacy Notice, Acceptable Use Policy, DSAR Procedure, Breach Response Plan, Retention Schedule, Information Security Policy, DPA Article 28 template, or Data Protection Complaints Procedure. Supports greenfield drafting and suggested-edits modes.
---

# Drafting Data Privacy Docs

## What this skill does

This skill drafts data privacy, GDPR-aligned, and information security documents for Irish, EU, and UK businesses. It is not legal advice. Every output is a starting draft intended for review and adaptation by the client's Data Protection Officer and legal counsel.

The skill supports ten document types, two delivery modes, and three voice registers. It interviews the user before drafting and produces a markdown master plus an optional `.docx` conversion.

## Token cost and scope per run

Each document this skill produces is a substantial deliverable. Templates run 3,000–6,000 words after the interview is filled in, the reference files loaded into context total 50k–100k words depending on jurisdiction, and the runtime flow uses multiple structured interview turns. A single document is expensive in tokens; producing all ten in one run is very expensive and the output becomes hard to review in one sitting.

When a user asks for "all ten", "the full suite", "everything we need for GDPR", or similar, surface the four-pass pattern below at Step 2 and ask which group to start with. The shared organisation interview from Step 3 only runs once per session, so producing two passes back-to-back in the same conversation is efficient — the second pass reuses the captured organisation profile.

| Pass | Documents | Reason for grouping |
|---|---|---|
| **Customer-facing** | Privacy Policy, Cookie Policy, Complaints Procedure | All in customer-facing definitive voice; all sit on the client's public website |
| **Workforce** | Employee Privacy Notice, Acceptable Use Policy | All workforce-facing; share lawful basis framing and AI use rules |
| **Operational** | DSAR Procedure, Breach Response Plan, Retention Schedule | All internal directive voice; cross-reference each other heavily |
| **Governance** | Information Security Policy, DPA Article 28 template | Apex governance documents; least likely to be requested alongside the others |

Multiple documents in one run are fine and supported — the user should pick deliberately rather than ask for the full ten in a single turn. If they confirm they want everything in one go after the four-pass pattern is offered, proceed, but warn the run will be long.

## Document types supported

1. **Privacy Policy / Privacy Notice** — customer-facing transparency document under GDPR Articles 13 and 14
2. **Cookie Policy** — ePrivacy Regulations 2011 (SI 336/2011) compliance for Irish sites; PECR for UK
3. **Data Protection Complaints Procedure** — customer-facing complaint handling under Articles 12 and 77
4. **Employee Privacy Notice** — workforce transparency, separate lawful bases from customer notice
5. **Acceptable Use Policy (AUP)** — staff IT and AI use rules
6. **Data Subject Rights / DSAR Procedure** — internal operational handling of Articles 15-22 requests
7. **Data Breach Response Plan** — Articles 33 and 34 notification procedure (72-hour clock)
8. **Data Retention Schedule** — the master retention reference for the organisation
9. **Information Security Policy** — apex security document; replaces "Information Security Policy" and "Information Systems Security Policy" if a client has both
10. **Data Processing Agreement (DPA) template** — Article 28 contract for processors and sub-processors

## When to use

Trigger on any request to draft, write, generate, create, or amend one of the document types listed above. Also trigger on more general requests like "draft a GDPR document", "write data privacy documents", "help with our data protection paperwork", "AI policy", or "policy for the EU AI Act".

Do **not** trigger on:
- Requests for legal advice ("is X compliant?") — these need a lawyer, not a drafted document
- Requests to write the actual privacy notice for Larry's own businesses (the skill drafts FOR clients; for Larry's own work, write directly without the skill)
- Requests to draft documents under US, Asian, or other non-EU/UK regimes (out of scope)

### Route to another skill when

Some requests sit on the boundary between this skill and adjacent ones. Pick the right skill by what the deliverable is, not by which words appear in the prompt. The wrong skill will damage the output — copywriting will strip legal terminology out of a Privacy Policy; this skill will produce a document the marketing team can't publish.

| Request looks like | Route to | Why |
|---|---|---|
| "Draft a data protection page for our website" / "write the privacy section of our marketing site" / "write a blog post about GDPR" / "draft a landing page about our security credentials" | **copywriting** skill | The deliverable is marketing or web copy. The copywriting skill knows headlines, CTAs, SEO, and brand voice. This skill drafts compliance documents and will not produce something the marketing team can publish. |
| "Write an SOP for [general operational thing]" / "document how we onboard new clients" / "write a process guide for our finance team" | **documenting-workflows** skill | Generic operational SOPs. Use this skill only when the SOP is a GDPR-mandated procedure (DSAR, Breach Response Plan, Data Protection Complaints Procedure). |
| "Draft an email to a customer explaining our privacy practices" / "reply to a candidate asking about our data handling" | **email-drafting** skill | Single business email, not a transparency document. |
| "SEO audit on our privacy policy page" / "optimise our privacy policy for search" | **seo-writing** skill | On-page SEO work, not policy drafting. |

If in doubt, ask the user one question: "Are you looking for a compliance document drafted to legal standards (carries the appropriate disclaimer for client review), or marketing or web copy about data protection?" That single question resolves most ambiguous triggers.

## Runtime flow

When invoked, follow these steps in order. Use the AskUserQuestion tool for each multi-choice question; ask one question per turn unless several are logically linked.

### Step 0 — Mandatory user notice (every run, before any other step)

Before any interview question is asked, and before any reference file or template is loaded, display the notice below verbatim to the user and require an explicit confirmation before proceeding to Step 1. Display this notice every time the skill runs — not only the first run in a session. Do not skip the notice on subsequent runs even if the user has just confirmed in a prior session.

> **Notice — read before continuing**
>
> This plugin drafts starting documents from reference material dated **2026-05-27** and from your interview answers. Two things you must accept before we proceed:
>
> 1. **Verification is your responsibility.** Every legal claim, Article citation, retention period, and procedural step in the output must be checked by the client's Data Protection Officer or a qualified data-protection adviser before the document is published, signed, or put into operational use. Items flagged `[verify with lawyer]` or `[UNCERTAIN — verify]` must be resolved, not deleted. The plugin does not provide legal advice.
>
> 2. **The reference material may be out of date.** GDPR guidance, EU AI Act phase activations, UK DUAA 2025 implementing regulations, DPC and ICO opinions, and CJEU/UK case law continue to move. The reference files in this plugin were last refreshed on 2026-05-27. If you know of material changes since that date, raise them now so the draft can be adjusted, and confirm against current sources before the document is finalised.
>
> Confirm you have read this notice and wish to continue.

If the user does not confirm, abort the run cleanly and do not load any reference files or templates. If the user confirms, proceed to Step 1.

### Step 1 — Mode selection

Ask the user which delivery mode they want:

- **Greenfield draft** — write a fresh document from scratch
- **Suggested-edits** — read an existing client document and propose amendments in the advisory hedged voice (Larry's Fexillon pattern)

The skill's behaviour diverges significantly between modes from Step 3 onwards.

### Step 2 — Document types and jurisdiction

Ask which document type(s) to draft this run. Users can pick one or several. If the user asks for "all ten", "everything", or "the full suite", surface the four-pass pattern from "Token cost and scope per run" and ask which group to start with. If they confirm they want everything in one run after that, proceed but warn the run will be long and the output dense.

Then ask the jurisdiction:

- **Ireland / EU** — primary supported jurisdiction; load `references/ireland-eu-gdpr.md` and (where AI processing is in scope) `references/eu-ai-act.md`
- **UK** — load `references/uk-gdpr-pecr.md`. Key DUAA 2025 divergences from EU GDPR to remember: Art. 6(1)(ea) Recognised Legitimate Interests (no balancing test); Articles 22A–22D replacing Art. 22 for automated decisions (permissive with safeguards); DSAR "reasonable and proportionate" search standard with formal stop-the-clock; three new PECR cookie exemption categories (analytics, security, functionality); soft opt-in extended to charities; £17.5m fine cap. Cite the ICO not the DPC, the IDTA/Addendum not SCCs, the Data Protection Act 2018 (as amended by DUAA 2025) not the Irish DPA 2018.
- **Both Ireland/EU and UK** — produce a single document with jurisdiction-marked sections, but only where both regimes are genuinely relevant to the client (most SMEs do not need this; default to one jurisdiction)

Never apply UK-specific provisions (e.g. Data (Use and Access) Act 2025 changes to lawful bases, the ICO's DSAR mechanics) to Irish output, and vice versa.

### Step 3 — Shared organisation interview

If the user has not already provided an organisation profile this session, run the shared organisation interview. Capture once per session; reuse for every subsequent document:

1. **Organisation legal name** and trading name(s)
2. **Sector** (financial services, health, education, retail, professional services, manufacturing, public sector, other)
3. **Registered office address** and registered company number (Ireland: CRO number; UK: Companies House number)
4. **DPO status** — appointed (with contact details), voluntary, or none (with reasoning recorded). Per Article 37 GDPR, the DPO is mandatory only in defined circumstances; do not assert mandatory unless the user confirms one of the Article 37(1) triggers.
5. **Primary lawful bases relied upon** — pick from Article 6(1)(a)-(f): consent, contract, legal obligation, vital interests, public task, legitimate interests
6. **Categories of personal data processed** (customer contact details, employee records, financial data, special category data under Article 9, criminal offence data under Article 10, children's data)
7. **International transfers** — none / EEA only / DPF-certified US / SCCs to other third countries / adequacy-decision countries. Note: the Article 30(5) ROPA exemption is largely illusory — almost any SME processing employees plus customers fails its conditions.
8. **AI use** — none / staff use of public AI tools (e.g. ChatGPT free tier) / contracted AI services (e.g. Claude for Work, Azure OpenAI) / embedded AI in own product / AI for automated decision-making affecting individuals. Larry's three-prong framing (internal tooling / embedded agent / staff use) can be a useful follow-up.

Save the captured profile to the conversation memory for reuse across multiple document drafts in the same session.

### Step 4 — Document-specific interview

Open `references/document-types.md` and locate the entry for the document being drafted. Each entry has an **Interview questions** section with 10–15 questions tailored to that document. Ask them in order. The questions are designed to surface the facts that drive specific clauses (retention periods, recipient categories, contact details, lawful bases per processing purpose, etc.).

For suggested-edits mode, the interview is shorter: ask the user to point the skill at the existing document (file path or pasted content), then ask which sections they want amended and whether the amendment is for AI compliance, GDPR gap-closing, or general modernisation.

### Step 5 — Attribution decision

Ask whether to include Larry's GenAI Skills Academy attribution block at the end of the document. Default is **yes** (matches Larry's Fexillon delivery style). Suppress when:
- The client prefers a clean handover with no third-party branding
- The document will be published verbatim on a client website
- The user explicitly asks to omit it

See `attribution.md` for the block content.

### Step 6 — Draft generation

Load the relevant template from `templates/<document-type>.md`. Templates are pre-populated drafts with substitution tokens like `[ORGANISATION_NAME]`, `[RETENTION_PERIOD_CUSTOMER_DATA]`, `[DPO_CONTACT]`. Substitute every token with the answers from the interview. Where a token has no answer (the user said "we don't do this" or "not applicable"), either remove the relevant section cleanly or mark it `[Not applicable to <Organisation>]` and explain why in a brief comment.

After substitution, adjust the voice register if the template was authored in one register and the chosen output mode calls for another. The three voices are codified in `references/voice-and-structure.md`. The high-level mapping:

| Document type | Voice |
|---|---|
| Privacy Policy, Cookie Policy, Complaints Procedure (when written to data subjects) | Customer-facing definitive |
| Employee Privacy Notice, AUP, DSAR Procedure, Breach Response Plan, Retention Schedule, Information Security Policy, DPA template | Internal directive |
| Any document in **suggested-edits mode** | Advisory hedged (Larry's Fexillon pattern) |

Cite every legal claim with the Article or section reference (GDPR Art. 33, AI Act Art. 50, DPA 2018 s. 31, ePrivacy Regs 2011 reg. 5, etc.). Carry forward any `[verify with lawyer]` flag that appears in the reference material — do not silently drop them. Do not fabricate citations.

### Step 7 — Self-check

Run the eight-point self-check from `references/voice-and-structure.md` before output. The checks cover:
1. Voice consistency throughout (no register drift)
2. Every legal claim has an Article/section citation
3. No fabricated citations
4. All `[verify]` flags carried forward
5. Document-type-specific mandatory sections all present
6. Jurisdiction-appropriate (no UK provisions in Irish output)
7. AI Act overlaps correctly handled (Art. 22 GDPR not double-cited with Art. 86 AI Act; workplace emotion recognition affirmed as non-use in Employee Privacy Notice and AUP)
8. Edit-warning disclaimer attached at the head of the document

### Step 8 — Output

Ask the user where to save the markdown master before writing anything. Do not assume a workspace layout — the user may be in any project directory. Offer a sensible default and let them override it:

- Suggested default: the current working directory, or a `deliverables/` subfolder within it, with the filename `YYYY-MM-DD-<Document-Name>.md` (ISO date, document name in title case).
- If the user works inside a structured workspace, they will give you the path — use whatever they provide.

Confirm the resolved path with the user, then write the file. After the markdown is saved, offer to produce a `.docx` conversion (via a docx/pandoc skill if one is available in the user's environment, otherwise note that the markdown is the deliverable). If the user accepts and conversion is available, save the `.docx` alongside the markdown.

Report the saved file path(s) to the user at the end.

## Voice rules summary

Full codification is in `references/voice-and-structure.md`. Short version:

**Customer-facing definitive** — second-person plain English. "We do not retain your data for longer than necessary." Active voice. Short sentences. Plain English equivalents for legal terms where they exist (use "give you a copy of the personal data we hold about you" alongside "right of access" the first time). Avoid corporate filler. Length: 1,500–4,000 words.

**Internal directive** — third-person formal. "The organisation shall notify the Data Protection Commission within 72 hours of becoming aware of a notifiable breach." "Shall" for obligations, "should" for recommendations. Clear role assignments. Numbered procedures for operational documents. Length varies by document — Breach Response Plan 1,500–2,500 words; Information Security Policy 4,000–8,000 words; Retention Schedule mostly tabular.

**Advisory hedged** — Larry's Fexillon pattern. "Fexillon may wish to specify that…". Modal verbs throughout. Working assumptions surfaced upfront. Per-edit structure: **Current state → Illustrative addition → Why this language → Open items for confirmation**. References-to-regulations block in full citation form. Companion-document cross-references. Attribution block at the end. This voice is used only in suggested-edits mode.

## Common pitfalls — do not repeat these

These are issues observed in real-world Irish SME documents (including the Fexillon originals) that the skill must avoid:

- **Broken section numbering** — every section starting with "1." (Fexillon Complaints Procedure). Always use sequential numbering and renumber after any insertion.
- **"PECR" cited where the Irish ePrivacy Regulations 2011 (SI 336/2011) is the correct instrument** — PECR is UK-specific. Use the Irish SI in Irish documents; cite the regulator as the Data Protection Commission, not the ICO.
- **Missing breach notification timeline** — Article 33 GDPR sets a 72-hour clock. The Irish DPC requires a self-declared risk rating (Low/Medium/High/Severe) on breach notifications — an Irish operational requirement beyond the GDPR text.
- **No Article references** — every substantive legal statement should cite the source (Article number for GDPR, section number for DPA 2018, regulation number for ePrivacy SI).
- **Wrong regulator name** — the Data Protection Commission (Ireland), the Information Commissioner's Office (UK), Coimisiún na Meán (Irish AVMS), and similar. Get the name right for the jurisdiction.
- **No DPO status** — always state whether the organisation has appointed a DPO and on what basis. Voluntary appointments should be flagged as voluntary; mandatory triggers (Article 37(1)) must be one of the three statutory cases.
- **No version control block** — Fexillon's documents had no version, no review date, no owner. Every drafted document should include a version/review/owner block at the head.
- **Outdated security minimums** — WPA2 cited (use WPA3 as preferred), 8-character password minimums (NIST SP 800-63B recommends 12+), 3-month log retention (12 months is the working minimum for insurers and NCSC guidance). Update to current best practice.
- **AI Act misalignment** — workplace emotion recognition is prohibited outright by Article 5 of the AI Act, not merely a transparency item under Article 50. The Employee Privacy Notice and the AUP must affirmatively state non-use, not "we will tell you if we do it".
- **Double-citing Art. 22 GDPR and Art. 86 AI Act** — Art. 86(3) is subsidiary to Art. 22 where they overlap. Where Art. 22 already applies (solely automated decisions with legal or significant effects), do not also cite Art. 86. They cover different territory: Art. 22 = any solely automated decision; Art. 86 = Annex III high-risk AI outputs, AI-assisted decisions included.

## Important constraints

- **UK English throughout.** Spelling, punctuation, vocabulary all UK.
- **Irish date format** (DD/MM/YYYY) in prose. ISO (YYYY-MM-DD) in filenames.
- **Every legal claim cites an Article or section.** No exceptions.
- **No fabricated citations.** If a citation cannot be confirmed against the reference material, leave it out or flag it.
- **Carry `[verify]` flags forward.** The Irish DPA 2018 section numbers for criminal offence data, research provisions, fines, and compensation are flagged in the reference material pending lawyer review. Do not silently drop them.
- **The disclaimer goes on every output.** Three variants (light, medium, strong) are in `references/voice-and-structure.md`. Pick by document type.
- **The attribution block goes on by default** but is suppressible per run.
- **Jurisdiction does not bleed.** Irish output never contains UK provisions and vice versa, unless the user explicitly requested both.

## Reference files — when to load each

Load only the references needed for the current run to keep context lean.

| File | Load when |
|---|---|
| `references/document-types.md` | Always — contains the per-document interview questions and mandatory clauses |
| `references/voice-and-structure.md` | Always — voice rules, disclaimer variants, attribution block, self-check |
| `references/ireland-eu-gdpr.md` | When jurisdiction is Ireland/EU or both |
| `references/eu-ai-act.md` | When AI use is "contracted AI", "embedded AI", or "automated decision-making", or when drafting AUP / Employee Privacy Notice / Privacy Policy where AI is in scope |
| `references/uk-gdpr-pecr.md` | When jurisdiction is UK or both |

## Attribution

See `attribution.md` for the GenAI Skills Academy attribution block. Default behaviour: include unless the user opts out at Step 5.

## Versioning and updates

- Skill version: 0.2.0 (Claude Code release; Ireland/EU + UK + AI Act references complete; 10 pre-populated templates)
- Last updated: 2026-05-27
- Owner: Larry Maguire — larry@genaiskills.io
- Source research files in `references/` are dated 2026-05-27. Re-run research and update reference files if any of the following events occur:
  - Material change to GDPR (post-2016 amendments)
  - AI Act phase activation (key dates: 02/08/2026, 02/12/2027, 02/08/2028) or AI Omnibus final text publication
  - New EDPB / DPC / ICO guidance on AI or automated decision-making
  - UK Data (Use and Access) Act 2025 implementing regulations
