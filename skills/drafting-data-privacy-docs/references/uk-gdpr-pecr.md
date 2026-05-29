# UK Data Protection Regime — Research Notes

**Purpose:** Underpins a Claude skill that drafts UK data privacy documents. Research only — not for client use.
**Compiled:** 27/05/2026
**Coverage as of:** May 2026, post-DUAA commencement (5 February 2026)
**Jurisdiction:** United Kingdom (England, Wales, Scotland, Northern Ireland)

---

## 0. State of the Law as of May 2026 — Read This First

The UK data protection regime currently rests on four instruments:

1. **UK GDPR** — the retained EU GDPR, now substantially amended by the DUAA 2025
2. **Data Protection Act 2018 (DPA 2018)** — sits alongside UK GDPR; contains Schedule 1 conditions, exemptions, law-enforcement and intelligence-services regimes
3. **Privacy and Electronic Communications Regulations 2003 (PECR)** — covers cookies, electronic marketing, traffic data
4. **Data (Use and Access) Act 2025 (DUAA)** — Royal Assent 19/06/2025; most data-protection provisions in Part 5 commenced **5 February 2026** via SI 2026/82 (Commencement No. 6)

**Important historical note for the skill:** The earlier Data Protection and Digital Information Bill (DPDI Bill) did **not** pass — it fell with the May 2024 general election. The DUAA is the Labour government's revised, narrower successor. Do not cite the DPDI Bill as in force.

**Key DUAA changes already in force (5 February 2026):**
- New "recognised legitimate interest" lawful basis (Article 6(1)(ea), Annex 1)
- Article 22 repealed and replaced with Articles 22A–22D (automated decision-making)
- "Reasonable and proportionate" search standard codified for DSARs
- "Stop the clock" for DSAR clarifications codified
- New PECR cookie consent exemptions
- "Charitable purposes" soft opt-in added to PECR
- Modernised ICO enforcement powers
- ICO renamed/restructured as the "Information Commission" (governance changes commencing once Board appointed)

**Not yet in force (as of May 2026):**
- Section 103 — statutory complaints-handling duty on controllers: **expected 19/06/2026**
- ICO governance restructure (full Information Commission Board): early 2026 onward

**EU adequacy:** The European Commission **renewed** the UK adequacy decisions on **19 December 2025**, valid for six years (to 27/12/2031), with a four-year mid-point review. EEA-to-UK data flows remain unrestricted.

**UK adequacy regulations:** The UK has its own adequacy regulations covering the EEA, Gibraltar, and a list of third countries inherited from the EU's adequacy decisions, plus the **UK Extension to the EU–US Data Privacy Framework** ("UK–US Data Bridge"). The DUAA changed the legal test from "essentially equivalent" to "**not materially lower**" — a slightly more permissive standard than the EU's.

---

## 1. Lawful Bases — Article 6 UK GDPR (Post-DUAA)

### Requirement

To process personal data lawfully you must identify a lawful basis before processing and document it. Following the DUAA, the lawful bases are:

- **Article 6(1)(a)** — Consent
- **Article 6(1)(b)** — Contract
- **Article 6(1)(c)** — Legal obligation
- **Article 6(1)(d)** — Vital interests
- **Article 6(1)(e)** — Public task
- **Article 6(1)(ea)** — **Recognised legitimate interest** (new — DUAA s.70)
- **Article 6(1)(f)** — Legitimate interests

### Recognised Legitimate Interest (new, in force 05/02/2026)

A closed list set out in the new **Annex 1 to the UK GDPR**. The five categories are:

1. Disclosures to bodies acting in the public interest where there is a basis in law
2. National security, public security, defence
3. Emergencies (responding to)
4. Detection, investigation or prevention of crime; apprehension or prosecution of offenders
5. Safeguarding of vulnerable individuals

**Key feature:** No legitimate interests assessment (LIA / balancing test) required. Processing must still be necessary and comply with all other UK GDPR principles (transparency, minimisation, etc).

### Codified Legitimate Interest Examples (Article 6(1)(f))

DUAA s.70 also added illustrative examples within Article 6(1)(f) that "may" be legitimate interests — these still require a full LIA:

- Direct marketing
- Intra-group transmission for internal administrative purposes
- Network and information system security

### Divergence from EU GDPR

- **EU GDPR has 6 lawful bases; UK GDPR now has 7** (recognised legitimate interest is UK-only)
- The EU does not exempt any processing from the balancing test in this way
- The codified Article 6(1)(f) examples mirror EU GDPR recitals but now sit in the operative text

### Plain English

You need a reason to process data. There are seven UK reasons. One new one (recognised legitimate interest) skips the balancing test but only covers five narrow public-interest scenarios.

---

## 2. Special Category Data — Article 9 UK GDPR + DPA 2018 Schedule 1

### Requirement

Article 9 prohibits processing of special category data (race/ethnicity, political opinions, religious/philosophical beliefs, trade-union membership, genetic data, biometric data for ID, health, sex life, sexual orientation) unless one of ten Article 9(2) conditions applies:

- (a) Explicit consent
- (b) Employment, social security, social protection
- (c) Vital interests (where data subject incapable of consent)
- (d) Not-for-profit body (members and former members)
- (e) Data manifestly made public by the data subject
- (f) Legal claims / judicial acts
- (g) Substantial public interest (with basis in law)
- (h) Health or social care (with basis in law)
- (i) Public health (with basis in law)
- (j) Archiving, research, statistics (with basis in law)

### UK-Specific Schedule 1 Conditions

If relying on (b), (h), (i) or (j), you must **also** meet a corresponding condition in **Part 1 of Schedule 1, DPA 2018**.

