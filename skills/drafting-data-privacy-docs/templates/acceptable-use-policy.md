# Acceptable Use Policy

| | |
|---|---|
| **Document type** | Internal Policy |
| **Owner (role)** | [POLICY_OWNER_ROLE — e.g. IT Director / Head of Information Security] |
| **Approver** | [APPROVER_ROLE — e.g. Chief Executive] |
| **Version** | [VERSION — e.g. 1.0.0] |
| **Effective date** | [EFFECTIVE_DATE_DDMMYYYY] |
| **Last reviewed** | [LAST_REVIEWED_DDMMYYYY] |
| **Next review** | [NEXT_REVIEW_DDMMYYYY] |
| **Classification** | Internal |
| **Distribution** | All workforce members, contractors, and other authorised users of [ORGANISATION_NAME] systems |

---

> **Edit warning.** This document is provided as an illustrative starting point and does not constitute legal advice. Before publication or operational use, it should be reviewed against the controller's actual processing activities, supplier contracts, and any sector-specific rules, and signed off by the Data Protection Officer (if appointed) or by a qualified data-protection adviser. Any item flagged in square brackets in this document — for example `[UNCERTAIN — verify]`, `[client to confirm]`, or `[verify with lawyer]` — must be resolved before the document is finalised.

---

## 1. Purpose, scope and definitions

### 1.1 Purpose

This Acceptable Use Policy (the "Policy") sets out the obligations of all users of [ORGANISATION_NAME] (the "Organisation") information technology systems, networks, devices, data and artificial intelligence ("AI") tools. The Policy supports the Organisation's discharge of its security obligations under GDPR Art. 32 and its accountability obligation under GDPR Art. 24, and it operationalises the AI literacy obligation under Article 4 of Regulation (EU) 2024/1689 (the "AI Act"), which has been in force since 02/02/2025.

### 1.2 Scope

The Policy applies to:

- All employees, officers, contractors, agency workers, interns, volunteers and other persons authorised to access the Organisation's systems or data (each a "User").
- All Organisation-owned devices and all personally owned devices used to access Organisation systems or data ("BYOD").
- All Organisation networks, applications, cloud services, email accounts, telephony, removable media and AI tools.
- All data processed using the above, regardless of classification.

### 1.3 Definitions

The capitalised terms in this Policy carry the meaning given below.

- **AI Tool** — any software, service or system that uses machine-learning, generative-AI, or other artificial-intelligence techniques, whether supplied by the Organisation, by a third-party provider, or accessed through a public website.
- **Personal Data** — has the meaning given in GDPR Art. 4(1).
- **Restricted Data**, **Confidential Data**, **Internal Data**, **Public Data** — the four classification tiers defined in the Information Security Policy (the "ISP"), section 6.
- **System** — any IT system, application, service or device in scope under section 1.2.
- **User** — see section 1.2.

---

## 2. User responsibilities

2.1 Every User shall read this Policy on first access to the Organisation's Systems and acknowledge it at intervals not exceeding 12 months thereafter.

2.2 Every User shall comply with this Policy at all times when accessing Systems or handling Organisation Data, whether on-site, off-site, on Organisation-owned equipment, or on personal equipment.

2.3 Every User shall report suspected security incidents, breaches of this Policy, or weaknesses in controls to [INCIDENT_REPORTING_CONTACT — e.g. it-helpdesk@[domain]] without undue delay and in any event within 24 hours of becoming aware. Incidents involving Personal Data are also governed by the Breach Response Plan and the timelines in GDPR Art. 33.

2.4 Every User shall complete the AI literacy training required under section 12 before using any AI Tool on behalf of the Organisation.

---

## 3. Acceptable use of IT systems

3.1 Systems shall be used for legitimate Organisation purposes. Limited personal use is permitted in line with section 4.

3.2 Users shall access only the Systems and Data they are authorised to access.

3.3 Users shall not attempt to bypass, disable or interfere with any security control, monitoring tool, or technical configuration of any System.

