# Data Retention Schedule

| Field | Value |
|---|---|
| Document title | Data Retention Schedule |
| Document type | Internal operational schedule |
| Owner (role) | [DOCUMENT_OWNER_ROLE: Data Protection Officer / Records Manager] |
| Version | [VERSION: 1.0.0] |
| Effective date | [EFFECTIVE_DATE: DD/MM/YYYY] |
| Last reviewed | [LAST_REVIEWED_DATE: DD/MM/YYYY] |
| Next review due | [NEXT_REVIEW_DATE: DD/MM/YYYY — annual review recommended] |
| Approved by | [APPROVED_BY: Senior management] |
| Classification | Internal |
| Applies to | [ORGANISATION_LEGAL_NAME] and all systems and repositories holding personal or business records |

---

> *This document is provided as an illustrative starting point and does not constitute legal advice. Before publication or operational use, it should be reviewed against the controller's actual processing activities, supplier contracts, and any sector-specific rules, and signed off by the Data Protection Officer (if appointed) or by a qualified data-protection adviser. Any item flagged in square brackets in this document — for example `[UNCERTAIN — verify]`, `[client to confirm]`, or `[verify with lawyer]` — must be resolved before the document is finalised.*

---

## 1. Purpose, scope and definitions

### 1.1 Purpose

This Schedule sets out how long [ORGANISATION_LEGAL_NAME] (the Controller) retains each category of personal data and supporting business records, the trigger that starts the retention clock, the legal or business basis for the period, and the disposal route at the end of the period. It discharges the storage-limitation principle in GDPR Art. 5(1)(e), supports the Record of Processing Activities under GDPR Art. 30, and supports the transparency requirement under GDPR Art. 13(2)(a).

### 1.2 Scope

This Schedule applies to personal data and supporting business records held in any format — electronic systems, paper files, voice recordings, video footage, AI inference logs and prompt logs — by or on behalf of the Controller, including data held by processors under Article 28 GDPR.

### 1.3 Definitions

| Term | Meaning |
|---|---|
| Retention period | The period during which the record is held in active use or accessible archive. |
| Trigger | The event at which the retention clock starts (e.g. date of collection, end of contract, end of accounting period, leaver date). |
| Active retention | Period during which the record is held in live, working systems and is routinely accessible. |
| Archive retention | Period during which the record is held in an archive store with restricted access, typically for regulatory, evidential or business-continuity reasons. |
| Disposal | The act of deleting or destroying the record at the end of the retention period. |
| Legal hold | A suspension of retention/disposal rules where the record is, or may become, evidence in litigation, regulatory action or investigation. |

## 2. Roles and responsibilities

| Role | Responsibility |
|---|---|
| Data Protection Officer (or Data Protection Lead) | Owns this Schedule. Approves changes. Liaises with data owners. |
| Records Manager | Operates disposal routines. Maintains the disposal log. |
| Data Owners | Named operational owners for each row. Responsible for ensuring the period and trigger remain accurate. |
| IT Operations | Implements automated deletion routines. Manages backup retention. |
| Legal Counsel | Applies and releases legal holds. |
| All staff | Apply the Schedule in day-to-day work. Do not retain records past the period without an approved exception. |

## 3. How to read this Schedule

Each row in the table at section 4 records: the category of record; the data owner; the retention period (active + archive where relevant); the trigger that starts the clock; the legal or business basis; the disposal route. ISO date formats (YYYY-MM-DD) are used in any operational date entry. Where the table cites a legal basis, the reference is to the source instrument; the citation is `[verify with lawyer]` unless flagged otherwise.

Where active and archive retention are both cited, the total period is the sum of the two and the trigger applies to the start of active retention. Records under legal hold are exempt from disposal until the hold is released.

## 4. Retention schedule

