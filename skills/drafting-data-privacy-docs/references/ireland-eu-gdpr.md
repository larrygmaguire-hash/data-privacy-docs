# Research Notes — Data Protection and GDPR (Ireland / EU)

> **Purpose:** Reference material for a Claude skill that drafts data privacy / GDPR documents for Irish and UK businesses.
> **Scope:** Ireland and the EU. UK / DPA 2018 (UK) and UK-GDPR are *not* covered in this document — see a separate UK note for that.
> **Status:** Research notes, not legal advice. Compiled on 2026-05-27. All citations link to primary sources or to the Irish Data Protection Commission ("DPC"). Anything tentative is flagged `[UNCERTAIN — verify with lawyer]`.

---

## Legislative Framework (Ireland)

From 25 May 2018 the core frameworks the DPC supervises in Ireland are:

- **General Data Protection Regulation (GDPR)** — Regulation (EU) 2016/679, directly applicable in all EU Member States.
- **Data Protection Act 2018** — gives further effect to the GDPR in Irish law (Part 3 of the Act). Signed into law on 24 May 2018.
- **Law Enforcement Directive (Directive (EU) 2016/680)** — transposed by Parts 5 and 6 of the Data Protection Act 2018; applies to processing for the prevention, investigation, detection or prosecution of criminal offences.
- **Data Protection Acts 1988 and 2003** — retained for certain pre-25 May 2018 matters and for processing relating to State security/defence/international relations.
- **ePrivacy Regulations 2011 (S.I. No. 336 of 2011)** — Irish transposition of the ePrivacy Directive 2002/58/EC; governs cookies, direct marketing by electronic means, and traffic/location data.