If relying on (g) — substantial public interest — you must meet **one of 23 specific conditions in Part 2 of Schedule 1, DPA 2018** (e.g. statutory and government purposes, equality of opportunity, racial/ethnic diversity at senior levels, preventing or detecting unlawful acts, safeguarding children, journalism in the public interest, anti-doping, etc).

### Appropriate Policy Document (APD)

Most Schedule 1, Part 2 conditions, and some Part 1 conditions, require the controller to have an **Appropriate Policy Document** in place explaining: (a) procedures for compliance with Article 5 principles, (b) retention and erasure policies. APD must be reviewed regularly and produced to the ICO on request.

### Criminal Offence Data — Article 10 UK GDPR + DPA 2018 Schedule 1

Article 10 data (criminal convictions and offences) requires both an Article 6 basis **and** a Schedule 1 condition. The conditions broadly mirror Article 9's Schedule 1 conditions.

### Divergence from EU GDPR

- The Schedule 1 conditions are UK-specific; EU Member States have their own Article 9(4) / national-law conditions
- APD requirement is a UK invention

### Plain English

Sensitive data needs both an Article 9 reason and a UK Schedule 1 condition. For "substantial public interest" you pick one of 23 specific UK uses, and you usually need a written policy document explaining how you stay compliant.

---

## 3. Data Subject Rights — UK GDPR Articles 12–22 (Post-DUAA)

### Rights (Articles 13–22, plus 34)

- **Article 13 / 14** — Right to be informed (transparency)
- **Article 15** — Right of access (SAR / DSAR)
- **Article 16** — Right to rectification
- **Article 17** — Right to erasure ("right to be forgotten")
- **Article 18** — Right to restriction
- **Article 19** — Notification obligation re rectification/erasure/restriction
- **Article 20** — Right to data portability
- **Article 21** — Right to object (including direct marketing — absolute)
- **Article 22A–22D** — Rights around automated decision-making (see §11)

### Time Limit

One month from receipt; extendable by two further months for complex or numerous requests (Article 12(3)).

### DUAA Changes to DSARs (in force 05/02/2026)

1. **"Reasonable and proportionate" search** — controllers need only carry out a search that is reasonable and proportionate in the circumstances; codifies earlier ICO guidance.
2. **"Stop the clock"** — if clarification is reasonably required, the time limit is paused until the data subject responds.
3. **New right to complain to controller** (Article 77A — section 103 DUAA) — data subjects can complain directly to the controller before escalating to the ICO. **Commences 19/06/2026.**

### Manifestly Unfounded / Excessive

Article 12(5) — controllers can charge a reasonable fee or refuse to act on a request that is manifestly unfounded or excessive. Burden of proof on the controller.

### Divergence from EU GDPR

- "Reasonable and proportionate" search is UK-only — the EU regime contains no equivalent express statutory limit on search effort
- "Stop the clock" is UK-only as a statutory mechanism
- New "complain to controller" route (Article 77A) is UK-only

### Plain English

Same eight rights as the EU. UK gives controllers more leeway on how hard they must search for SARs and lets them pause the clock for clarification. From June 2026 controllers must also run a formal complaints process.

---

## 4. Transparency / Privacy Notices — Articles 13 & 14 UK GDPR

### Requirement

Information must be **concise, transparent, intelligible, easily accessible, and in clear and plain language** (Article 12(1)). Provide at point of collection (Article 13) or within a reasonable period, normally one month (Article 14).

### Mandatory Content

For data collected from the data subject (Article 13):

- Identity and contact details of controller (and representative, where applicable)
- DPO contact details (if appointed)
- Purposes of the processing **and** the lawful basis
- The legitimate interests pursued (if relying on Article 6(1)(f))
- Recipients or categories of recipients
- International transfer details and safeguards relied on
- Retention period or criteria
- The data subject's rights (access, rectification, erasure, restriction, portability, objection)
- Right to withdraw consent (if consent relied on)
- Right to complain to the ICO
- Whether provision is statutory/contractual; consequences of not providing
- Existence of automated decision-making (Article 22) and meaningful information about logic, significance and consequences

Article 14 adds: the source of the data; categories of personal data processed.

### ICO Position on Specificity (2024 enforcement guidance)

The ICO has held that vague descriptions of recipients ("analytics providers", "business partners") and retention ("as long as necessary") are **insufficient**. Notices should name recipients or give sufficiently specific categories, and provide concrete retention examples.

### Divergence from EU GDPR

Substantively the same. UK Article 13/14 wording carried over near-identically. ICO transparency expectations broadly track EDPB's WP260 guidance.

### Plain English

Tell people what you do with their data, in plain language, at the time you collect it. Cover who you are, why you're processing, how long you'll keep it, who you share it with, where it goes, and what rights they have.

---

## 5. Personal Data Breach Notification — Articles 33 & 34 UK GDPR

### Notification to the ICO (Article 33)

- **Trigger:** any personal data breach **unless** unlikely to result in risk to the rights and freedoms of natural persons
- **Time limit:** without undue delay, and where feasible **not later than 72 hours** after becoming aware
- **Beyond 72 hours:** must give reasons for the delay
- **Phased reporting** permitted (Article 33(4)) where full information is not immediately available
- **Method:** ICO's online breach-reporting tool at ico.org.uk; cyber incidents required to be reported online unless system access prevents it; phone line 0303 123 1113

### Required content (Article 33(3))

- Nature of breach; categories and approximate numbers of data subjects and records
- DPO / contact-point details
- Likely consequences
- Measures taken or proposed

