# Information Security Policy

| | |
|---|---|
| **Document type** | Apex Information Security Policy |
| **Owner (role)** | [POLICY_OWNER_ROLE — e.g. Information Security Lead / IT Director] |
| **Approver** | [APPROVER_ROLE — e.g. Chief Executive / Board] |
| **Version** | [VERSION — e.g. 1.0.0] |
| **Effective date** | [EFFECTIVE_DATE_DDMMYYYY] |
| **Last reviewed** | [LAST_REVIEWED_DDMMYYYY] |
| **Next review** | [NEXT_REVIEW_DDMMYYYY] |
| **Classification** | Internal |
| **Distribution** | All employees, contractors, third parties with access to [ORGANISATION_NAME] information assets |

---

> **Edit warning.** This document carries operational weight. It is an illustrative starting point only and does not constitute legal advice. Adoption requires review by the controller's Data Protection Officer (where appointed), the Information Security Lead / IT Director (as applicable), and legal counsel. Any item flagged in square brackets must be resolved before the document is finalised. Statutory deadlines referenced in this document — notably the 72-hour breach notification under GDPR Art. 33 — are legal obligations, not internal targets.

---

## 1. Purpose, scope and objectives

### 1.1 Purpose

This Information Security Policy (the "Policy") is the apex information-security document for [ORGANISATION_NAME] (the "Organisation"). It sets out the Organisation's information-security objectives, the framework of supporting policies and standards, and the assignment of roles and responsibilities. The Policy discharges the "security of processing" obligation in GDPR Art. 32 and supports the accountability obligation in GDPR Art. 24.

### 1.2 Scope

The Policy applies to:

- all information assets owned by, processed by, or under the custody of the Organisation, in any format (electronic, paper, voice, visual);
- all systems, networks, applications, cloud services, endpoints and physical sites operated by or on behalf of the Organisation;
- all personnel — employees, officers, contractors, agency workers, interns, volunteers — and all third parties with authorised access to the above;
- all AI tools and AI-derived data assets deployed by the Organisation.

### 1.3 Objectives

The Organisation shall:

- preserve the **confidentiality**, **integrity** and **availability** of information appropriate to the risk to data subjects, the Organisation, and other affected parties (GDPR Art. 32(1)(b));
- apply the principle of risk-based proportionality (GDPR Art. 32(1));
- maintain the ability to restore the availability of and access to personal data in a timely manner in the event of an incident (GDPR Art. 32(1)(c));
- regularly test, assess and evaluate the effectiveness of technical and organisational measures (GDPR Art. 32(1)(d));
- meet contractual security obligations to controllers, customers and partners;
- where applicable, support compliance with sectoral overlays — NIS2 / Cyber Security Act 2024 (S.I. 360 of 2018 and successor instruments) `[verify exact transposition status]`, PCI-DSS, Central Bank operational resilience expectations, and the AI Act.

### 1.4 Policy framework

This Policy sits at the apex of the Organisation's policy framework. The supporting policies and standards listed in section 19 are subordinate to, and shall be consistent with, this Policy.

---

## 2. Definitions and asset classes

### 2.1 Definitions

- **Asset** — any information, system, application, device, facility or person of value to the Organisation.
- **Confidentiality, Integrity, Availability ("CIA")** — the three core security properties protected by this Policy.
- **Information Security Incident** — any actual or suspected event compromising or threatening the CIA of any Asset.
- **Personal Data Breach** — has the meaning given in GDPR Art. 4(12).
- **Restricted, Confidential, Internal, Public** — the four classification tiers defined in section 6.

### 2.2 Asset classes

- **Information assets** — structured data, documents, code, configuration, logs.
- **System assets** — applications, databases, cloud services, virtual and physical servers.
- **Endpoint assets** — laptops, desktops, mobile phones, tablets, removable media.
- **Network assets** — routers, switches, firewalls, wireless access points, VPN gateways, segmentation boundaries.
- **Identity assets** — accounts, credentials, certificates, cryptographic keys.
- **Facility assets** — premises, server rooms, archives.
- **Human assets** — personnel and contractors with knowledge and access.

---

## 3. Roles and responsibilities

| Role | Key responsibilities |
|---|---|
| [BOARD_OR_EXECUTIVE_ROLE] | Approves the Policy and the risk appetite. Receives regular security reports. |
| [ISMS_MANAGER_ROLE — e.g. Information Security Lead / CISO] | Owns this Policy and the wider information security management system ("ISMS"). Maintains the policy framework. Chairs the security risk forum. |
| [IT_LEAD_ROLE — e.g. IT Director / Head of IT] | Operates the technical controls. Owns the asset inventory, the change-management process, and the patching and vulnerability programmes. |
| [DPO_ROLE — e.g. Data Protection Officer / Data Protection Lead] | Advises on GDPR-related security obligations. Acts as contact for the Data Protection Commission. Oversees the breach decision-making process. |
| [AI_GOVERNANCE_ROLE — e.g. AI Governance Lead] | Owns AI-system risk classification, the AI inventory, AI Act compliance, and human-oversight assignments. |
| [HR_LEAD_ROLE] | Owns personnel security — screening, onboarding, leaver process, training delivery. |
| [FACILITIES_LEAD_ROLE] | Owns physical security and environmental controls. |
| Asset owners (named per system) | Accountable for the classification, access permissions, and operational hygiene of the asset assigned. |
| All staff | Comply with this Policy and the Acceptable Use Policy. Complete required training. Report incidents. |

