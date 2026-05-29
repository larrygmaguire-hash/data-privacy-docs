# Data Breach Response Plan

| Field | Value |
|---|---|
| Document title | Data Breach Response Plan |
| Document type | Internal incident-response procedure |
| Owner (role) | [DOCUMENT_OWNER_ROLE: Data Protection Officer / Information Security Lead] |
| Version | [VERSION: 1.0.0] |
| Effective date | [EFFECTIVE_DATE: DD/MM/YYYY] |
| Last reviewed | [LAST_REVIEWED_DATE: DD/MM/YYYY] |
| Next review due | [NEXT_REVIEW_DATE: DD/MM/YYYY — annual review and after any material incident] |
| Approved by | [APPROVED_BY: Senior management / Board] |
| Classification | Internal — Confidential |
| Applies to | [ORGANISATION_LEGAL_NAME] and all staff, contractors and processors acting on its behalf |

---

> *This document is provided as an illustrative starting point and does not constitute legal advice. Before publication or operational use, it should be reviewed against the controller's actual processing activities, supplier contracts, and any sector-specific rules, and signed off by the Data Protection Officer (if appointed) or by a qualified data-protection adviser. Any item flagged in square brackets in this document — for example `[UNCERTAIN — verify]`, `[client to confirm]`, or `[verify with lawyer]` — must be resolved before the document is finalised.*

---

## ONE-PAGE SUMMARY ACTION CARD

> **THE 72-HOUR CLOCK STARTS WHEN THE CONTROLLER BECOMES "AWARE" OF THE BREACH — NOT WHEN INVESTIGATION COMPLETES (GDPR Art. 33(1)).**

| Hour | Action | Owner |
|---|---|---|
| T+0 | Detection. Anyone identifying a possible breach reports to the Incident Response Lead by [INCIDENT_REPORTING_CHANNEL: email/phone/Teams channel]. | All staff |
| T+0 to T+1h | Triage and confirmation. Convene the response team. Open the incident record. | Incident Response Lead |
| T+1h to T+4h | Containment and evidence preservation. | Information Security Lead |
| T+4h to T+24h | Risk assessment and self-declared rating (Low / Medium / High / Severe). | DPO |
| T+24h to T+48h | Draft notification to the DPC where rating is Medium or higher. | DPO |
| Before T+72h | Submit notification to the DPC via the breach reporting portal. | DPO (with approval per section 7) |
| Without undue delay (where high risk) | Communicate to affected data subjects. | DPO and Communications Lead |
| T+72h onwards | Phased follow-up notifications; post-incident review. | Incident Response Lead |

| Contact | Detail |
|---|---|
| Incident Response Lead | [INCIDENT_RESPONSE_LEAD] |
| Deputy / out-of-hours | [DEPUTY_INCIDENT_LEAD] |
| Data Protection Officer | [DPO_CONTACT] |
| Privacy contact email | [PRIVACY_CONTACT_EMAIL] |
| Forensic / IR retainer | [EXTERNAL_IR_RETAINER: vendor name and 24/7 number] |
| Cyber insurer notification line | [INSURER_NOTIFICATION_LINE] |
| **DPC breach reporting portal** | **https://forms.dataprotection.ie/report-a-breach-of-personal-data** |
| DPC email | info@dataprotection.ie |
| DPC postal — Dublin | Data Protection Commission, 6 Pembroke Row, Dublin 2, D02 X963 |
| DPC postal — Portarlington | Data Protection Commission, Canal House, Portarlington, R32 AP23 |

---

## 1. Purpose, scope and definitions

### 1.1 Purpose

This Plan governs the response by [ORGANISATION_LEGAL_NAME] (the Controller) to any personal data breach. It discharges the Controller's obligations under GDPR Articles 33 (notification to the supervisory authority) and 34 (communication to the data subject), and supports the security obligation in GDPR Article 32 and the accountability obligation in GDPR Article 24.