### Notification to Data Subjects (Article 34)

- **Trigger:** breach **likely to result in a high risk** to rights and freedoms
- **Time:** without undue delay
- **Content:** plain language description; nature of breach; DPO contact; likely consequences; measures taken
- **Exceptions** (Article 34(3)):
  (a) Data was rendered unintelligible (e.g. strong encryption)
  (b) Subsequent measures mean high risk no longer likely
  (c) Disproportionate effort — then public communication or equivalent

### Processor Duty (Article 33(2))

Processor must notify controller without undue delay on becoming aware.

### Documentation (Article 33(5))

All breaches — including non-notifiable ones — must be documented internally.

### Divergence from EU GDPR

Substantively identical wording. UK uses the ICO's own reporting portal rather than national DPA portals across the EU.

### Plain English

Tell the ICO within 72 hours unless it's clearly low-risk. Tell the affected individuals if the risk to them is high. Log every breach internally even if you don't have to report it.

---

## 6. ROPA and DPO Requirements

### ROPA — Article 30 UK GDPR

Controllers and processors must maintain a written record of processing activities. Required contents differ slightly for controllers (Article 30(1)) and processors (Article 30(2)).

### Small-Business Exemption — Article 30(5)

Organisations with **fewer than 250 employees** are exempt **unless** the processing:

- Is **not occasional**, **OR**
- Is **likely to result in a risk** to the rights and freedoms of data subjects, **OR**
- Involves **special category data** (Article 9) or **criminal offence data** (Article 10)

In practice the exemption is narrow — most regular business processing (employees, customers, marketing) is "not occasional" and therefore falls outside the exemption. The ICO's view is that all but the smallest organisations need some form of ROPA.

`[UNCERTAIN — verify]` The DUAA has not, as of May 2026, formally amended Article 30, but ICO guidance is under review. Check for updates before drafting.

### DPO — Articles 37–39 UK GDPR

Mandatory DPO if the controller/processor is:

- A **public authority** (excluding courts in judicial capacity), **OR**
- Engaged in **regular and systematic monitoring** of data subjects on a **large scale**, **OR**
- Engaged in **large-scale processing of special category or criminal-offence data**

DPO must have expert knowledge of data protection law and practice; operates independently; reports to the highest management level; cannot be dismissed for performing their tasks.

### DUAA and the "Senior Responsible Individual" — IMPORTANT CORRECTION

**The DUAA did NOT introduce the SRI.** The earlier Data Protection and Digital Information (DPDI) Bill (2022-2024) proposed replacing DPOs with a "Senior Responsible Individual" drawn from senior management. The DPDI Bill **fell at the July 2024 general election**. When the new government brought the DUAA forward, the SRI proposal was **dropped**. As of May 2026, the DPO requirement under UK GDPR Articles 37-39 remains **unchanged** by DUAA.

Confirmed by Stephenson Harwood's textual comparison of DPDI vs DUAA: *"The DPDI Bill would have replaced DPOs with Senior Responsible Individuals. The DUAA keeps the DPO requirement unchanged, which should be a source of comfort to organisations, minimising changes to governance structures in the near future."*

Several secondary sources (consultancy blogs, HR vendor guides — including activeMind UK in the Sources list below) **incorrectly** describe the SRI as live UK law. Treat any client document referencing an "SRI" with caution and verify against the statute.

### Divergence from EU GDPR

- Article 30(5) wording is the same
- DPO requirements (Arts 37-39) substantively identical
- No UK-specific "SRI" role exists in current law

### Plain English

If you have fewer than 250 staff and only do routine, low-risk processing, you might not need a written ROPA — but most businesses still do. You need a DPO if you're a public body, do large-scale monitoring, or handle large amounts of sensitive data. There is **no** UK "SRI" requirement — that was a defeated proposal from the previous government.

---

## 7. International Data Transfers

### UK GDPR Chapter V (Articles 44–49)

Transfers of personal data outside the UK are restricted unless one of the following applies:

1. **Adequacy regulations** (Article 45) — the country is on the UK's adequacy list
2. **Appropriate safeguards** (Article 46) — IDTA, UK Addendum, BCRs, certification, etc
3. **Derogations** (Article 49) — explicit consent, contract performance, important reasons of public interest, legal claims, vital interests, public registers

### UK Adequacy List (as of May 2026)

- All EEA states + Gibraltar
- Inherited list from EU adequacy decisions: Andorra, Argentina, Faroe Islands, Guernsey, Isle of Man, Israel, Japan, Jersey, New Zealand, South Korea, Switzerland, Uruguay
- Canada (commercial organisations subject to PIPEDA — partial)
- **United States** — partial, only for organisations certified to the **UK Extension to the EU–US Data Privacy Framework** ("UK–US Data Bridge", in force from 12/10/2023)

### UK IDTA and UK Addendum

- **IDTA** — UK International Data Transfer Agreement, a standalone UK contract for restricted transfers. In force from 21/03/2022.
- **UK Addendum** — modifies the EU SCCs (2021) for use as a UK safeguard. Useful where you already have EU SCCs and want a single contract covering both EU and UK exports.

Both must be supported by a **transfer risk assessment** (TRA). The ICO provides a TRA tool.

### DUAA Change — "Not Materially Lower" Standard

DUAA amends the test the Secretary of State / controller must apply when assessing adequacy or appropriate safeguards. The new test is whether the receiving country provides protection that is **"not materially lower"** than UK standards, replacing the prior "essentially equivalent" standard. Practical effect: slightly more permissive than the EU equivalent test from Schrems II.

`[UNCERTAIN — verify]` The ICO is planning to update the IDTA and Addendum during 2026; current versions remain valid.