The Organisation shall maintain a current roster of named individuals against each role and review it at intervals not exceeding 12 months.

---

## 4. Information security risk management

### 4.1 Risk-based approach

The Organisation shall manage information security risk in accordance with the risk-based approach in GDPR Art. 32(1) — taking into account the state of the art, the costs of implementation, the nature, scope, context and purposes of processing, and the risk to the rights and freedoms of natural persons.

### 4.2 Risk register

A current security risk register shall be maintained by the [ISMS_MANAGER_ROLE]. The register shall record, for each risk:

- the asset and the threat;
- the inherent risk (likelihood and impact);
- the controls in place;
- the residual risk;
- the risk owner;
- the treatment decision (treat, transfer, tolerate, terminate);
- the date of last review.

### 4.3 Risk assessment cadence

- Strategic / organisation-wide review: at least annually, signed off by [BOARD_OR_EXECUTIVE_ROLE].
- System / project review: prior to go-live for any new system or material change, and at least every 24 months thereafter.
- DPIA (GDPR Art. 35): where processing is likely to result in a high risk to the rights and freedoms of natural persons, in accordance with the Data Protection Commission's list of operations requiring a DPIA.
- FRIA (AI Act Art. 27): where the Organisation is a deployer of certain high-risk AI systems (creditworthiness, life and health insurance pricing, public-service delivery), as required.

### 4.4 Testing and assurance

- External penetration testing: at intervals not exceeding 12 months, and after material architecture changes.
- Vulnerability scanning: not less than monthly for externally exposed assets and quarterly for internal assets.
- Phishing simulation: at intervals not exceeding 6 months.
- Backup restore tests: at intervals not exceeding 6 months (see section 13).
- Incident-response tabletop exercises: at least annually (see section 14).
- ISO/IEC 27001:2022 alignment self-assessment: at least annually (see Annex A).

---

## 5. Human resource security

### 5.1 Pre-employment

5.1.1 The Organisation shall apply pre-employment screening proportionate to the role, including identity verification, employment references covering the previous [SCREENING_HISTORY_YEARS — e.g. 5] years, and, where the role warrants, Garda vetting (where the National Vetting Bureau (Children and Vulnerable Persons) Acts 2012 and 2016 apply), professional qualification checks, and adverse-media checks.

5.1.2 Contracts of employment and contractor agreements shall include confidentiality clauses, an obligation to comply with this Policy and the Acceptable Use Policy, and acknowledgement of monitoring as set out in the Employee Privacy Notice.

### 5.2 During employment

5.2.1 All personnel shall complete the Organisation's security awareness training programme on joining, and refresher training at intervals not exceeding 12 months. Records of completion shall be retained (see section 18).

5.2.2 The training programme shall cover: this Policy, the Acceptable Use Policy, password and authentication hygiene, phishing and social engineering, data classification and handling, incident reporting, and AI literacy (AI Act Art. 4).

### 5.3 Termination and change of role

5.3.1 The leaver and mover process shall include:

- revocation of system, application and physical access on the leaver date or as agreed for off-boarding;
- return of all Organisation devices, removable media and physical access tokens;
- reminder of post-employment confidentiality obligations;
- in the case of a mover, recalibration of access rights to the new role on a least-privilege basis (see section 7).

5.3.2 [HR_LEAD_ROLE] and [IT_LEAD_ROLE] shall maintain a joint joiner/mover/leaver runbook and review it at intervals not exceeding 12 months.

---

## 6. Asset management and classification

### 6.1 Asset inventory

The Organisation shall maintain a current inventory of information and system assets. Each asset record shall include the owner, the classification (section 6.2), the systems on which it resides, and the retention rule (cross-referenced to the Data Retention Schedule).

### 6.2 Four-tier classification

Information assets shall be classified into one of the four tiers below. Where an asset contains content of multiple classifications, it shall be treated according to the highest classification it contains.