### 4.1 Customer / client records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| C-01 | Customer account records (contact details, account number, contract terms) | [DATA_OWNER_CUSTOMER] | Duration of relationship | [RETENTION_PERIOD_CUSTOMER_RECORDS: 7 years] | End of customer relationship | Limitation period for contract claims, Statute of Limitations 1957 (Ireland) s. 11(1)(a) — 6 years; held to 7 to overlap tax records `[verify]` | Deletion from CRM and backup expiry |
| C-02 | Transactional records (orders, invoices, payments) | [DATA_OWNER_FINANCE] | Current tax year | [RETENTION_PERIOD_TAX_RECORDS: 6 years] | End of accounting period in which the transaction occurred | Taxes Consolidation Act 1997 (Ireland) s. 886 — 6 years `[verify]` | Deletion from finance system; secure shredding for paper |
| C-03 | Support tickets and call recordings | [DATA_OWNER_CUSTOMER_SERVICE] | [RETENTION_PERIOD_SUPPORT_TICKETS: 2 years] | — | Date of ticket closure | Business need for service quality and dispute resolution | Deletion from ticketing platform |
| C-04 | Complaints register entries | [DATA_OWNER_DPO] | [RETENTION_PERIOD_COMPLAINTS: 2 years] | — | Date of complaint closure | Business need; defence of any subsequent claim | Deletion from complaints log |
| C-05 | Marketing consent records | [DATA_OWNER_MARKETING] | Duration of consent | [RETENTION_PERIOD_CONSENT_RECORDS: 5 years after withdrawal] | Date of consent or withdrawal | GDPR Art. 7(1) — controller must be able to demonstrate consent; ePrivacy Regulations 2011 reg. 5 | Deletion from consent management platform |
| C-06 | Marketing engagement analytics (opens, clicks, segments) | [DATA_OWNER_MARKETING] | [RETENTION_PERIOD_MARKETING_ANALYTICS: 13 months] | — | Date of event | Business need; aligned to typical analytics-cookie consent window | Aggregation or deletion |
| C-07 | DSAR case files (closed) | [DATA_OWNER_DPO] | [RETENTION_PERIOD_DSAR_FILES: 3 years] | — | Date of case closure | Accountability under GDPR Art. 5(2) and defence of any subsequent complaint | Secure deletion |
| C-08 | CCTV / video surveillance footage | [DATA_OWNER_FACILITIES] | [RETENTION_PERIOD_CCTV: 30 days] | Longer where incident under review | Date of recording | DPC guidance on CCTV — typical 30 days unless incident requires longer | Automatic overwrite |
| C-09 | Visitor / sign-in records | [DATA_OWNER_FACILITIES] | [RETENTION_PERIOD_VISITOR_LOGS: 30 days] | — | Date of visit | Business need; health and safety | Deletion or shredding |