### Inbound — EU → UK Adequacy

European Commission **renewed** UK adequacy on **19 December 2025**, valid for six years (to 27/12/2031), with mid-point review. EEA-to-UK flows continue without additional safeguards.

### Divergence from EU GDPR

- Different forms: UK IDTA / UK Addendum vs EU SCCs
- "Not materially lower" test (UK) vs "essentially equivalent" (EU, post-Schrems II)
- Separate UK adequacy regulations vs EU adequacy decisions
- US partial adequacy via UK Extension to EU–US DPF (UK-specific)

### Plain English

You can send UK personal data to the EEA freely and to a list of "adequate" countries freely. Anywhere else, you need the UK IDTA, the UK Addendum to the EU SCCs, or another safeguard, plus a risk assessment. The US is partially covered if the recipient is signed up to the UK extension of the EU–US Data Privacy Framework.

---

## 8. PECR — Privacy and Electronic Communications Regulations 2003

PECR sits alongside (not under) the UK GDPR. Enforced by the ICO. Covers cookies/tracking, electronic marketing, traffic data, security of services.

### 8.1 Cookies & Storage/Access Technologies — Regulation 6

#### Requirement

You must obtain consent before storing or accessing information on a user's device, **except** where the activity falls within one of the statutory exceptions.

#### Pre-DUAA Exemptions

- **Strictly necessary** for the service explicitly requested by the user
- **Communications transmission** purposes

#### DUAA Additions (in force 05/02/2026)

Three new categories exempt from consent:

1. **Statistical / audience measurement** — first-party only, anonymised, **sole purpose** (multi-purpose cookies do not qualify)
2. **Service improvements** — first-party only, narrow scope
3. **Emergency assistance** and certain safety-of-life situations
4. **Software security/updates** — automatic updates to maintain security

(Exact list per ICO updated guidance, April 2026. The ICO consulted in autumn 2025; final guidance published 29/04/2026.)

#### Consent Standard

Consent must be UK GDPR-standard: freely given, specific, informed, unambiguous, by clear affirmative action. Pre-ticked boxes are not valid. Cookie walls and dark patterns risk invalidating consent.

### 8.2 Electronic Marketing — Regulations 19–24

#### B2C Email/SMS — Regulation 22

Requires **prior consent** of the recipient **unless** the **soft opt-in** applies.

#### Soft Opt-In (Reg 22(3))

Permits unsolicited email/SMS marketing where **all** of:

1. Contact details were obtained in the **course of a sale or negotiations for a sale** of a product/service to the recipient
2. Marketing is for the sender's **similar products or services**
3. Recipient was given a **simple opportunity to refuse** at point of collection and **in every subsequent message**

#### DUAA — New "Charitable Purposes" Soft Opt-In (in force 05/02/2026)

Charities can now rely on a soft opt-in for electronic marketing where:

1. Contact details were obtained from the individual **in the course of the individual expressing interest in, offering, or providing support for** the charity's charitable purposes
2. Marketing is **solely to further the same or similar charitable purposes**
3. A simple opt-out was offered at collection **and** is offered in every message

**Limitation:** Only available for new supporters whose details are collected after 05/02/2026; pre-existing contacts still require consent. (Per ICO guidance, May 2026.)

#### B2B Email — Regulation 22

Email to **corporate subscribers** (companies, LLPs, government bodies) is not subject to the prior-consent rule. Email to **individual subscribers** (including sole traders and partnerships in some cases) **is** subject to Reg 22. Recipients can still object under Article 21 UK GDPR.

#### Telephone Marketing — Regulations 21 & 21A

- **Live calls** — permitted unless number is on the **TPS** (Telephone Preference Service) or the recipient has objected to that sender
- **Automated calls** — prior consent required (Reg 19)
- **Claims management, pensions, insurance** — specific opt-in regimes under Reg 21A/21B

#### Postal Marketing

Outside PECR — governed by UK GDPR + the MPS (Mailing Preference Service, voluntary).

### 8.3 Fines under PECR

DUAA aligned PECR fines with UK GDPR levels: up to **£17.5 million or 4% of global turnover**, whichever is higher (previously capped at £500,000).

### Divergence from EU regime

- EU equivalent is the ePrivacy Directive 2002/58 (still in force; the ePrivacy Regulation has not been enacted)
- UK has gone first with substantive PECR reform via DUAA — EU still works under the 2002 Directive
- UK soft opt-in for charities is unique
- New UK cookie exemptions are unique

### Plain English

For cookies: ask first, unless the cookie is strictly necessary, first-party analytics-only, or one of a few other narrow categories now in force. For B2C email marketing: get consent, or use the soft opt-in if you sold them something similar and gave them a way to opt out. Charities now have their own soft opt-in for new supporters. B2B email to corporate addresses doesn't need consent under PECR but still needs to respect objections.

---

## 9. Children's Data — Age Appropriate Design Code (AADC, "Children's Code")

### Status

- Statutory code under section 123 of the DPA 2018
- Published 12/08/2020; in force from 02/09/2020 (with 12-month transition); fully enforceable from 02/09/2021
- Applies to **information society services likely to be accessed by children** in the UK (age under 18)

### The 15 Standards

1. Best interests of the child
2. Data protection impact assessments
3. Age-appropriate application
4. Transparency
5. Detrimental use of data
6. Policies and community standards
7. Default settings (privacy-by-default)
8. Data minimisation
9. Data sharing
10. Geolocation
11. Parental controls
12. Profiling
13. Nudge techniques
14. Connected toys and devices
15. Online tools