| Tier | Definition | Examples | Minimum handling rule |
|---|---|---|---|
| **Public** | Approved for unrestricted disclosure outside the Organisation. | Marketing materials, published policies, statutory disclosures. | No specific handling controls. |
| **Internal** | For use within the Organisation; not to be disclosed externally without authorisation. | Internal communications, draft documents, unpublished plans. | Access by all staff with a business need. Not to be published or sent externally without approval. |
| **Confidential** | Sensitive business or personal data; restricted to named recipients or authorised roles. | Personal Data of employees and customers; commercial pricing; contracts; non-public financials. | Access on a least-privilege basis. Encrypted in transit (TLS 1.3) and at rest (AES-256). Logged access. |
| **Restricted** | Highly sensitive data including special-category Personal Data (GDPR Art. 9), criminal-offence data (GDPR Art. 10), credentials, cryptographic keys, M&A and litigation material. | Health data, biometric data, payment card primary account numbers, secrets. | Access by named role only. Encrypted in transit and at rest. Strict logging and audit. No copy to personal devices. No external transmission without DPO approval. |

### 6.3 Labelling

Confidential and Restricted documents shall be labelled accordingly in the document header or footer, or via the document-management system's classification metadata.

---

## 7. Access control

### 7.1 Principles

7.1.1 Access shall be granted on the principles of least privilege and segregation of duties.

7.1.2 Each individual shall have a unique account. Shared accounts shall be eliminated; where unavoidable, they shall be controlled via privileged-access management with full auditability.

### 7.2 Identity, authentication and credentials

7.2.1 Multi-factor authentication ("MFA") shall be enforced for:

- all remote access to Organisation systems;
- all access to Confidential or Restricted Data;
- all access to administrative or privileged accounts;
- all access to cloud-administration consoles;
- all access to source-code repositories and CI/CD pipelines.

7.2.2 Password and pass-phrase standard:

