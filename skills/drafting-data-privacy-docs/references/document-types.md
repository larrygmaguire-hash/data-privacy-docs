# Document Types Reference — `drafting-data-privacy-docs`

> **Purpose:** Per-document checklist consulted by the skill before drafting. Ten document types in scope. Each entry gives purpose, audience, voice register, mandatory and recommended sections, a heading template, interview questions, common pitfalls, and the footer disclaimer.
>
> **Jurisdiction scope:** Ireland / EU (primary). UK divergences flagged inline; deeper UK detail in the UK research notes. Where UK handling differs materially and is not yet codified here, sections carry `[UK — to be expanded after UK research completes]`.
>
> **Voice registers** referenced below are codified in `voice-and-structure.md`:
> 1. **Customer-facing definitive** — second-person plain English, "we do not retain…"
> 2. **Internal directive** — third-person formal, "shall" for obligations
> 3. **Advisory hedged** — Larry's house style for suggested-edits mode, "may", "could", "might"

---

## Article-citation rule (applies to every document)

Every legal claim in any output must carry an Article (or section) reference: `GDPR Art. 33`, `DPA 2018 (Ireland) s. 31`, `AI Act Art. 50`, `ePrivacy Regulations 2011 (S.I. 336/2011) reg. 5`, `DUAA 2025 s. 70` (UK), etc. Where the research notes flagged `[UNCERTAIN — verify with lawyer]`, the skill must carry that flag into the draft.

---

## 1. Privacy Policy / Privacy Notice (external)

### Purpose
Public statement to data subjects (typically website visitors and customers) explaining what personal data the organisation collects, why, on what lawful basis, how long it is kept, with whom it is shared, what rights the subject has, and how to exercise them. Discharges Articles 13 and 14 GDPR.

### Primary audience
Data subjects — visitors, prospects, customers, enquirers.

### Voice register
**Customer-facing definitive.** Plain English, second-person. Use correct legal terminology where it matters (lawful basis, data subject, processor) but explain it. Layered notice is acceptable (short summary + full text).

### Mandatory sections (GDPR Arts. 13 and 14)
- Identity and contact details of the controller (and representative, if any).
- DPO contact details (where appointed; GDPR Art. 37).
- Purposes of processing and the **lawful basis** for each (Art. 6) — and any Article 9 condition for special-category data.
- Where Art. 6(1)(f) is relied on: the legitimate interests pursued.
- Recipients or categories of recipients.
- International transfers, the third country/organisation, and the safeguard relied on (Arts. 44–50: adequacy decision, SCCs, BCRs, DPF, derogation).
- Retention period or the criteria used to determine it.
- Data subject rights — access (Art. 15), rectification (Art. 16), erasure (Art. 17), restriction (Art. 18), portability (Art. 20), objection (Art. 21).
- Right to withdraw consent at any time (Art. 7(3)) where consent is the basis.
- Right to lodge a complaint with the supervisory authority — **the Data Protection Commission** in Ireland; **the Information Commissioner's Office (ICO)** in the UK.
- Whether the provision of data is statutory/contractual/necessary; the consequences of not providing.
- The existence of automated decision-making, including profiling under **GDPR Art. 22**, with **meaningful information about the logic involved** and the significance and envisaged consequences. The CJEU *Schufa / Dun & Bradstreet Austria* (C-203/22, Feb 2025) standard requires this to be genuinely intelligible, not trade-secret-shielded boilerplate. `[UNCERTAIN — verify case citation and date before quoting in client text.]`
- For Article 14 collection (data not from subject): categories of data, the **source**, and whether from publicly accessible sources.

### Mandatory AI-related additions (where relevant)
- **Chatbot / agent disclosure** — required by AI Act Art. 50(1) at first interaction, even where the chatbot is not high-risk.
- **AI-generated content labelling** — where the organisation publishes AI-generated text on matters of public interest or AI-generated images/audio/video (deepfakes), AI Act Art. 50(4) requires disclosure.
- **High-risk AI decisions** — where the organisation deploys a high-risk Annex III AI system that produces legal or similarly significant effects, notice to affected persons is required (AI Act Art. 26(11)); the right to explanation lives in **AI Act Art. 86** (subsidiary to GDPR Art. 22).
- Cross-reference the GDPR Art. 22 wording above so the privacy notice covers both regimes without contradiction.

### Recommended sections (good practice / DPC / ICO)
- Cookie / tracking technologies summary with a link to the full Cookie Policy.
- Children's data — where the service is offered to under-16s in Ireland (DPA 2018 s. 31) or under-13s in the UK, a child-oriented section or separate notice.
- Security measures — high-level summary (Art. 32) without disclosing exploitable detail.
- Last-updated date and change-log link.
- How the controller verifies identity for rights requests (proportionate, not excessive).

### Section heading template
1. Who we are and how to contact us
2. The personal data we collect
3. How we collect it (directly, from third parties, from public sources)
4. Why we use it and our lawful basis
5. Special-category and criminal-offence data
6. Who we share it with
7. International transfers
8. How long we keep it
9. Your rights and how to exercise them
10. Automated decision-making and profiling (including any AI use)
11. Cookies and similar technologies (cross-reference Cookie Policy)
12. Children
13. Security
14. Complaints — to us and to the supervisory authority
15. Changes to this notice

### Interview questions (12)
1. Legal name, trading name(s), and contact address of the controller?
2. Is there a DPO? If so, name and contact email/postal address.
3. What categories of data subject do you process data about (visitors, customers, employees, suppliers, donors, students, patients)?
4. What categories of personal data do you collect for each category of subject? Include any **special-category** data (health, racial/ethnic, biometric, political, religious, trade-union, sex life/orientation, genetic) and **criminal-offence** data.
5. For each processing purpose, what is your lawful basis (Art. 6)? For special-category data, which Art. 9(2) condition? *Why each matters: drafting without confirmed lawful bases produces unsafe text.*
6. Where do you source data from (the subject, a third party, a public source)?
7. Who do you share data with (named processors, categories of recipient)?
8. Do any transfers leave the EEA? If yes — which countries, which safeguard (adequacy / SCCs / DPF / BCRs)?
9. What retention periods apply to each category? If a schedule exists, link it.
10. Do you use any AI tools that touch personal data, automated decision-making, profiling, chatbots, or generative AI on outputs? List them.
11. Is the service used by children under 16 (IE) / under 13 (UK)?
12. Are you a public authority (changes the legitimate-interests basis — Art. 6(1)(f) is unavailable for public-task processing).

