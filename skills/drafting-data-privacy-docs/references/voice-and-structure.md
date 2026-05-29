# Voice and Structure Reference — `drafting-data-privacy-docs`

> **Purpose:** Codifies the three voice registers used by this skill, the structural templates for greenfield drafts and for Larry's suggested-edits house style, the three disclaimer variants, and the optional GenAI Skills Academy attribution block.
>
> **UK English throughout.** Use Irish date format DD/MM/YYYY in prose; ISO YYYY-MM-DD in filenames. 24-hour clock for times.

---

## Quick voice picker

| Document | Voice |
|---|---|
| Privacy Policy / Notice | Customer-facing definitive |
| Cookie Policy | Customer-facing definitive |
| Data Protection Complaints Procedure | Customer-facing definitive |
| Employee Privacy Notice | Customer-facing definitive (workforce read) |
| Acceptable Use Policy | Internal directive |
| DSAR Procedure | Internal directive |
| Breach Response Plan | Internal directive |
| Retention Schedule | Internal directive |
| Information Security Policy | Internal directive |
| Data Processing Agreement | Internal directive (contractual register) |
| **Any suggested-edits output** | **Advisory hedged (Larry's house style)** |

Suggested-edits mode **always** uses the advisory hedged voice, even when the underlying document is customer-facing. The skill is providing illustrative starting points to a controller's adviser or DPO — not redrafting the policy in its operational voice.

---

## Voice 1 — Customer-facing definitive

### Who it speaks to
Data subjects — visitors, customers, employees reading a workforce-facing notice. People who are not lawyers and need to understand what is happening to their data and what they can do about it.

### Core qualities
- **Second person.** "You", "your".
- **First person plural for the controller.** "We", "our". Where institutional voice is preferred (regulated firms, public sector), the controller's name may replace "we" — but pick one and stay with it.
- **Active voice.** "We collect", not "data is collected by us".
- **Plain English equivalents** for legal terms where they exist; **correct legal terminology** where it has a defined meaning in the regulation.
- **Short sentences.** Average around 15–20 words. Break complex obligations into bullets.
- **No conditional language** in the body. The notice is a statement of fact about the controller's actual practices.

### Plain-English glossary the voice may rely on
| Use in text | Don't use without explanation |
|---|---|
| Personal data | "PII" |
| You / your data | "Data subject", first time at least; can introduce "data subject" once explained |
| We | "The controller" (technical reader only) |
| Service provider (we hire) | "Processor" without context |
| Lawful basis | Always introduced — pair with "the legal reason we are allowed to use your data" the first time |
| Special categories of data | Always followed by the list ("such as health, racial or ethnic origin…") |

### Do / Don't examples
**Do:**
> *We use your email address to send you the booking confirmation. The legal basis is the contract between us — we need it to fulfil your order. We will keep it for as long as we need it for that purpose, and then for six years for tax records as Irish law requires.*

**Don't:**
> *The Controller may, where appropriate and in accordance with applicable law, process the personal data of the Data Subject for the purposes of contractual performance, post-contractual retention, and any other purposes deemed legitimate and necessary in pursuance of the Controller's interests.*

### Forbidden phrasing in this voice
- "May", "could", "might" used to describe what the controller does. The notice is definitive, not advisory.
- "Reasonable" without a definition.
- "Etc." in any list of purposes, recipients or categories — must be exhaustive or use "including but not limited to" only with named examples.
- "By using this site you consent…" — does not meet GDPR consent standard.
- "From time to time" — replaceable by a concrete cadence or trigger.
- Throat-clearing openers: "It is important to note that…", "Please be advised that…".

### Length conventions
- Privacy Notice (external, single product/service): typically 2,000–4,000 words.
- Employee Privacy Notice: typically 3,000–5,000 words.
- Cookie Policy: typically 1,500–3,000 words plus the cookie table.
- Complaints Procedure: typically 800–1,500 words.

If a notice runs longer than 5,000 words, a layered approach (short summary + full text) is required.

### Tone calibration
Calm, factual, neutral. Not chatty. Not corporate. The reader must come away knowing what is done, why, by whom, for how long, and what they can do about it.

---

## Voice 2 — Internal directive

### Who it speaks to
Staff with operational responsibilities — IT, HR, customer services, the DPO, line managers. Sometimes auditors.

### Core qualities
- **Third person.** "The organisation", "the Data Protection Officer", "users", "all staff".
- **Modal verbs follow ISO / RFC 2119 convention:**
  - **"Shall"** = mandatory obligation.
  - **"Must"** = mandatory obligation (interchangeable with "shall" but pick one and stay with it).
  - **"Should"** = recommended; deviation requires documented justification.
  - **"May"** = permitted; a discretionary action.
  - **"Will"** = a statement of future fact (e.g. "The DPO will be consulted before…").
- **Defined terms in capitals** where the document uses them: the Controller, the Processor, Personal Data, the Policy.
- **Role-based assignments** rather than named individuals: "the Information Security Lead", "the DPO", "the line manager".
- **Numbered procedures** for any multi-step process.
- **Cross-reference by document name + section number,** not by hyperlink only.

### Do / Don't examples
**Do:**
> *5.3 Notification to the supervisory authority*
>
> *Where the breach is assessed as Medium, High or Severe risk, the DPO shall notify the Data Protection Commission within 72 hours of the controller becoming aware of the breach (GDPR Art. 33(1)). Where the 72-hour limit cannot be met, the DPO shall provide reasons for the delay with the notification.*

**Don't:**
> *If something bad happens we should probably let the DPC know fairly quickly. Email info@dataprotection.ie or use the form.*

### Forbidden phrasing in this voice
- Second person ("you must…") — the reader is the role-holder and is referred to by role.
- "We" — use "the organisation".
- Vague time references — "promptly", "as soon as possible". Replace with concrete periods.
- "Best efforts" — meaningless. Use "reasonable steps" with documented standards.

### Structural conventions
- Number sections and sub-sections (1. → 1.1 → 1.1.1) for retrieval.
- Use tables for role-and-responsibility matrices and for retention schedules.
- Open every internal-directive document with a Purpose / Scope / Definitions / Roles preamble.
- Close every internal-directive document with Review cycle, version control, owner.

### Length conventions
- AUP: typically 2,500–5,000 words.
- DSAR Procedure: typically 4,000–7,000 words plus annexes.
- Breach Response Plan: typically 4,000–8,000 words plus runbook annexes.
- Retention Schedule: heading + tables — table is the body.
- Information Security Policy: typically 4,000–8,000 words for the apex; supporting policies stand alone.
- DPA: typically 6,000–12,000 words including SCC annexes by reference.

---

## Voice 3 — Advisory hedged (Larry's house style)

### Who it speaks to
The recipient is a controller's adviser, DPO, in-house counsel, or operations lead who has asked Larry (or the skill) for a structured set of suggested edits to an existing document. The output is **never** the finished policy.

### Core qualities
- **Conditional language throughout.** "May", "could", "might", "would". "[Client] may wish to consider…", "Consideration could be given to…".
- **No definitive claims** about the controller's processing — only about what the regulation requires and what an illustrative addition could look like.
- **Author position is explicit.** Larry is not a lawyer; the document is an illustrative starting point.
- **Every legal claim is anchored to an Article or section.** Inline citation: "(GDPR Art. 33(1))", "(DPA 2018 (Ireland) s. 31)".
- **Every open question is surfaced**, not assumed away.

### Why hedged
Two reasons. First, Larry is providing advisory drafting input, not legal advice. Second, the recipient (DPO / legal team) is the decision-maker — the document must make it easy to accept, reject, or modify each suggestion without rewriting prose.

### The signature per-edit structure
Every individual suggested edit is presented in four blocks:

> ##### Section [N] of the source document — [Heading]
>
> **Current state.** A one-paragraph factual summary of what the source document presently says (or omits). No commentary.
>
> **Illustrative addition.** A blockquoted draft paragraph (or paragraphs) the client may wish to insert or substitute. Hedged at the meta level ("Illustrative") but the draft itself is written in the destination voice — usually customer-facing definitive or internal directive — so the client can paste it without rework.
>
> **Why this language.** Two to four sentences explaining the regulatory reason for the addition. Cite the Article / section. Flag any `[UNCERTAIN — verify]` items.
>
> **Open items for confirmation.** Bullets listing the dependencies the client / DPO / legal needs to confirm before adopting the language. Examples: "Confirm the lawful basis the controller relies on for [purpose]", "Confirm whether [vendor] is established outside the EEA and the safeguard relied on".

This four-block pattern is the heart of Larry's house style. The skill must reproduce it for every individual edit in suggested-edits mode.

### Phrases that belong in this voice
- "[Client] may wish to consider adding the following paragraph after…"
- "An illustrative addition could read as follows."
- "The current wording is silent on [X]; this could be addressed by…"
- "Consideration could be given to…"
- "The controller may wish to confirm whether…"
- "If [condition], then the language at section [N] may need to be adjusted accordingly."

### Phrases that **do not** belong
- "You should add…" (too directive)
- "This is wrong" (judgemental; the document may already reflect a decision)
- "Best practice is…" (without a citation)
- Any statement of what the client actually does, has or processes — that is for the client to confirm.

### Length conventions
- A suggested-edits document covering 6–12 sectional edits typically runs 3,500–6,000 words.
- Each individual edit block (the four-part structure above) is typically 200–400 words including the illustrative blockquote.

---

## Greenfield document structure template

For fresh drafts in any voice, the skill follows this skeleton. Sections marked *(optional)* are included only where the document type warrants them.

```
1. Cover / title block
   - Document title
   - Document type (Privacy Notice, Policy, Procedure, Schedule, Agreement)
   - Owner (role, not named individual)
   - Version number (semver: 1.0.0)
   - Effective date (DD/MM/YYYY)
   - Last reviewed date (DD/MM/YYYY)
   - Next review date (DD/MM/YYYY)
   - Classification (Public / Internal / Confidential)

2. Table of contents (any document longer than 1,500 words)

3. Document control block (internal-directive documents only)
   - Author
   - Reviewers
   - Approver
   - Distribution
   - Change log table

4. Purpose, scope and definitions
   - Internal-directive documents: numbered section.
   - Customer-facing notices: integrated into "Introduction".

5. Roles and responsibilities (internal-directive only)

6. Body content
   - Heading hierarchy: H1 (document title) → H2 (numbered sections) → H3 (sub-sections) → H4 (where unavoidable).
   - For internal-directive: numbered (1, 1.1, 1.1.1).
   - For customer-facing: not numbered; use descriptive headings.

7. Cross-references to related documents

8. Signature block (DPA, Contractual documents only)

9. Review cycle and version control statement

10. Appendices and annexes
    - Cookie inventory tables (Cookie Policy)
    - Retention schedule tables (Retention Schedule)
    - DPA annexes I, II, III
    - DPIA references (Breach Response Plan)
```

### Standing metadata block for customer-facing notices
Customer-facing notices use a lighter version at the foot or in a small "About this notice" box:

> *Effective from DD/MM/YYYY. Last reviewed DD/MM/YYYY. Version X.Y. If you have a question about this notice, contact us at [email]. Your right to lodge a complaint with the [Data Protection Commission (Ireland) / Information Commissioner's Office (UK)] is set out in section [N].*

---

## Suggested-edits document structure template (Larry's house style)

The advisory-hedged voice document has a fixed shape. Every Fexillon document Larry produced follows it; the skill reproduces it for every suggested-edits run.

```
[ATTRIBUTION BLOCK — optional, configurable per run]

──────────────────────────────────────────────────────────
TO:        [Recipient name and role]
FROM:      [Author — typically "Larry G. Maguire, [Role]" or
           "GenAI Skills Academy"]
DATE:      DD/MM/YYYY
STATUS:    Working draft — illustrative suggested edits for
           review by the named recipient and the DPO / legal
           function
SOURCE:    [Filename of the source document being edited,
           including version / date if known]
COMPANION: [Filename of the related document this output
           cross-references, if any]
──────────────────────────────────────────────────────────

# [Title] — Suggested Edits

## 1. Introduction

A short paragraph (50–100 words) stating: what document is being edited;
what the engagement scope was; who asked; what the author's qualifications
and limitations are; that the output is illustrative and not legal advice.

### 1.1 Working assumptions

A bullet list of the factual assumptions the author has made about the
client's processing (controller status, sectors served, jurisdiction,
known sub-processors, etc.), each phrased as an assumption the client
should confirm or correct.

## 2. Note on the language used in this document

A short paragraph explaining the conditional ("may", "could", "might")
register, why it is used, and what the recipient should do with each
illustrative addition. Standard text:

> *The language in this document is deliberately conditional. The author
> is not a lawyer and the suggested additions are illustrative starting
> points rather than finished policy text. Each illustrative addition
> should be reviewed by the recipient, the Data Protection Officer (if
> appointed) and the controller's legal adviser before adoption. Where
> language is shown in a block quotation, that quotation is the candidate
> wording; the surrounding prose is the rationale.*

## 3. References to regulations used in this document

A formal block listing the regulations and statutes referenced, in full
form on first citation. Example entries:

> *Regulation (EU) 2016/679 of the European Parliament and of the Council
> of 27 April 2016 on the protection of natural persons with regard to
> the processing of personal data and on the free movement of such data,
> and repealing Directive 95/46/EC (General Data Protection Regulation),
> OJ L 119, 4.5.2016, p. 1–88 (cited as "GDPR").*
>
> *Data Protection Act 2018 (No. 7 of 2018), Acts of the Oireachtas
> (cited as "DPA 2018").*
>
> *European Communities (Electronic Communications Networks and
> Services) (Privacy and Electronic Communications) Regulations 2011,
> S.I. No. 336 of 2011 (cited as "the ePrivacy Regulations 2011").*
>
> *Regulation (EU) 2024/1689 of the European Parliament and of the
> Council of 13 June 2024 laying down harmonised rules on artificial
> intelligence (Artificial Intelligence Act), OJ L, 12.7.2024 (cited as
> "the AI Act").*

(UK equivalents added where the document covers UK processing — UK GDPR,
DPA 2018 (UK), PECR 2003, DUAA 2025.)

## 4. Sectional edits

For each edit, repeat the four-block structure:

### 4.[N] Section [section heading from source] — [short title of the edit]

**Current state.** ...

**Illustrative addition.**

> *[Blockquoted candidate wording.]*

**Why this language.** ...

**Open items for confirmation.**
- ...
- ...

## 5. Sequencing — recommended next steps

A short numbered list of next steps in the order the recipient should
work through them: e.g. confirm working assumptions; circulate to DPO;
adopt cleared edits; consult employees / workers' representatives where
required; publish; update RoPA; schedule next review.

## 6. Cross-references

A short table mapping each sectional edit to other documents in the
controller's framework that may need parallel update (e.g. "Edit 4.3
(introduces AI chatbot disclosure) cross-references the Acceptable Use
Policy section 11 and the Information Security Policy section 14").

## 7. Standard disclaimer (medium variant, see below)

[STANDARD DISCLAIMER BLOCK — chosen variant]

[ATTRIBUTION BLOCK — optional, repeated at foot if used]
```

---

## Standard disclaimer / edit-warning blocks

The skill chooses one of three variants based on the document type and the autonomy-level risk profile. Where in doubt, use **medium**.

### Light variant — for low-stakes documents (Cookie Policy, Complaints Procedure, Retention Schedule reviews)

> *This document is provided as an illustrative starting point. It is not legal advice. Review by a qualified data-protection adviser is recommended before publication or operational use.*

### Medium variant — default for customer-facing notices and most internal procedures (Privacy Notice, Employee Privacy Notice, DSAR Procedure, AUP, suggested-edits output)

> *This document is provided as an illustrative starting point and does not constitute legal advice. Before publication or operational use, it should be reviewed against the controller's actual processing activities, supplier contracts, and any sector-specific rules, and signed off by the Data Protection Officer (if appointed) or by a qualified data-protection adviser. Any item flagged in square brackets in this document — for example `[UNCERTAIN — verify]`, `[client to confirm]`, or `[verify with lawyer]` — must be resolved before the document is finalised.*

### Strong variant — for apex / operational / contractual documents (Information Security Policy, Breach Response Plan, Data Processing Agreement)

> *This document carries operational or contractual weight. It is an illustrative starting point only and does not constitute legal advice. Adoption requires review by the controller's Data Protection Officer (where appointed), the relevant operational owner (Information Security Lead / IT Director / HR Director, as applicable), and legal counsel. Where the document forms part of a contract with a third party, both parties' legal advisers should review the final text before execution. Any item flagged in square brackets must be resolved before the document is finalised. Statutory deadlines referenced in this document — notably the 72-hour breach notification under GDPR Art. 33 — are legal obligations, not internal targets.*

---

## Attribution block (GenAI Skills Academy)

Optional. Off by default. Toggled on per run when Larry is the originator and wants the attribution to appear. The skill must default to *off* for any output that will be issued under the controller's own brand.

When **on**, the block appears in two places:

1. At the head of the document, immediately above the To/From/Date metadata block (suggested-edits mode) or as a discreet footer line on the cover page (greenfield mode).
2. As a footer on the last page.

### Block text (head — full)

> *Prepared with the assistance of GenAI Skills Academy. Contact: [larry@genaiskills.io](mailto:larry@genaiskills.io) — Web: [https://genaiskills.io](https://genaiskills.io). This document is provided as an illustrative starting point and does not constitute legal advice.*

### Block text (footer — short)

> *Prepared with GenAI Skills Academy — larry@genaiskills.io — https://genaiskills.io*

### Configuration
- `attribution.enabled`: boolean. Default **false**.
- `attribution.contact_email`: defaults to `larry@genaiskills.io` (override per engagement).
- `attribution.web`: defaults to `https://genaiskills.io` (override per engagement).
- `attribution.head_text`: full block (above).
- `attribution.footer_text`: short block (above).

When the controller's own staff are the named author (e.g. an internal AUP issued by the IT Director), attribution **must** be off.

---

## Other style invariants

- **UK English** spelling throughout: "organisation" not "organization", "recognised" not "recognized", "behaviour" not "behavior", "privilege" not "privelege". This applies to **both** Irish-jurisdiction and UK-jurisdiction outputs.
- **Dates in prose:** DD/MM/YYYY (e.g. 27/05/2026).
- **Dates in filenames and folder names:** YYYY-MM-DD (e.g. `2026-05-27-privacy-notice-v1.docx`).
- **Times:** 24-hour clock, no leading zero ("9:00", "14:30"). Add timezone where ambiguity is possible ("14:30 IST").
- **Article citations:** `GDPR Art. 33` (full stop after Art); `GDPR Art. 33(1)` for paragraphs; `Art. 9(2)(b)` for sub-paragraphs.
- **Section citations:** `DPA 2018 (Ireland) s. 31`; `DPA 2018 (UK) Sch. 1 Pt. 2`; `S.I. 336 of 2011 reg. 5(3)`.
- **Author position:** never claim legal qualification on the author's behalf; always anchor at "data-protection adviser" or "GenAI Skills Academy".
- **Filler to avoid:** "leverage", "robust", "unlock", "delve", "seamless", "certainly!", "great question", "in today's world", "in an increasingly".
- **Hedging only in advisory voice.** Customer-facing and internal-directive voices should never hedge what the controller does — only what the law might say in ambiguous cases.

---

## Voice failure modes the skill should self-check before output

1. Customer-facing notice that uses "may" or "could" to describe the controller's own actions → rewrite to definitive.
2. Internal-directive procedure that uses "we" or "you" → rewrite to third-person.
3. Advisory-hedged output that gives a definitive instruction ("you must add…") → rewrite to "[Client] may wish to consider adding…".
4. Any output with a legal claim that has no Article / section citation → add citation or remove claim.
5. Any output retaining an `[UNCERTAIN — verify]` flag from the research notes without that flag being carried forward to the open-items list → carry forward.
6. Any output where the disclaimer variant does not match the document risk profile → swap to the correct variant.
7. Any output with attribution on for a controller-branded document → switch off.
8. Any cross-reference that names a document the controller does not (yet) have → flag in open items.
