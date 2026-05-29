# EU AI Act — Research Notes for Skill Drafting

**Subject:** Regulation (EU) 2024/1689 (the "AI Act").
**Scope:** Compliance picture for a typical Irish / UK SME that **uses** AI tools (LLM-based products, automated decision-making). Provider/developer obligations flagged but not the focus.
**Audience for these notes:** a non-lawyer building a Claude skill to draft data-privacy and AI-related documents.
**As at:** 27 May 2026.
**Status:** background research. Not legal advice. Flag any `[UNCERTAIN — verify]` items before drafting client-facing text.

---

## 1. The four risk tiers

The Commission and the published Act both confirm a four-tier risk-based architecture (Commission AI Act page, May 2026; FLI High-Level Summary, Feb 2024).

| Tier | What it covers | Where in the Act | Effect |
|------|---------------|------------------|--------|
| Unacceptable risk | 8 prohibited practices | Art. 5 (Chapter II) | Banned outright. In force from 2 February 2025. |
| High risk | Annex I product-safety AI + Annex III use-case AI | Arts. 6–49 (Chapter III) | Heavy obligations on providers; meaningful obligations on deployers. Phased: most rules apply from 2 August 2026; embedded-in-products rules extended to 2 August 2028 by the "AI Omnibus" simplification adopted 19 November 2025 / political agreement 7 May 2026 (Commission). Certain Annex III areas now from 2 December 2027. |
| Limited risk (transparency) | Chatbots, generative AI output, deepfakes, emotion recognition, biometric categorisation | Art. 50 (Chapter IV) | Disclosure / labelling. Applies from 2 August 2026. |
| Minimal / no risk | Everything else (spam filters, AI-enabled games, etc.) | Not regulated by the Act | No specific obligations under the Act. |