### 1.2 Scope

This Plan applies to all personal data processed by, or on behalf of, the Controller, regardless of format (electronic, paper, voice recording, image, video) or location (Controller premises, employee devices, cloud systems, processor systems). It applies to all staff, contractors, agents and processors.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| Personal data breach | A breach of security leading to the accidental or unlawful destruction, loss, alteration, unauthorised disclosure of, or access to, personal data transmitted, stored or otherwise processed (GDPR Art. 4(12)). |
| "Aware" of a breach | The point at which the Controller has a reasonable degree of certainty that a security incident has occurred which has led to personal data being compromised. Awareness is not delayed by the absence of a complete investigation. Where there is reasonable doubt, the Controller shall act as if awareness has been triggered and confirm or reverse the assessment as facts emerge. |
| DPC | The Data Protection Commission, the Irish supervisory authority. |
| Incident Response Lead | The role designated under section 3 to chair the response team. |
| Response team | The cross-functional group convened under section 3 to manage an incident. |
| Risk rating | The self-declared rating required by the DPC on every breach notification — Low, Medium, High, or Severe. |

## 2. What counts as a personal data breach

### 2.1 Categories

A personal data breach may be one or more of:

| Category | Description | Examples |
|---|---|---|
| Confidentiality breach | Unauthorised or accidental disclosure of, or access to, personal data. | Misdirected email containing personal data; lost laptop without disk encryption; phishing leading to credential theft and data exfiltration; unauthorised internal access. |
| Integrity breach | Unauthorised or accidental alteration of personal data. | Records overwritten in error; unauthorised modification of HR data; ransomware altering files. |
| Availability breach | Accidental or unlawful loss of access to, or destruction of, personal data. | Ransomware encrypting personal data; accidental deletion without backup; supplier outage preventing access to records. |

### 2.2 Ransomware

A ransomware incident affecting personal data shall be treated as a confidentiality breach unless and until the Controller can rule out exfiltration of personal data. The Controller shall not classify ransomware as a pure availability incident by default.

### 2.3 Examples that have been treated as breaches by the DPC

- Loss or theft of an unencrypted device containing personal data.
- Misdirected email or post containing personal data.
- Unauthorised access by a staff member to records they had no business need to view.
- Personal data published in error to a public-facing system.
- Failure of access controls during a system change.
- Personal data shared with the wrong vendor, group company, or recipient.

## 3. Who does what — roles and responsibilities

| Role | Responsibility |
|---|---|
| Incident Response Lead | [INCIDENT_RESPONSE_LEAD]. Chairs the response team. Owns the incident record. Authorises external communications subject to the approval matrix in section 7. |
| Deputy Incident Lead | [DEPUTY_INCIDENT_LEAD]. Covers when the Incident Response Lead is unavailable. |
| Data Protection Officer (or Data Protection Lead) | [DPO_CONTACT]. Owns the risk assessment and the notification decision. Drafts the notification to the DPC. Drafts the communication to data subjects. |
| Information Security Lead | Leads technical containment, evidence preservation and forensic analysis. Liaises with the external IR retainer where engaged. |
| IT Operations | Executes containment actions. Preserves logs and system images. |
| HR | Lead role where the breach involves employee data or where staff conduct is implicated. |
| Communications Lead | Drafts and clears any external statements, customer notices, media lines. |
| Legal Counsel | [LEGAL_COUNSEL_CONTACT]. Advises on notification scope, exemptions, liability and litigation hold. |
| Senior management / Board | Approves notification to the DPC. Receives post-incident report. |
| Processors | Notify the Controller without undue delay (GDPR Art. 33(2)) and assist in the response. |

## 4. Step 1 — Detection and triage (T+0)

### 4.1 Reporting in

4.1.1 Any staff member, contractor or processor who identifies or reasonably suspects a personal data breach shall report it immediately via [INCIDENT_REPORTING_CHANNEL]. Out-of-hours, the deputy contact at [OUT_OF_HOURS_CONTACT] is used.