### Age of Consent for ISS

Section 9 DPA 2018 sets the threshold at **13** (lowest permitted under GDPR Article 8). Below 13, parental consent required when consent is the lawful basis.

### Age Assurance — ICO Opinion (updated February 2024)

- Self-declaration alone insufficient for high-risk services
- "Waterfall technique" — combining methods recommended
- Facial age estimation now considered widely used / accurate for many use-cases

### DUAA Touchpoints

`[UNCERTAIN — verify exact provisions]` DUAA includes provisions on data protection **by design for children** in Part 5 commencement (per gov.uk commencement summary). ICO has indicated the Children's Code will be updated; no formal replacement code published as of May 2026.

### Divergence from EU GDPR

- The Children's Code is UK-only as a statutory code; EU Member States set their own ages for digital consent (13–16) and the EDPB issues guidance but not a binding equivalent code
- UK age of consent for ISS is 13; this is at the lower end of EU range

### Plain English

If your online service might be used by under-18s in the UK, you must design it with the 15 standards built in — privacy-by-default, minimal data, no dark patterns, age-appropriate explanations. Below 13, you need parental consent for consent-based processing.

---

## 10. ICO Enforcement, Fines, and Complaints

### Enforcement Powers — Pre-DUAA

- **Information notices** — require provision of information (DPA 2018 s.142)
- **Assessment notices** — compulsory audit (s.146)
- **Enforcement notices** — require/prohibit action (s.149)
- **Penalty notices** — fines under UK GDPR Article 83 (s.155)

### Fining Maxima

- **Standard maximum** — £8.7 million or 2% global annual turnover (whichever higher)
- **Higher maximum** — £17.5 million or 4% global annual turnover (whichever higher)
- PECR penalties now aligned with these UK GDPR levels via DUAA

### DUAA — Modernised ICO Powers (in force 05/02/2026)

- Power to **compel witnesses to attend interview**
- Power to **require technical reports** from controllers/processors
- Renamed governance structure — the **Information Commission** (a corporate body), led by the Commissioner. Full Board appointments expected early 2026; some Part 6 provisions awaiting commencement.
- New statutory objectives for the ICO when carrying out functions (Stage 1 regs, in force 20/08/2025)

### Complaints — Data Subject Routes (post-DUAA)

The DUAA introduces a **two-stage complaints process**:

1. **Complain to the controller first** (new Article 77A — section 103 DUAA)
   - Controllers must provide accessible electronic complaint form, plus email/post options
   - Acknowledge within **30 days**
   - Take appropriate steps to resolve without undue delay
   - Communicate outcome in plain language
   - Inform data subject of right to escalate to ICO

2. **Then complain to the ICO** if dissatisfied (Article 77)

The complaints-handling duty on controllers (s.103 DUAA) is **expected to commence 19/06/2026** — **not yet in force as of May 2026**. Controllers should be preparing now.

The ICO can already receive complaints directly; the new regime channels them via the controller first.

### Right to Compensation

Article 82 UK GDPR — material and non-material damage; UK courts award lower non-material damages than EU courts in general (see *Lloyd v Google* [2021] UKSC 50 — Supreme Court restricting class-action damages for "loss of control").

### Divergence from EU GDPR

- ICO investigatory powers (compel witnesses, require technical reports) are UK-specific
- Two-stage complaints process (controller-first) is UK-only
- ICO renamed Information Commission — UK governance change
- *Lloyd v Google* limits low-value mass claims — no direct EU equivalent

### Plain English

Maximum fines are £17.5m or 4% of global turnover. From June 2026 you must run a formal complaints process — acknowledge within 30 days, resolve, tell the person what you did, and tell them they can escalate to the ICO. The ICO has tougher investigation tools now too.

---

## 11. AI and Automated Decision-Making

### 11.1 ADM — Articles 22A–22D UK GDPR (in force 05/02/2026)

**DUAA section 80 repealed Article 22 and replaced it with Articles 22A–22D.** This is the most significant UK/EU divergence in the DUAA.

#### Article 22A — Definitions

ADM = a decision **based solely on automated processing** (including profiling) with **no meaningful human involvement**, having legal or similarly significant effects.

#### Article 22B — When ADM is permitted (ordinary personal data)

ADM is now **generally permitted** for ordinary personal data, subject to safeguards. Lawful bases such as **legitimate interests** can support ADM — a significant liberalisation. This effectively returns to a "permissive with safeguards" model resembling the pre-GDPR DPA 1998 position.

#### Article 22B — Special category data

ADM using special category data **remains prohibited** unless:
- Explicit consent, OR
- Necessary for contractual / legal reasons **combined with** substantial public interest grounds (Article 9(2)(g))

#### Article 22C — Safeguards (all ADM)

Controllers must:
- Provide individuals with information about the decision
- Enable individuals to make representations
- Provide the right to obtain human intervention
- Provide the right to contest the decision

#### Article 22D — Regulations

Enabling power for the Secretary of State to set further rules.

### 11.2 ICO ADM Guidance

- ICO consultation on draft updated ADM guidance launched **31 March 2026**, closing **29 May 2026**
- Final guidance expected summer 2026
- ICO has also published a **Recruitment Report** (April 2026) on use of ADM in recruitment — flags meaningful human involvement, transparency, bias testing

### 11.3 UK AI Regulation Generally — "Pro-Innovation" Framework

**The UK does not have an AI Act equivalent to the EU's Regulation (EU) 2024/1689.**

The UK's approach (set out in the **AI Regulation White Paper, March 2023** and the government response, February 2024):