### Common pitfalls to avoid
- Listing lawful basis as "consent" by default. Consent is rarely appropriate in employment or service-delivery contexts; controllers reach for it instead of analysing the real basis.
- Vague recipient descriptions ("trusted partners", "service providers"). ICO 2024 enforcement signals that named recipients or sufficiently specific categories are expected.
- Retention as "as long as necessary" without examples or the criteria used.
- Failing to identify the supervisory authority correctly — **Data Protection Commission** in Ireland (not "DPC Ireland" without first defining; never "the ICO" for Irish controllers).
- Confusing PECR (UK) with the Irish **ePrivacy Regulations 2011 (S.I. 336/2011)**. PECR has no force in Ireland.
- Missing Art. 22 / AI Act Art. 50 overlap — see contradictions note in `voice-and-structure.md`.
- No update date, no change log, no version control.

### Edit-warning footer text (medium variant — see `voice-and-structure.md` for the three variants)
> *This privacy notice is provided as an illustrative starting point. It is not legal advice. Before publication, it should be reviewed by a qualified data-protection adviser (or your DPO) against the controller's actual processing activities, supplier contracts, and any sector-specific rules.*

---

## 2. Cookie Policy

### Purpose
Discloses cookies and similar tracking technologies; supports lawful consent capture under the ePrivacy regime (Ireland: ePrivacy Regulations 2011, reg. 5; UK: PECR 2003, reg. 6).

### Primary audience
Website visitors. Sits alongside the cookie consent banner.

### Voice register
**Customer-facing definitive.** Plain English. Tables for the cookie inventory.

### Mandatory sections (Ireland: ePrivacy Regulations 2011 S.I. 336/2011 reg. 5; UK: PECR reg. 6 with DUAA amendments)
- Definition of cookies and similar technologies (pixels, fingerprinting, local storage).
- **What cookies are set, by whom, for what purpose, and for how long** (per-cookie or per-cookie-category inventory). DPC and ICO guidance treats this as non-negotiable.
- The lawful basis — consent (GDPR Art. 6(1)(a)) — except for cookies "strictly necessary" for a service explicitly requested by the user (Ireland: reg. 5(5); UK: PECR reg. 6(4)).
- That consent must be a clear affirmative act (per GDPR-standard consent referenced by reg. 5).
- How to withdraw or change consent at any time (Art. 7(3) GDPR), and how to manage cookies in the browser.
- Whether cookies set third-party / cross-site identifiers that involve international transfers.
- Contact point for cookie questions.

### Recommended sections
- A "Cookie banner behaviour" subsection — Reject All present with equal prominence to Accept All; no non-essential cookies fire before consent.
- A version / "last reviewed" date.
- Plain-language category descriptions: strictly necessary, performance/analytics, functional, advertising/marketing.

### Section heading template
1. What cookies are and why we use them
2. Categories of cookies on this site
3. Cookie inventory table (name, provider, purpose, duration, category, third-party / cross-border?)
4. Consent — how we obtain it and how to change it
5. Browser controls
6. Updates to this policy

### Interview questions (10)
1. Is there a current cookie audit / scan? If not, the skill should flag that the inventory cannot be drafted without one.
2. Cookie consent management platform used (Cookiebot, OneTrust, Iubenda, in-house)?
3. Do you fire any non-essential cookies before consent (Google Analytics, Meta Pixel, LinkedIn Insight, etc.)?
4. Does the banner offer Reject All with equal prominence to Accept All?
5. Do you use any analytics tool whose vendor is outside the EEA (Google Analytics 4, Meta, LinkedIn)?
6. Do you use any session-replay or heatmap tools (Hotjar, FullStory, Microsoft Clarity)?
7. Do you use any fingerprinting / probabilistic identification?
8. Where is the cookie inventory data being pulled from?
9. Jurisdiction(s) the website serves — Ireland only, UK only, or both?
10. Has the controller obtained a consent log retention period (typical 6–24 months)?

### Common pitfalls to avoid
- Citing PECR for an Irish controller. PECR is UK only; in Ireland use the **ePrivacy Regulations 2011 (S.I. 336/2011)**.
- "By using this site you consent to cookies" wording — this does not meet the GDPR consent standard (DPC Cookies Guidance, April 2020).
- Treating analytics cookies as "strictly necessary" — the DPC has confirmed they are not.
- No reject button or a reject button styled to be harder to click than accept.
- Omitting the duration column — DPC enforcement sweeps in 2020–2022 cited this repeatedly.
- For UK: relying on the new DUAA "statistical / audience measurement" cookie exception without confirming the cookie is **first-party only, anonymised, and the sole purpose** is statistics. Multi-purpose analytics cookies do not qualify.

### Edit-warning footer text (light variant)
> *This cookie policy reflects the cookies declared in the website audit dated [DATE]. Re-audit after any change to tags, analytics or marketing platforms and update accordingly.*

---

## 3. Data Protection Complaints Procedure (external)

### Purpose
Customer-facing procedure setting out how a data subject can complain to the organisation about its handling of their personal data, what response they can expect, and the escalation route to the supervisory authority.

### Primary audience
Data subjects.

### Voice register
**Customer-facing definitive.** Calm, neutral, second-person.