4.1.2 Reports of suspected breach shall not be delayed pending investigation. A report based on a credible suspicion is preferred to a delayed report based on confirmed fact.

### 4.2 Triage

4.2.1 The Incident Response Lead shall, on receipt of a report:

- Open an incident record at [INCIDENT_RECORD_LOCATION].
- Convene the response team (immediately for suspected Medium/High/Severe; within four hours otherwise).
- Record the time of the report, the time of suspected breach, and the time of "awareness" as defined in 1.3.

### 4.3 The "aware" determination

4.3.1 The 72-hour clock under GDPR Art. 33(1) starts from the moment the Controller becomes aware of the breach. The Incident Response Lead, in consultation with the DPO, shall record the date and time of awareness in the incident record and the reasoning for that determination.

4.3.2 Where awareness cannot be pinpointed precisely, the earliest defensible point shall be used.

## 5. Step 2 — Containment and evidence preservation

### 5.1 Containment

5.1.1 The Information Security Lead shall direct containment actions, which may include: isolating affected systems; revoking compromised credentials; blocking malicious indicators; recalling a misdirected message; suspending an account; or restoring from clean backups.

5.1.2 Containment shall be balanced against evidence preservation. Destructive containment (system reimaging) shall be deferred until forensic images have been taken where reasonably practicable.

### 5.2 Evidence preservation

5.2.1 The Information Security Lead shall preserve: relevant system logs; email and message records; access logs; firewall and proxy logs; endpoint telemetry; and a chain-of-custody record of any device handled.

5.2.2 Where external forensic support is engaged, [EXTERNAL_IR_RETAINER] shall be contacted and instructed to operate under legal privilege where appropriate.

### 5.3 Litigation hold

5.3.1 The Legal Counsel shall consider whether a litigation hold should be applied to relevant records. Where applied, the Data Retention Schedule's retention rules are suspended for the affected records until the hold is released.

## 6. Step 3 — Risk assessment and rating

### 6.1 Assessment

6.1.1 The DPO shall assess the breach for the likelihood and severity of risk to the rights and freedoms of natural persons, taking into account:

- The type of breach (confidentiality, integrity, availability).
- The nature, sensitivity and volume of personal data affected.
- The ease of identification of individuals.
- The severity of consequences for individuals (identity theft, financial loss, damage to reputation, loss of confidentiality of professionally protected data, discrimination, any other significant economic or social disadvantage).
- The special characteristics of the data subjects (e.g. children, vulnerable adults).
- The special characteristics of the Controller (e.g. medical practice, financial institution).
- The number of affected individuals.

### 6.2 DPC self-declared risk rating

6.2.1 The DPO shall assign one of the following ratings, as required by the DPC on every breach notification:

| Rating | Description |
|---|---|
| Low | Unlikely to result in any meaningful risk to data subjects. May not require notification to the DPC but must be recorded in the internal register (section 12). |
| Medium | Likely to result in some risk to data subjects. Notify the DPC. Communication to data subjects not generally required. |
| High | Likely to result in a high risk to the rights and freedoms of data subjects. Notify the DPC. Communicate to affected data subjects under GDPR Art. 34 unless an exemption in Art. 34(3) applies (section 8). |
| Severe | Significant high risk. Notify the DPC. Communicate to affected data subjects. Escalate to senior management and Board. |

6.2.2 The rating shall be recorded in the incident record together with the reasoning. The rating may be revised as facts develop; revisions shall be documented.

### 6.3 AI-system involvement

6.3.1 Where the breach involves an AI system within the meaning of the AI Act (Regulation (EU) 2024/1689) processing personal data — for example, exfiltration of prompt logs, inference logs or model training inputs containing personal data — the DPO shall also consider:

