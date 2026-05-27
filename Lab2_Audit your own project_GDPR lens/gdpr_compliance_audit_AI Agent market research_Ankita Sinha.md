# GDPR Compliance Audit — Market Research AI Agent

**Project audited:** Project 3 — Market Research AI Agent
**Auditor:** Ankita Sinha
**Course:** AI Integration and Consulting
**Date:** [27-05-2026]

---

## Phase 1 — Data Processing Brief

**Does the system process personal data? (Explicit confirmation)**
Yes. Although the system does not collect any data about its own users (there are no accounts, logins, names, or emails), it does process personal data within the content it generates — specifically, the names of identifiable individuals. This is confirmed explicitly: the system processes personal data, so GDPR applies.

**What personal data does the system process?**
The personal data consists of the names of natural persons that appear in research reports: company executives, primarily the CEO, and individuals named in the recent news articles the system retrieves. No contact details, identifiers, financial data about individuals, or behavioural data are processed. If the Telegram delivery feature is used, a Telegram chat ID — which identifies a recipient's messaging account — is also processed.

**Where does that data come from?**
The personal data is not provided by the user. It is retrieved from third-party data sources: a financial data API (executive names in company profiles) and a news API (people named in news articles). The user supplies only a company name as input, which is not personal data.

**What is the data used for? (each purpose listed separately)**
There is a single purpose: generating a written market research report about a company. The names are included as incidental factual context (for example, identifying who leads a company). The personal data is not used for any other purpose — not for profiling, marketing, or analysis of the individuals themselves.

**Who processes it?**
Three parties process the data. The system's own code, run by the developer/operator, orchestrates the report. OpenAI's API processes the data when generating the report text. The financial data API (Financial Modeling Prep) and news API (NewsAPI) process the data as the original sources. NewsAPI and FMP act as data sources; OpenAI acts as a processing service.

**Where is the data stored and processed?**
Generated reports are stored locally, on the operator's own computer, in a local `reports/` folder. Processing by the OpenAI API occurs on OpenAI's servers, which are based in the United States — meaning personal data crosses an EU border during processing. The exact processing locations of the news and financial APIs are not currently documented.

**Does the system make or assist in any decision affecting people? Is there human review?**
The system does not make or assist any decision about the individuals whose names appear in reports. It produces general research about companies, not assessments, scores, or rankings of people. In addition, every report is reviewed by a human before it is circulated.

---

## Phase 2 — Personal Data Inventory

| Data category | Source | Purpose(s) | Retention period (known/estimated) | Crosses EU border? |
|---|---|---|---|---|
| Names of company executives (e.g. CEO) | Financial Modeling Prep API | Generating the market research report | Indefinite — reports are saved locally with no deletion policy | Yes — data is processed via the OpenAI API on US-based servers |
| Names of individuals mentioned in news articles | NewsAPI | Generating the market research report (recent news section) | Indefinite — reports are saved locally with no deletion policy | Yes — data is processed via the OpenAI API on US-based servers |
| Telegram chat ID (only if delivery feature is used) | Provided by the operator when configuring Telegram delivery | Delivering the finished report to a Telegram chat | Indefinite — stored in the `.env` configuration and in Telegram's message history | Yes — Telegram is a non-EU messaging service |

**Purpose-change flag** (data collected for one purpose, used for another):
The executive names held by Financial Modeling Prep were originally collected to provide financial data services, and names in news articles were originally published for journalism. This system uses that personal data for a related but distinct purpose: generating research reports. The repurposing is flagged here for transparency. The new purpose is assessed as *compatible* with the original purpose, since all uses fall within a broadly informational and business-research context and do not involve profiling or assessment of the individuals themselves. For a commercial deployment, this compatibility assessment should be confirmed by legal review.

---

## Phase 3 — Role Map