### 4.2 Employee, contractor and recruitment records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| E-01 | Personnel file (active employee) | [DATA_OWNER_HR] | Duration of employment | [RETENTION_PERIOD_PERSONNEL_FILE: 7 years post-leaver] | Date of leaving | Limitation periods for employment claims and reference requests `[verify]` | Secure deletion / shredding |
| E-02 | Payroll records | [DATA_OWNER_PAYROLL] | Current period | [RETENTION_PERIOD_PAYROLL: 6 years] | End of accounting period | Taxes Consolidation Act 1997 s. 886; PAYE Regulations `[verify]` | Secure deletion |
| E-03 | Pension records | [DATA_OWNER_HR] | Life of scheme | [RETENTION_PERIOD_PENSION: Life of scheme + 6 years] | End of member entitlement | Pensions Act 1990; Revenue requirements `[verify]` | Secure deletion |
| E-04 | Recruitment — unsuccessful candidates | [DATA_OWNER_HR] | [RETENTION_PERIOD_UNSUCCESSFUL_CANDIDATES: 12 months] | — | Date of decision communicated to candidate | Defence of any discrimination claim under the Employment Equality Acts 1998–2015 | Secure deletion / shredding |
| E-05 | Recruitment — successful candidates | [DATA_OWNER_HR] | — | Merge into E-01 on appointment | Date of appointment | — | — |
| E-06 | Working time records | [DATA_OWNER_HR] | [RETENTION_PERIOD_WORKING_TIME: 3 years] | — | Date of record | Organisation of Working Time Act 1997 s. 25 — at least 3 years `[verify]` | Secure deletion |
| E-07 | Occupational health records | [DATA_OWNER_HR] | Duration of employment | [RETENTION_PERIOD_OCC_HEALTH: 7 years post-leaver] | Date of leaving | Special-category data under GDPR Art. 9(2)(b) supported by Data Protection Act 2018 s. 46 `[verify]`; potential occupational disease claim periods | Secure deletion / shredding |
| E-08 | Accident and incident records | [DATA_OWNER_HSE_LEAD] | [RETENTION_PERIOD_ACCIDENT_RECORDS: 10 years] | — | Date of incident | Safety, Health and Welfare at Work Act 2005; potential personal injury claim period | Secure deletion / shredding |
| E-09 | Disciplinary and grievance files | [DATA_OWNER_HR] | Duration of employment | [RETENTION_PERIOD_DISCIPLINARY: 6 years post-leaver] | Closure of process | Defence of employment claims | Secure deletion |
| E-10 | Garda vetting records (where applicable) | [DATA_OWNER_HR] | Duration of role requiring vetting | — | End of role requiring vetting | National Vetting Bureau (Children and Vulnerable Persons) Acts 2012–2016 | Secure deletion |
| E-11 | Workplace email and messaging archives | [DATA_OWNER_IT] | [RETENTION_PERIOD_EMAIL_ARCHIVE: 3 years] | — | Date of message | Business need; aligned to litigation-readiness | Automated deletion |
| E-12 | Building access logs | [DATA_OWNER_FACILITIES] | [RETENTION_PERIOD_ACCESS_LOGS: 90 days] | — | Date of event | Business need; security | Automatic deletion |

### 4.3 Supplier and processor records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| S-01 | Supplier contracts and DPAs | [DATA_OWNER_PROCUREMENT] | Duration of contract | [RETENTION_PERIOD_SUPPLIER_CONTRACTS: 7 years post-termination] | End of contract | Limitation period for contract claims under the Statute of Limitations 1957 — 6 years; held to 7 to overlap tax records `[verify]` | Secure deletion |
| S-02 | Supplier due diligence records | [DATA_OWNER_PROCUREMENT] | Duration of relationship | [RETENTION_PERIOD_SUPPLIER_DUE_DILIGENCE: 6 years post-termination] | End of relationship | Accountability and contract claims | Secure deletion |
| S-03 | Sub-processor approval and notification records | [DATA_OWNER_DPO] | Duration of relationship | [RETENTION_PERIOD_SUBPROCESSOR_RECORDS: 6 years post-termination] | End of relationship | GDPR Art. 28(2) accountability | Secure deletion |
| S-04 | Processor audit reports (and responses) | [DATA_OWNER_DPO] | Until superseded | [RETENTION_PERIOD_PROCESSOR_AUDIT: 6 years] | Date of audit | Accountability under GDPR Art. 5(2) | Secure deletion |

### 4.4 Financial, tax and statutory records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| F-01 | Statutory accounting records | [DATA_OWNER_FINANCE] | Current period | [RETENTION_PERIOD_ACCOUNTING: 6 years] | End of accounting period | Companies Act 2014 (Ireland) s. 281 — 6 years `[verify]` | Secure deletion / shredding |
| F-02 | Tax records (VAT, PAYE, CT) | [DATA_OWNER_FINANCE] | Current period | [RETENTION_PERIOD_TAX: 6 years] | End of accounting period | Taxes Consolidation Act 1997 s. 886; VAT Consolidation Act 2010 `[verify]` | Secure deletion |
| F-03 | AML/CFT customer due diligence records | [DATA_OWNER_COMPLIANCE] | Duration of relationship | [RETENTION_PERIOD_AML: 5 years post end of relationship] | End of business relationship | Criminal Justice (Money Laundering and Terrorist Financing) Act 2010 (as amended) — 5 years `[verify]` | Secure deletion |
| F-04 | Statutory company registers (members, directors, beneficial owners) | [DATA_OWNER_COMPANY_SECRETARY] | Life of company | Life of company + 6 years | Dissolution | Companies Act 2014; Beneficial Ownership of Companies Regulations 2019 | Secure deletion / shredding |
| F-05 | Insurance claims files | [DATA_OWNER_FINANCE] | Duration of claim | [RETENTION_PERIOD_INSURANCE_CLAIMS: 7 years post-closure] | Closure of claim | Limitation periods for potential subrogated claims | Secure deletion |