3.4 Users shall not connect any unauthorised device, removable media, or network to any System without prior approval from [IT_APPROVAL_ROLE].

---

## 4. Personal use

4.1 Limited personal use of the Organisation's email, telephony and internet is permitted provided it:

- does not interfere with the User's duties;
- does not consume disproportionate System resources;
- complies with sections 5, 7, 8 and 10; and
- does not expose the Organisation to legal, reputational or security risk.

4.2 Users should have no expectation of privacy in respect of any activity carried out on the Organisation's Systems, subject to section 13 (Monitoring) and the Employee Privacy Notice.

---

## 5. Prohibited use

The following uses of any System are prohibited at all times.

5.1 Accessing, storing, transmitting, downloading or distributing material that is unlawful, obscene, defamatory, discriminatory, harassing, threatening, or that infringes intellectual-property rights.

5.2 Using Systems to carry out, attempt or assist in any offence, including under the Criminal Damage Act 1991 (as amended), the Criminal Justice (Offences Relating to Information Systems) Act 2017, the Communications (Retention of Data) Act 2011, or the Non-Fatal Offences Against the Person Act 1997 (harassment).

5.3 Bypassing copyright, software licensing terms, or paywalls.

5.4 Using Systems for personal commercial gain, gambling, day-trading, or running a private business.

5.5 Installing or using unapproved software (see section 8).

5.6 Sharing authentication credentials with any other person, including colleagues, contractors, or family members.

5.7 Sending Restricted or Confidential Data over any unencrypted channel, to any personal email account, or to any AI Tool not on the Approved AI Tools List (see section 11).

5.8 Connecting unauthorised devices or networks to Organisation infrastructure.

5.9 Disabling endpoint protection, encryption, mobile-device-management profiles, or system-update mechanisms.

5.10 Using any AI Tool for any practice prohibited under AI Act Art. 5 — see section 11.5.

---

## 6. Authentication and access

6.1 Users shall authenticate using their unique account credentials and the multi-factor authentication ("MFA") method specified by the Organisation.

6.2 Passwords shall be a minimum of [PASSWORD_MIN_LENGTH: 14 characters] and shall meet the complexity, history and rotation rules set out in the ISP, section 7. Pass-phrases of at least 16 characters are preferred.

6.3 Users shall not write down, store in plain text, or share their passwords. Approved password managers shall be used.

6.4 Users shall lock screens when leaving a workstation unattended (Windows + L on Windows; Ctrl + Cmd + Q on macOS). Workstations shall be configured for automatic lock after [SCREEN_LOCK_TIMEOUT_MINUTES — e.g. 10] minutes of inactivity.

6.5 Users shall not access Organisation Systems from public or untrusted Wi-Fi without using the Organisation's approved VPN, except where the System enforces TLS 1.2 or higher (TLS 1.3 preferred) and the User has confirmed the Wi-Fi connection is legitimate.

---

## 7. Data handling and classification

7.1 All Organisation Data shall be handled in accordance with the four-tier classification scheme set out in the ISP, section 6:

- **Public** — approved for unrestricted disclosure.
- **Internal** — for use within the Organisation; not to be disclosed externally without authorisation.
- **Confidential** — sensitive business or personal data; restricted to named recipients and authorised roles.
- **Restricted** — highly sensitive, including special-category Personal Data under GDPR Art. 9 and criminal-offence data under GDPR Art. 10. Subject to additional controls in the ISP.

7.2 Restricted and Confidential Data shall be:

- transmitted only over encrypted channels (TLS 1.2 minimum, TLS 1.3 preferred for in-transit; AES-256 minimum for at-rest);
- stored only in approved Organisation systems;
- shared only with authorised recipients on a least-privilege basis; and
- never copied to personal devices or personal storage accounts.

7.3 Users shall apply a "clean desk and clear screen" rule when handling Confidential or Restricted Data — physical documents secured at the end of each working day, screens locked when unattended, and printing only where necessary and immediately collected.

7.4 Users shall not enter any Personal Data, special-category data, criminal-offence data, source code subject to restrictive licences, or other Confidential or Restricted Data into any AI Tool unless that tool is on the Approved AI Tools List and the use is consistent with section 11.