- **Principles-based, sector-led**: existing regulators (ICO, FCA, Ofcom, MHRA, CMA, etc) apply five cross-sector principles
- **Five principles**: safety/security/robustness; appropriate transparency and explainability; fairness; accountability and governance; contestability and redress
- **Non-statutory** at present — guidance to regulators only

#### Indicators of Possible Future Legislation

- New Labour government has signalled an **AI Bill** could be introduced during 2026
- Focus likely on **frontier / foundation models** rather than general AI
- AI Opportunities Action Plan — One Year On report published 29/01/2026

`[UNCERTAIN — verify]` No AI Bill has been introduced to Parliament as of May 2026.

### 11.4 ICO AI Guidance (separate from formal regulation)

- **Guidance on AI and Data Protection** (most recent material update 2023, with iterative ICO blog updates)
- **Explainability in AI** — joint ICO/Alan Turing Institute guidance "Explaining decisions made with AI"
- **AI auditing framework** — methodology for ICO assessments

### Divergence from EU regime

- **Major divergence**: UK has no AI Act; EU AI Act in force from August 2024 with staged application through 2027
- **Major divergence**: UK ADM regime now permissive (Articles 22A–22D) vs EU GDPR Article 22 which remains a general prohibition with limited exceptions
- UK regulator-led model vs EU horizontal product-safety-style legislation

### Plain English

The UK does **not** have an AI Act. Existing regulators handle AI under their own rules using five government-set principles. The DUAA has flipped UK automated-decision rules from "prohibited with exceptions" to "allowed with safeguards" — except where sensitive data is involved, where it's still prohibited. People still get the right to challenge an automated decision, ask for human review, and get information about how the decision was made.

---

## 12. Quick Reference — UK vs EU GDPR Divergences (post-DUAA, May 2026)

| Topic | EU GDPR | UK (post-DUAA) |
|-------|---------|----------------|
| Lawful bases | 6 | 7 (adds recognised legitimate interest) |
| Annex of recognised LIs | None | Yes — Annex 1 UK GDPR |
| Article 22 (ADM) | Prohibition + narrow exceptions | Replaced with 22A–22D — permissive with safeguards (except special category) |
| Special category | Article 9 + national-law conditions | Article 9 + DPA 2018 Schedule 1 (UK-specific conditions, APD requirement) |
| Adequacy test | "Essentially equivalent" (Schrems II) | "Not materially lower" (DUAA) |
| SCCs | EU SCCs (2021) | UK IDTA + UK Addendum to EU SCCs |
| Cookies | ePrivacy Directive 2002/58 | PECR 2003 + new DUAA exemptions (analytics, security, emergency) |
| Charity marketing | No specific soft opt-in | New charitable purposes soft opt-in (PECR) |
| DPO | Articles 37–39 | Articles 37–39 (unchanged — SRI proposal was dropped from DUAA) |
| DSAR search | No express limit | "Reasonable and proportionate" + stop-the-clock |
| Complaints | Direct to DPA | Two-stage: controller first, then ICO (from 19/06/2026) |
| Children's code | EDPB guidance | Statutory Children's Code (AADC), 15 standards |
| Age of digital consent | 13–16 per Member State | 13 |
| Regulator | National DPAs | ICO / Information Commission |
| Standard max fine | €10m / 2% | £8.7m / 2% |
| Higher max fine | €20m / 4% | £17.5m / 4% |
| AI | EU AI Act (2024/1689) | No AI Act; pro-innovation framework + ICO guidance |

---

## 13. Identified Uncertainties to Verify Before Drafting Client Documents

1. **Article 30 ROPA** under DUAA — confirm whether commencement regulations have amended thresholds; ICO guidance "under review" as of early 2026. `[UNCERTAIN — verify]`
2. **SRI vs DPO** — RESOLVED: the SRI proposal in the DPDI Bill was dropped from DUAA. DPO regime (UK GDPR Arts 37-39) remains unchanged. Treat secondary sources still describing a live "SRI" requirement (some HR/compliance vendor blogs) as inaccurate.
3. **Children's Code revisions** — DUAA Part 5 references "data protection by design for children" but a revised code has not been published. `[UNCERTAIN — verify]`
4. **PECR cookie exemptions — exact list** — the ICO's final guidance is dated 29/04/2026 but the precise statutory text in PECR Regulation 6 as amended by DUAA Schedule 12 should be checked. `[UNCERTAIN — verify against legislation.gov.uk]`
5. **UK AI Bill** — no Bill introduced as of May 2026 but signalled. Monitor parliamentary business. `[UNCERTAIN]`
6. **Section 103 complaints duty — commencement date** — gov.uk says "approximately 12 months after Royal Assent" → 19/06/2026 target. Confirm via Commencement No. 7 regulations once made. `[UNCERTAIN — verify]`
7. **Updated IDTA / Addendum** — ICO has indicated updates during 2026. Current versions remain valid in the interim.

---

## Sources

### Legislation and Government