### Mandatory content
- The right to complain to the controller in the first instance.
- The right to lodge a complaint with the **Data Protection Commission** (Ireland) or **Information Commissioner's Office** (UK) — GDPR Art. 77.
- The right to a judicial remedy — GDPR Arts. 78–79.
- The right to compensation — GDPR Art. 82.
- Contact details for the controller's complaints function (and DPO if appointed).
- Realistic timeframes: typically acknowledge within 5 working days; substantive response within 30 calendar days, aligned to the rights-request one-month limit at Art. 12(3).
- DPC contact details — postal addresses (6 Pembroke Row, Dublin 2, D02 X963; Canal House, Portarlington, R32 AP23), webform at forms.dataprotection.ie/contact, email info@dataprotection.ie. The DPC does not accept complaints by phone.
- `[UK]` ICO contact details — Wycliffe House, Water Lane, Wilmslow, SK9 5AF; ico.org.uk/make-a-complaint; 0303 123 1113. **[UK — note new statutory complaints-handling duty on controllers under DUAA 2025 s. 103 / new Art. 77A UK GDPR; expected commencement 19 June 2026 — verify before drafting.]**

### Recommended sections
- What the data subject should include in a complaint (identity, what happened, what outcome they seek).
- How identity will be verified proportionately.
- What records will be kept and for how long (a typical period is 2 years post-resolution).
- Internal escalation path — frontline handler → DPO / data protection lead → senior management.

### Section heading template
1. Purpose and scope
2. How to make a complaint to us
3. What we will do when we receive your complaint
4. Timeframes
5. Our internal escalation path
6. If you remain dissatisfied — your rights to escalate to the supervisory authority, the courts, and to claim compensation
7. Records we keep
8. Changes to this procedure

### Interview questions (10)
1. Who in the organisation owns this procedure operationally (DPO / Data Protection Lead / HR / Customer Services)?
2. What channel(s) should the data subject use to lodge a complaint (form / email / postal)?
3. What service level commitments can the controller realistically make on acknowledgement and substantive response?
4. Is there an internal escalation tier above the first responder?
5. Does the controller have a separate complaints register? If yes, what is the retention period?
6. Will the controller offer redress in any pre-defined situations, or is each case considered on its facts?
7. Jurisdiction — Ireland only, UK only, or both? Determines which supervisory authority gets named first.
8. Is the controller part of a group with a parent-level complaints function the data subject may also approach?
9. Does any sectoral regulator (Central Bank, ComReg, FCA) also handle the type of complaint and need cross-reference?
10. Is the controller subject to a redress scheme (financial services, telecoms) that requires specific signposting?

### Common pitfalls to avoid
- Naming the wrong supervisory authority (the Fexillon originals reportedly cited "DPC" / "ICO" inconsistently — confirm at run time).
- Stating "30 working days" rather than 30 calendar days / one month (Art. 12(3)).
- Promising a fee where one cannot lawfully be charged (Art. 12(5) — fees only where requests are manifestly unfounded or excessive).
- Failing to mention the right to **compensation** (Art. 82) and the right to a **judicial remedy** (Arts. 78–79). Most templates omit these.
- Using "data controller" without defining it for a lay audience.

### Edit-warning footer text (light variant)
> *This procedure should be reviewed annually and after any material change to the organisation's complaints-handling resources or to supervisory-authority contact details.*

---

## 4. Employee Privacy Notice

### Purpose
Article 13 transparency to current and prospective employees (and contractors, volunteers, work experience, interns where personal data is processed). Covers the full HR data lifecycle.

### Primary audience
Workforce — employees, applicants, leavers, contractors.

### Voice register
**Customer-facing definitive** in tone (second-person, plain English) — workforce members are also data subjects and the document is read by them. Use "we" for the employer.

### Mandatory sections (GDPR Arts. 13, 14)
Same as the external privacy notice (Section 1 above), plus:
- The employment-context lawful bases — typically Art. 6(1)(b) (contract of employment), Art. 6(1)(c) (legal obligation: tax, social welfare, employment law records), Art. 6(1)(f) (legitimate interests: HR administration, security). **Consent (Art. 6(1)(a)) is rarely valid** in the employment context due to the power imbalance — DPC's *Data Protection in the Workplace: Employer Guidance* is clear on this.
- For special-category data (occupational health, sick leave, accident reports, equality monitoring): Art. 9(2)(b) (employment / social security / social protection law) supported by sections 45–54 of the Data Protection Act 2018 (Ireland); Schedule 1 conditions in the DPA 2018 (UK).
- Monitoring disclosures — CCTV, vehicle tracking (DPC has specific guidance), email/internet monitoring, building access, time and attendance. State purpose, legal basis, and retention.
- Recruitment data — what is kept from unsuccessful candidates and for how long (typically 6–12 months for defence against discrimination claims; document the basis).
- Post-employment retention — payroll, pension, tax, leaver references, litigation files.

### AI-specific additions (where AI is used in the workplace)
- Where AI is used for recruitment screening, performance monitoring, task allocation, or termination support: the system is **high-risk** under Annex III §4 of the AI Act. The Art. 26(7) duty to **inform workers' representatives and affected workers before deployment** must be signalled.
- **Emotion recognition** in the workplace is **prohibited** under AI Act Art. 5 (with narrow medical/safety carve-outs). The notice must state the employer does not use it.
- A Fundamental Rights Impact Assessment (FRIA) under AI Act Art. 27 may apply for public-sector employers and certain private operators of public services.

### Recommended sections
- Where the personnel file is stored and who has access.
- DSAR process for employees, including how this interacts with HR records.
- Where the employee can find the Acceptable Use Policy, IT Monitoring Policy, and CCTV Policy.

### Section heading template
1. Introduction and who this notice covers
2. Who we are
3. Categories of personal data we process about you
4. Where we get it from
5. Why we process it and our lawful bases
6. Special-category and criminal-record data
7. Monitoring in the workplace
8. AI tools and automated decisions in HR (where applicable)
9. Who we share it with (payroll, pension, occupational health, regulators)
10. International transfers
11. How long we keep it
12. Your rights
13. How to raise a query or complaint
14. Changes to this notice