> Sources: [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [FLI High-Level Summary](https://artificialintelligenceact.eu/high-level-summary/).

The Commission's published pyramid graphic gives the same four tiers in the same order ([Commission, AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)).

---

## 2. Prohibited AI practices (Article 5)

Eight categories are banned. In force since **2 February 2025** (Art. 113(a)). The Commission has issued Guidelines on Prohibited AI Practices to support application.

The eight practices (Commission summary, May 2026; corroborated by FLI summary citing Art. 5):

1. Harmful subliminal, manipulative or deceptive techniques that distort behaviour and cause significant harm.
2. Harmful exploitation of vulnerabilities (age, disability, socio-economic).
3. Social scoring by public or private actors that causes detrimental treatment.
4. Predicting an individual's risk of committing a criminal offence based solely on profiling or personality traits (some narrow exceptions).
5. Untargeted scraping of facial images from the internet or CCTV to build / expand facial recognition databases.
6. **Emotion recognition in workplaces and educational institutions** (except medical or safety reasons). Directly relevant to HR-deployer use cases.
7. Biometric categorisation inferring sensitive attributes (race, political opinions, trade-union membership, religion / philosophy, sex life, sexual orientation).
8. "Real-time" remote biometric identification (RBI) in public spaces for law enforcement (very narrow exceptions; judicial authorisation required).

**Additional prohibition added by the AI Omnibus (political agreement 7 May 2026):** non-consensual sexually explicit / intimate AI-generated content ("nudification" apps) and AI-generated CSAM ([Commission, 7 May 2026](https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens)). `[UNCERTAIN — verify exact final text once the amending Regulation is published; political agreement reached but formal adoption needs confirmation.]`

**SME action:** screen any AI use case against this list **before** anything else. Workplace emotion-detection (e.g. AI scoring sales calls for "stress" or "engagement") and education-setting emotion-detection are already unlawful.

> Sources: [Art. 5 (FLI)](https://artificialintelligenceact.eu/article/5/); [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [Commission Guidelines on Prohibited Practices](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act).

---

## 3. High-risk AI systems (Chapter III; Annexes I and III)

### 3.1 Classification rule (Art. 6)

An AI system is high-risk if either:

- it is a safety component of, or itself, a product covered by EU harmonisation legislation listed in **Annex I** (e.g. machinery, medical devices, in-vitro diagnostics, lifts, toys), **and** the product requires third-party conformity assessment; **or**
- it falls within an Annex III use case (Art. 6(2)).

Art. 6(3) carves out systems performing only narrow procedural tasks, improving prior human output, detecting decision-making patterns without replacing human assessment, or doing preparatory work — **unless** the system profiles individuals, in which case it is always high-risk.

> Source: [Art. 6 (FLI)](https://artificialintelligenceact.eu/article/6/); [FLI High-Level Summary](https://artificialintelligenceact.eu/high-level-summary/).

### 3.2 Annex III categories most relevant to a typical SME

Listed verbatim in the FLI summary and the Commission's AI Act page:

- **Employment, workers management and access to self-employment** — recruitment, targeted job ads, CV screening, candidate evaluation, promotion/termination decisions, task allocation, performance monitoring. Most SME HR use of AI for hiring lives here.
- **Education and vocational training** — admissions, learning-outcome evaluation, monitoring during tests.
- **Access to essential private and public services** — creditworthiness (except fraud detection), eligibility for benefits, health/life insurance pricing and risk assessment, emergency-call triage.
- **Biometrics** (non-banned): remote biometric ID (not verification), biometric categorisation of sensitive attributes, emotion recognition (outside workplaces/education).
- **Critical infrastructure**, **law enforcement**, **migration/asylum/border control**, **administration of justice and democratic processes** — typically out of scope for most SMEs.

> Source: [Annex III categories table — FLI](https://artificialintelligenceact.eu/high-level-summary/); [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai).

### 3.3 Provider obligations (Arts. 8–17) — for context

Providers must establish a risk management system, ensure data governance / dataset quality, produce technical documentation, build in logging and human oversight capability, achieve appropriate accuracy/robustness/cybersecurity, run a quality management system, and undergo conformity assessment plus CE marking. Bulk of the Act's weight.

> Source: [FLI High-Level Summary](https://artificialintelligenceact.eu/high-level-summary/) (citing Arts. 8–17).

### 3.4 Deployer obligations for high-risk AI (Art. 26)

This is the central article for an SME that **uses** a high-risk AI tool (e.g. an off-the-shelf CV-screening product). Per Art. 26:

- Use the system **in accordance with the provider's instructions for use**.
- Assign **human oversight** to natural persons who have the necessary competence, training and authority.
- Ensure input data is **relevant and sufficiently representative** for the intended purpose, to the extent the deployer controls the input data.
- **Monitor** operation; if the deployer has reason to consider the use may result in risk per Art. 79(1) or identifies a serious incident, it must **inform the provider and the relevant market surveillance authority** and suspend use as appropriate.
- **Keep logs** automatically generated by the system for at least **six months** (longer if other EU/national law requires).
- If the deployer is an **employer** and the system is used in the workplace, **inform workers' representatives and affected workers** before putting the system into use (Art. 26(7)).
- **Inform affected natural persons** when subject to the use of a high-risk system that takes or assists in decisions about them (Art. 26(11)).
- Use the **information in instructions** to comply with the **Article 35 GDPR DPIA** obligation where applicable.
- Cooperate with competent authorities.

> Sources: [Art. 26 (FLI)](https://artificialintelligenceact.eu/article/26/); [AI Act Service Desk Art. 26](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26).

### 3.5 Fundamental Rights Impact Assessment — FRIA (Art. 27)

A **deployer-side** obligation. Applies **before first use** of certain high-risk AI systems:

- **Bodies governed by public law**, **private operators providing public services**, **and** deployers of certain Annex III high-risk systems (notably creditworthiness/credit scoring under point 5(b) and risk assessment / pricing in life and health insurance under point 5(c)) must perform a FRIA.
- The FRIA must describe deployer processes, period and frequency of use, categories of natural persons / groups affected, specific risks of harm, human oversight measures, and the measures to be taken if risks materialise (including internal governance and complaint mechanisms).
- The deployer notifies the **market surveillance authority** of the results using a template (the AI Office is to develop a questionnaire / automated tool to simplify compliance).
- The FRIA can be combined with the GDPR DPIA where the processing overlaps (Art. 27(4)).

> Sources: [Art. 27 (FLI)](https://artificialintelligenceact.eu/article/27/); search of EU sources May 2026.

**SME action:** most private-sector SMEs that simply use a vendor LLM for, say, customer service will not trigger Art. 27. But a credit broker, insurance intermediary, or any entity carrying out public-service functions could. Flag this in the skill's risk-screening logic.

### 3.6 Right to an explanation of individual decision-making (Art. 86)

Affected persons subject to a decision **taken on the basis of output from a high-risk AI system listed in Annex III** (with limited exceptions) which produces **legal or similarly significant effects** have the right to obtain from the deployer **clear and meaningful explanations** of the role of the AI in the decision-making procedure and the main elements of the decision. Applies from 2 August 2026.

Art. 86(3) carves out the right where another EU instrument already provides one — i.e. defers to **Art. 22 GDPR** for fully automated decisions.

> Source: [Article 86 — discussion via Tech Policy Press, RAILS blog (analysis sources)](https://www.techpolicy.press/understanding-right-to-explanation-and-automated-decisionmaking-in-europes-gdpr-and-ai-act/). `[UNCERTAIN — verify the exact list of carve-outs in Art. 86 directly against EUR-Lex before drafting client text.]`

---

## 4. Transparency obligations for limited-risk systems (Article 50)

Applies to **any** AI system used in one of the four situations below — not only high-risk. Critically broad. **Applies from 2 August 2026.** ([Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [FLI Article 50 practical guide, 14 May 2026](https://artificialintelligenceact.eu/transparency-rules-article-50/).)

| # | Situation | Who is on the hook | What's required |
|---|-----------|--------------------|-----------------|
| 50(1) | AI **interacts directly with a natural person** (chatbots, voice assistants, AI agents) | **Provider** (design obligation) | Design so the user is informed they are interacting with AI, at the latest at the time of first interaction. Exception: where it is "obvious to a reasonably well-informed, observant and circumspect" person. Law-enforcement carve-out. |
| 50(2) | AI **generates synthetic content** (text, image, audio, video) — including GPAI | **Provider** | Outputs must be **marked in a machine-readable format** and **detectable as artificially generated/manipulated**. Standardised technical solutions being developed via the Code of Practice on AI-generated content (final expected June 2026). Exception for assistive standard-editing functions that do not substantially alter input data/semantics. |
| 50(3) | AI used for **emotion recognition** or **biometric categorisation** | **Deployer** | Inform exposed natural persons. Comply also with GDPR. Note: emotion recognition in workplaces / education is **prohibited** under Art. 5, not just subject to transparency. |
| 50(4) | **Deepfakes** (image/audio/video that resembles real persons/events) **or** AI-generated **text published on matters of public interest** | **Deployer** | Disclose that the content is artificially generated or manipulated. For deepfakes in artistic/satirical/creative work, the disclosure may be more limited and not hamper enjoyment of the work. For public-interest text, the disclosure is **not required** where there has been substantive human review and a natural/legal person bears editorial responsibility. |

Disclosure must be **clear, distinguishable, at the latest at the time of first interaction or exposure**, and meet accessibility requirements. Footnote-style or T&Cs-buried disclosures will not satisfy ([FLI Article 50 guide](https://artificialintelligenceact.eu/transparency-rules-article-50/)).

**Practical EU labelling work:** A proposed standardised "AI" label (localised as "KI" in German, "IA" in French) and a fully-AI-generated vs AI-assisted taxonomy are being developed in the second draft of the Code of Practice on Marking and Labelling of AI-Generated Content (Commission, 5 March 2026).

> Sources: [FLI Art. 50 Practical Guide, 14 May 2026](https://artificialintelligenceact.eu/transparency-rules-article-50/); [Commission draft Article 50 Guidelines (May 2026)](https://digital-strategy.ec.europa.eu/en/library/draft-guidelines-implementation-transparency-obligations-certain-ai-systems-under-article-50-ai-act); [Commission, second draft Code of Practice on AI-generated content (March 2026)](https://digital-strategy.ec.europa.eu/en/library/commission-publishes-second-draft-code-practice-marking-and-labelling-ai-generated-content).

---

## 5. General-Purpose AI (GPAI) model rules (Articles 51–55)

Applicable to **providers of GPAI models** (not deployers of GPAI-based applications, except where the deployer's customisation crosses the "provider" threshold — see §11 below).

Key rules ([FLI High-Level Summary](https://artificialintelligenceact.eu/high-level-summary/)):

- **All GPAI model providers** (Art. 53): draw up technical documentation; provide information to downstream integrators; comply with the EU **Copyright Directive**; publish a **sufficiently detailed summary of training content** (using the Commission's template).
- **Free and open-licence GPAI** providers: only need to comply with copyright and training-data summary, **unless** the model presents systemic risk.
- **Systemic-risk GPAI** (compute threshold > 10²⁵ FLOPs, currently c. 15 models worldwide per Epoch AI data) — Art. 55: also conduct model evaluations / adversarial testing; assess and mitigate systemic risks; report serious incidents to the AI Office; ensure cybersecurity.

**Code of Practice (GPAI)** — voluntary tool to demonstrate compliance with Arts. 53/55 obligations on transparency, copyright, and safety/security. Published by the Commission in July 2025 alongside the GPAI Guidelines and the public-training-content template.

**Timeline:** GPAI provider rules in application from **2 August 2025**. Models placed on the market before that date have until **2 August 2027** to be brought into compliance (Art. 111(3)).

**SME relevance:** an SME deployer using an off-the-shelf GPAI-based product (ChatGPT Enterprise, Claude for Work, Gemini, Mistral, etc.) does **not** carry the Art. 53/55 obligations themselves — those sit with the model provider. The deployer's job is to (a) check the provider's downstream documentation under Art. 53(1)(b) and (b) use it to populate the deployer's own GDPR/AI Act documentation.

> Sources: [FLI High-Level Summary — GPAI section](https://artificialintelligenceact.eu/high-level-summary/); [Commission Guidelines for GPAI providers (July 2025)](https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act); [Commission GPAI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai); [FLI Small Businesses' Guide, Feb 2025](https://artificialintelligenceact.eu/small-businesses-guide-to-the-ai-act/).

---

## 6. AI literacy obligation (Article 4)

**Applies from 2 February 2025** (Art. 113(a)).

> "Providers and deployers of AI systems shall take measures to ensure, to their best extent, a sufficient level of AI literacy of their staff and other persons dealing with the operation and use of AI systems on their behalf, taking into account their technical knowledge, experience, education and training and the context the AI systems are to be used in, and considering the persons or groups of persons on whom the AI systems are to be used." (Art. 4)

The Commission has published a [Living Repository of AI literacy practices](https://digital-strategy.ec.europa.eu/en/library/living-repository-foster-learning-and-exchange-ai-literacy) and an [AI Literacy FAQ](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers). Inclusion in the repository does not grant a presumption of compliance.

**Enforcement:** national market surveillance authorities begin enforcing from **2 August 2026** ([Commission FAQ on AI literacy](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers)).

**SME action:** every SME deploying any AI tool must:
- Identify staff and contractors who use AI systems on the business's behalf.
- Provide proportionate training: what AI is, the limits and risks of the specific systems in use, the business's internal AI use policy, escalation routes.
- **Document** what training was provided, to whom, and when. The Act does not prescribe a format, but practical compliance requires a written record.

> Sources: [Art. 4 (FLI)](https://artificialintelligenceact.eu/article/4/); [Commission AI Literacy FAQ](https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers); [FLI AI Literacy Programs (23 May 2025)](https://artificialintelligenceact.eu/ai-literacy-programs/).

---

## 7. Interaction with the GDPR

### 7.1 Article 22 GDPR — solely automated decision-making and profiling

- Continues to apply in full. A decision **based solely** on automated processing (including profiling) that produces legal or similarly significant effects on the data subject is **prohibited** unless one of the Art. 22(2) gateways applies (contract necessity, EU/Member State law, explicit consent), and even then the data subject retains the right to obtain **human intervention**, **express their point of view**, and **contest the decision** (Art. 22(3) GDPR). For special-category data, only Art. 9(2)(a) or (g) gateways apply.
- The **CJEU's Schufa judgment (Dun & Bradstreet Austria; C-203/22, Feb 2025)** confirmed that "meaningful information about the logic involved" under Art. 15(1)(h) GDPR must be **genuinely intelligible** to the data subject — not a description of trade-secret-protected mathematics. Trade secrets do not justify outright refusal; the controller must provide the information to the supervisory authority or court, which then balances. `[UNCERTAIN — verify the exact case citation and date before quoting in a client document.]`
- The AI Act's Art. 86 right to explanation is **subsidiary**: where Art. 22 GDPR already gives a right to explanation, the AI Act right does not duplicate it.

### 7.2 Article 35 GDPR DPIA

- A DPIA is required where processing is "likely to result in a high risk" — which almost always applies to AI involving personal data (Recital 91 GDPR; Irish DPC, [DPIA guidance](https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-impact-assessments)).
- The DPC's Irish list of mandatory DPIA cases includes processing involving novel technology and large-scale profiling.
- Art. 26(9) AI Act says deployers of high-risk AI **shall use the information provided by the provider under Art. 13 to comply with the Art. 35 GDPR DPIA**. In practice, the GDPR DPIA and AI Act FRIA (Art. 27) will overlap and can be combined.

### 7.3 EDPB Opinion 28/2024 (18 December 2024)

Adopted at the request of the Irish DPC. Covers three issues:

1. **Anonymity of AI models** — assessed case by case; very unlikely to identify directly or indirectly, or to extract personal data via queries. Non-exhaustive list of methods to demonstrate anonymity.
2. **Legitimate interest (Art. 6(1)(f) GDPR)** — usable for development and deployment of AI models only if the three-step necessity / balancing test is satisfied. Criteria for the "reasonable expectations" leg include whether data was publicly available, the relationship with the controller, the source, the nature of the service, and whether individuals are actually aware their personal data is online.
3. **Unlawfully processed training data** — can taint downstream deployment, **unless the model has been duly anonymised**.

The DPC welcomed the Opinion and treats it as guiding its supervisory approach.

> Sources: [EDPB Opinion 28/2024 press release (18 Dec 2024)](https://www.edpb.europa.eu/news/news/2024/edpb-opinion-ai-models-gdpr-principles-support-responsible-ai_en); [Full Opinion PDF](https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf); [DPC welcome statement (18 Dec 2024)](https://www.dataprotection.ie/en/irish-data-protection-commission-welcomes-edpb-opinion-use-personal-data-development-and-deployment).

### 7.4 Irish DPC guidance on AI/LLMs (18 July 2024)

The DPC's blog identifies the key practical risk vectors for organisations using AI:

- Unwanted / unanticipated processing of personal data input to or used to train/fine-tune a model.
- Inability to honour data-subject rights (access, erasure, rectification) once data is inside an opaque model.
- Onward processing risks from third-party AI vendors.
- "Memorisation" — the model regurgitating training data including personal data.
- Filter circumvention — security risk to personal data outputs.
- Inaccurate or biased outputs leading to automated decisions with significant consequences.
- Failure on storage limitation (no retention schedule).

The DPC recommends a formal **risk assessment** and, where indicated, a **DPIA** before deploying any AI product that touches personal data, with particular care for minors or vulnerable groups.

> Source: [DPC, "AI, Large Language Models and Data Protection", 18 July 2024](https://www.dataprotection.ie/en/dpc-guidance/blogs/AI-LLMs-and-Data-Protection).

---

## 8. Enforcement — authorities and fines

### 8.1 The AI Office (Commission)

Established within DG CNECT to monitor and enforce GPAI obligations (Chapter V) and coordinate at EU level. Operates the AI Act Service Desk and the AI Pact.

> Sources: [Commission, AI Office](https://digital-strategy.ec.europa.eu/en/policies/ai-office); [FLI, The AI Office summary](https://artificialintelligenceact.eu/the-ai-office-summary/).

### 8.2 National competent authorities — Ireland

Ireland uses a **distributed model**. On 16 September 2025 the Department of Enterprise, Tourism and Employment confirmed the designation of **15 National Competent Authorities** under Art. 70 ([DETE, 16 Sept 2025](https://enterprise.gov.ie/en/news-and-events/department-news/2025/september/20250916.html)):

- Central Bank of Ireland
- Coimisiún na Meán
- Commission for Communications Regulation (ComReg)
- Commission for Railway Regulation
- Commission for Regulation of Utilities (CRU)
- Competition and Consumer Protection Commission (CCPC)
- **Data Protection Commission (DPC)**
- Health and Safety Authority (HSA)
- Health Products Regulatory Authority (HPRA)
- Health Services Executive (HSE)
- Marine Survey Office (Dept. of Transport)
- Minister for Enterprise, Tourism and Employment
- Minister for Transport
- National Transport Authority
- Workplace Relations Commission (WRC)

A **National AI Office** is to be established by **2 August 2026** as the central coordinating authority and single point of contact, hosting a regulatory sandbox.

The implementing instrument is the **European Union (Artificial Intelligence) (Designation) Regulations 2025 (S.I.)** issued on 25 July 2025 by the Minister for Enterprise, Tourism and Employment. `[UNCERTAIN — verify exact S.I. number and full title before citation; sourced via Bird & Bird / Lexology summaries rather than the SI register directly.]`

### 8.3 Fines (Art. 99)

Three-tier maximums, applied as the **higher** of a fixed amount or a percentage of worldwide annual turnover — **except for SMEs and start-ups, where the lower applies** ([FLI Small Businesses' Guide](https://artificialintelligenceact.eu/small-businesses-guide-to-the-ai-act/); Art. 99):

| Breach | Cap (general) | Cap (SME) |
|--------|---------------|-----------|
| Prohibited practices (Art. 5) | **€35m or 7%** of worldwide turnover, whichever higher | Whichever **lower** |
| Most other obligations (high-risk, transparency, deployer obligations, etc.) | **€15m or 3%**, higher | Lower |
| Supplying incorrect/incomplete/misleading info to authorities | **€7.5m or 1%**, higher | Lower |

GPAI providers have a separate fine regime under Art. 101 — capped at **€15m or 3%** of worldwide turnover. `[UNCERTAIN — verify Art. 101 specifics before drafting.]`

> Sources: [Art. 99 (FLI)](https://artificialintelligenceact.eu/article/99/); [AI Act Service Desk Art. 99](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99); [FLI Small Businesses' Guide](https://artificialintelligenceact.eu/small-businesses-guide-to-the-ai-act/).

---

## 9. Phased timeline — what is in force as of 27 May 2026

From [FLI Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/) and the [Commission AI Act page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai), updated with the AI Omnibus adoption (19 Nov 2025) and political agreement (7 May 2026).

| Date | What applies |
|------|--------------|
| 12 July 2024 | Published in OJ. |
| **1 August 2024** | Entry into force (no rules yet apply). |
| 2 November 2024 | Member States deadline to list fundamental-rights bodies. |
| **2 February 2025 — IN FORCE** | **Art. 5 prohibitions** and **Art. 4 AI literacy**. |
| 2 May 2025 | GPAI Codes of Practice due. |
| **2 August 2025 — IN FORCE** | Notified bodies (Ch. III §4), **GPAI rules (Ch. V)**, **governance (Ch. VII)**, confidentiality (Art. 78), **penalties (Arts. 99–100)**. Member States to designate national competent authorities. |
| 2 February 2026 | Commission guidelines on Art. 6 (high-risk classification) due. Drafts published 19 May 2026 ([Commission press release](https://digital-strategy.ec.europa.eu/en/news/commission-seeks-feedback-draft-guidelines-classification-high-risk-artificial-intelligence-systems)). |
| **2 August 2026** | **Most of the rest of the Act applies** — including **Art. 50 transparency** and **deployer obligations for Annex III high-risk systems** (Arts. 26–27), **except Art. 6(1) (Annex I product-safety high-risk)**. Member States must have at least one AI regulatory sandbox operational. **Ireland's National AI Office to be established by this date.** |
| **2 December 2027** | Per the AI Omnibus political agreement: rules for high-risk AI in **certain Annex III areas** (biometrics, critical infrastructure, education, employment, migration/asylum/border control) **start to apply**. `[UNCERTAIN — this date originated from the May 2026 political agreement; confirm against the final amending Regulation once published.]` |
| **2 August 2027 → moved to 2 August 2028** | Art. 6(1) (Annex I product-safety embedded high-risk: e.g. AI in lifts, toys, medical devices) — **extended to 2 August 2028** by the AI Omnibus. |
| 2 August 2030 | Public-sector deployers of high-risk systems already in service must be compliant by this date. |
| 31 December 2030 | Large-scale IT systems (Annex X) brought into compliance. |

> Sources: [FLI Implementation Timeline](https://artificialintelligenceact.eu/implementation-timeline/); [Commission AI Act page, "Application timeline"](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai); [Commission, "EU agrees to simplify AI rules", 7 May 2026](https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens).

**What this means in plain terms as of 27 May 2026:** prohibitions, AI literacy, GPAI rules, governance and penalty machinery are **all in force**. The big change still coming is **2 August 2026**, which lights up Article 50 transparency for deployers, the deployer obligations for the bulk of high-risk systems, and the FRIA obligation.

---

## 10. Sector-specific overlays

- **Medical devices.** AI used as a safety component of, or as, a medical device or in-vitro diagnostic device is **high-risk** under Art. 6(1) (Annex I lists Regulation (EU) 2017/745 MDR and 2017/746 IVDR). AI Act conformity is dovetailed with the MDR/IVDR conformity assessment route. Now under the extended 2 August 2028 transition for embedded products. `[UNCERTAIN — verify the AI Act / MDR interaction in the final omnibus text.]`
- **Recruitment and HR.** AI for recruitment, screening, candidate evaluation, promotion / termination, task allocation, performance monitoring is **high-risk** (Annex III §4). Workplace emotion recognition is **prohibited** under Art. 5. Per Art. 26(7), employers must inform workers' representatives and affected workers before putting a workplace high-risk AI system into use. See FLI's [staffing businesses guide (17 March 2026)](https://artificialintelligenceact.eu/what-the-act-means-for-staffing-businesses/).
- **Financial credit scoring.** Creditworthiness assessment of natural persons is **high-risk** (Annex III §5(b)); detection of financial fraud is excluded. Triggers Art. 27 FRIA for the deployer. The Central Bank of Ireland is a designated competent authority.
- **Insurance.** Risk assessment and pricing for **life and health insurance** is high-risk (Annex III §5(c)). FRIA applies.
- **Education access.** AI determining access, admission, evaluation of learning outcomes, monitoring during tests is **high-risk** (Annex III §3). Emotion recognition in education is **prohibited**.

> Sources: [FLI High-Level Summary, Annex III table](https://artificialintelligenceact.eu/high-level-summary/); [FLI, What the EU AI Act Means for Staffing Businesses](https://artificialintelligenceact.eu/what-the-act-means-for-staffing-businesses/); [Commission AI Act page, "High risk" examples](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai).

---

## 11. When a deployer becomes a "provider" (substantial modification)

Art. 25 catches a deployer who:

- puts their **name or trademark** on an existing high-risk AI system already on the market, or
- makes a **substantial modification** to a high-risk system so that it remains high-risk, or
- **modifies the intended purpose** of an AI system (including a GPAI system) so that the result is a high-risk AI system.

In each case, the deployer is **deemed the provider** of the modified system and assumes the full Arts. 8–17 provider obligations.

**SME relevance.** Fine-tuning a foundation model with proprietary data, building a bespoke RAG agent on top of a general LLM, white-labelling a vendor product, or repurposing a customer-service LLM for credit-scoring will all potentially flip the SME into provider territory. Flag this in the skill. See the FLI guest analysis [Modifying AI Under the EU AI Act (5 November 2025)](https://artificialintelligenceact.eu/modifying-ai-under-the-eu-ai-act/).

> Source: [Art. 25 (FLI)](https://artificialintelligenceact.eu/article/25/); [FLI, Modifying AI Under the EU AI Act, 5 Nov 2025](https://artificialintelligenceact.eu/modifying-ai-under-the-eu-ai-act/).

---

## 12. The United Kingdom

The UK has **not** adopted an equivalent of the AI Act. Approach is the "pro-innovation" sectoral / principles-based framework set out in the [2023 White Paper, "A pro-innovation approach to AI regulation"](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach/white-paper) and the [Government Response (February 2024)](https://www.gov.uk/government/consultations/ai-regulation-a-pro-innovation-approach-policy-proposals/outcome/a-pro-innovation-approach-to-ai-regulation-government-response). Five cross-sector principles:

1. Safety, security and robustness.
2. Appropriate transparency and explainability.
3. Fairness.
4. Accountability and governance.
5. Contestability and redress.

These principles are **non-statutory**. Existing UK regulators (ICO, FCA, CMA, Ofcom, MHRA, EHRC, etc.) are expected to apply them within their existing mandates. The ICO has issued detailed AI guidance under the UK GDPR.

Status as at May 2026: In January 2026 the UK Government wrote to **19 regulators** asking them to publish AI plans covering high-potential sectors (life sciences, financial services, manufacturing, law) and report annually. The Government has consistently stated it "will not rush to regulate" via comprehensive legislation but acknowledges some statutory measures are likely in time. There is an [AI Growth Lab](https://www.gov.uk/government/calls-for-evidence/ai-growth-lab/ai-growth-lab) initiative.

**Practical effect for Irish SMEs with UK operations:** the UK does not impose AI-Act-equivalent obligations. UK-only operations are out of scope. **However**, Art. 2 of the EU AI Act has extra-territorial reach where the **output of the AI system is used in the EU** — so an Irish SME providing services into the EU from the UK, or a UK SME serving EU customers, still falls in scope of the Act (Art. 2(1)(c)).

For UK-deployed AI on personal data, the **UK GDPR** and **Data Protection Act 2018** continue to apply, including the s. 14 / Art. 22-equivalent rules on solely automated decision-making. ICO guidance on AI and data protection is the closest UK analogue to the DPC's. `[UNCERTAIN — verify whether the Data (Use and Access) Bill 2024–25 has been enacted and whether it has modified Art. 22-equivalent rules; this was in flux when last checked.]`

> Sources: [Gov.uk, pro-innovation White Paper](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach); [Government Response, Feb 2024](https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach/white-paper); [AI Growth Lab](https://www.gov.uk/government/calls-for-evidence/ai-growth-lab/ai-growth-lab).

---

## 13. Minimum documentation expected of an SME using an LLM-based tool

Not a single Article spells this out as a list. The following is synthesised from Arts. 4, 13, 26, 27, 50, 86, Art. 35 GDPR, the DPC's July 2024 blog, and the FLI Article 50 practical guide. Treat this as a baseline checklist for any SME deploying an LLM-based product such as ChatGPT Enterprise, Claude for Work, Microsoft Copilot, Gemini, etc. in customer service or HR.

1. **AI inventory / register.** A list of every AI system in use across the business, who the provider is, what the system does, the data fed in, the output, the users, and the risk classification (prohibited / high-risk / limited-risk / minimal). The Commission's Compliance Checker indicates AI literacy and transparency are the two most-common compliance triggers (FLI Article 50 guide).
2. **Provider documentation.** Retain the provider's instructions for use, intended-purpose statement, system characteristics (Art. 13), training-data summary if GPAI (Art. 53(1)(d)), and any conformity assessment / CE marking documentation. Required to populate the deployer's GDPR DPIA per Art. 26(9).
3. **Risk assessment / DPIA.** A documented GDPR Art. 35 DPIA covering the AI processing. Where Art. 27 AI Act FRIA applies (creditworthiness, insurance, public-service delivery), a combined FRIA / DPIA.
4. **AI use policy.** An internal policy stating what AI tools staff may use, what data may be entered (especially personal data and confidential information), prohibited uses, escalation routes, and the human-review requirement before customer-facing or HR-decision outputs are relied on.
5. **AI literacy training record.** Evidence that staff and contractors who use AI have had proportionate training (Art. 4). Date, content, attendees.
6. **Human oversight assignment.** A named role responsible for monitoring each high-risk AI system in use, with documented competence (Art. 26(2)).
7. **Logging.** Where the system is high-risk, the deployer must keep automatically generated logs for at least 6 months (Art. 26(6)). For non-high-risk LLM use, logging is good practice but not mandated by the AI Act itself.
8. **Worker information notice.** Where AI is used in the workplace (e.g. HR screening, performance monitoring), a written notice to workers and their representatives before deployment (Art. 26(7)).
9. **Customer / data-subject transparency notices.**
   - Chatbot disclosure ("You are interacting with an AI assistant.") at the start of interaction (Art. 50(1)).
   - Privacy notice update covering AI processing, automated decision-making logic and consequences (Arts. 13 / 14 GDPR; CJEU Schufa).
   - Labelling of AI-generated content used externally (Art. 50(4) — text on matters of public interest; deepfakes).
   - Notice to affected persons where they are subject to a high-risk AI decision (Art. 26(11)).
10. **Vendor / data-processing contract.** A Data Processing Agreement compliant with Art. 28 GDPR, plus AI-specific terms requiring the vendor to support deployer compliance (provider Art. 13 documentation, incident reporting, audit rights).
11. **Incident response procedure.** Process for identifying serious incidents and notifying the provider and the market surveillance authority where required (Art. 26(5)).
12. **Retention schedule.** For both the AI logs and any personal data fed into the AI tool.

For Irish SMEs, the natural anchoring authority is the **Data Protection Commission** for GDPR-side matters, and the relevant **national competent authority** for AI-Act-side matters (DPC for biometrics use, WRC for workplace AI, CCPC for consumer issues, Central Bank for financial AI, etc.).

---

## Sources

### Primary EU legislation and Commission

- Regulation (EU) 2024/1689 (AI Act) — full text: <https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32024R1689>
- European Commission, AI Act policy page: <https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai>
- Commission, Guidelines on Prohibited AI Practices: <https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-prohibited-artificial-intelligence-ai-practices-defined-ai-act>
- Commission, Guidelines on AI System Definition: <https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-ai-system-definition-facilitate-first-ai-acts-rules-application>
- Commission, Guidelines on scope of obligations for GPAI providers (July 2025): <https://digital-strategy.ec.europa.eu/en/library/guidelines-scope-obligations-providers-general-purpose-ai-models-under-ai-act>
- Commission, GPAI Code of Practice: <https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai>
- Commission, Draft Article 50 Guidelines (May 2026): <https://digital-strategy.ec.europa.eu/en/library/draft-guidelines-implementation-transparency-obligations-certain-ai-systems-under-article-50-ai-act>
- Commission, Code of Practice on Marking and Labelling AI-Generated Content (second draft, March 2026): <https://digital-strategy.ec.europa.eu/en/library/commission-publishes-second-draft-code-practice-marking-and-labelling-ai-generated-content>
- Commission, AI Literacy FAQ: <https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers>
- Commission, Living Repository of AI literacy practices: <https://digital-strategy.ec.europa.eu/en/library/living-repository-foster-learning-and-exchange-ai-literacy>
- Commission, "EU agrees to simplify AI rules" (AI Omnibus political agreement, 7 May 2026): <https://digital-strategy.ec.europa.eu/en/news/eu-agrees-simplify-ai-rules-boost-innovation-and-ban-nudification-apps-protect-citizens>
- Commission, "Supporting the implementation of the AI Act with clear guidelines": <https://digital-strategy.ec.europa.eu/en/news/supporting-implementation-ai-act-clear-guidelines>
- Commission, Digital Omnibus AI Regulation Proposal: <https://digital-strategy.ec.europa.eu/en/library/digital-omnibus-ai-regulation-proposal>
- AI Act Service Desk: <https://ai-act-service-desk.ec.europa.eu/en>

### Future of Life Institute — Article-level references

- Implementation Timeline: <https://artificialintelligenceact.eu/implementation-timeline/>
- High-Level Summary (Feb 2024, updated): <https://artificialintelligenceact.eu/high-level-summary/>
- Small Businesses' Guide (19 Feb 2025): <https://artificialintelligenceact.eu/small-businesses-guide-to-the-ai-act/>
- Article 50 Practical Guide (14 May 2026): <https://artificialintelligenceact.eu/transparency-rules-article-50/>
- AI Literacy Programs (23 May 2025): <https://artificialintelligenceact.eu/ai-literacy-programs/>
- What the EU AI Act Means for Staffing Businesses (17 March 2026): <https://artificialintelligenceact.eu/what-the-act-means-for-staffing-businesses/>
- Modifying AI Under the EU AI Act (5 November 2025): <https://artificialintelligenceact.eu/modifying-ai-under-the-eu-ai-act/>
- Article 4 (AI literacy): <https://artificialintelligenceact.eu/article/4/>
- Article 5 (Prohibited practices): <https://artificialintelligenceact.eu/article/5/>
- Article 6 (Classification): <https://artificialintelligenceact.eu/article/6/>
- Article 25 (Provider obligations along the value chain): <https://artificialintelligenceact.eu/article/25/>
- Article 26 (Deployer obligations): <https://artificialintelligenceact.eu/article/26/>
- Article 27 (FRIA): <https://artificialintelligenceact.eu/article/27/>
- Article 50 (Transparency): <https://artificialintelligenceact.eu/article/50/>
- Article 99 (Penalties): <https://artificialintelligenceact.eu/article/99/>
- The AI Office summary: <https://artificialintelligenceact.eu/the-ai-office-summary/>

### EDPB and DPC (GDPR / AI interplay)

- EDPB Opinion 28/2024 (press release, 18 Dec 2024): <https://www.edpb.europa.eu/news/news/2024/edpb-opinion-ai-models-gdpr-principles-support-responsible-ai_en>
- EDPB Opinion 28/2024 (full text PDF): <https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf>
- EDPB Statement 3/2024 on DPA role in AI Act: <https://www.edpb.europa.eu/system/files/2024-07/edpb_statement_202403_dpasroleaiact_en.pdf>
- DPC (Ireland), "AI, Large Language Models and Data Protection", 18 July 2024: <https://www.dataprotection.ie/en/dpc-guidance/blogs/AI-LLMs-and-Data-Protection>
- DPC, welcome of EDPB Opinion (18 Dec 2024): <https://www.dataprotection.ie/en/irish-data-protection-commission-welcomes-edpb-opinion-use-personal-data-development-and-deployment>
- DPC, DPIA guidance: <https://www.dataprotection.ie/en/organisations/know-your-obligations/data-protection-impact-assessments>

### Ireland — national implementation

- Department of Enterprise, Tourism and Employment, "Ireland leads the way in EU AI regulation" (16 September 2025): <https://enterprise.gov.ie/en/news-and-events/department-news/2025/september/20250916.html>

### UK — pro-innovation approach

- UK Government, AI Regulation: a pro-innovation approach (policy page): <https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach>
- White Paper: <https://www.gov.uk/government/publications/ai-regulation-a-pro-innovation-approach/white-paper>
- Government Response, February 2024: <https://www.gov.uk/government/consultations/ai-regulation-a-pro-innovation-approach-policy-proposals/outcome/a-pro-innovation-approach-to-ai-regulation-government-response>
- AI Growth Lab: <https://www.gov.uk/government/calls-for-evidence/ai-growth-lab/ai-growth-lab>

### Additional commentary used to corroborate

- Tech Policy Press, on the AI Act / GDPR right to explanation interaction: <https://www.techpolicy.press/understanding-right-to-explanation-and-automated-decisionmaking-in-europes-gdpr-and-ai-act/>
- AI Act Service Desk, Article 26: <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-26>
- AI Act Service Desk, Article 99: <https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-99>

---

## Uncertainties flagged for verification

- `[UNCERTAIN — verify]` exact text of the AI Omnibus amendments once the final amending Regulation is published in the Official Journal (date currently c. May–June 2026).
- `[UNCERTAIN — verify]` the Irish Statutory Instrument number and title (European Union (Artificial Intelligence) (Designation) Regulations 2025) — sourced via Bird & Bird and Lexology summaries rather than the Irish Statute Book directly.
- `[UNCERTAIN — verify]` Art. 86 specific scope and carve-outs against EUR-Lex before drafting client text.
- `[UNCERTAIN — verify]` Art. 101 GPAI provider fine specifics.
- `[UNCERTAIN — verify]` CJEU Schufa / Dun & Bradstreet Austria case citation and date.
- `[UNCERTAIN — verify]` Status of the UK Data (Use and Access) Bill 2024–25 — possible modifications to Art. 22-equivalent rules under UK GDPR.
- `[UNCERTAIN — verify]` Exact interaction between AI Act conformity assessment and MDR/IVDR for medical AI under the extended omnibus timeline.