### 4.5 IT, security and AI system records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| I-01 | System and application logs (general) | [DATA_OWNER_IT] | [RETENTION_PERIOD_SYSTEM_LOGS: 12 months] | — | Date of event | Business need; security monitoring; aligned to GDPR Art. 32 | Automated deletion |
| I-02 | Security event logs (SIEM) | [DATA_OWNER_INFOSEC] | [RETENTION_PERIOD_SIEM: 12 months] | [RETENTION_PERIOD_SIEM_ARCHIVE: 24 months archive] | Date of event | Security monitoring; incident investigation | Automated deletion |
| I-03 | Backup data — operational | [DATA_OWNER_IT] | [BACKUP_RETENTION_OPERATIONAL: 30 days] | — | Date of backup | Business continuity | Backup expiry / overwrite |
| I-04 | Backup data — archive | [DATA_OWNER_IT] | — | [BACKUP_RETENTION_ARCHIVE: 12 months] | Date of backup | Business continuity; aligned to longest active retention | Backup expiry |
| I-05 | Authentication and access logs | [DATA_OWNER_INFOSEC] | [RETENTION_PERIOD_AUTH_LOGS: 12 months] | — | Date of event | Security; investigation of unauthorised access | Automated deletion |
| I-06 | Incident response files (closed) | [DATA_OWNER_DPO] | [RETENTION_PERIOD_INCIDENT_FILES: 6 years] | — | Date of closure | Accountability; defence of any subsequent claim | Secure deletion |
| I-07 | DPIA records | [DATA_OWNER_DPO] | Life of processing activity | [RETENTION_PERIOD_DPIA: 6 years after processing ends] | End of processing activity | Accountability under GDPR Arts. 5(2) and 35 | Secure deletion |
| I-08 | Record of Processing Activities (RoPA) | [DATA_OWNER_DPO] | Life of processing activity | [RETENTION_PERIOD_ROPA: 6 years after processing ends] | End of processing activity | GDPR Art. 30 | Secure deletion |
| I-09 | AI system — automatically generated logs (high-risk under AI Act) | [DATA_OWNER_AI_LEAD] | [RETENTION_PERIOD_AI_HIGH_RISK_LOGS: 6 months minimum] | Longer where another EU/national law requires | Date of event | AI Act Art. 26(6) — at least 6 months for high-risk systems | Secure deletion |
| I-10 | AI system — prompt logs and inference logs (non-high-risk) | [DATA_OWNER_AI_LEAD] | [RETENTION_PERIOD_AI_PROMPTS: 90 days] | — | Date of event | Business need; data-minimisation under GDPR Art. 5(1)(c) | Secure deletion |
| I-11 | AI literacy training records (AI Act Art. 4) | [DATA_OWNER_HR] | Duration of employment | [RETENTION_PERIOD_AI_TRAINING: 6 years post-leaver] | Date of leaving | Accountability under AI Act Art. 4; aligned to employment record retention | Secure deletion |

### 4.6 Governance and compliance records