| Entity | Role (controller / processor / joint controller) | Processing activity | DPA in place? |
|---|---|---|---|
| Client / operator (the developer, in the current project) | Controller | Decides why and how personal data is processed — i.e. to generate market research reports, using a chosen set of APIs and agent logic | Not applicable — the controller does not need a DPA with itself; it needs DPAs with its processors (see below) |
| You / developer | Controller (same entity as the operator in the current course-project setup) | Built and operates the system; determines the purpose and means of processing | As above |
| OpenAI (LLM API provider) | Processor | Processes the personal data contained in prompts (executive and news-article names) to generate report text, acting on the controller's instruction | Required. OpenAI publishes a standard DPA for API customers, but it has not been formally accepted/signed for this project. This is a gap to close. |
| NewsAPI and Financial Modeling Prep | Independent (separate) controllers | Each independently collected and maintains its own dataset for its own business purposes; the system retrieves data from them rather than instructing them to process on its behalf | Not a processor relationship, so no DPA is required. Standard data-licensing terms apply. |

**International transfers — transfer mechanism:**
Personal data is transferred outside the EEA when it is sent to the OpenAI API (US-based servers). A valid transfer mechanism is required. OpenAI's standard DPA incorporates Standard Contractual Clauses (SCCs), and the EU–US Data Privacy Framework adequacy decision may also be available depending on OpenAI's certification status. The applicable mechanism should be confirmed when the OpenAI DPA is formally accepted. The transfer locations of NewsAPI and FMP are not currently documented and should also be verified.

---

## Phase 4 — Lawful Basis Assessment

| Purpose | Proposed lawful basis | One-line justification | Flag for legal review? |
|---|---|---|---|
| Including executive and news-article names in generated research reports | Legitimate interests (Article 6(1)(f)) | The names are already public and factual, are used in individuals' professional capacity for a reasonable business-research purpose, and consent or contract are not workable bases for this kind of public data. | Yes — recommended for legal confirmation before commercial deployment |
| Processing a Telegram chat ID to deliver a report (if delivery feature used) | Legitimate interests (Article 6(1)(f)) | The chat ID is provided by the operator for the specific purpose of receiving reports; processing it is limited to delivery and is expected by the recipient. | Yes — recommended for legal confirmation before commercial deployment |

**Legitimate Interests Assessment (LIA) — for the inclusion of names in reports:**

- **Is the interest legitimate?** Yes. The concrete business need is producing useful, accurate market research reports. Identifying who leads a company is genuinely relevant business information that readers reasonably expect in a company report.

- **Is the processing necessary?** Yes. A research report about a company realistically needs to name its leadership; this is standard, expected business information. The system processes only names that are already public and does not collect excessive or additional personal data, so there is no materially less intrusive way to achieve the purpose.

- **Does the individual's interest override?** No. The data is already publicly available, it is factual rather than evaluative, the individuals are named in their professional capacity rather than their private lives, and the data is used in a limited way with no profiling. The privacy impact is low, so the individuals' interests do not override the legitimate business interest.

**Conclusion:** The processing passes the three-part LIA. Legitimate interests is a defensible lawful basis. As with any lawful-basis determination, it should be confirmed by legal review before a commercial deployment.

---

## Phase 5 — Risk and Rights Analysis

**Special category data (Article 9):**
No special-category data is deliberately processed. The system handles names, company financial data, and business news — none of which are special-category data in themselves. There is a low residual possibility that special-category information (for example, a health-related leave of absence or a political donation by an executive) could appear incidentally within a retrieved news article. This is not a deliberate processing activity, but it should be acknowledged. If such content were to appear systematically, an Article 9 condition would need to be identified; in the current design the risk is low and incidental.

**Automated decision-making (Article 22):**
Article 22 is not triggered. The system does not produce decisions with legal or similarly significant effects on individuals — it generates research about companies, not assessments, scores, or decisions about people. Furthermore, every report is reviewed by a human before circulation, so even the report as a whole is not the product of solely automated processing. No Article 22 safeguards are therefore required, though the existing human-review step is itself a meaningful safeguard.