- [Data (Use and Access) Act 2025 — overview](https://www.legislation.gov.uk/ukpga/2025/18)
- [SI 2026/82 — DUAA Commencement No. 6 Regulations 2026](https://www.legislation.gov.uk/uksi/2026/82/contents/made)
- [SI 2026/31 — DUAA Commencement No. 5 Regulations 2026](https://www.legislation.gov.uk/uksi/2026/31/made)
- [Data Protection Act 2018 — Part 2, Chapter 2 (special categories)](https://www.legislation.gov.uk/ukpga/2018/12/part/2/chapter/2/crossheading/special-categories-of-personal-data)
- [GOV.UK — DUAA Plans for Commencement (updated 05/02/2026)](https://www.gov.uk/guidance/data-use-and-access-act-2025-plans-for-commencement)
- [GOV.UK — Data (Use and Access) Act 2025 collection](https://www.gov.uk/government/collections/data-use-and-access-act-2025)
- [GOV.UK — DUAA Factsheets](https://www.gov.uk/government/publications/data-use-and-access-act-2025-factsheets)
- [GOV.UK — AI Regulation: A Pro-Innovation Approach (White Paper)](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach)
- [GOV.UK — DUAA: data protection and privacy changes (summary)](https://www.gov.uk/guidance/data-use-and-access-act-2025-data-protection-and-privacy-changes)
- [Stephenson Harwood — DUAA vs DPDI Bill (confirms SRI dropped, DPO unchanged)](https://www.stephensonharwood.com/insights/data-use-and-access-act-2025-a-comparison-with-its-predecessor-the-data-protection-and-digital-information-bill-the-dpdi-bill/)

### ICO Guidance

- [ICO — Guide to Lawful Basis (Article 6)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/)
- [ICO — Recognised Legitimate Interest](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/recognised-legitimate-interest/)
- [ICO — Legitimate Interests](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/legitimate-interests/)
- [ICO — Special Category Data](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/a-guide-to-lawful-basis/special-category-data/)
- [ICO — What are the rules on special category data](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-are-the-rules-on-special-category-data/)
- [ICO — Right to be Informed](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-be-informed/)
- [ICO — What privacy information should we provide](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/the-right-to-be-informed/what-privacy-information-should-we-provide/)
- [ICO — Personal Data Breaches: A Guide (Articles 33–34)](https://ico.org.uk/for-organisations/report-a-breach/personal-data-breach/personal-data-breaches-a-guide/)
- [ICO — 72 Hours: How to Respond to a Personal Data Breach](https://ico.org.uk/for-organisations/advice-for-small-organisations/personal-data-breaches/72-hours-how-to-respond-to-a-personal-data-breach/)
- [ICO — Report a Breach (reporting tool)](https://ico.org.uk/for-organisations/report-a-breach/personal-data-breach/)
- [ICO — Who needs to document processing (Article 30)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/documentation/who-needs-to-document-their-processing-activities/)
- [ICO — What do we need to document under Article 30](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/documentation/what-do-we-need-to-document-under-article-30-of-the-gdpr/)
- [ICO — Data Protection Officers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-officers/)
- [ICO — Adequacy Regulations](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/adequacy-regulations/)
- [ICO — Is the restricted transfer covered by adequacy regulations](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/adequacy-regulations/is-the-restricted-transfer-covered-by-adequacy-regulations/)
- [ICO — UK Extension to the EU–US Data Privacy Framework](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/adequacy-regulations/how-does-the-uk-extension-to-the-eu-us-data-privacy-framework-work/)
- [ICO — IDTA and UK Addendum](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/appropriate-safeguards/what-are-standard-data-protection-clauses-the-uk-idta-and-the-addendum/)
- [ICO — Guide to International Transfers](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/international-transfers/international-transfers-a-guide/)
- [ICO — Cookies and similar technologies (PECR)](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/cookies-and-similar-technologies/)
- [ICO — Guidance on the use of storage and access technologies (April 2026)](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/)
- [ICO — Age Appropriate Design Code (Children's Code)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/)
- [ICO — Introduction to the Children's Code](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/introduction-to-the-childrens-code/)
- [ICO — Statement on commencement of DUAA (February 2026)](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/02/statement-on-the-commencement-of-the-data-use-and-access-act-duaa/)
- [ICO — DUAA: how does this affect me (public-facing)](https://ico.org.uk/about-the-ico/what-we-do/legislation-we-cover/data-use-and-access-act-2025/the-data-use-and-access-act-2025-how-does-this-affect-me/)
- [ICO — Privacy and electronic communications (DUAA summary)](https://ico.org.uk/about-the-ico/what-we-do/legislation-we-cover/data-use-and-access-act-2025/the-data-use-and-access-act-2025-duaa-summary-of-the-changes/privacy-and-electronic-communications/)
- [ICO — Consultation on enforcement procedural guidance (Oct 2025)](https://ico.org.uk/about-the-ico/ico-and-stakeholder-consultations/2025/10/ico-consultation-on-data-protection-enforcement-procedural-guidance/)
- [ICO — Plans for new and updated guidance](https://ico.org.uk/about-the-ico/what-we-do/our-plans-for-new-and-updated-guidance/)

### EU Commission Adequacy

- [European Commission — Data protection adequacy for non-EU countries](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)
- [EDPB — Draft UK adequacy decisions: opinions adopted (October 2025)](https://www.edpb.europa.eu/news/news/2025/draft-uk-adequacy-decisions-edpb-adopts-opinions_en)

### Practitioner Commentary (background, secondary)

- [DLA Piper — Commencement of DUAA data protection provisions (Feb 2026)](https://privacymatters.dlapiper.com/2026/02/uk-commencement-of-the-data-protection-provisions-in-the-data-use-and-access-act/)
- [Clifford Chance — Key aspects of DUAA take effect (Feb 2026)](https://www.cliffordchance.com/insights/resources/blogs/talking-tech/en/articles/2026/02/key-aspects-of-the-data--use-and-access--act-take-effect.html)
- [Travers Smith — UK ADM reforms: new era](https://www.traverssmith.com/knowledge/knowledge-container/uks-data-protection-reforms-take-effect-a-new-era-for-automated-decision-making/)
- [Kennedys — DUAA dates and planned guidance 2026](https://www.kennedyslaw.com/en/thought-leadership/article/2026/the-data-use-and-access-act-2025-commencement-dates-and-planned-guidance-for-2026/)
- [Kennedys — ICO 2026 updated international transfer guidance](https://www.kennedyslaw.com/en/thought-leadership/article/2026/the-ico-s-2026-updated-international-transfer-guidance-decoding-the-new-uk-regime/)
- [Bird & Bird — UK privacy reform going live](https://www.twobirds.com/en/insights/2026/uk/uk-gdpr-uk-privacy-reform-is-finally-going-live--what-does-your-business-need-to-do-now)
- [Bird & Bird — ICO consultation on draft ADM guidance](https://www.twobirds.com/en/insights/2026/ico-launches-consultation-on-draft-guidance-on-automated-decision-making-and-profiling)
- [Hogan Lovells — DUAA data protection provisions come into force](https://www.hoganlovells.com/en/publications/uks-data-use-and-access-act-2025-data-protection-provisions-come-into-force)
- [Hogan Lovells — AI and ADM in the UK Part I](https://www.hoganlovells.com/en/publications/ai-and-automated-decisionmaking-in-the-uk-part-i-the-new-rules-and-regulatory-guidance)
- [AO Shearman — New UK guidance on recognised legitimate interest](https://www.aoshearman.com/en/insights/ao-shearman-on-data/new-and-updated-uk-guidance-on-recognised-legitimate-interest)
- [AO Shearman — ICO regulatory approach post-DUAA](https://www.aoshearman.com/en/insights/ao-shearman-on-data/the-ico-publishes-its-regulatory-approach-in-light-of-data-use-and-access-act)
- [Hunton — UK ICO publishes guidance on recognised legitimate interest](https://www.hunton.com/privacy-and-cybersecurity-law-blog/uk-ico-publishes-guidance-on-recognized-legitimate-interest-basis)
- [Hunton — EU Commission renews UK data adequacy decisions](https://www.hunton.com/privacy-and-information-security-law/european-commission-renews-uk-data-adequacy-decisions)
- [Womble Bond Dickinson — DUAA Commencement No 6 in force](https://www.womblebonddickinson.com/uk/insights/articles-and-briefings/duaa-commencement-no-6-regulations-are-now-force-what-organisations)
- [Lewis Silkin — UK data reform becomes reality](https://www.lewissilkin.com/insights/2026/02/09/uk-data-reform-becomes-reality-what-this-means-for-you-and-what-you-need-to-do-n-102mh5x)
- [Lewis Silkin — Charitable purposes soft opt-in (May 2026)](https://www.lewissilkin.com/insights/2026/05/08/the-charitable-purposes-soft-opt-in-ico-issues-updated-direct-marketing-guidanc-102ms57)
- [Mayer Brown — Preparing for the DUAA complaints procedure requirement](https://www.mayerbrown.com/en/insights/publications/2026/02/preparing-for-the-data-use-and-access-act-2025-upcoming-complaints-procedure-requirement)
- [Michelmores — New complaints regime from June 2026](https://www.michelmores.com/commercial-litigation-insight/ico-guidance-explained-the-new-data-protection-complaints-regime-from-june-2026/)
- [Farrer & Co — DUAA five key changes for businesses](https://www.farrer.co.uk/news-and-insights/data-use-and-access-act-2025-five-key-changes-for-businesses/)
- [Burges Salmon — ICO draft cookies guidance post-DUAA](https://www.burges-salmon.com/articles/102l7bs/key-insights-from-the-icos-updated-draft-cookies-guidance-following-duaa/)
- [Burges Salmon — ADM ICO consultation post-DUAA](https://www.burges-salmon.com/articles/102mruj/automated-decision-making-ico-consults-on-new-guidance-following-duaa-reforms/)
- [Bratby Law — Recognised legitimate interests](https://bratby.law/recognised-legitimate-interests-duaa-uk-eu-divergence/)
- [Bratby Law — UK adequacy decision (EU→UK)](https://bratby.law/uk-adequacy-decision-inbound-eu-to-uk-transfers/)
- [Handley Gill — DUAA Commencement No 6](https://www.handleygill.co.uk/handley-gill-blog/data-use-and-access-act-2025-commencement-no-6-regulations-si-2026-82)
- [Handley Gill — DPO Article 37 requirement](https://www.handleygill.co.uk/handley-gill-blog/hand-up-data-protection-officer-dpo-requirement-article-37-gdpr-ukgdpr)
- [activeMind UK — Senior Responsible Individual](https://www.activemind.uk/guides/senior-responsible-individual/)
- [activeMind UK — IDTA + Addendum guide](https://www.activemind.uk/guides/idta/)
- [Penningtons — Charitable marketing PECR rules relaxed](https://www.penningtonslaw.com/insights/charitable-marketing-pecr-rules-relaxed/)
- [Mills & Reeve — Electronic marketing rules for charities (May 2026)](https://www.mills-reeve.com/blogs/charity/may-2026/electronic-marketing-rules-for-charities-clarified-in-new-ico-guidance/)
- [Anderson Strathern — UK–US Data Bridge](https://www.andersonstrathern.co.uk/insights/uk-us-data-bridge-what-uk-organisations-need-to-know/)
- [Inside Privacy (Covington) — UK ICO consults on ADM (April 2026)](https://www.insideprivacy.com/united-kingdom-2/uk-ico-consults-on-draft-automated-decision-making-guidance-and-sets-expectations-for-adm-in-recruitment/)
- [White & Case — UK AI tracker](https://www.whitecase.com/insight-our-thinking/ai-watch-global-regulatory-tracker-united-kingdom)