---

## 8. Software, devices and removable media

8.1 Only software supplied or approved by [IT_APPROVAL_ROLE] may be installed on Organisation devices. The current Approved Software List is maintained at [APPROVED_SOFTWARE_LIST_LOCATION].

8.2 Browser extensions, plug-ins and mobile-application installations are subject to the same approval requirement.

8.3 Removable media (USB sticks, external drives, SD cards) shall be used only where:

- the device is encrypted to AES-256;
- the use is for a specific authorised purpose;
- the device has been issued or approved by [IT_APPROVAL_ROLE]; and
- the data on it is securely erased on completion of the purpose.

8.4 Users shall not connect any unknown removable device to any System. Found devices shall be handed to [IT_APPROVAL_ROLE].

8.5 Users shall keep operating systems, browsers and applications up to date. Automatic update mechanisms shall not be disabled.

---

## 9. Remote working, travel and BYOD

9.1 Users working remotely shall:

- use only the VPN and remote-access tools approved by [IT_APPROVAL_ROLE];
- ensure the home or remote network is secured with a WPA3 (or where unavailable, WPA2-AES) wireless password and a router firmware that is currently supported by the vendor;
- prevent visual or audible exposure of Restricted or Confidential Data to family members, household visitors, or co-working space occupants;
- store paper records securely;
- shred or securely return paper records when no longer needed.

9.2 Travel rules:

- Devices shall not be left unattended in vehicles, hotel rooms or public spaces.
- Restricted Data should not be carried on a device crossing a border outside the EEA without prior approval from [DPO_ROLE — e.g. DPO / Data Protection Lead].
- Users should be aware that some non-EEA jurisdictions may require device inspection at the border.

9.3 BYOD:

- Personal devices used to access Organisation Systems shall be enrolled in the Organisation's mobile device management ("MDM") profile.
- The MDM profile shall enforce full-device or container-level encryption, screen lock, automatic update, and remote wipe of Organisation data.
- The User consents to remote wipe of Organisation data on loss, theft, departure from the Organisation, or breach of this Policy.
- The Organisation does not access personal data on the User's personal device beyond what the MDM profile is configured to manage, save where law or this Policy requires.

---

## 10. Email, messaging and social media

10.1 Users shall:

- use Organisation email and messaging for Organisation business;
- treat all incoming emails as potentially malicious — verify unexpected attachments, links and payment-related requests through a second channel before acting;
- report suspected phishing using [PHISHING_REPORT_BUTTON_OR_ADDRESS];
- avoid auto-forwarding Organisation email to any external address.

10.2 When using social media:

- Users shall not disclose Restricted, Confidential or Internal Data;
- Users speaking publicly about Organisation matters in a professional capacity shall comply with [SOCIAL_MEDIA_POLICY_REFERENCE — e.g. "the Communications Policy section 4"]; and
- Users shall not represent personal views as those of the Organisation.

10.3 Bulk external email to data subjects shall comply with the ePrivacy Regulations 2011 (S.I. 336/2011), reg. 13 (electronic mail marketing), including the opt-in / soft opt-in rules and unsubscribe requirements.

---

## 11. AI tools — approved list, restrictions, human review

This section governs the use of AI Tools by Users on behalf of the Organisation. It supplements, and does not replace, the data-handling rules at section 7, the security controls in the ISP, and the transparency obligations in the Privacy Notice and Employee Privacy Notice.

### 11.1 Approved AI Tools List

11.1.1 Users shall use only AI Tools listed on the Approved AI Tools List ("AAITL") maintained at [APPROVED_AI_TOOLS_LIST_LOCATION] and updated by [AI_GOVERNANCE_ROLE — e.g. Head of AI Governance / IT Director and DPO jointly]. The AAITL covers three common use categories — code-completion AI tools (for example GitHub Copilot, Cursor), generative-AI for drafting documents and analysis (for example ChatGPT Enterprise, Claude for Work, Microsoft Copilot, Gemini), and AI features embedded in approved vendor products (for example Office, Adobe, Salesforce). Each use category may carry tool-specific handling notes (see 11.3.2).