### Interview questions (13)
1. Sectoral context — does the employer hold a regulated activity (financial services, healthcare, education, transport) that affects retention or monitoring rules?
2. Headcount and worker categories (permanent, fixed-term, contractors, agency, volunteers, interns)?
3. What HR systems are in use (HRIS, payroll, ATS, performance management, time and attendance, e-learning)?
4. Is CCTV in use? Where? Who has access? Retention period?
5. Is vehicle tracking in use for any role? — DPC has dedicated guidance.
6. What monitoring of email/internet/Teams/Slack/Microsoft 365 occurs, and on what basis?
7. Any AI tools touching HR — CV screening, video interview analysis, productivity monitoring, generative-AI for performance summaries? Vendor names?
8. Have workers' representatives been informed about the AI tools (AI Act Art. 26(7))?
9. Are pre-employment background checks / Garda vetting (Ireland) / DBS checks (UK) conducted?
10. Retention periods for each HR data category — applicant files, personnel file, payroll, pension, leaver reference?
11. Cross-border data flows — is the HRIS hosted outside the EEA?
12. Is occupational health managed in-house or via a third party? DPA in place?
13. Does the employer rely on legitimate interests for any HR purpose, and has a Legitimate Interests Assessment (LIA) been carried out?

### Common pitfalls to avoid
- Citing consent as the lawful basis for routine HR processing.
- No mention of monitoring tools that are in fact in use.
- Omitting AI use entirely while deploying ATS / CV-screening / video-interview tooling.
- Treating pre-employment data and personnel-file data as one block (different retention periods, different purposes).
- For Ireland: ignoring the Workplace Relations Commission's role as the AI Act national competent authority for workplace AI.

### Edit-warning footer text (medium variant)
> *This notice should be reviewed against the employer's actual HR systems, monitoring tools and AI deployments before issue, and re-issued whenever any of these change. Where AI is used in employment decisions, the AI Act Art. 26(7) information duty to workers' representatives is separate from this notice and must be discharged in parallel.*

---

## 5. Acceptable Use Policy (AUP)

### Purpose
Internal policy telling employees and other authorised users what they may and may not do with the organisation's IT systems, networks, devices and data — including AI tools.

### Primary audience
All workforce members with access to systems.

### Voice register
**Internal directive.** Third-person formal. "Users shall…", "The organisation may…".

### Mandatory content
There is no single GDPR article requiring an AUP, but it is treated as a core element of "appropriate technical and organisational measures" under GDPR Art. 32 and demonstrates Art. 24 accountability. Where the organisation deploys AI, the AUP is the most natural vehicle for the **AI Literacy obligation in AI Act Art. 4** (in force 2 February 2025).

Must cover:
- Permitted uses of corporate IT, network, email, telephony, mobile devices, removable media, BYOD.
- Personal use boundaries.
- Prohibited content and behaviour (offensive, unlawful, discriminatory, infringing).
- Password and authentication standards (cross-reference Information Security Policy).
- Data classification handling — what may leave the network, encryption requirements.
- Software installation rules — only from approved sources.
- Remote working and travel rules.
- Monitoring statement (cross-reference Employee Privacy Notice).
- **AI usage rules** (see below).
- Consequences of breach — disciplinary process cross-reference.

### AI-specific content
- The list of approved AI tools.
- What data may **not** be entered into any AI tool — typically personal data of customers and colleagues, special-category data, confidential business information, source code subject to restrictive licences, third-party confidential information.
- Whether outputs of generative AI may be used directly, and the human-review requirement before customer-facing or HR-decision outputs are relied on.
- Disclosure requirements when AI has been used to produce a deliverable (where the customer or counterparty has been told they are dealing with a person, AI Act Art. 50(1) chatbot rules apply).
- Reporting incidents (AI Act Art. 26(5) serious-incident reporting; cross-reference Breach Response Plan for any incident involving personal data).
- A reminder that **workplace emotion recognition is prohibited** (AI Act Art. 5) — staff must not deploy tools that scan colleagues' voices or video for emotion.
- A reminder that **AI literacy training** (AI Act Art. 4) is required for everyone using AI systems on the organisation's behalf.

### Section heading template
1. Purpose, scope and definitions
2. User responsibilities
3. Acceptable use of IT systems
4. Personal use
5. Prohibited use
6. Authentication and access
7. Data handling and classification
8. Software, devices and removable media
9. Remote working, travel, BYOD
10. Email, messaging and social media
11. AI tools — approved list, restrictions, human review
12. AI literacy and training
13. Monitoring
14. Reporting incidents and security events
15. Breaches of this policy and disciplinary consequences
16. Roles and responsibilities (Owner, IT, HR, DPO)
17. Review cycle and version control

### Interview questions (12)
1. Are personal use of corporate IT and BYOD allowed? On what terms?
2. What AI tools are currently approved for use? Any banned?
3. Has the organisation entered into enterprise / Workspace agreements with any AI vendor that affect data-handling terms?
4. What data classification scheme is in use (Public / Internal / Confidential / Restricted)?
5. Is MFA enforced organisation-wide? Single sign-on in place?
6. What rules apply to removable media (USB sticks, external drives)?
7. Is there a clean-desk / clear-screen rule?
8. Who owns the policy operationally (typically the IT Director / Head of Information Security)?
9. Is there a disciplinary policy this AUP feeds into?
10. Has AI literacy training (AI Act Art. 4) been delivered? When? To whom? Logged where?
11. Are workers' representatives consulted on monitoring tools (Ireland)?
12. Cross-references — Information Security Policy, Employee Privacy Notice, Breach Response Plan, DSAR Procedure. Are all four in place?

### Common pitfalls to avoid
- Omitting AI rules entirely while ChatGPT, Claude, Copilot, Gemini are in everyday use.
- Allowing free use of public AI tools for any data classification — even Internal-classified.
- Vague monitoring statement — workers must know what monitoring exists.
- No version control or owner; the document drifts from reality.
- Calling the policy mandatory without naming the consequences of breach.
- Confusion of AUP scope with Information Security Policy scope — AUP is about user behaviour, ISP is about controls.

### Edit-warning footer text (medium variant)
> *This policy is operational and must be reviewed at least annually and after any material change to the IT estate or AI tooling. The AI sections require sign-off from the IT and Data Protection functions in parallel.*

