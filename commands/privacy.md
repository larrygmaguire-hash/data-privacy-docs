---
description: Draft data privacy, GDPR, AI Act, ePrivacy or security documents for IE, EU, UK clients
argument-hint: "[document-type or 'suite']"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion
model: sonnet
---

# /privacy

Run this command to start a data privacy or GDPR drafting session for a client.

## What this command does

1. Loads the `drafting-data-privacy-docs` skill, which first displays a **mandatory user notice** (Step 0) covering verification responsibility and the date of the underlying reference material, then runs the full eight-step interview flow.
2. Asks the user to pick the delivery mode — **greenfield draft** (fresh document) or **suggested-edits** (amend an existing document in the advisory hedged voice).
3. Asks which document type(s) to draft this run. For full-suite requests, surfaces the four-pass grouping (Customer-facing / Workforce / Operational / Governance) and asks which pass to start with.
4. Asks the jurisdiction — Ireland/EU, UK, or both. Loads the corresponding reference file(s).
5. Runs the shared organisation interview once per session — name, sector, DPO status, lawful bases, data categories, transfers, AI use.
6. Runs the document-specific interview from `references/document-types.md` for each requested document.
7. Asks whether to include the GenAI Skills Academy attribution block (default on).
8. Generates each document using the appropriate voice register, substituting interview answers into the pre-populated templates.
9. Applies the eight-point self-check before output (voice consistency, Article citations present, no fabricated citations, `[verify]` flags carried forward, jurisdiction-appropriate, AI Act overlaps handled correctly, disclaimer attached).
10. Asks the user where to save, then writes the markdown master and offers `.docx` conversion via the docx skill.

## How to begin

When the user runs `/privacy`, immediately invoke the `drafting-data-privacy-docs` skill. The skill's **Step 0 — Mandatory user notice** must be displayed and explicitly confirmed by the user before any interview question is asked or any reference file is loaded. This applies on every run, not only the first. Do not begin asking questions yourself in the command — the skill owns the notice, the interview flow, and the eight-step runtime.

## Document types this command can produce

- **Privacy Policy / Privacy Notice** — GDPR Articles 13 and 14 transparency document, customer-facing
- **Cookie Policy** — ePrivacy Regulations 2011 (SI 336/2011) or PECR, customer-facing
- **Data Protection Complaints Procedure** — Articles 12 and 77, customer-facing
- **Employee Privacy Notice** — workforce-facing, separate lawful bases from customer notice
- **Acceptable Use Policy (AUP)** — staff IT and AI use rules
- **Data Subject Rights (DSAR) Procedure** — internal handling of Articles 15-22 requests
- **Data Breach Response Plan** — Articles 33 and 34, the 72-hour DPC/ICO notification clock
- **Data Retention Schedule** — the master retention reference
- **Information Security Policy** — apex security document
- **Data Processing Agreement (DPA) template** — Article 28 contract for processors

## Output files

The skill asks the user to confirm a save path before writing. Suggested default is the current working directory or a `deliverables/` subfolder, with the filename `YYYY-MM-DD-<Document-Name>.md`. A `.docx` conversion alongside the markdown is offered after the master is saved.

## Reference files the skill loads

- `skills/drafting-data-privacy-docs/references/document-types.md` — always loaded, contains the per-document interview questions and mandatory clauses
- `skills/drafting-data-privacy-docs/references/voice-and-structure.md` — always loaded, codifies the three voices and disclaimer variants
- `skills/drafting-data-privacy-docs/references/ireland-eu-gdpr.md` — loaded when jurisdiction is Ireland/EU
- `skills/drafting-data-privacy-docs/references/eu-ai-act.md` — loaded when AI processing is in scope
- `skills/drafting-data-privacy-docs/references/uk-gdpr-pecr.md` — loaded when jurisdiction is UK

## Templates

Ten pre-populated markdown templates with `[PLACEHOLDER]` substitution tokens live in `skills/drafting-data-privacy-docs/templates/`. The skill fills the tokens from the interview, adjusts voice register if required, and applies the disclaimer.

## Token cost note

A single document run consumes substantial tokens (substantive references plus a structured interview plus a 3,000–6,000 word output). Producing all ten documents in one run is expensive and dense. The skill surfaces a four-pass pattern up-front when a user asks for the full suite. Multiple documents in a single run are supported, but the user is steered to pick deliberately rather than ask for everything in one turn.

## Boundary cases

Route to another skill when the request is actually:

- Marketing or web copy about data privacy → a copywriting skill
- A generic operational SOP (not a GDPR-mandated procedure) → a workflow-documentation skill
- A single business email about privacy → an email-drafting skill
- SEO optimisation of a privacy page → an SEO-writing skill

The skill's SKILL.md contains the full routing table.