- Whether the system is high-risk under Annex III of the AI Act, in which case the deployer must keep automatically generated logs for at least six months (AI Act Art. 26(6)) which may form part of the breach evidence.
- Whether a serious-incident notification to the AI system's provider and the relevant market surveillance authority is required (AI Act Art. 26(5)).
- Whether the Controller's status as deployer has changed to provider under AI Act Art. 25 due to substantial modification of the system.

## 7. Step 4 — Decision: notify the supervisory authority

### 7.1 The 72-hour duty

7.1.1 Where the breach is rated Medium, High or Severe, the DPO shall notify the Data Protection Commission within 72 hours of the Controller becoming aware (GDPR Art. 33(1)).

7.1.2 Notification within 72 hours is required unless the breach is unlikely to result in a risk to the rights and freedoms of natural persons (Low rating). The reasoning for non-notification shall be recorded in the internal register (section 12).

### 7.2 Late notification

7.2.1 Where the 72-hour deadline cannot be met, the notification shall be accompanied by the reasons for the delay (GDPR Art. 33(1)).

### 7.3 Phased notification

7.3.1 Where full information is not available within 72 hours, an initial notification shall be made on the basis of the information then known, with subsequent phased updates as further information becomes available (GDPR Art. 33(4)).

### 7.4 Approval matrix

| Rating | Approver of notification |
|---|---|
| Medium | DPO, with sign-off by Incident Response Lead |
| High | DPO, with sign-off by senior management |
| Severe | DPO, with sign-off by [SEVERE_APPROVER: CEO / Board chair] |

### 7.5 Channel

7.5.1 Notification to the DPC shall be made via the DPC breach reporting portal at https://forms.dataprotection.ie/report-a-breach-of-personal-data.

7.5.2 Where the portal is unavailable, notification may be made by email to info@dataprotection.ie in the prescribed subject-line format. The DPC issues an automated reply with a `DPC` reference (for example `DPC0601123456`); this reference shall be added to the incident record.

7.5.3 For breaches in scope of S.I. 336 of 2011 (telecoms / internet service provider breaches), the separate ePrivacy form shall be used.

## 8. Step 5 — Decision: communicate to data subjects

### 8.1 When required

8.1.1 Where the breach is likely to result in a high risk to the rights and freedoms of data subjects, the Controller shall communicate the breach to the affected subjects without undue delay (GDPR Art. 34(1)).

### 8.2 Exemptions

8.2.1 Communication to data subjects is not required where one of the following applies (GDPR Art. 34(3)):

- The Controller had applied appropriate technical and organisational measures to the affected data and those measures rendered the data unintelligible to any person not authorised to access it (typically, strong encryption with the key not also compromised).
- The Controller has taken subsequent measures that ensure the high risk is no longer likely to materialise.
- Communication would involve disproportionate effort, in which case a public communication or similar equally effective measure shall be made instead.

8.2.2 Reliance on an exemption shall be approved by the DPO and recorded in the incident record together with the reasoning. The DPC may require communication regardless if it disagrees with the assessment (GDPR Art. 34(4)).

## 9. Step 6 — Notification content and channel

### 9.1 Notification to the DPC (GDPR Art. 33(3))

The notification shall describe:

| Required content | Drafting note |
|---|---|
| Nature of the breach | Categories and approximate number of data subjects and personal data records affected. |
| Contact point | Name and contact details of the DPO or other contact point. |
| Likely consequences | Plain-English statement of the likely impact on data subjects. |
| Measures taken | Steps taken or proposed to address the breach and mitigate adverse effects. |

### 9.2 Communication to data subjects (GDPR Art. 34(2))

9.2.1 The communication shall be in clear and plain language and shall include at least the four elements above adapted for a lay audience.

9.2.2 Where direct communication is impracticable, a public communication or equivalent measure shall be made (Art. 34(3)(c)).

9.2.3 The communication shall offer practical actions the data subject may take to protect themselves (e.g. change passwords, monitor accounts, be alert to phishing).

## 10. Step 7 — Processor involvement and parallel duties