Source: [DPC — Data Protection Legislation](https://www.dataprotection.ie/en/who-we-are/data-protection-legislation).

The DPC was established under the Data Protection Act 2018 as the State's supervisory authority, replacing the previous Office of the Data Protection Commissioner. The DPC has two offices — Dublin (6 Pembroke Row, D02 X963) and Portarlington (Canal House, R32 AP23).

---

## Lawful Bases for Processing (Article 6)

GDPR Article 6(1) sets out six lawful bases — at least one must apply for any processing of personal data:

- **(a) Consent** — freely given, specific, informed, unambiguous; cannot be assumed from silence, pre-ticked boxes or inactivity. Withdrawable.
- **(b) Contract** — processing necessary to perform a contract to which the data subject is party, or to take steps at their request prior to entering a contract.
- **(c) Legal obligation** — processing necessary to comply with a legal obligation to which the controller is subject (Irish examples: tax records, anti-money-laundering checks).
- **(d) Vital interests** — necessary to protect the vital interests of the data subject or another person (e.g. emergency medical situations).
- **(e) Public task / official authority** — necessary for a task carried out in the public interest or in the exercise of official authority.
- **(f) Legitimate interests** — necessary for the legitimate interests of the controller or a third party, except where overridden by the data subject's rights. *Not available to public authorities acting in their public tasks.*

**Irish detail:** The Data Protection Act 2018 further qualifies some of these in Part 3 (e.g. processing for tasks in the public interest must usually have a basis in Irish law).

**SME action:** For every processing activity, identify and document the lawful basis *before* processing. State it in your privacy notice.

Sources: [Citizens Information — Overview of GDPR](https://www.citizensinformation.ie/en/government-in-ireland/data-protection/overview-of-general-data-protection-regulation/); [DPC — Lawful processing](https://www.dataprotection.ie/en/organisations/know-your-obligations/lawful-processing); [GDPR (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02016R0679-20160504).

### Special Category Data (Article 9)

Processing of "special categories" is prohibited unless an Article 9(2) condition applies. Special categories are:

- Racial or ethnic origin
- Political opinions
- Religious or philosophical beliefs
- Trade union membership
- Genetic data
- Biometric data processed for the purpose of uniquely identifying a natural person
- Data concerning health
- Data concerning a natural person's sex life or sexual orientation

Article 9(2) conditions include: explicit consent; employment / social security / social protection law obligations; vital interests where the subject is incapable of consent; not-for-profit body's own members; data manifestly made public by the subject; legal claims; substantial public interest with a basis in Member State law; preventive or occupational medicine and other health purposes; public health; archiving / research / statistics in the public interest.

**Irish detail:** Sections 45–54 of the Data Protection Act 2018 give further effect to several Article 9(2) conditions (e.g. employment law, health and social care, insurance, research). Section 36 allows the Minister to prescribe additional suitable and specific measures for processing special categories.

**SME action:** Treat special category data as high-risk by default. Identify which Article 9(2) condition you rely on *in addition* to your Article 6 basis. Document additional safeguards.

Sources: [GDPR Article 9 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679&from=EN#d1e2001-1-1); [Data Protection Act 2018 (Irish Statute Book)](https://www.irishstatutebook.ie/eli/2018/act/7/enacted/en/html).

### Criminal Offence Data (Article 10)

Processing of personal data relating to criminal convictions and offences is only permitted under official authority or where authorised by Member State law providing appropriate safeguards. **Section 55 of the Data Protection Act 2018** sets out the Irish framework. `[UNCERTAIN — verify exact section number with lawyer]`

---

## Data Subject Rights (Articles 12–22)

All requests must be responded to without undue delay and at the latest within **one month** of receipt (Article 12(3)); extendable by a further two months for complex/numerous requests, with notice to the subject within the first month. Information must be provided free of charge (Article 12(5)) unless the request is manifestly unfounded or excessive.

- **Article 13** — Information to be provided where data are collected *from* the data subject (see "Privacy Notice Content" below).
- **Article 14** — Information to be provided where data are *not* obtained from the data subject; must be provided within a reasonable period and at the latest within one month.
- **Article 15 — Right of access** — confirmation that data is being processed, a copy of the data, and the Article 13/14 information.
- **Article 16 — Right to rectification** — inaccurate data corrected; incomplete data completed.
- **Article 17 — Right to erasure ("right to be forgotten")** — applies in specific grounds, e.g. data no longer necessary, consent withdrawn (and no other basis), unlawful processing, legal obligation to erase. Several exemptions (freedom of expression, legal obligation, public interest in health, archiving, legal claims).
- **Article 18 — Right to restriction of processing** — e.g. while accuracy is contested, or where processing is unlawful but the subject opposes erasure.
- **Article 19** — Notification obligation regarding rectification, erasure or restriction.
- **Article 20 — Right to data portability** — receive personal data the subject provided, in a structured, commonly used, machine-readable format; transmit to another controller where technically feasible. *Only applies where processing is based on consent or contract and is carried out by automated means.*
- **Article 21 — Right to object** — to processing based on Article 6(1)(e) or (f) (public task / legitimate interests). Absolute right to object to direct marketing (Article 21(2)–(3)).
- **Article 22 — Automated individual decision-making, including profiling** — right not to be subject to a decision based solely on automated processing which produces legal or similarly significant effects, unless necessary for a contract, authorised by Member State law with safeguards, or based on explicit consent.

**Irish detail:** Section 60 of the Data Protection Act 2018 sets out restrictions on data subject rights for important public interests (e.g. national security, defence, prevention of crime, taxation). Sections 61–62 deal with rights restrictions for specific purposes. `[UNCERTAIN on exact section numbers — verify against the Act]`

**SME action:** Have a documented process for receiving and handling rights requests; train staff to recognise them (they don't have to be made on a form or use specific words). Verify identity proportionately. Keep a log of requests and responses.

Sources: [DPC — Rights of individuals under the GDPR](https://www.dataprotection.ie/en/individuals/rights-individuals-under-general-data-protection-regulation); [GDPR Articles 12–22 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02016R0679-20160504); [DETE — Data Protection](https://enterprise.gov.ie/en/who-we-are/corporate-information/data-protection/).

---

## Privacy Notice Content (Articles 13 and 14)

A privacy notice provided when data are collected from the data subject (Article 13) must contain:

- Identity and contact details of the controller and, where applicable, the controller's representative.
- Contact details of the Data Protection Officer (where one is appointed).
- Purposes of the processing and the lawful basis (Article 6) for each.
- Where Article 6(1)(f) is relied on, the legitimate interests pursued.
- Recipients or categories of recipients of the personal data.
- Whether the controller intends to transfer the data to a third country or international organisation, and the safeguards relied on (e.g. adequacy decision, SCCs).
- Storage period or the criteria used to determine it.
- The existence of data subject rights — access, rectification, erasure, restriction, objection, portability.
- Where processing is based on consent, the right to withdraw consent at any time.
- The right to lodge a complaint with the supervisory authority (the DPC in Ireland).
- Whether provision of the data is a statutory or contractual requirement, or a requirement necessary to enter a contract; whether the subject is obliged to provide it; consequences of failing to provide.
- The existence of automated decision-making, including profiling under Article 22(1) and (4), and meaningful information about the logic involved, plus the significance and envisaged consequences.

Article 14 (data not obtained from the subject) adds:

- The categories of personal data concerned.
- The source of the data, and whether it came from publicly accessible sources.

**SME action:** A layered privacy notice (short summary plus full notice) is acceptable. Use plain language. Review at least annually or whenever processing changes.

Sources: [GDPR Articles 13–14 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02016R0679-20160504); [DPC — Transparency requirement](https://www.dataprotection.ie/en/organisations/know-your-obligations/transparency); [Citizens Information — Overview of GDPR](https://www.citizensinformation.ie/en/government-in-ireland/data-protection/overview-of-general-data-protection-regulation/).

---

## Controller Obligations

### Records of Processing Activities (Article 30)

Controllers (and processors) must maintain a Record of Processing Activities (RoPA). The RoPA is a standalone record evidencing the principle of accountability (Article 5(2)).

For a controller, Article 30(1) requires the RoPA to contain:

- Name and contact details of the controller (and any joint controller, representative, DPO).
- Purposes of processing.
- Description of categories of data subjects and categories of personal data.
- Categories of recipients to whom data has been or will be disclosed (including third countries).
- Transfers to third countries / international organisations, and documentation of safeguards.
- Envisaged retention periods.
- General description of the technical and organisational security measures (Article 32).

For a processor, Article 30(2) requires a similar but processor-focused record.

**Article 30(5) "SME exemption":** Organisations with fewer than 250 employees are not required to keep a RoPA *unless* the processing is likely to result in a risk to the rights and freedoms of data subjects, the processing is not occasional, or the processing includes special category data or criminal offence data. **In practice, almost every SME processes employee data (occasional but special category-adjacent) and customer data on a non-occasional basis, so the exemption rarely applies in full.** The DPC takes the position that all controllers should maintain some form of RoPA as good practice.

**SME action:** Keep a RoPA even if you think you fall under the exemption. Update it at least annually. A spreadsheet is fine for small organisations.

Sources: [DPC — Records of Processing (Article 30) Guidance](https://www.dataprotection.ie/en/dpc-guidance/records-of-processing-article-30-guidance); [DPC RoPA Guidance Note (PDF, April 2023)](https://www.dataprotection.ie/sites/default/files/uploads/2023-04/Records%20of%20Processing%20Activities%20(RoPA)%20under%20Article%2030%20GDPR.pdf).

### Data Protection by Design and by Default (Article 25)

Controllers must implement appropriate technical and organisational measures, both at the time of determining the means of processing and at the time of the processing itself, to give effect to data protection principles (data minimisation, purpose limitation, etc.) and to safeguard data subject rights. By *default*, only personal data necessary for each specific purpose are processed.

**SME action:** Document a basic privacy-by-design assessment for any new system, app or process — what data, why, how minimised, how secured, how long retained.

Source: [DPC — Data Protection by Design and by Default](https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-design-and-default).

### Data Protection Impact Assessment (Article 35)

A DPIA is mandatory where processing is "likely to result in a high risk to the rights and freedoms of natural persons". Article 35(3) expressly requires a DPIA for:

- Systematic and extensive evaluation of personal aspects based on automated processing, including profiling, producing legal or similarly significant effects.
- Large-scale processing of special category data or criminal offence data.
- Systematic monitoring of a publicly accessible area on a large scale (e.g. extensive CCTV).

The DPC has published a **List of Types of Processing Operations which Require a DPIA** in Ireland (the "Article 35(4) list"). Triggers include, among others: large-scale processing of biometrics; large-scale processing of genetic data; processing involving the tracking of individuals' geolocation; processing where data was acquired from third parties for matching/combining; profiling of vulnerable persons including children. `[Confirm full current list against the DPC PDF before relying.]`

The DPIA itself must include: a systematic description of the processing and purposes; necessity and proportionality assessment; risk assessment; and measures to address risks (Article 35(7)).

**SME action:** Run a screening question set for any new high-risk activity (e.g. new tracking, large-scale monitoring, special category data). If unsure, do a short DPIA — the cost is low and it documents the analysis.

Sources: [DPC — Data Protection Impact Assessments](https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-impact-assessments); [DPC DPIA Guide (PDF, Oct 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-10/Guide%20to%20Data%20Protection%20Impact%20Assessments%20(DPIAs)_Oct19_0.pdf); [DPC — List of processing operations requiring a DPIA (PDF)](https://www.dataprotection.ie/sites/default/files/uploads/2018-11/Data-Protection-Impact-Assessment.pdf); [DPC — Sample DPIA Template (PDF, Nov 2024)](https://www.dataprotection.ie/sites/default/files/uploads/2024-11/Sample-DPIA-Template-EN.pdf).

### Data Protection Officer (Articles 37–39)

A DPO must be appointed (Article 37(1)) where:

- Processing is carried out by a public authority or body (except courts in their judicial capacity).
- The core activities of the controller or processor consist of processing operations which, by their nature, scope and/or purposes, require *regular and systematic monitoring* of data subjects *on a large scale*.
- The core activities consist of large-scale processing of special category data or criminal offence data.

**Irish detail:** Section 88 of the Data Protection Act 2018 deals with the DPO role for public bodies. The DPC operates a [DPO Register](https://forms.dataprotection.ie/register-a-dpo) and requires notification of DPO appointments.

The DPO's tasks (Article 39) include: informing and advising the controller and staff; monitoring compliance; advising on DPIAs; cooperating with the supervisory authority; acting as contact point for the DPC.

The DPO must report to the highest management level (Article 38(3)), be given sufficient resources, must not be dismissed or penalised for performing their tasks, and must not have a conflict of interest. May be an employee or external (Article 37(6)).

**SME action:** Most small businesses do not need a DPO. If you don't have a DPO, you still need someone who is accountable for data protection internally. Document who that person is. If your core activity *is* large-scale monitoring or special category processing, appoint one.

Sources: [DPC — Who needs a DPO?](https://www.dataprotection.ie/en/dpos/who-needs-dpo); [DPC — Qualifications for DPOs](https://www.dataprotection.ie/en/dpos/qualifications-dpos); [DPC — DPO Register form](https://forms.dataprotection.ie/register-a-dpo).

---

## Processor Obligations and Article 28 Contracts

Where a controller engages a processor, a written contract (or other legal act) under Article 28 is mandatory. The DPC describes this as a "Data Processing Contract" or DPA.

Mandatory contents per Article 28(3):

- Subject matter, duration, nature and purpose of the processing.
- Type of personal data being processed.
- Categories of data subjects.
- Obligations and rights of the controller.

The contract must also bind the processor to:

- Process personal data only on documented instructions from the controller (including for international transfers) — unless required by EU or Member State law to do otherwise.
- Ensure persons authorised to process the data are under a duty of confidentiality.
- Take all measures required by Article 32 (security of processing).
- Engage sub-processors only with prior specific or general written authorisation; pass equivalent obligations down to sub-processors; remain liable to the controller for sub-processor performance.
- Assist the controller (by appropriate technical and organisational measures) in responding to data subject rights requests.
- Assist the controller in complying with Articles 32–36 (security, breach notification, DPIA).
- At the controller's choice, delete or return all the personal data at the end of the service.
- Make available all information necessary to demonstrate compliance and allow for and contribute to audits.

The European Commission has published Standard Contractual Clauses for controller–processor relationships under Article 28(7) — the Commission Implementing Decision (EU) 2021/915 of 4 June 2021. These can be used as a "ready-made" Article 28 contract.

**SME action:** When you sign up a vendor that processes personal data on your behalf (payroll provider, email platform, CRM, cloud storage), check they have a DPA. Most large providers publish one. If they don't, request one before signing.

Source: [DPC — Controller and Processor relationships](https://www.dataprotection.ie/en/organisations/know-your-obligations/controller-and-processor-relationships).

---

## Personal Data Breach Notification

### To the DPC — Article 33

A personal data breach must be notified to the DPC **not later than 72 hours after the controller becomes aware of it**, unless the breach is unlikely to result in a risk to the rights and freedoms of natural persons. Where the 72-hour deadline is missed, reasons for the delay must accompany the notification. Phased notifications are permitted where full information is not available within 72 hours.

The notification must (per Article 33(3)):

- Describe the nature of the breach, including categories and approximate number of data subjects and personal data records affected.
- Communicate the name and contact details of the DPO or other contact point.
- Describe the likely consequences.
- Describe the measures taken or proposed to address the breach and mitigate adverse effects.

**Irish DPC specifics:** The DPC operates a [breach notification web-form](https://forms.dataprotection.ie/report-a-breach-of-personal-data). Initial notifications are also accepted via email (info@dataprotection.ie) in a prescribed subject-line format. As of the new case-management rollout, the DPC issues an automated reply with a reference prefixed `DPC` (e.g. `DPC0601123456`). Telecoms / ISP providers use a separate form under S.I. 336 of 2011.

The DPC requires controllers to apply a **self-declared risk rating** to each breach: Low / Medium / High / Severe. Even where there is no risk and no notification is required, controllers must keep an internal record of the breach, the reasoning, who decided no risk applied, and the rating (Article 33(5) requires an internal register of all breaches).

### To the Data Subject — Article 34

Where a breach is *likely to result in a high risk* to the rights and freedoms of data subjects, the controller must communicate it to those subjects **without undue delay**, in clear and plain language, describing the nature of the breach, the contact point, the likely consequences, and the measures taken.

Exemptions (Article 34(3)):
- Appropriate technical and organisational measures had been applied (e.g. encryption rendering the data unintelligible).
- The controller has taken subsequent measures ensuring high risk is no longer likely to materialise.
- It would involve disproportionate effort — in which case a public communication or similar equally effective measure must be made.

**SME action:** Have a documented incident-response process — who decides, who notifies, where the form is, what evidence to capture. Train staff that "breach" includes accidental loss, unauthorised access *and* lost laptops or misdirected emails.

Sources: [DPC — Breach Notification](https://www.dataprotection.ie/en/organisations/know-your-obligations/breach-notification); [DPC — A Quick Guide to GDPR Breach Notifications (PDF, Aug 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-08/190812%20GDPR%20Breach%20Notification%20Quick%20Guide.pdf); [DPC — A Practical Guide to Personal Data Breach Notifications (PDF, Oct 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-10/Data%20Breach%20Notification_Practical%20Guidance_Oct19.pdf); [DPC breach reporting form](https://forms.dataprotection.ie/report-a-breach-of-personal-data).

---

## International Transfers (Chapter V, Articles 44–50)

Transfers of personal data to a "third country" (any country outside the EEA) or international organisation may only take place if:

- **Article 45 — Adequacy decision:** The European Commission has decided that the country/territory ensures an adequate level of protection. Current adequacy decisions include (non-exhaustive): Andorra, Argentina, Canada (commercial organisations), Faroe Islands, Guernsey, Isle of Man, Israel, Japan, Jersey, New Zealand, Republic of Korea, Switzerland, United Kingdom, Uruguay, and the **United States (Data Privacy Framework — adequacy decision adopted 10 July 2023, but only for organisations certified to the DPF)**. `[Verify the live list with the European Commission before relying.]`

- **Article 46 — Appropriate safeguards** (no adequacy decision):
  - **Standard Contractual Clauses (SCCs)** — new modular SCCs were adopted by Commission Implementing Decision (EU) 2021/914 on 4 June 2021 (in force 27 June 2021). Four modules: C2C, C2P, P2P, P2C.
  - **Binding Corporate Rules (BCRs)** — Article 47.
  - **Approved codes of conduct** with binding commitments — Article 40(3).
  - **Approved certification mechanisms** with binding commitments — Article 42(2).
  - Legally binding instruments between public authorities; or administrative arrangements with enforceable rights.

- **Article 49 — Derogations** for specific situations (consent, contract necessity, important reasons of public interest, legal claims, vital interests, public registers). To be used only where no Article 45 or 46 mechanism is available; not for routine, repetitive transfers.

### Transfer Impact Assessment (TIA)

Following the CJEU's *Schrems II* judgment (Case C-311/18, 16 July 2020), controllers and processors relying on Article 46 transfer tools (notably SCCs) must carry out a **case-by-case assessment** of the law and practice of the third country to determine whether the transfer tool, possibly supplemented by additional measures, achieves an "essentially equivalent" level of protection. This assessment is commonly called a Transfer Impact Assessment (TIA). The EDPB's *Recommendations 01/2020* set out the six-step methodology. `[Verify EDPB recommendations are still current.]`

**Irish detail:** The DPC was the Irish supervisory authority in *Schrems II* and has issued an [Explanatory Memorandum on SCCs](https://www.dataprotection.ie/en/dpc-guidance/law/scclitigation). DPC guidance reiterates that SCCs are *not* a one-size-fits-all solution.

**UK transfers:** Since the UK adequacy decision (Commission Implementing Decision (EU) 2021/1772, 28 June 2021), data can flow from Ireland to the UK without further safeguards. The decision contains a sunset clause and is under periodic review.

**SME action:** Map every vendor / sub-processor that touches personal data. Note where each one stores or accesses it. For non-EEA recipients, identify the transfer mechanism (adequacy, SCCs, DPF) and document a TIA where SCCs are relied on.

Sources: [DPC — International Transfers](https://www.dataprotection.ie/en/organisations/international-transfers/transfers-personal-data-third-countries-or-international-organisations); [European Commission — Adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en); [European Commission — EU-US Data Privacy Framework adequacy decision (PDF)](https://commission.europa.eu/system/files/2023-07/Adequacy%20decision%20EU-US%20Data%20Privacy%20Framework.pdf); [EDPB — Information note on EU-US DPF (PDF, July 2023)](https://www.edpb.europa.eu/system/files/2023-07/edpb_informationnoteadequacydecisionus_en.pdf).

---

## Children's Data

**Article 8 GDPR — Conditions applicable to a child's consent in relation to information society services:**

- Where consent is the basis for processing a child's personal data in connection with an information society service offered directly to the child, the child's consent is lawful only where the child is at least the age set by Member State law (between 13 and 16).
- For children below that age, processing requires parental consent or authorisation.

**Irish digital age of consent — Section 31 of the Data Protection Act 2018:**

- The age of a child specified for the purposes of Article 8 is **16 years**.
- Article 8 does not apply to preventative or counselling services in Ireland.
- The Minister was required to commence a review within 3 years of the section coming into operation. `[UNCERTAIN — verify whether the review has concluded and whether the age has been changed.]`

The DPC has published [*Fundamentals for a Child-Oriented Approach to Data Processing*](https://www.dataprotection.ie/sites/default/files/uploads/2021-12/Fundamentals%20for%20a%20Child-Oriented%20Approach%20to%20Data%20Processing_FINAL_EN.pdf) (December 2021). The DPC has a [dedicated children's page](https://www.dataprotection.ie/en/children).

**SME action:** If your service is targeted at, or used by, children under 16 in Ireland and you rely on consent, you must obtain verifiable parental consent. For schools and youth-facing organisations, a child-oriented privacy notice is required.

Sources: [Data Protection Act 2018, Section 31 (Irish Statute Book)](https://www.irishstatutebook.ie/eli/2018/act/7/section/31/enacted/en/html); [DPC — Children's data and parental consent (PDF, April 2023)](https://www.dataprotection.ie/sites/default/files/uploads/2023-04/DPC_ChildrensData_ParentalConsent.pdf); [DPC — Children Front and Centre (Fundamentals)](https://www.dataprotection.ie/sites/default/files/uploads/2021-12/Fundamentals%20for%20a%20Child-Oriented%20Approach%20to%20Data%20Processing_FINAL_EN.pdf); [Citizens Information — Overview of GDPR (Children's section)](https://www.citizensinformation.ie/en/government-in-ireland/data-protection/overview-of-general-data-protection-regulation/).

---

## ePrivacy / Cookies and Direct Electronic Marketing

The ePrivacy Directive 2002/58/EC was transposed into Irish law as the **European Communities (Electronic Communications Networks and Services) (Privacy and Electronic Communications) Regulations 2011 (S.I. No. 336 of 2011)** ("ePrivacy Regulations").

### Cookies and Similar Technologies — Regulation 5

- **Regulation 5(3)** — Storing information, or gaining access to information already stored, in the terminal equipment of a user requires the user's *consent*, after the user has been provided with clear and comprehensive information.
- **Regulation 5(5)** — Consent is *not* required for cookies that are strictly necessary for the provision of a service explicitly requested by the user (e.g. session cookies for a shopping basket, load-balancing, security).
- GDPR-standard consent applies: a clear affirmative act, freely given, specific, informed and unambiguous. Implied consent, pre-ticked boxes, continued browsing, "by using this site you consent" banners, and cookie walls do *not* meet the standard.

The DPC's April 2020 [Guidance Note on Cookies and Other Tracking Technologies](https://www.dataprotection.ie/sites/default/files/uploads/2020-04/Guidance%20note%20on%20cookies%20and%20other%20tracking%20technologies.pdf) and accompanying [Cookies Sweep Report](https://www.dataprotection.ie/sites/default/files/uploads/2020-04/Report%20by%20the%20DPC%20on%20the%20use%20of%20cookies%20and%20other%20tracking%20technologies.pdf) set out the DPC's enforcement expectations. The DPC gave operators six months from April 2020 to come into compliance.

**Analytics cookies require consent** in Ireland — the DPC has explicitly stated they are *not* "strictly necessary". `[Confirm — see DPC FAQ "Do I need consent for analytics cookies?"]`

### Direct Electronic Marketing — Regulations 13 (electronic mail), 14 (telephone)

- Unsolicited marketing email/SMS to individuals requires prior opt-in consent — with a limited "soft opt-in" exception where the contact details were obtained in the context of a sale of a similar product or service, and an unsubscribe option was provided then and in every subsequent message.
- Telephone marketing to landlines is permitted unless the subscriber has registered on the National Directory Database (NDD) opt-out list; calls to mobile numbers require prior consent (regulatory and DPC enforcement position). `[Confirm — verify regulation references.]`
- Fines for breach of the ePrivacy Regulations are a criminal-style prosecution by the DPC under Regulation 17, separate from GDPR administrative fines.

**SME action:** Cookie banners must allow "reject all" with equal prominence to "accept all". Don't drop non-essential cookies before consent. Maintain a consent log. For email marketing, ensure every contact has either opt-in consent or a documented soft opt-in basis.

Sources: [DPC — Guidance on Cookies and Other Tracking Technologies](https://www.dataprotection.ie/en/dpc-guidance/guidance-cookies-and-other-tracking-technologies); [DPC — Cookies guidance note (PDF, April 2020)](https://www.dataprotection.ie/sites/default/files/uploads/2020-04/Guidance%20note%20on%20cookies%20and%20other%20tracking%20technologies.pdf); [DPC — Rules for direct electronic marketing](https://www.dataprotection.ie/en/organisations/rules-electronic-and-direct-marketing); [ePrivacy Regulations 2011 (S.I. 336/2011)](http://www.irishstatutebook.ie/eli/2011/si/336/).

---

## DPC Enforcement Powers and Complaints Procedure

### How an individual makes a complaint to the DPC

- The DPC encourages the individual to first raise the matter directly with the data controller in writing.
- If unresolved, the individual lodges a concern via the [DPC online form](https://forms.dataprotection.ie/contact) or by email to info@dataprotection.ie. The DPC does not accept complaints by phone.
- The DPC must provide an outcome report or update within **3 months** under the Data Protection Act 2018.
- The complaint is assessed; the DPC may attempt amicable resolution, conduct complaint handling, or initiate an inquiry.

### DPC corrective powers (per Article 58 GDPR and the Data Protection Act 2018, Part 6)

The DPC may:

- Issue warnings and reprimands.
- Order compliance with data subject requests.
- Order processing operations to be brought into compliance with GDPR.
- Order erasure, rectification or restriction; and notify recipients.
- Impose a temporary or definitive limitation, including a ban on processing.
- Order suspension of data flows to a third country.
- Withdraw certifications.
- Impose **administrative fines** up to **€20 million** or **4% of total worldwide annual turnover** of the preceding financial year, whichever is higher (for "tier-two" infringements under Article 83(5)); the lower tier (Article 83(4)) is €10 million / 2%.

**Irish detail:** Fines imposed by the DPC do not become payable until confirmed by the Circuit Court (Data Protection Act 2018, sections 141–143 broadly — `[verify exact section numbers]`). Appeals lie to the Circuit Court.

Sources: [DPC — Complaints handling, Investigations and Enforcement](https://www.dataprotection.ie/en/individuals/exercising-your-rights/complaints-handling-investigations-and-enforcement-individuals); [DPC — Making a complaint with the DPC (FAQ)](https://www.dataprotection.ie/en/faqs/initial-contact-dpc/making-complaint-dpc); [DPC — Fines decisions](https://www.dataprotection.ie/en/dpc-guidance/decisions/fines).

---

## Irish Sectoral Overlays an SME May Encounter

The GDPR is the baseline; certain sectors have additional Irish-law obligations. The most common for an SME:

- **Employment data** — covered by GDPR, the Data Protection Act 2018, plus the *Terms of Employment (Information) Acts 1994–2014*, *Payment of Wages Act 1991*, *Organisation of Working Time Act 1997*, *Workplace Relations Act 2015* and others. The DPC has published [Data Protection in the Workplace: Employer Guidance](https://www.dataprotection.ie/en/dpc-guidance/data-protection-in-the-workplace-employer-guidance) and specific notes on [Employer Vehicle Tracking](https://www.dataprotection.ie/en/dpc-guidance/employer-vehicle-tracking) and [Use of CCTV in the workplace](https://dataprotection.ie/en/dpc-guidance/case-studies/purpose-limitation/use-cctv-workplace). Consent is rarely a valid basis in the employment context due to the power imbalance.

- **Health and HSE-related data** — handled under GDPR Article 9 and section 52 of the Data Protection Act 2018 (and the Health Research Regulations 2018 — S.I. 314 of 2018 — for research). The HSE is the largest controller in the State. SMEs in the health/wellness space and clinics need to treat health data as Article 9 special category and apply additional safeguards. `[Verify section reference.]`

- **Financial services** — regulated by the Central Bank of Ireland; Central Bank Codes of Conduct (e.g. Consumer Protection Code) and AML/CFT obligations under the *Criminal Justice (Money Laundering and Terrorist Financing) Act 2010* (as amended) create lawful basis Article 6(1)(c) processing. Retention periods are prescribed (e.g. AML records for 5 years post-relationship end).

- **Direct marketing and electronic communications** — see the ePrivacy section above.

- **CCTV / surveillance** — DPC has multiple guidance notes; large-scale public-area monitoring is a DPIA trigger.

- **Statistics and research** — covered by Article 89 GDPR and by sections 41–43 of the Data Protection Act 2018. `[Verify section references.]`

- **Tax and Revenue** — Article 6(1)(c) legal obligation; Revenue's processing is also governed by the *Taxes Consolidation Act 1997*.

- **Charities and not-for-profits** — the Charities Regulatory Authority's *Charities Governance Code* references data protection as part of governance.

**SME action:** Identify which sectoral rules apply to *your* organisation in addition to GDPR. The two that catch almost everyone are *employment data* and *electronic marketing*.

Sources: [DPC — Data Protection in the Workplace](https://www.dataprotection.ie/en/dpc-guidance/data-protection-in-the-workplace-employer-guidance); [DPC — Employer Vehicle Tracking](https://www.dataprotection.ie/en/dpc-guidance/employer-vehicle-tracking); [Citizens Information — Data protection in the workplace](https://www.citizensinformation.ie/en/employment/employment-rights-and-conditions/data-protection-at-work/data-protection-in-the-workplace/).

---

## Quick-Reference Table — Article Citations

| Topic | GDPR Article | DPA 2018 (Ireland) |
|---|---|---|
| Definitions | Art. 4 | s. 2 / s. 69 (LED Part 5) |
| Principles | Art. 5 | — |
| Lawful bases | Art. 6 | Part 3 |
| Consent conditions | Art. 7 | — |
| Children's consent | Art. 8 | s. 31 (digital age = 16) |
| Special categories | Art. 9 | ss. 45–54 |
| Criminal offence data | Art. 10 | s. 55 `[verify]` |
| Information to data subject | Arts. 13–14 | — |
| Right of access | Art. 15 | s. 60 restrictions |
| Rectification | Art. 16 | — |
| Erasure | Art. 17 | — |
| Restriction | Art. 18 | — |
| Portability | Art. 20 | — |
| Object | Art. 21 | — |
| Automated decisions | Art. 22 | — |
| Restrictions on rights | Art. 23 | s. 60 |
| Controller responsibility | Art. 24 | — |
| Privacy by Design / Default | Art. 25 | — |
| Joint controllers | Art. 26 | — |
| Processor contract | Art. 28 | — |
| Records of Processing | Art. 30 | — |
| Security of processing | Art. 32 | — |
| Breach to supervisory authority | Art. 33 | — |
| Breach to data subject | Art. 34 | — |
| DPIA | Art. 35 | — |
| Prior consultation | Art. 36 | — |
| DPO designation | Art. 37 | s. 88 (public bodies) |
| DPO position | Art. 38 | — |
| DPO tasks | Art. 39 | — |
| International transfers | Arts. 44–50 | — |
| SCCs | Art. 46(2)(c)–(d) | — |
| BCRs | Art. 47 | — |
| Derogations | Art. 49 | — |
| Supervisory authority | Arts. 51–59 | Part 2 — DPC established |
| Corrective powers | Art. 58 | Part 6 |
| Administrative fines | Art. 83 | ss. 141–143 `[verify]` |
| Right to lodge complaint | Art. 77 | Part 6, Ch. 3 |
| Right to judicial remedy | Arts. 78–79 | — |
| Compensation | Art. 82 | s. 117 `[verify]` |

`[All section numbers in this table that are tagged `verify` should be checked against the actual text of the Data Protection Act 2018 before being relied on in a drafted document.]`

---

## Sources

### Primary user-provided URLs
- [DPC — Data Protection Legislation](https://www.dataprotection.ie/en/who-we-are/data-protection-legislation)
- [DETE — Data Protection and the GDPR](https://enterprise.gov.ie/en/who-we-are/corporate-information/data-protection/)
- [Citizens Information — Overview of the General Data Protection Regulation (GDPR)](https://www.citizensinformation.ie/en/government-in-ireland/data-protection/overview-of-general-data-protection-regulation/)

### Legislation (primary)
- [GDPR — Regulation (EU) 2016/679 (consolidated, EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02016R0679-20160504)
- [Data Protection Act 2018 — full text (Irish Statute Book)](https://www.irishstatutebook.ie/eli/2018/act/7/enacted/en/html)
- [Data Protection Act 2018, Section 31 — digital age of consent](https://www.irishstatutebook.ie/eli/2018/act/7/section/31/enacted/en/html)
- [Law Enforcement Directive 2016/680 (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016L0680)
- [European Communities (Electronic Communications Networks and Services) (Privacy and Electronic Communications) Regulations 2011 — S.I. 336/2011](http://www.irishstatutebook.ie/eli/2011/si/336/)

### DPC Guidance
- [DPC — Breach Notification](https://www.dataprotection.ie/en/organisations/know-your-obligations/breach-notification)
- [DPC — A Quick Guide to GDPR Breach Notifications (PDF, Aug 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-08/190812%20GDPR%20Breach%20Notification%20Quick%20Guide.pdf)
- [DPC — A Practical Guide to Personal Data Breach Notifications (PDF, Oct 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-10/Data%20Breach%20Notification_Practical%20Guidance_Oct19.pdf)
- [DPC — Records of Processing (Article 30) Guidance](https://www.dataprotection.ie/en/dpc-guidance/records-of-processing-article-30-guidance)
- [DPC — RoPA Guidance Note (PDF, April 2023)](https://www.dataprotection.ie/sites/default/files/uploads/2023-04/Records%20of%20Processing%20Activities%20(RoPA)%20under%20Article%2030%20GDPR.pdf)
- [DPC — Data Protection Impact Assessments](https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-impact-assessments)
- [DPC — Guide to DPIAs (PDF, Oct 2019)](https://www.dataprotection.ie/sites/default/files/uploads/2019-10/Guide%20to%20Data%20Protection%20Impact%20Assessments%20(DPIAs)_Oct19_0.pdf)
- [DPC — List of Types of Processing Operations which Require a DPIA (PDF)](https://www.dataprotection.ie/sites/default/files/uploads/2018-11/Data-Protection-Impact-Assessment.pdf)
- [DPC — Sample DPIA Template (PDF, Nov 2024)](https://www.dataprotection.ie/sites/default/files/uploads/2024-11/Sample-DPIA-Template-EN.pdf)
- [DPC — Who needs a DPO?](https://www.dataprotection.ie/en/dpos/who-needs-dpo)
- [DPC — Qualifications for DPOs](https://www.dataprotection.ie/en/dpos/qualifications-dpos)
- [DPC — Controller and Processor relationships (Art. 28 guidance)](https://www.dataprotection.ie/en/organisations/know-your-obligations/controller-and-processor-relationships)
- [DPC — International Transfers](https://www.dataprotection.ie/en/organisations/international-transfers/transfers-personal-data-third-countries-or-international-organisations)
- [DPC — Guidance on Cookies and Other Tracking Technologies](https://www.dataprotection.ie/en/dpc-guidance/guidance-cookies-and-other-tracking-technologies)
- [DPC — Cookies and Tracking Technologies Guidance Note (PDF, April 2020)](https://www.dataprotection.ie/sites/default/files/uploads/2020-04/Guidance%20note%20on%20cookies%20and%20other%20tracking%20technologies.pdf)
- [DPC — Cookies Sweep Report (PDF, April 2020)](https://www.dataprotection.ie/sites/default/files/uploads/2020-04/Report%20by%20the%20DPC%20on%20the%20use%20of%20cookies%20and%20other%20tracking%20technologies.pdf)
- [DPC — Rules for direct electronic marketing](https://www.dataprotection.ie/en/organisations/rules-electronic-and-direct-marketing)
- [DPC — Children's Data and Parental Consent (PDF, April 2023)](https://www.dataprotection.ie/sites/default/files/uploads/2023-04/DPC_ChildrensData_ParentalConsent.pdf)
- [DPC — Fundamentals for a Child-Oriented Approach to Data Processing (PDF, Dec 2021)](https://www.dataprotection.ie/sites/default/files/uploads/2021-12/Fundamentals%20for%20a%20Child-Oriented%20Approach%20to%20Data%20Processing_FINAL_EN.pdf)
- [DPC — Complaints handling, Investigations and Enforcement for Individuals](https://www.dataprotection.ie/en/individuals/exercising-your-rights/complaints-handling-investigations-and-enforcement-individuals)
- [DPC — Making a complaint (FAQ)](https://www.dataprotection.ie/en/faqs/initial-contact-dpc/making-complaint-dpc)
- [DPC — Data Protection in the Workplace](https://www.dataprotection.ie/en/dpc-guidance/data-protection-in-the-workplace-employer-guidance)
- [DPC — Employer Vehicle Tracking](https://www.dataprotection.ie/en/dpc-guidance/employer-vehicle-tracking)
- [DPC — Transparency requirement](https://www.dataprotection.ie/en/organisations/know-your-obligations/transparency)
- [DPC — Lawful processing](https://www.dataprotection.ie/en/organisations/know-your-obligations/lawful-processing)
- [DPC — Data Protection by Design and by Default](https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-design-and-default)
- [DPC — Breach reporting form](https://forms.dataprotection.ie/report-a-breach-of-personal-data)
- [DPC — DPO registration form](https://forms.dataprotection.ie/register-a-dpo)
- [DPC — Explanatory Memorandum on SCC litigation](https://www.dataprotection.ie/en/dpc-guidance/law/scclitigation)

### European Commission and EDPB
- [European Commission — Adequacy decisions](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en)
- [European Commission — Standard Contractual Clauses for international transfers](https://commission.europa.eu/publications/standard-contractual-clauses-international-transfers_en)
- [European Commission — EU-US Data Privacy Framework adequacy decision (PDF, July 2023)](https://commission.europa.eu/system/files/2023-07/Adequacy%20decision%20EU-US%20Data%20Privacy%20Framework.pdf)
- [European Commission — EU-US data transfers](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/eu-us-data-transfers_en)
- [EDPB — Information note on data transfers under the GDPR to the United States (PDF, July 2023)](https://www.edpb.europa.eu/system/files/2023-07/edpb_informationnoteadequacydecisionus_en.pdf)