11.1.2 The AAITL records, for each approved tool:

- the provider and the contracting entity;
- the data classifications the tool is approved to process;
- whether the tool is approved for use with Personal Data and on what lawful basis;
- the contract reference, including the Data Processing Agreement (Art. 28 GDPR) where Personal Data is processed;
- the date of the most recent risk assessment / Data Protection Impact Assessment (Art. 35 GDPR); and
- the named human-oversight owner where the tool is classified high-risk under the AI Act.

11.1.3 Users wishing to use a new AI Tool shall submit a request to [AI_GOVERNANCE_ROLE]. Use prior to approval and addition to the AAITL is prohibited.

### 11.2 Personal AI accounts

11.2.1 Users shall not use personal AI accounts (including personal ChatGPT, Claude, Gemini, Copilot, Mistral or any other consumer-tier account) for any Organisation work, regardless of data classification.

11.2.2 Users shall not log into Organisation accounts using personal credentials, nor link personal AI accounts to Organisation Systems.

### 11.3 Data that may be entered into AI Tools

11.3.1 The following data shall not be entered into any AI Tool without prior written approval from [AI_GOVERNANCE_ROLE]:

- Restricted Data;
- Confidential Data;
- Personal Data of customers, employees, contractors, or any other identifiable individual;
- special-category Personal Data (GDPR Art. 9) and criminal-offence data (GDPR Art. 10);
- source code subject to restrictive open-source licences or third-party confidentiality;
- third-party confidential information received under a non-disclosure agreement;
- live financial data, regulatory submissions, or unpublished commercial pricing.

11.3.2 Where an AI Tool is approved for use with Confidential or Personal Data on the AAITL, Users shall comply with any tool-specific handling notes (for example, "Enterprise tenant only — no public ChatGPT", "Data residency: EEA only", "Output requires human review before external use").

### 11.4 Human review and verification

11.4.1 Users are responsible for the accuracy of any output produced with the assistance of an AI Tool. AI Tools are known to produce plausible but incorrect output ("hallucinations"). Users shall verify factual, legal, numerical and citation content before relying on or sharing any AI-generated text.

11.4.2 AI-generated output shall not be relied on for HR decisions (recruitment shortlisting, performance assessment, promotion, disciplinary action, dismissal), credit decisions, eligibility for services, or other decisions producing legal or similarly significant effects, except where (a) the AI Tool is on the AAITL for that purpose, (b) a documented human review is conducted, and (c) the affected person has been informed in accordance with GDPR Arts. 13–14 and, where applicable, AI Act Arts. 26(7) and 26(11).

11.4.3 Where AI-generated content is to be published externally on a matter of public interest, the disclosure obligation in AI Act Art. 50(4) shall be discharged, unless the exception (substantive human review with editorial responsibility) applies. Where the Organisation publishes an AI chatbot or agent that interacts with natural persons, the disclosure obligation in AI Act Art. 50(1) shall be discharged at the point of first interaction.

### 11.5 Prohibited AI uses (AI Act Art. 5)

11.5.1 Users shall not deploy, develop, or procure any AI Tool that performs a practice prohibited under AI Act Art. 5, including but not limited to:

- harmful subliminal, manipulative or deceptive techniques (Art. 5(1)(a));
- harmful exploitation of vulnerabilities of age, disability, or socio-economic situation (Art. 5(1)(b));
- social scoring producing detrimental treatment (Art. 5(1)(c));
- prediction of criminal-offence risk based solely on profiling or personality traits (Art. 5(1)(d));
- untargeted scraping of facial images from the internet or CCTV to build facial-recognition databases (Art. 5(1)(e));
- **emotion recognition in the workplace** (Art. 5(1)(f)) — see 11.5.2; and
- biometric categorisation inferring sensitive attributes (Art. 5(1)(g)).