### 10.1 Notification from processors

10.1.1 Processors shall notify the Controller of any personal data breach without undue delay (GDPR Art. 33(2)). The Controller's Data Processing Agreements require this with a defined window — typically 24 to 48 hours. The Incident Response Lead shall confirm the contractual position with the relevant processor.

### 10.2 Parallel regulatory duties

10.2.1 The Controller may be subject to parallel notification duties under other regimes. The Incident Response Lead, supported by Legal Counsel, shall assess whether any of the following apply:

| Regime | Trigger |
|---|---|
| NIS2 / European Union (Measures for a High Common Level of Cybersecurity Across the Union) Regulations | Significant incident affecting an essential or important entity. `[verify Irish transposition reference]` |
| Cyber insurer | Per the policy. Notification to the insurer often must be made within a window shorter than 72 hours. |
| Central Bank of Ireland | Material ICT incidents for regulated firms. |
| ComReg / S.I. 336 of 2011 | Telecoms or internet service provider breaches. |
| Sectoral regulator | Per the regulated activity. |
| AI Act market surveillance authority | Serious incidents involving high-risk AI systems (Art. 26(5)). |

## 11. Step 8 — Post-incident review and corrective action

### 11.1 Review

11.1.1 The Incident Response Lead shall convene a post-incident review within [POST_INCIDENT_REVIEW_PERIOD: 20 working days] of the incident being closed. The review shall cover root cause, the response timeline, what worked, what did not, and lessons learned.

### 11.2 Corrective action

11.2.1 The review output shall include a corrective action plan with owners and dates. The Information Security Lead shall track each action to closure.

### 11.3 Plan update

11.3.1 Where the review identifies a gap in this Plan, the DPO shall update the Plan and re-issue it. Material updates shall be approved by senior management.

## 12. The breach register

### 12.1 Maintaining the register

12.1.1 The DPO shall maintain a breach register at [BREACH_REGISTER_LOCATION] in which every personal data breach is recorded, whether notifiable or not (GDPR Art. 33(5)).

### 12.2 Minimum content

The register shall record, for each incident: a unique identifier; date and time of awareness; description of the breach; categories and numbers of subjects and records affected; risk rating; the notification decision and reasoning; communications made; corrective actions; closure date.

### 12.3 Retention

12.3.1 Closed incident files shall be retained for [INCIDENT_FILE_RETENTION: 6 years from closure] in accordance with the Data Retention Schedule.

## 13. Training and tabletop exercises

### 13.1 Awareness training

13.1.1 All staff shall receive annual training on what counts as a personal data breach and how to report it. New starters shall receive the training within [NEW_STARTER_TRAINING_WINDOW: 30 days] of joining.

### 13.2 Tabletop exercises

13.2.1 The response team shall conduct a tabletop exercise at least annually. The exercise shall test the 72-hour decision flow, the DPC notification channel, the communication-to-subjects decision, and the processor-notification flow. The output shall feed the corrective action plan.

## 14. Cross-references

- Information Security Policy — controls that prevent and detect breaches.
- DSAR Procedure — where a rights request reveals a possible breach, this Plan is invoked.
- Data Retention Schedule — retention of incident records and logs.
- Data Processing Agreement (Art. 28 template) — processor notification windows and assistance obligations.
- Acceptable Use Policy — user behaviour rules relevant to breach prevention.
- AI usage policy (where adopted) — AI-system incident handling under AI Act Arts. 26(5) and 26(6).

## 15. Version control

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| [VERSION: 1.0.0] | [EFFECTIVE_DATE: DD/MM/YYYY] | [AUTHOR_ROLE] | [APPROVED_BY] | Initial issue. |

---

*Operational. This Plan governs the Controller's statutory duty under GDPR Arts. 33 and 34. The 72-hour clock is not advisory. Significant changes to roles, escalation routes, or notification channels shall be reviewed by the DPO and senior management before adoption.*