---

## 6. Data Subject Rights / DSAR Procedure (internal)

### Purpose
Internal operational procedure for receiving, logging, verifying, handling, and responding to requests under GDPR Arts. 15–22.

### Primary audience
Front-of-house staff, customer services, HR, the DPO / Data Protection Lead, IT support.

### Voice register
**Internal directive.** Step-by-step. "The handler shall…", "The DPO will…".

### Mandatory content (GDPR Arts. 12, 15–22)
- The eight rights and the conditions on each: access (Art. 15), rectification (Art. 16), erasure (Art. 17), restriction (Art. 18), notification to recipients (Art. 19), portability (Art. 20), objection (Art. 21), automated-decision rights (Art. 22).
- A request does **not** have to be made on a form or contain specific words (Art. 12 makes this clear). Staff must be trained to recognise them.
- Identity verification — proportionate, not excessive (Art. 12(6)).
- Timeline: one month from receipt (Art. 12(3)), extendable by two months for complex/numerous requests with notice within the first month.
- Free of charge (Art. 12(5)) unless the request is manifestly unfounded or excessive — in which case a reasonable fee, or refusal with reasons.
- The right to lodge a complaint with the supervisory authority must be communicated where the controller refuses or restricts a response.
- Restrictions on rights — DPA 2018 (Ireland) s. 60 et seq.; DPA 2018 (UK) Schedule 2 exemptions. `[verify exact section references]`

### UK-specific additions (DUAA 2025)
- **"Reasonable and proportionate" search standard** is codified — the controller need only carry out a search that is reasonable and proportionate in the circumstances.
- **"Stop the clock"** — where clarification is reasonably required, the one-month clock pauses until the data subject responds.
- **Statutory complaints-handling duty** under new Art. 77A UK GDPR — expected commencement 19 June 2026. `[verify commencement at run time]`
- For UK Article 22 — note that Article 22 was repealed and replaced by Articles 22A–22D from 5 February 2026. `[UK — substantive divergence, verify before drafting UK-only procedure]`

### Section heading template
1. Purpose, scope and definitions
2. The rights covered
3. How requests are recognised and received
4. Logging and acknowledgement
5. Identity verification
6. The one-month timeline (and exceptions)
7. Searching for data
8. Reviewing and redacting (third-party data, exemptions)
9. Drafting the response
10. Refusals and partial responses — reasoning and rights-to-complain wording
11. Special handling — child subjects, deceased persons, joint data
12. Right-by-right procedures (access, rectification, erasure, restriction, portability, objection, Art. 22)
13. Records, KPIs and review
14. Roles and responsibilities
15. Version control

### Interview questions (12)
1. Who is the named single point of contact for rights requests (DPO / Data Protection Lead)?
2. What systems hold personal data (HRIS, CRM, finance, support tickets, email archive, cloud storage, paper files)?
3. How will staff be trained to recognise requests in tickets, emails, chats?
4. What identity-verification approach is proportionate for the user base (existing customer login? government ID? trusted relationship?)?
5. Is there an electronic case-management tool for rights requests, or a spreadsheet?
6. Volume — typical number of requests per month?
7. Are there standard redaction rules for third-party personal data?
8. Are there exemptions the controller routinely relies on (legal professional privilege, ongoing investigation, management forecasting)?
9. UK-only — has the organisation prepared for the s. 103 statutory complaints duty?
10. Where does the controller currently fall short on the one-month timeline?
11. Does any sector regulator require parallel handling (e.g. financial complaints)?
12. Retention period for closed DSAR files (typical 2–3 years post-closure)?

### Common pitfalls to avoid
- Treating a DSAR as an administrative task rather than a legal obligation.
- Demanding excessive identification (e.g. notarised ID for an existing customer who can log in).
- Charging a fee as a deterrent.
- Missing the one-month deadline without giving the two-month extension notice.
- Forgetting to provide a copy of the **Article 13/14 information** as part of a Subject Access Response (Art. 15(1)(a)–(h)).
- For employer responses: failing to redact third-party employee data.
- Refusing in full when only some data falls under an exemption — partial responses are required.

### Edit-warning footer text (strong variant)
> *Operational. This procedure governs the controller's discharge of a statutory duty under GDPR Arts. 12–22. Significant changes (escalation routes, system list, identity-verification standards) must be reviewed by the DPO or external data-protection counsel before adoption.*

---

## 7. Data Breach Response Plan

### Purpose
Internal incident-response playbook for personal data breaches. Discharges GDPR Arts. 33 and 34 and supports Art. 32 security and Art. 24 accountability.

### Primary audience
IT/security responders, the DPO / Data Protection Lead, senior management, communications, HR (for staff-involving incidents), legal.

### Voice register
**Internal directive.** Timed checklists. Clear role assignments.

### Mandatory content (GDPR Arts. 33, 34, 32)
- Definition of "personal data breach" — a breach of security leading to accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to, personal data (Art. 4(12)).
- Detection and reporting routes from any staff member.
- **72-hour clock to notify the supervisory authority** (Art. 33(1)) — running from the moment the controller becomes "aware". Late notifications must be accompanied by reasons for the delay. Phased notification is permitted.
- The Art. 33(3) notification content: nature of breach, categories and approximate numbers of subjects and records, DPO/contact, likely consequences, measures taken.
- Self-declared risk rating (DPC: Low / Medium / High / Severe) for every breach.
- **Internal breach register** — all breaches, including those not notified (Art. 33(5)).
- **Communication to data subjects** where the breach is "likely to result in a high risk" (Art. 34) — without undue delay, in clear and plain language.
- Exemptions to Art. 34: encryption rendering data unintelligible; subsequent measures eliminating the high risk; disproportionate effort (public communication required instead).
- For processors: duty to notify the controller **without undue delay** (Art. 33(2)).

### Channels for notification
- **Ireland — DPC:** breach reporting form at forms.dataprotection.ie/report-a-breach-of-personal-data; email info@dataprotection.ie with prescribed subject-line format; automated reply with `DPC` reference (e.g. `DPC0601123456`). Telecoms/ISPs use the separate S.I. 336/2011 form.
- **UK — ICO:** ico.org.uk online breach reporting tool; phone 0303 123 1113 for cyber incidents where system access is lost.