**DPIA trigger (EDPB nine criteria):**
Reviewing the nine EDPB criteria, the system clearly meets at most one — "use of innovative technology," since it is an LLM-based AI agent. It does not involve evaluation/scoring of people, automated decisions with significant effects, systematic monitoring, special-category data at scale, large-scale processing, vulnerable individuals, or rights-blocking transfers. As fewer than two criteria are clearly met, a DPIA is likely not strictly mandatory. However, because the system uses AI and processes personal data, conducting a lightweight DPIA before any commercial deployment would be good practice and would strengthen accountability.

**Data subject rights friction:**
The system currently has no workflow for handling data subject rights requests. Three rights would create operational friction: (1) Right of access — there is no index of which individuals are named in which reports, so responding to an access request would require manual searching. (2) Right to erasure — reports are stored in a local folder with no deletion mechanism, so erasing a specific individual's data would be manual and unreliable. (3) Right to object — there is no process for an individual to object to being named in reports. The current design cannot guarantee a timely response to any of these. Establishing a basic rights-request process would be needed before deployment.

---

## Phase 5b — Law Stacking Check

**AI Act cross-check:**
A separate EU AI Act audit classified the system as Limited Risk (transparency tier). The AI Act imposes one obligation that GDPR does not: Article 50 transparency — the requirement to disclose to users that report content is AI-generated. The two laws stack, and this transparency duty must be met independently of GDPR.

**ePrivacy check:**
ePrivacy does not apply. The system is a command-line tool and a locally run web app; it does not use cookies, tracking pixels, or device-level data collection, and it does not access the content of electronic communications. The optional Telegram delivery sends a report the recipient has requested and does not involve intercepting communications, so no ePrivacy consent requirement is triggered.

**Data Act check:**
Not applicable. The system does not involve connected-product data, IoT data, or cloud-switching scenarios.

---

## Phase 6 — Compliance Memo

**To:** Data Protection Officer / Legal Counsel
**From:** Ankita Sinha
**Re:** GDPR first-pass compliance assessment — Market Research AI Agent
**Date:** [fill in]

**Bottom line: Proceed with conditions.** The system processes only a narrow, low-sensitivity set of personal data — the names of company executives and individuals mentioned in news articles — for a single, well-defined research purpose; it is lawful in principle but cannot be deployed commercially until a small number of documentation and process gaps are closed.

**Assessment summary.** The system does not collect any data about its own users — no accounts, names, or contact details. The only personal data it handles is names that appear inside generated reports, drawn from third-party financial and news APIs. There is no profiling, no scoring of individuals, no automated decision-making affecting people, and every report is reviewed by a human before circulation. The appropriate lawful basis is legitimate interests, and the processing passes a three-part Legitimate Interests Assessment because the data is public, factual, and used in individuals' professional capacity. The overall privacy risk is low.

**Top three actions, in sequence.**
1. **Establish a Data Processing Agreement with the LLM provider (OpenAI) before any further personal data is processed.** OpenAI publishes a standard DPA incorporating Standard Contractual Clauses; it must be formally accepted, as a controller–processor relationship legally requires a DPA and the processing involves a transfer of personal data to the United States.
2. **Define and implement a data retention policy.** Generated reports are currently stored indefinitely with no deletion mechanism. A defined retention period and an automated or routine deletion process should be established so personal data is not kept longer than necessary.
3. **Create a basic data subject rights workflow.** The system currently cannot reliably respond to access, erasure, or objection requests. A simple, documented process for locating and removing an individual's data within statutory timeframes should be put in place before deployment.

**Residual risks (remaining even after the above).**
- News articles retrieved by the system could incidentally include special-category information about an individual; this cannot be fully prevented by design.
- The processing locations and terms of the news and financial APIs are not fully documented, leaving some transfer exposure unconfirmed.
- Legitimate interests remains a basis that can be challenged; an individual could still object to being named, and each objection would need case-by-case handling.

**What this memo is not.** This is a first-pass advisory assessment, not a legal opinion, not a Data Protection Impact Assessment, and not a certification of compliance. The client must engage qualified legal counsel before relying on this assessment for any compliance decision.