| # | Record category | Data owner | Active retention | Archive retention | Trigger | Legal / business basis | Disposal route |
|---|---|---|---|---|---|---|---|
| G-01 | Data protection policies and procedures (current and superseded versions) | [DATA_OWNER_DPO] | Current version | [RETENTION_PERIOD_POLICY_VERSIONS: 6 years per superseded version] | Date of supersession | Accountability under GDPR Art. 5(2) | Secure deletion |
| G-02 | Breach register entries | [DATA_OWNER_DPO] | Permanent (register) | — | — | GDPR Art. 33(5) | — |
| G-03 | Board and committee minutes | [DATA_OWNER_COMPANY_SECRETARY] | Life of company | Life of company + 6 years | Dissolution | Companies Act 2014 `[verify]` | Secure deletion |
| G-04 | Internal audit reports | [DATA_OWNER_FINANCE] | [RETENTION_PERIOD_AUDIT_REPORTS: 6 years] | — | Date of report | Business need; governance | Secure deletion |

## 5. Disposal routes

5.1 Electronic records shall be disposed of by secure deletion from live systems, followed by expiry from backup systems in line with the backup retention rules in section 4.5. Where deletion from a third-party processor system is required, the Data Owner shall instruct the processor in writing under the relevant Data Processing Agreement and obtain confirmation.

5.2 Paper records shall be disposed of by cross-cut shredding or by engagement of a confidential disposal contractor under written agreement. A disposal certificate shall be obtained where the contractor offers one.

5.3 The Records Manager shall maintain a disposal log recording: the category of record; the trigger date; the disposal date; the method used; and the name of the person carrying out the disposal.

## 6. Backup retention

6.1 The Controller's backup arrangements retain copies of personal data for the period set out at rows I-03 and I-04 of the table. Backups are personal data within the meaning of GDPR Art. 4(1) and are subject to the same protections.

6.2 Where erasure is granted under GDPR Art. 17, the record shall be deleted from live systems on receipt of the request and shall be deleted from backups on the next backup rotation, subject to any legal hold. The data subject shall be informed of this position where it is relevant to the response.

## 7. Legal hold / litigation hold override

7.1 Where a record is, or may become, evidence in litigation, regulatory action, criminal investigation or a data-subject complaint to the supervisory authority, the Records Manager shall apply a legal hold to that record on instruction from Legal Counsel.

7.2 A record under legal hold shall not be disposed of, regardless of the period in this Schedule, until the hold is released in writing by Legal Counsel.

7.3 The Records Manager shall maintain a register of records under legal hold, recording: the records affected; the reason; the date the hold was applied; and the date it is released.

## 8. Exceptions and exception register

8.1 Where a Data Owner proposes to retain a record beyond, or to dispose of a record before, the period in this Schedule, the DPO shall approve the exception in writing.

8.2 The DPO shall maintain an exception register recording: the records affected; the requested deviation; the reason; the approver; the duration of the exception; and the review date.

8.3 Exceptions shall be reviewed at the same time as the annual review of this Schedule.

## 9. Review cycle and version control

9.1 This Schedule shall be reviewed at least annually by the DPO in consultation with the Data Owners and with Legal Counsel. Reviews shall also be triggered by: a material change to the Controller's systems or processing activities; a change in applicable law; new sector-regulator guidance; the introduction of a new AI system; or the finding of an audit, DSAR or breach investigation that reveals a gap in the Schedule.

9.2 Material changes shall be approved by senior management and re-issued under a new version number.

## 10. Cross-references

- Privacy Notice — public-facing summary of retention information drawn from this Schedule.
- Employee Privacy Notice — workforce-facing summary.
- Record of Processing Activities (RoPA) — aligned data categories.
- DSAR Procedure — backup retention statement to be communicated where relevant.
- Data Breach Response Plan — retention of incident records (row I-06).
- Information Security Policy — security controls on records throughout the lifecycle.

## 11. Version control

| Version | Date | Author | Approver | Change |
|---|---|---|---|---|
| [VERSION: 1.0.0] | [EFFECTIVE_DATE: DD/MM/YYYY] | [AUTHOR_ROLE] | [APPROVED_BY] | Initial issue. |

---

*Retention periods should be set in consultation with the Controller's legal, tax, HR and sector-regulatory advisers. The illustrative periods in this Schedule are starting points, not legal advice. Every period flagged `[verify]` shall be confirmed against the source instrument before the Schedule is finalised.*