### Section heading template
1. Purpose, scope and definitions
2. What counts as a personal data breach
3. Who does what — roles and responsibilities (the response team)
4. Step 1: Detection and triage (T+0)
5. Step 2: Containment and evidence preservation
6. Step 3: Risk assessment and rating
7. Step 4: Decision — notify the supervisory authority? (within 72 hours)
8. Step 5: Decision — communicate to data subjects? (high-risk)
9. Step 6: Notification content and channel
10. Step 7: Processor involvement and parallel duties
11. Step 8: Post-incident review and corrective action
12. The breach register
13. Training and tabletop exercises
14. Version control

### Interview questions (12)
1. Who chairs the breach response team? Who deputises?
2. What is the out-of-hours route to the DPO / Data Protection Lead?
3. Where is the breach register held? Format (spreadsheet, GRC tool)?
4. Who has authority to confirm notification to the supervisory authority?
5. Who has authority to communicate to data subjects?
6. What forensic capability is available (in-house IR, retained third-party IR firm)?
7. Are processors (cloud providers, payroll provider, CRM vendor) required to notify within a defined period? Check the DPA each one has signed.
8. Has the response plan been tested in the last 12 months (tabletop)?
9. Have all relevant staff had refresher training on what counts as a breach (lost USB, misdirected email)?
10. Does the controller carry cyber insurance with a notification requirement, and is the insurer's process aligned with this plan?
11. Is there a parallel sectoral notification duty (NIS2 — Cyber Security Act 2024 in Ireland, S.I. 360 of 2018; Central Bank operational incidents; PSD2 for payments)?
12. Retention period for closed incident files (typical 6–7 years).

### Common pitfalls to avoid
- Counting the 72 hours from full investigation rather than from "becoming aware" (the latter is the legal trigger).
- No internal register for non-notifiable breaches — the Art. 33(5) duty is independent of the notification duty.
- No documented decision on why a breach was *not* notified.
- Sending a Communication to Data Subjects in jargon — Art. 34 requires "clear and plain language".
- Forgetting the parallel obligations under processor DPAs.
- Treating ransomware encrypting personal data as merely an availability incident — it is a confidentiality breach unless and until the controller can rule out exfiltration.

### Edit-warning footer text (strong variant)
> *Operational. This plan governs the controller's statutory duty under GDPR Arts. 33 and 34. The 72-hour clock is not advisory. Significant changes to roles, escalation routes, or notification channels must be reviewed by the DPO and senior management before adoption.*

---

## 8. Data Retention Schedule

### Purpose
Internal operational document specifying how long each category of personal data is retained, on what legal basis, and the disposal route. Discharges the storage-limitation principle (GDPR Art. 5(1)(e)) and supports Article 30 RoPA and Article 13(2)(a) transparency.

### Primary audience
Records managers, IT, HR, finance, legal, customer-facing teams.

### Voice register
**Internal directive.** Tabular. "Shall be retained for X period."

### Mandatory content
- Categories of personal data (aligned with the RoPA).
- Retention period for each.
- Legal/business basis for the period — statutory minimum, sectoral requirement, limitation period for claims, business need with rationale.
- Trigger for the retention clock (date of collection / end of contract / end of tax year / leaver date).
- Disposal method (deletion from live system + backup retention; secure shredding for paper).
- Owner of each retention rule.

### Common Irish / UK statutory anchors (illustrative, non-exhaustive)
- **Tax records** — Revenue Commissioners (Ireland): 6 years from end of accounting period (s. 886 Taxes Consolidation Act 1997). HMRC (UK): 6 years (5 for self-employed). `[verify exact reference]`
- **Employment records** — broadly 6–7 years post-leaver in Ireland (employment claims limitation under the Workplace Relations Act 2015 is normally 6 months but extends to 12; record retention as a defence usually 6 years). `[verify]`
- **AML/CFT records** — 5 years post end of business relationship (Criminal Justice (Money Laundering and Terrorist Financing) Act 2010, as amended; UK: Money Laundering Regulations 2017 reg. 40). `[verify]`
- **Health and safety records** — typically 5 years; longer for accident and near-miss records and any record involving claims.
- **CCTV** — typically 30 days unless an incident requires longer; DPC guidance.
- **Marketing consent records** — at least 5 years from collection / last use; ICO guidance suggests 2 years from last contact.
- **Pension records** — for the life of the scheme plus 6 years; very long retention.
- **AI logs** — at least 6 months for high-risk systems (AI Act Art. 26(6)); align with overall security log retention.

### Section heading template
1. Purpose, scope and definitions
2. Roles and responsibilities
3. How to read this schedule
4. Schedule (table — by data category)
5. Disposal routes
6. Backup retention statement
7. Legal hold / litigation hold override
8. Exceptions and exception register
9. Review cycle and version control

### Interview questions (10)
1. Is there an existing retention schedule, or is this a greenfield draft?
2. What data categories does the RoPA list?
3. Which sectoral retention rules apply (financial, healthcare, education, telecoms, regulated profession)?
4. What is the backup retention policy (typical 30/60/90 days for working backups; longer for archive)?
5. Is there a documented legal-hold process for litigation / regulatory investigation?
6. Who owns each data category operationally?
7. Are there any data sources where deletion is technically difficult (legacy systems, vendor-controlled archives, voice recordings)?
8. Has the controller mapped marketing-consent retention separately from customer-record retention?
9. What is the disposal route — automatic deletion job, manual run, vendor-side?
10. How frequently will the schedule be reviewed (annually is typical)?

### Common pitfalls to avoid
- "As long as necessary" with no period.
- A single period for "customer data" without breaking out marketing consent, transactional records, support tickets, complaints.
- No trigger date — leaving handlers to guess from when to count.
- Ignoring backup retention — backups are personal data too.
- No legal-hold carve-out, leading to inadvertent destruction of evidence.
- Confusing limitation periods (which dictate when claims can be brought) with statutory retention minimums (which dictate when records must be kept).