11.5.2 The Organisation affirmatively does not deploy any AI Tool that infers, analyses or scores the emotional state of employees, candidates, contractors or any other workforce member from voice, facial expression, micro-expression, gait, typing cadence, or other biometric or behavioural signal. This prohibition applies regardless of vendor claims about consent or anonymisation. The narrow medical and safety carve-outs in Art. 5(1)(f) are not engaged by any current or planned Organisation use case [client to confirm if a medical/safety carve-out is genuinely engaged].

### 11.6 Prompt-injection and AI-specific security awareness

11.6.1 Users shall be aware that AI Tools may be manipulated by malicious content embedded in third-party documents, emails or web pages ("prompt injection"). Where Users feed external content to an AI Tool, that content shall be from a trusted source or treated with the same scepticism as any other untrusted input.

11.6.2 Users shall not paste content from suspicious emails, unknown websites, or unexpected attachments into an AI Tool to "summarise" or "rewrite" it.

11.6.3 Suspected manipulation, jailbreaking, or other anomalous AI behaviour shall be reported to [INCIDENT_REPORTING_CONTACT].

### 11.7 Use of Organisation data for vendor training

11.7.1 No Organisation data, Personal Data or Confidential Data shall be used by an AI Tool's provider to train, fine-tune, or otherwise improve the provider's models unless this has been expressly authorised in writing by [AI_GOVERNANCE_ROLE] and the relevant Data Processing Agreement (Art. 28 GDPR).

11.7.2 Where the AAITL records a tool as "approved with training opt-out", Users shall verify the opt-out is active before use.

### 11.8 Logging and oversight

11.8.1 Where an AI Tool is classified high-risk under the AI Act (typically: AI in recruitment, performance management, task allocation, or essential services), logs of inferences and decisions shall be retained for at least 6 months in accordance with AI Act Art. 26(6), or longer where the ISP retention rule requires.

11.8.2 Each high-risk AI Tool shall have a named human-oversight owner with the competence, training and authority to monitor its operation and intervene where necessary (AI Act Art. 26(2)).

---

## 12. AI literacy and training

12.1 In accordance with AI Act Art. 4, the Organisation shall take measures to ensure a sufficient level of AI literacy for all Users who use AI Tools on its behalf. Training shall be proportionate to the User's role, the nature of the AI Tools they use, and the data and decisions involved.

12.2 The minimum training set is:

- a baseline AI awareness module for all Users with system access, covering what AI is, how the Organisation defines AI Tools, the AAITL, this Policy, and escalation routes;
- a role-specific module for Users in HR, customer service, sales, marketing, legal and any function that operates an AI Tool involving Personal Data;
- a high-risk AI module for human-oversight owners and senior managers responsible for AI procurement and deployment.

12.3 Completion of AI literacy training shall be logged centrally by [TRAINING_OWNER_ROLE — e.g. HR / People Operations]. Records shall include date, attendee, module, and version. Records shall be retained for the duration of employment plus the period specified in the Data Retention Schedule.

12.4 Refresher training shall be provided at intervals not exceeding 12 months and after any material change to the AAITL or this Policy.

---

## 13. Monitoring

13.1 The Organisation monitors use of its Systems for the purposes of:

- security (intrusion detection, malware prevention, data-loss prevention);
- ensuring compliance with this Policy;
- investigating suspected breaches of policy or law;
- supporting the discharge of statutory obligations (e.g. retention obligations under tax, AML and employment law);
- legitimate operational requirements (capacity planning, troubleshooting).

13.2 Categories of monitoring, the lawful bases relied on (typically GDPR Art. 6(1)(b) contract, Art. 6(1)(c) legal obligation, Art. 6(1)(f) legitimate interests, with Art. 9(2)(b) where special-category data is involved), retention periods and access controls are set out in the Employee Privacy Notice.

13.3 Monitoring shall be proportionate, transparent, and conducted in accordance with the Data Protection Commission's guidance on data protection in the workplace.

13.4 The Organisation does not use AI Tools to monitor workplace emotional state — see section 11.5.2.

---