- minimum [PASSWORD_MIN_LENGTH: 14 characters] for user accounts; 16 characters or a pass-phrase for privileged accounts;
- screening against known breached-credential lists at the point of set or change;
- no mandatory periodic rotation in the absence of a compromise indicator (aligned with current National Cyber Security Centre and NIST guidance) [verify against the Organisation's chosen guidance source];
- credential change on suspicion of compromise.

7.2.3 Password managers approved by [IT_LEAD_ROLE] shall be used; credentials shall not be shared, written down in plaintext, or stored in unencrypted files.

7.2.4 Single sign-on ("SSO") shall be used where supported by the asset.

### 7.3 Privileged access

7.3.1 Privileged access (administrator, root, schema-owner, key-management roles) shall be:

- restricted to named role-holders with a documented business need;
- separate from each role-holder's standard user account;
- subject to MFA;
- session-recorded where the privileged-access management tool supports it;
- reviewed by the [ISMS_MANAGER_ROLE] at intervals not exceeding 6 months.

### 7.4 Joiner, mover, leaver

7.4.1 New accounts shall be provisioned on a least-privilege basis using a role-based access-control template.

7.4.2 Account changes triggered by a role change shall be processed within [MOVER_SLA_DAYS — e.g. 5] working days of the change.

7.4.3 Leaver accounts shall be disabled on the leaver date (or earlier where agreed for off-boarding) and deleted after the retention period required for audit and litigation purposes.

### 7.5 Access review

7.5.1 User access reviews shall be conducted at intervals not exceeding 6 months. Privileged access shall be reviewed at intervals not exceeding 3 months.

7.5.2 Exceptions shall be logged with an expiry date and a documented rationale.

---

## 8. Cryptography and key management

### 8.1 Standards

8.1.1 Data at rest holding Confidential or Restricted Data shall be encrypted with **AES-256** or a stronger algorithm.

8.1.2 Data in transit shall be protected with **TLS 1.3** (TLS 1.2 acceptable only where a counterparty system does not support 1.3 and the cipher suite is restricted to current secure suites).

8.1.3 Email containing Confidential or Restricted Data sent outside the Organisation shall be transmitted via S/MIME, opportunistic TLS with MTA-STS, or a secure file-share alternative. Plain SMTP is not acceptable.

8.1.4 Disk encryption (BitLocker, FileVault, LUKS) shall be enabled on all endpoints, including BYOD where the device accesses Confidential or Restricted Data.

### 8.2 Key management

8.2.1 Cryptographic keys shall be generated, stored, rotated and destroyed using a hardware security module ("HSM") or an equivalent cloud key-management service approved by [IT_LEAD_ROLE].

8.2.2 Key roles shall be segregated: the holder of a key shall not also be the approver of its use for production data.

8.2.3 Key rotation: at intervals not exceeding 12 months for data-encryption keys and 24 months for root keys, and immediately on suspected compromise.

8.2.4 Hashing of passwords and other secrets shall use a current memory-hard function (Argon2id preferred, or bcrypt or scrypt where Argon2id is not supported by the platform).

8.2.5 Legacy hash and cipher algorithms (MD5, SHA-1, DES, RC4) shall not be used for any new system. Legacy systems still relying on them shall be inventoried and migrated according to a documented plan.

---

## 9. Physical and environmental security

### 9.1 Premises

9.1.1 Premises housing Confidential or Restricted Data shall:

- be physically secured with controlled access (badge, key, or supervised reception);
- have access logs retained for not less than 12 months;
- have visitor management with sign-in and escort requirements;
- have CCTV at perimeter and points of access, operated in accordance with the CCTV Policy and the Data Protection Commission's guidance.

### 9.2 Server rooms and on-premises data facilities

9.2.1 Server rooms shall have:

- access restricted to named individuals;
- separate environmental controls (cooling, fire suppression, leak detection);
- uninterruptible power supply ("UPS") and backup power;
- a tested manual and automatic shutdown procedure.

### 9.3 Clean desk and clear screen

9.3.1 Confidential and Restricted Data shall not be left visible on desks, printers, screens or whiteboards when unattended.

9.3.2 Screens shall lock automatically after [SCREEN_LOCK_TIMEOUT_MINUTES — e.g. 10] minutes of inactivity, and manually whenever the workstation is left unattended.

9.3.3 Printing of Confidential or Restricted Data shall use secure-print release at the printer.

---

## 10. Equipment management

10.1 Endpoint baseline: all Organisation laptops, desktops, mobile phones and tablets shall be:

- enrolled in the Organisation's mobile device management ("MDM") or unified endpoint management ("UEM") system;
- configured with disk encryption (see section 8.1.4);
- protected by endpoint detection and response ("EDR") with central reporting;
- patched in line with the patching standard (see section 12.2);
- registered in the asset inventory.

10.2 Mobile devices and removable media — see section 11.

10.3 Decommissioning and disposal:

- data-bearing devices shall be securely wiped (NIST SP 800-88 *Clear* or *Purge* level, or vendor-equivalent) before redeployment;
- end-of-life devices shall be destroyed by a certified destruction service, with a destruction certificate retained for not less than 7 years;
- paper records containing Confidential or Restricted Data shall be cross-cut shredded or destroyed by a certified service.

---

## 11. Mobile, remote working and BYOD

### 11.1 Mobile devices

11.1.1 Mobile devices accessing Organisation systems shall be enrolled in MDM, encrypted, screen-locked with biometric or PIN, set to automatic OS update, and configured for remote wipe.

### 11.2 Remote working

11.2.1 Remote access to Organisation systems shall use:

- the Organisation's approved VPN, zero-trust network access ("ZTNA") or remote-desktop gateway;
- MFA;
- a managed or compliance-checked endpoint.

11.2.2 Remote workers shall ensure home and other off-site networks use **WPA3** wireless encryption, or **WPA2-AES** where WPA3 is not available, on a router with vendor-supported firmware. Open or WEP-secured Wi-Fi shall not be used.

### 11.3 BYOD

11.3.1 Personal devices used to access Organisation Confidential or Restricted Data shall:

- be enrolled in the Organisation's MDM with a managed work container;
- enforce remote wipe of the work container on departure, loss, theft or compromise;
- not store Confidential or Restricted Data outside the managed container.

11.3.2 BYOD users shall sign the BYOD acknowledgement [client to confirm whether a separate BYOD agreement is in place; if not, this Policy and the Acceptable Use Policy form the basis].

---

## 12. Software, system controls and development

### 12.1 Approved software

Only software supplied or approved by [IT_LEAD_ROLE] may be installed on Organisation systems. The Approved Software List shall be maintained centrally and reviewed at intervals not exceeding 6 months.

### 12.2 Patching and vulnerability management

| Severity | Maximum time to patch |
|---|---|
| Critical (CVSS 9.0–10.0) or actively exploited | 7 days |
| High (CVSS 7.0–8.9) | 30 days |
| Medium (CVSS 4.0–6.9) | 90 days |
| Low (CVSS 0.1–3.9) | At next routine cycle |

Exceptions shall be approved by [ISMS_MANAGER_ROLE] with a documented compensating control.

### 12.3 Change management

12.3.1 Changes to production systems shall be subject to a change-management process covering risk assessment, security review, approval, implementation, testing and rollback.

12.3.2 Emergency changes shall be retrospectively reviewed within 5 working days.

### 12.4 Secure development

Where the Organisation develops software:

- security shall be embedded in the development lifecycle (threat modelling, secure-coding standards, peer review);
- dependencies shall be tracked through a software bill of materials and scanned for known vulnerabilities;
- secrets shall not be committed to source-code repositories — secret scanning shall be enabled;
- pre-production environments shall not contain production data unless it is anonymised or pseudonymised in accordance with GDPR Art. 32(1)(a).

### 12.5 Anti-malware and email security

Endpoints shall run an EDR product configured for real-time scanning. Mail gateways shall apply anti-malware, anti-phishing, DMARC/DKIM/SPF enforcement, and attachment sandboxing.

---

## 13. Network and communications security

### 13.1 Network architecture

13.1.1 The Organisation's network shall be segmented so that:

- Restricted Data systems are isolated from general user networks;
- payment-card-environment systems (where applicable) are isolated to support PCI-DSS scope;
- guest Wi-Fi is isolated from the Organisation's internal network;
- administrative access paths are separated from user paths.

13.1.2 Firewalls shall be configured on a deny-by-default basis with documented rule sets, reviewed at intervals not exceeding 6 months.

### 13.2 Wireless

Internal wireless networks shall use **WPA3-Enterprise** with 802.1X authentication, or **WPA3-Personal** where Enterprise is not feasible. WPA2 is acceptable as a fallback only on equipment that does not yet support WPA3, with a documented migration plan.

### 13.3 Communications encryption

13.3.1 All web-facing services shall enforce TLS 1.3 (TLS 1.2 only where required for compatibility; SSL and TLS 1.0/1.1 disabled).

13.3.2 HSTS, secure cookie flags, and Content Security Policy headers shall be applied to web applications under the Organisation's control.

### 13.4 Remote and third-party connectivity

Vendor and integration connectivity shall be authenticated, encrypted, rate-limited, and logged. Direct database access from third-party networks is not permitted.

---

## 14. Logging and monitoring

### 14.1 Logging baseline

The Organisation shall collect logs from:

- authentication and identity systems (success, failure, MFA challenge, password reset);
- privileged-access actions;
- key business applications (creation, modification, deletion of records containing Personal Data);
- file-share access to Confidential and Restricted Data;
- network perimeter (firewall, VPN, web gateway, DNS);
- endpoint EDR;
- cloud-administration consoles;
- AI Tool inference logs where the AI Tool is high-risk under the AI Act (see section 18).

### 14.2 Retention

Security logs shall be retained for not less than **12 months** in actively searchable storage. Logs supporting incident investigation may be moved to cold/archive storage at 12 months and retained for a further [COLD_STORAGE_RETENTION_MONTHS — minimum 6, e.g. 6-24] months. Where sectoral retention (e.g. PCI-DSS, NIS2) requires longer retention, the longer rule applies.

### 14.3 Monitoring

14.3.1 Logs shall be aggregated into a central log management or SIEM platform.

14.3.2 Detection rules shall be tuned for the Organisation's most likely threat scenarios — credential abuse, business-email compromise, data exfiltration, ransomware precursors, unusual privileged activity.

14.3.3 Alerts shall be triaged within [ALERT_TRIAGE_SLA_MINUTES — e.g. 60 minutes during business hours; 4 hours out of hours] of being raised.

14.3.4 Log integrity shall be protected — tamper-evident storage, restricted write access, time synchronised to a trusted source.

---

## 15. Backup and recovery

### 15.1 Backup standard

The Organisation shall apply the **3-2-1 rule**: at least three copies of important data, on two different media types, with at least one copy off-site or in a logically separated cloud region.

15.1.1 Backups of Confidential and Restricted Data shall be encrypted using AES-256 with keys held separately from the backup media.

15.1.2 At least one backup copy shall be **immutable or air-gapped** for resilience against ransomware.

### 15.2 Testing

Restore tests shall be conducted at intervals not exceeding 6 months and after any material backup-system change. Results shall be recorded in the test register held by [IT_LEAD_ROLE].

### 15.3 Recovery objectives

| System tier | Recovery Time Objective (RTO) | Recovery Point Objective (RPO) |
|---|---|---|
| Tier 1 — critical [client to define] | [RTO_TIER1] | [RPO_TIER1] |
| Tier 2 — important | [RTO_TIER2] | [RPO_TIER2] |
| Tier 3 — standard | [RTO_TIER3] | [RPO_TIER3] |

### 15.4 Business continuity and disaster recovery

A Business Continuity Plan and IT Disaster Recovery Plan shall be maintained by [BCP_OWNER_ROLE] and exercised at least annually.

---

## 16. Incident response

### 16.1 Cross-reference

This section operates alongside the Breach Response Plan, which governs the detailed playbook. Where any conflict arises between this section and the Breach Response Plan, the latter prevails for operational steps.

### 16.2 Detection and reporting

16.2.1 All personnel shall report suspected Information Security Incidents to [INCIDENT_REPORTING_CONTACT] without undue delay and in any event within 24 hours of becoming aware.

16.2.2 The incident response team — chaired by [IR_LEAD_ROLE] — shall convene on receipt of any Medium, High or Severe rated incident.

### 16.3 GDPR Art. 33 and Art. 34 obligations

16.3.1 Where the incident is a Personal Data Breach within GDPR Art. 4(12), the [DPO_ROLE] shall conduct the risk assessment using the Data Protection Commission's Low / Medium / High / Severe rating.

16.3.2 Where the risk to the rights and freedoms of natural persons is not unlikely, the [DPO_ROLE] shall notify the Data Protection Commission **within 72 hours of the Organisation becoming aware** (GDPR Art. 33(1)) via the breach reporting form at forms.dataprotection.ie/report-a-breach-of-personal-data.

16.3.3 Where the breach is likely to result in a high risk to data subjects, communication to those data subjects shall be made without undue delay in clear and plain language (GDPR Art. 34).

16.3.4 An internal register of all Personal Data Breaches, including those not notified, shall be maintained in accordance with GDPR Art. 33(5).

### 16.4 Sectoral notifications

Where the incident also triggers a notification obligation under NIS2 / the Cyber Security Act 2024 `[verify exact transposition reference]`, PCI-DSS card-brand notification, Central Bank operational-incident reporting, or AI Act Art. 26(5) serious-incident reporting, those obligations shall be discharged in parallel and the parallel paths recorded in the incident file.

### 16.5 Post-incident review

A post-incident review shall be completed for every Medium, High or Severe incident within [POST_INCIDENT_REVIEW_DAYS — e.g. 30] calendar days, with lessons-learned tracked through to closure on the risk register.

### 16.6 Testing

Tabletop incident-response exercises shall be conducted at least annually. Major exercise findings shall feed into the risk register and into the Breach Response Plan.

---

## 17. Third-party and supplier security

### 17.1 Supplier risk management

17.1.1 Before engaging any supplier that will access, process, store or transmit Confidential or Restricted Data, [PROCUREMENT_ROLE] and [ISMS_MANAGER_ROLE] shall conduct a supplier risk assessment. The depth of assessment shall be proportionate to the data classification and the criticality of the service.

17.1.2 Supplier due diligence shall include, as proportionate: certifications held (ISO 27001, SOC 2), security questionnaire, evidence of recent penetration testing, breach history, location of processing, and sub-processor chain.

### 17.2 Contracts

17.2.1 Suppliers processing Personal Data on the Organisation's behalf shall be bound by a Data Processing Agreement compliant with GDPR Art. 28, signed before any Personal Data is shared.

17.2.2 Contracts shall include, as proportionate: security obligations consistent with this Policy, breach notification obligations to the Organisation (typically 24-48 hours from supplier awareness), audit rights, sub-processor flow-down, return / deletion on termination, and a commitment to support the Organisation's data-subject-rights handling.

### 17.3 Ongoing oversight

Suppliers handling Restricted Data shall be subject to a review at intervals not exceeding 12 months. Suppliers handling Confidential Data at intervals not exceeding 24 months. Suppliers in either tier shall be reassessed promptly on any material change (acquisition, security incident, change of sub-processor).

---

## 18. AI deployment hardening

This section applies where the Organisation deploys, integrates, or otherwise uses any AI Tool (as defined in the Acceptable Use Policy) involving Organisation data, customer data or workforce data. It complements the rules on AI use in the Acceptable Use Policy section 11.

### 18.1 AI inventory and classification

18.1.1 [AI_GOVERNANCE_ROLE] shall maintain an AI inventory listing every AI Tool in use, the provider, the data fed in, the output, the human-oversight owner, and the classification under the AI Act (prohibited / high-risk / limited-risk / minimal).

18.1.2 The inventory shall record the most recent risk assessment, the related DPIA (GDPR Art. 35), and where applicable the FRIA (AI Act Art. 27).

### 18.2 Account scope and tenancy

18.2.1 The Organisation shall use enterprise- or business-tier accounts for any AI Tool processing Confidential or Restricted Data. Consumer-tier accounts and personal accounts are not permitted (see Acceptable Use Policy section 11.2).

18.2.2 Where the AI Tool offers data residency in the EEA, EEA residency shall be selected.

18.2.3 Single sign-on shall be configured where supported.

### 18.3 Identity and access management

18.3.1 Access to AI administrative consoles shall be limited to named role-holders, subject to MFA and to the privileged-access controls in section 7.3.

18.3.2 API keys and service-account credentials for AI services shall be stored in the Organisation's approved secret manager, rotated at intervals not exceeding 12 months, and revoked promptly on personnel change or suspected compromise.

### 18.4 Network egress

18.4.1 AI Tool endpoints shall be reached over TLS 1.3 connections.

18.4.2 Where feasible, AI Tool traffic shall be routed through the Organisation's web security gateway, with data-loss-prevention rules applied to outbound payloads carrying Confidential or Restricted Data.

18.4.3 Direct egress from non-managed endpoints to AI Tool APIs shall be controlled where the Organisation operates an internal AI proxy or gateway.

### 18.5 Encryption

18.5.1 AI Tool traffic shall be encrypted in transit (TLS 1.3) and any persisted prompt, output or training data shall be encrypted at rest (AES-256).

18.5.2 Where the AI Tool provider supports customer-managed keys, the Organisation shall use them for Confidential and Restricted Data.

### 18.6 Provider scope

18.6.1 The Organisation shall obtain and retain the provider's downstream documentation under AI Act Art. 13 / Art. 53(1)(b) where applicable, including the intended purpose, capabilities, limitations, training-data summary, and instructions for use.

18.6.2 Contracts with AI providers shall expressly state whether the Organisation's data may be used by the provider for training or fine-tuning. The default shall be **no training use** unless expressly authorised.

18.6.3 Sub-processor chain (model provider, fine-tuning processor, infrastructure provider) shall be identified in the Art. 28 GDPR Data Processing Agreement.

### 18.7 Inference logging

18.7.1 For AI Tools classified as high-risk under the AI Act, automatically generated logs shall be retained for at least **6 months** in accordance with AI Act Art. 26(6), aligned with the wider logging standard in section 14.

18.7.2 Where the AI Tool produces an output that supports a decision producing legal or similarly significant effects on a natural person, the log shall include sufficient information to support the right to explanation under GDPR Art. 22 and AI Act Art. 86.

### 18.8 Human oversight

18.8.1 Each high-risk AI Tool shall have a named human-oversight owner with the competence, training and authority to monitor its operation and intervene where necessary (AI Act Art. 26(2)).

18.8.2 The human-oversight owner shall complete the high-risk AI module of the AI literacy programme (AI Act Art. 4).

### 18.9 Prohibited uses

18.9.1 The Organisation shall not deploy any AI Tool that performs a practice prohibited under AI Act Art. 5, including **workplace emotion recognition** (Art. 5(1)(f)). See Acceptable Use Policy section 11.5.

---

## 19. Policy framework — supporting policies and standards

| Document | Owner |
|---|---|
| Acceptable Use Policy | [AUP_OWNER_ROLE] |
| Breach Response Plan | [DPO_ROLE] |
| Data Retention Schedule | [DPO_ROLE] |
| Data Subject Rights / DSAR Procedure | [DPO_ROLE] |
| Employee Privacy Notice | [DPO_ROLE] |
| Privacy Notice | [DPO_ROLE] |
| Data Protection Complaints Procedure | [DPO_ROLE] |
| Cookie Policy | [DPO_ROLE] |
| CCTV Policy | [FACILITIES_LEAD_ROLE] |
| Encryption Standard | [IT_LEAD_ROLE] |
| Mobile and BYOD Standard | [IT_LEAD_ROLE] |
| Backup and Recovery Standard | [IT_LEAD_ROLE] |
| Patching and Vulnerability Standard | [IT_LEAD_ROLE] |
| Access Control Standard | [IT_LEAD_ROLE] |
| Approved AI Tools List | [AI_GOVERNANCE_ROLE] |
| Data Processing Agreement (template) | [LEGAL_ROLE] |

---

## 20. Training and awareness

All personnel shall complete:

- Security awareness training on joining and annually thereafter;
- AI literacy training proportionate to role (AI Act Art. 4) — see Acceptable Use Policy section 12;
- Role-specific training for incident responders, system administrators, AI human-oversight owners, and the DPO function.

Training completion shall be tracked by [TRAINING_OWNER_ROLE]. Training records shall be retained for the duration of employment plus the audit retention period in the Data Retention Schedule.

---

## 21. Compliance

### 21.1 Legal and regulatory

The Organisation shall comply with applicable legal and regulatory obligations including:

- Regulation (EU) 2016/679 (GDPR);
- Data Protection Act 2018 (No. 7 of 2018);
- European Communities (Electronic Communications Networks and Services) (Privacy and Electronic Communications) Regulations 2011, S.I. No. 336 of 2011 (the "ePrivacy Regulations 2011");
- Regulation (EU) 2024/1689 (the AI Act);
- [SECTORAL_LEGISLATION — e.g. Cyber Security Act 2024 / NIS2 transposition where in scope; Central Bank operational resilience expectations; PCI-DSS where payment cards are processed].

### 21.2 Internal audit

The [INTERNAL_AUDIT_ROLE] (or, where outsourced, the appointed audit provider) shall include information security within its rolling audit programme, with a substantive review at intervals not exceeding 24 months.

### 21.3 Independent assurance

Where the Organisation pursues or maintains external certification (ISO/IEC 27001:2022, SOC 2 Type II, Cyber Essentials Plus), the audit cycle of the relevant scheme governs.

---

## 22. Review cycle and version control

22.1 This Policy shall be reviewed by [ISMS_MANAGER_ROLE] at intervals not exceeding 12 months, and additionally upon any material change to the IT estate, the AI inventory, the regulatory perimeter, or the Organisation's risk profile.

22.2 Material changes shall be approved by [APPROVER_ROLE].

| Version | Date | Author | Reviewer | Approver | Summary of change |
|---|---|---|---|---|---|
| [VERSION] | [EFFECTIVE_DATE_DDMMYYYY] | [AUTHOR_ROLE] | [REVIEWER_ROLE] | [APPROVER_ROLE] | Initial issue |

---

## Annex A — Mapping to ISO/IEC 27001:2022 Annex A controls

The mapping below is indicative. It supports gap analysis and is not a statement of certification. The Organisation [HOLDS / DOES NOT HOLD / IS PURSUING] external ISO/IEC 27001:2022 certification [client to confirm].

| ISO/IEC 27001:2022 Annex A theme | Policy section(s) |
|---|---|
| Organisational controls (A.5) | 1, 3, 4, 17, 19, 21 |
| People controls (A.6) | 5, 20, Acceptable Use Policy |
| Physical controls (A.7) | 9, 10 |
| Technological controls (A.8) | 7, 8, 10, 11, 12, 13, 14, 15, 16, 18 |

A more granular control-by-control mapping is maintained by [ISMS_MANAGER_ROLE] in the Statement of Applicability.

---

## Annex B — Administrator Annex (technical controls and admin-only procedures)

This Annex consolidates the technical controls and admin-only operational procedures referenced in the body of the Policy. It is intended for the IT, security and AI governance functions. Non-technical staff need not engage with this Annex in their day-to-day work, save where directed.

### B.1 Cryptographic baseline

| Control area | Standard |
|---|---|
| Symmetric encryption | AES-256 (GCM mode preferred) |
| Asymmetric encryption | RSA 3072+, ECDSA P-256+, Ed25519 |
| Hashing (general) | SHA-256 / SHA-384 / SHA-512 |
| Hashing (passwords) | Argon2id (preferred); bcrypt or scrypt acceptable |
| TLS | TLS 1.3 (TLS 1.2 only as fallback with current cipher suites) |
| Wireless | WPA3-Enterprise (preferred), WPA3-Personal, WPA2-AES as legacy fallback only |
| Key store | HSM or approved cloud KMS |
| Key rotation | Data keys ≤12 months; root keys ≤24 months; on compromise: immediate |

### B.2 Patching and vulnerability service levels

See section 12.2.

### B.3 Logging baseline

| Log source | Minimum retention (active) | Cold/archive |
|---|---|---|
| Authentication and identity | 12 months | + [COLD_STORAGE_RETENTION_MONTHS] |
| Privileged access | 12 months | + [COLD_STORAGE_RETENTION_MONTHS] |
| Business applications (CRUD on Personal Data) | 12 months | + [COLD_STORAGE_RETENTION_MONTHS] |
| Network perimeter | 12 months | + [COLD_STORAGE_RETENTION_MONTHS] |
| Endpoint EDR | 12 months | + [COLD_STORAGE_RETENTION_MONTHS] |
| AI inference (high-risk systems) | At least 6 months (AI Act Art. 26(6)); 12 months recommended | + [COLD_STORAGE_RETENTION_MONTHS] |

### B.4 Backup and recovery operational rules

- 3-2-1 backup rule (section 15).
- Encrypted at rest (AES-256) with keys held separately.
- At least one immutable or air-gapped copy.
- Restore tests at intervals not exceeding 6 months.

### B.5 Joiner-mover-leaver runbook

Maintained jointly by [HR_LEAD_ROLE] and [IT_LEAD_ROLE]; reviewed annually.

### B.6 AI deployment hardening checklist

For every new AI Tool deployment, the [AI_GOVERNANCE_ROLE] shall complete:

1. AI Act classification (prohibited / high-risk / limited-risk / minimal).
2. GDPR Art. 35 DPIA (combined with AI Act Art. 27 FRIA where applicable).
3. Enterprise tenancy and EEA data residency confirmation.
4. SSO, MFA and IAM configuration sign-off.
5. Network egress and DLP rule configuration.
6. Encryption settings, including customer-managed keys where supported.
7. Provider Art. 13 documentation collected.
8. Art. 28 GDPR Data Processing Agreement signed; sub-processor list confirmed; training-use position recorded.
9. Inference logging configured to at least 6 months retention.
10. Human-oversight owner named; competence and training confirmed.
11. Worker information notice issued under AI Act Art. 26(7) where the system is deployed in the workplace.
12. AAITL entry created and approved.

### B.7 Annual / periodic operational calendar

| Activity | Cadence |
|---|---|
| Strategic risk review | Annual |
| Penetration test | Annual + on material change |
| Vulnerability scan (external) | Monthly |
| Vulnerability scan (internal) | Quarterly |
| Phishing simulation | Six-monthly |
| Backup restore test | Six-monthly |
| Privileged-access review | Three-monthly |
| User-access review | Six-monthly |
| Firewall rule-set review | Six-monthly |
| Approved Software List review | Six-monthly |
| Supplier review (Restricted) | Annual |
| Supplier review (Confidential) | Two-yearly |
| Incident-response tabletop | Annual |
| ISMS roles roster review | Annual |
| Policy framework review | Annual |
| ISO/IEC 27001 self-assessment | Annual |
| Training refresh (security + AI literacy) | Annual |