### Edit-warning footer text (medium variant)
> *Retention periods should be set in consultation with the controller's legal, tax, HR and sector-regulatory advisers. The illustrative periods in this schedule are starting points, not legal advice.*

---

## 9. Information Security Policy

### Purpose
Apex internal security document setting the organisation's information-security objectives, control framework, and responsibilities. Discharges GDPR Art. 32 "security of processing" and provides the umbrella for the AUP, Breach Response Plan, Access Control Policy, Backup Policy, etc.

### Primary audience
All staff (as a high-level statement); IT and security functions (as the controlling framework).

### Voice register
**Internal directive.** Formal. "The organisation shall…", "All systems shall…".

### Mandatory content (GDPR Art. 32)
Art. 32 requires "appropriate technical and organisational measures to ensure a level of security appropriate to the risk", taking into account the state of the art, the costs of implementation, and the nature, scope, context and purposes of processing as well as the risk to data subjects. Specific mentions:
- Pseudonymisation and encryption.
- Confidentiality, integrity, availability and resilience.
- Ability to restore availability and access in a timely manner.
- Regular testing, assessing and evaluating effectiveness.

The Policy should cover (alignment with ISO 27001 / NIS2 is good practice):
- Scope, assets, classification.
- Roles and responsibilities (CISO / Information Security Lead, DPO, IT, asset owners, all staff).
- Risk management approach.
- Access control (least privilege, MFA, joiner/mover/leaver).
- Authentication and password standards.
- Endpoint and mobile device security.
- Network security (firewalls, segmentation, monitoring).
- Application security (development lifecycle, vulnerability management, patching).
- Cryptography and key management.
- Operational security (logging, monitoring, change management).
- Supplier security (cross-reference DPA template).
- Physical security.
- Personnel security (screening, training, AUP cross-reference).
- Incident management (cross-reference Breach Response Plan).
- Business continuity and disaster recovery.
- Compliance with legal, regulatory and contractual requirements.

### Sectoral overlays
- **NIS2 / Cyber Security Act** — applies to essential and important entities; expands the security and incident-reporting regime. `[Ireland: National Cyber Security Centre / S.I. transposing NIS2 — verify exact transposition status before citing.]` `[UK: Network and Information Systems Regulations 2018; reform expected — verify.]`
- **PCI-DSS** for any payment card processing.
- **Central Bank / FCA** operational resilience requirements for regulated firms.

### Section heading template
1. Purpose, scope and objectives
2. Definitions and asset classes
3. Roles and responsibilities
4. Information security risk management
5. Human resource security
6. Asset management and classification
7. Access control
8. Cryptography
9. Physical and environmental security
10. Operations security
11. Communications security
12. System acquisition, development and maintenance
13. Supplier relationships
14. Information security incident management
15. Business continuity
16. Compliance
17. Policy framework — supporting policies and standards
18. Review cycle and version control

### Interview questions (12)
1. Does the organisation hold or pursue an external certification (ISO 27001, SOC 2, Cyber Essentials)?
2. Is the organisation in scope of NIS2 as an essential or important entity?
3. Headcount, geographic footprint, regulated activities?
4. Cloud-first, hybrid, or on-premises?
5. Is there a CISO / Head of Information Security? Reporting line?
6. Frequency of risk assessments and pen tests?
7. Asset inventory tool / CMDB in place?
8. Backup approach and last tested restore?
9. Vendor risk management programme — TPRM tool, frequency of review?
10. PCI scope? Cardholder data processed in-house or fully outsourced?
11. Are AI tools treated as in-scope assets?
12. How is the policy framework versioned and where is it published?

### Common pitfalls to avoid
- Copying an ISO 27001 statement of applicability into a "policy" — these are different artefacts.
- No reference to GDPR Art. 32 by name (this is a data-protection-driven policy).
- A control-by-control list with no risk-management context — Art. 32 expects risk-based proportionality.
- No supporting policy inventory — the ISP should reference the AUP, Access Control, Backup, Encryption Standard, Mobile Device, BYOD, Vulnerability Management, etc.
- No review owner or cycle.

### Edit-warning footer text (strong variant)
> *Apex security policy. Significant changes require senior management / board sign-off and review by the DPO. The policy must be re-issued at least annually and after any material change to the IT estate, regulatory perimeter (NIS2, sectoral), or sector-specific certifications held.*

---

## 10. Data Processing Agreement (Article 28 template)

### Purpose
B2B contract between a controller and a processor (or processor and sub-processor) discharging the mandatory written-contract requirement under GDPR Art. 28. Used when the organisation engages a vendor that processes personal data on its behalf, or when the organisation itself acts as a processor for a customer.

### Primary audience
Procurement, legal, commercial, vendors.

### Voice register
**Internal directive** for the body of the contract; legal/contractual style. Defined terms in capitals. "The Processor shall…", "The Controller will…".

### Mandatory content (GDPR Art. 28(3))
- Subject matter, duration, nature and purpose of the processing.
- Type of personal data.
- Categories of data subjects.
- Obligations and rights of the controller.
- The processor's binding obligations to:
  - Process only on documented instructions from the controller, including for international transfers, unless required by EU/Member State (or, for UK contracts, UK) law to do otherwise.
  - Ensure persons authorised to process the data are under a duty of confidentiality.
  - Take all measures required by Art. 32 (security).
  - Engage sub-processors only with prior specific or general written authorisation; pass down equivalent obligations; remain liable for sub-processor performance.
  - Assist the controller in responding to data subject rights requests (Chapter III rights).
  - Assist the controller with Arts. 32–36 obligations (security, breach notification, DPIA).
  - At the controller's choice, delete or return all personal data at the end of the service.
  - Make available all information necessary to demonstrate compliance and allow for / contribute to audits.