## 14. Reporting incidents and security events

14.1 Users shall report the following to [INCIDENT_REPORTING_CONTACT] without undue delay, and in any event within 24 hours of becoming aware:

- suspected personal data breaches (GDPR Art. 4(12));
- suspected security incidents (malware, unauthorised access, lost or stolen devices);
- suspected social engineering, phishing, vishing or smishing;
- suspected misuse of AI Tools, including outputs that may breach AI Act Art. 5;
- physical security events (tailgating, lost passes, found documents);
- any other event the User reasonably believes could compromise the security, confidentiality, integrity or availability of Organisation data or Systems.

14.2 The Organisation's Breach Response Plan governs the assessment, containment, notification (including the 72-hour clock under GDPR Art. 33), and post-incident review of personal data breaches. AI Act Art. 26(5) serious-incident reporting to the relevant market surveillance authority is the responsibility of [AI_GOVERNANCE_ROLE].

14.3 Users shall not investigate, contain or remediate an incident themselves except as directed by [INCIDENT_REPORTING_CONTACT].

---

## 15. Breaches of this Policy and disciplinary consequences

15.1 Breach of this Policy may result in disciplinary action up to and including dismissal, in accordance with [DISCIPLINARY_POLICY_REFERENCE — e.g. the Disciplinary Procedure at section X of the Employee Handbook].

15.2 For contractors, agency workers and other non-employee Users, breach may result in termination of the engagement.

15.3 Breaches that involve potential criminal conduct may be reported to An Garda Síochána or other competent authority.

15.4 The Organisation may suspend a User's access to Systems pending investigation of a suspected breach.

---

## 16. Roles and responsibilities

| Role | Responsibility |
|---|---|
| [POLICY_OWNER_ROLE] | Owns this Policy. Reviews annually. Approves changes. |
| [IT_APPROVAL_ROLE] | Maintains the Approved Software List. Approves device, network and removable-media exceptions. Operates monitoring tools. |
| [AI_GOVERNANCE_ROLE] | Maintains the Approved AI Tools List. Approves new AI Tools. Operates the AI risk-assessment process. Reports serious AI incidents under AI Act Art. 26(5). |
| [DPO_ROLE] | Advises on GDPR-related aspects of monitoring, AI deployments, and personal-data handling. Acts as contact point for the Data Protection Commission. |
| [HR_ROLE] | Owns AI literacy training records. Runs the disciplinary procedure where Policy breach is found. |
| [TRAINING_OWNER_ROLE] | Designs and delivers AI literacy training. Maintains training records. |
| All Users | Comply with this Policy. Complete required training. Report incidents. |

---

## 17. Related documents

This Policy operates as part of a wider policy framework. Users shall also be familiar with:

- the Information Security Policy;
- the Employee Privacy Notice;
- the Breach Response Plan;
- the Data Retention Schedule;
- the Data Protection Complaints Procedure;
- the Approved AI Tools List;
- [ADDITIONAL_RELATED_DOCUMENTS — e.g. Disciplinary Procedure, Communications Policy, Travel Policy].

---

## 18. Review cycle and version control

18.1 This Policy shall be reviewed at intervals not exceeding 12 months, and additionally on any material change to:

- the IT estate (new core platforms, network architecture, identity provider);
- the AI Tool inventory;
- the regulatory landscape (notably AI Act phased applicability — see section 11);
- the Organisation's risk profile.

18.2 Version control:

| Version | Date | Author | Reviewer | Summary of change |
|---|---|---|---|---|
| [VERSION] | [EFFECTIVE_DATE_DDMMYYYY] | [AUTHOR_ROLE] | [REVIEWER_ROLE] | Initial issue |

---

## Acknowledgement

I confirm that I have read and understood this Acceptable Use Policy and agree to comply with it.

| | |
|---|---|
| **Name** | [USER_NAME] |
| **Role** | [USER_ROLE] |
| **Date** | [ACKNOWLEDGEMENT_DATE_DDMMYYYY] |
| **Signature** | [USER_SIGNATURE] |