### Recommended / standard additions
- **International transfers schedule** — identifying which transfers leave the EEA / UK and the safeguard relied on. Where SCCs are required, the SCC module (C2P or P2P) is incorporated by reference and the Annexes I and II are completed.
- **Annexes:** processing details (Annex I); technical and organisational measures (Annex II); list of approved sub-processors (Annex III).
- **Notification of intended sub-processor changes** — typical 14–30 day prior notice with right to object.
- **Audit rights** — frequency, notice, scope; auditor confidentiality obligations.
- **Breach notification window** to the controller — typically 24–48 hours (faster than the controller's 72-hour duty under Art. 33).
- **Return / deletion on termination** — the chosen option and the deadline.
- **Indemnity and liability** position — Art. 82 GDPR joint and several liability framework as the floor.
- **Governing law and jurisdiction** — typically Irish law and Irish courts for Irish controllers; English law and courts for UK controllers; with EU/UK SCCs governed by their own law where incorporated.

### AI-specific additions (where the processor provides an AI tool)
- Provider documentation — the processor undertakes to provide the Art. 13 AI Act information needed for the controller's deployer compliance (Art. 26(9) AI Act).
- Sub-processor flow-down — model providers, fine-tuning processors, infrastructure providers.
- Use of the controller's data for the processor's own training of AI models — typically expressly **prohibited** unless agreed in writing.
- Logging and retention — alignment with the deployer's six-month minimum (Art. 26(6) AI Act).
- Serious-incident reporting — alignment with Art. 73 (provider) / Art. 26(5) (deployer).
- Where the processor's modifications could make the controller a "provider" under AI Act Art. 25, allocate responsibility.

### Standard EU artefact
- **Commission Implementing Decision (EU) 2021/915 of 4 June 2021** — Standard Contractual Clauses for controller-processor relationships under Art. 28(7). May be used as a ready-made Art. 28 contract.
- **Commission Implementing Decision (EU) 2021/914** — modular SCCs for international transfers (4 June 2021, in force 27 June 2021): C2C, C2P, P2P, P2C modules.

### UK additions
- IDTA (International Data Transfer Agreement) or UK Addendum to the EU SCCs for restricted transfers from the UK.
- Acknowledge the DUAA 2025 "not materially lower" standard if relevant. `[UK — verify ICO position on IDTA / Addendum updates planned for 2026.]`

### Section heading template
1. Definitions and interpretation
2. Compliance with data protection laws
3. Description of processing (Annex I)
4. Processor obligations
5. Confidentiality
6. Security (Annex II)
7. Sub-processing (Annex III)
8. Assistance with data subject rights
9. Assistance with breach notification, DPIA and prior consultation
10. International transfers (Schedule — SCCs / IDTA / DPF reliance)
11. Audits and information rights
12. Liability and indemnities
13. Return or deletion on termination
14. AI-specific obligations (where applicable)
15. General provisions (notices, governing law, jurisdiction, entire agreement)
16. Annex I — Processing details
17. Annex II — Technical and organisational measures
18. Annex III — Sub-processors

### Interview questions (15)
1. Is the contracting party acting as controller or processor in this engagement?
2. Counterparty's legal name, place of establishment, contracting entity?
3. Subject matter and purpose of the processing in plain terms?
4. Duration of the processing (term of service plus return/deletion run-off)?
5. Categories of data subjects and personal data?
6. Any special-category or criminal-offence data?
7. Sub-processors — list known sub-processors at signature; what notice for changes?
8. Where are data processed and stored — list all countries?
9. Where transfers leave the EEA / UK, what safeguard (adequacy, SCCs, DPF, IDTA, BCRs)?
10. Breach notification window from processor to controller?
11. Audit rights — onsite, remote, third-party, frequency, cost allocation?
12. Return-or-delete on termination — controller's preference and deadline?
13. Is an AI tool involved? If yes, model provider chain known? Training-data terms?
14. Liability cap negotiated — what is it, and how does it interact with Art. 82 GDPR joint-and-several liability?
15. Governing law and dispute-resolution preference?

### Common pitfalls to avoid
- Treating a generic vendor T&Cs page as an Art. 28 contract — most do not satisfy the eight Art. 28(3)(a)–(h) clauses.
- Missing the international-transfer mechanism for non-EEA vendors.
- Authorising sub-processors generally without a notification-and-objection mechanism.
- Liability carve-outs that conflict with Art. 82 joint and several liability for data-subject claims.
- AI vendors silently using controller data for model improvement — must be expressly addressed.
- Where the organisation acts as processor for a customer (the reverse case), accepting controller-form obligations not actually owed under Art. 28.

### Edit-warning footer text (strong variant)
> *Contractual. This template is an illustrative starting point. Any material change to its allocation of obligations, sub-processing arrangements, transfer mechanism, liability or governing law must be reviewed by legal counsel for both controller and processor before execution.*

---

## Cross-document interaction map

The skill should keep this in mind when drafting one document — it routinely cross-references the others:

| Document | Naturally references | Typically references back |
|---|---|---|
| Privacy Notice | Cookie Policy, Complaints Procedure, DSAR contact | — |
| Cookie Policy | Privacy Notice | Privacy Notice |
| Complaints Procedure | Privacy Notice, DSAR Procedure | Privacy Notice |
| Employee Privacy Notice | AUP, monitoring policies, Retention Schedule | AUP |
| AUP | Information Security Policy, Employee Privacy Notice, Breach Response Plan | ISP |
| DSAR Procedure | Privacy Notice, Retention Schedule, Breach Response Plan | Privacy Notice, Complaints Procedure |
| Breach Response Plan | Information Security Policy, DSAR Procedure, DPA template | ISP, DPA |
| Retention Schedule | Privacy Notice, Employee Privacy Notice, RoPA | Privacy Notice, EPN |
| Information Security Policy | AUP, Breach Response Plan, Retention Schedule | All |
| DPA (Art. 28) | Privacy Notice (recipient categories), Breach Response Plan | Privacy Notice, Breach Plan |

When generating any document in greenfield mode, the skill should ask the user which of the related documents already exist and which need to be drafted or updated in the same engagement. Internally inconsistent document sets are the single most common audit finding flagged by both the DPC and the ICO in their published case studies.
