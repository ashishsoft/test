


---

## Step-by-Step

### 1. Metadata Services, Lumio & 2027 Data Pipeline
* **Current State:**
  * Metadata services need to be exposed as a service for downstream consumption [2]. A vendor has been hired to build this in **Q1/Q2 2027**, though Sandeep lacks confidence in that timeline [2].
  * **Lumio** currently pulls raw metadata from **ADMF** (and LMF) [2, 3]. It uses a cosine similarity and BM25 reranker algorithm to pick the top four matches, an NLM-based SQL generation engine with a validator, and Python's NetworkX library to build a semantic layer [3].
  * For immediate ADMF needs (such as Ashish’s home lending question), the team can piggyback on Lumio [2].
  * Looking ahead to 2027, there are **30+ OC use cases** waiting for data access, and taking actual data to tax ("data identity") is expected to be a major workstream [3].
* **Issues:**
  * Lumio should not be responsible for building the semantic layer; that belongs on the MF or SDMC side under AMIA [3].
  * Sandeep asked **Chris Brown** for the 2027 use cases but has not heard back yet [3].
  * Per **Prasad**, even when Chris Brown’s team brings requirements, they often do not know what is actually needed [3]. The engineering team will need to draft and drive the requirements for them to refine so they take ownership and provide sponsorship [3].
  * Business stakeholders often underestimate what is possible in the AI era, so the team must actively shape their thought process and demonstrate what can be built [4].

### 2. Autonomous Agents POC & Presentation Strategy
* **Current State:**
  * Sandeep, **Shraddha**, and **Satish** are running an India-specific POC (to be presented to **Chris McLaren**) using **GitHub Copilot** and **Claude** [1].
  * They are building **7–8 autonomous agents** inside a **VS Code extension**: given a Jira number, the agents handle planning, probing questions (with minimal human-in-the-loop), design, development, documentation, and PR creation up to the lead [1].
  * Compared to **Mike Slaney’s** solution (a web page that loads Jira items, currently works only on Claude, and may require more onboarding steps), Sandeep’s approach is kept close to the developer in VS Code and is tool-agnostic—running on Copilot, Claude (MD5), and extending to **Devin** this week [5].
  * **Core Narrative:** Enabling engineers with tools alone will hit a ceiling; **autonomous agents** embedded in every team under the new micro-structure are what will maximize efficiency [6].
* **Next Steps:**
  * Sandeep will share the documentation and MD/MD5 files with Ashish [6, 7].
  * Ashish will research the solution and build tailored presentation slides for both **developer** and **executive** audiences [6, 7].

### 3. Data Accelerators & Adoption Challenges
* **Current State:**
  * The enterprise is pushing to migrate away from **Informatica** to a **Sparkflow** converter, and the team has also built utilities for **SS packages** [8].
  * Several initiatives are kept **India-specific** initially to build connect with Indian leadership before bringing them to US leadership (such as Prasad) once they gain traction [9].
* **Issues:**
  * Accelerator adoption hits roadblocks due to complexity mismatches [8]. When the Informatica-to-Sparkflow converter was presented at the "Under the Hood" forum, teams noted heavy use of database-specific **stored procedures** in their mappings [8].
  * Because Sparkflow is a serverless framework focused strictly on distributed processing, it does not support executing stored procedures [8].

### 4. Satish’s Expectations, Risks & Product Value
* **Current State & Risks:**
  * **Satish** is detail-oriented, direct, and blunt—even one level down [10, 11]. He challenges spending and questions whether specific AI products are actually needed [10, 12].
  * **PTA / ADS Contract:** Satish is not convinced of PTA’s value (similar to Sandeep and Shraddha), viewing it as basic information collection rather than scanning pipelines to generate contracts [10, 13]. As a result, he has lost interest and left it to **Nitin** and contractors [13].
  * **Token & Cost Philosophy:** Satish has been vocal in the **DD council** against wasting tokens [14]. The team’s philosophy must be to **"make the villain very big"** first—securing consensus on a major problem before building a solution [14].
  * **Team Size & Book of Work:** Satish questioned Sandeep and Shraddha on why such a large team is needed for synthetic data generation given the current book of work [15]. Sandeep acknowledged that without a solidified book of work, sustaining the team (plus potentially adding 12–13 more people) will be difficult [15, 16].
  * **Hands-On Requirement:** Satish expects PEs and leads to be hands-on; several PEs were excluded from the agent-building group because they are not hands-on [17, 18].
  * **Productivity Analysis:** To generate enterprise value if the book of work is thin, Satish is driving an AI-based **productivity analysis** of developer stories (since story points can be inflated) to measure true effort and AI usage [18].
* **SynthIQ & SAS Cruncher Justification:**
  * Ashish believes he can justify **synthetic data generation (SynthIQ)** and **SAS Cruncher** [16].
  * **SynthIQ** has grown significantly—teams are asking if it can replace **Delphix** because pulling production data into lower environments is slow and risky (e.g., PII exposure if a developer misses a column configuration) [16]. SynthIQ delivers production-like data on day one while eliminating that risk and saving costs [16, 19].
  * **Tachyon / Chintan Mehta’s team** wants SynthIQ because obtaining real production data structures for AI model development (e.g., modeling marketing campaign impact on home lending origination) normally takes months [19, 20].
* **Next Steps:**
  * Ashish will refine his existing **SynthIQ** PPT/value statement with specific details on which LOBs have reached out and the current value added, then share it with Sandeep [17].

### 5. Contributing Beyond the Core Team
* **Current State:**
  * Last year, Sandeep led the **Ignite** program for engineers interested in spending extra time on automation and AI use cases [21]. Due to limited funding, initiatives like Informatica-to-Sparkflow and Lumio were executed as **stretch assignments** [22].
* **Next Steps:**
  * Ashish can share his areas of interest outside his primary deliverables, and Sandeep will plug him into relevant stretch assignments [22].

### 6. Organizational Structure & Leadership Transitions
* **Three Pillars Overview:**
  1. **Enterprise Data Governance:** Led by **Loren** (US) and **Nitin** (India) [23]. Business/product is led by **Suresh** (with **Nitina** under him), and technology is led by **Prasad** [23]. Covers ADMF, SDMC, and Information Marketplace [23].
  2. **Middle Pillar:** Led by **Chris McLaren** [24]. Includes **EDAS** (led by **DIM** in US / **Suresh Prakash Jagan** in India on product, and **Damian Ga** as Sandeep’s US tech counterpart), **DPC** (**Bedros** in US; **Ashish Katra** under Satish in India), and **General Platform** (**Lakshman** in India; new US leader replacing **MC Shankar**, who passed away) [24-26]. DPC and General Platform are tech-only without a product side [26].
  3. **Grow Pillar (Pillar 3):** Includes **BIC** (**Sakur Karnney** / **Shall Kernney** on tech; **Sue** in US and **Rashid** in India on business) and **AI** (recently stood up, where Ashish sits) [26, 27].
* **Leadership Changes & Bandwidth:**
  * With **Jasmine** departing, **Chris Brown** and **Prasad** sit under different pillar managers (**Stefan** in Pillar 2 for Prasad; **Sue** in Pillar 3 for Chris Brown, though Sue is close to retirement) [27].
  * An opening for Jasmine’s role is posted on LinkedIn, and Sandeep expects that hire to eventually become the pillar leader (with Chris Brown and **Charity** reporting into them) [27, 28].
  * Previously Jasmine led both EDAS and AI; now Sandeep is onboarding **Damian** on EDAS while shifting more focus to the growing AI team [28, 29]. **AI** and **AMIA** are the only areas in growth mode while other areas face reductions [29].

### 7. Pod Structure & Ashish’s Role
* **Current State:**
  * Sandeep and Satish envision Ashish as a **pod lead (L2 level)** in Bangalore with two team members, alongside **Ravi** as another pod lead [29, 30].
  * Ashish is expected to operate at a broader India-wide level (beyond what Ravi covers) and partner with Ravi as a backup to build a strong India leadership structure [30].
  * Ashish confirmed he wants to remain hands-on with code [31]. Sandeep noted that **Harish** and **Prasad** speak highly of Ashish [31].
  * If convinced by a strong storyline, Satish will champion the work to **Akash Ghana** (his India reporting line; globally he reports to Akash/Chris) and bring the team into local leadership calls [12].

### 8. Key Technical Contacts, Team & Whom to Avoid
* **Recommended Hands-On PEs (Bangalore):** **Satish**, **Abhishek**, and **Sep/Separ** [32, 33].
* **Avoid:** Two PEs in **Hyderabad** (Sandeep advised Ashish not to go to them) [33].
* **Technical Managers:** **Rup (Rrook Gandala)**—considered the most technical manager under Sandeep—and **Shraddha** (built lineage in 2 days and demoed to Chris McLaren) [33, 34].
* **Hyderabad Lead Engineers (under Rup):** **Arun Kuru (Aruna Kulur)** and **Savani**, who built **Lumio** and are well-regarded by Satish [35]. Arun Kuru also created a workaround using the **GHCP endpoint** for local coding/learning when teams could not obtain a Tachyon key (which required >\$5M in savings) [36, 37].
* **Bangalore Team:** **Gori Nagre** (campus grad) and **Priya Sharma** (previously under Sandeep/Rome; energetic) [38]. Ashish is expected to mold and train the team [38].
* **Next Steps:**
  * Ashish can introduce himself to **Rup** and **Buu** (on the fourth floor), and Sandeep offered to set up an introductory call with Rup [34, 35].

### 9. Visibility Forums & Closing
* **Leads Forum:** Monthly forum led by Satish (with Sandeep, P4s, and P5s) for demos and discussing blockers; Sandeep will add Ashish to this forum [37-39].
* **Monthly L3 Review:** Starting in **2027**, AI will have its own separate monthly review with Satish (previously combined with EDAS), using Satish’s predefined template [40]. Sandeep expects Ashish to attend and be the main speaker for key initiatives [40].
* **Satish 1-on-1:** Sandeep will notify Ashish when Satish visits Bangalore so Ashish can schedule a 1-on-1 [39].

---

## Summary of Current State & Critical Issues
* **Metadata & 2027 Pipeline Uncertainty:** Vendor delivery for metadata services (Q1/Q2 2027) lacks confidence, Chris Brown has not sent the 2027 OC use cases, and business stakeholders need help defining requirements [2, 3].
* **Accelerator Adoption Roadblocks:** Informatica-to-Sparkflow conversion struggles with stored procedures that Sparkflow does not support [8].
* **Leadership Scrutiny & Book of Work Risk:** Satish is skeptical of low-value tools (e.g., PTA), strict on token waste, and questioning headcount/team size without a solidified book of work [10, 13-15].
* **Org Transition:** Jasmine’s departure and Sue’s upcoming retirement create shifting reporting lines while Sandeep balances onboarding Damian on EDAS with scaling the AI team [27-29].

---

## Consolidated Next Steps & Action Items

| Owner | Action Item | Reference |
| :--- | :--- | :--- |
| **Sandeep** | Share documentation and MD/MD5 files for the VS Code autonomous agents POC with Ashish. | [6, 7] |
| **Sandeep** | Share 2027 details once heard back from Chris and Prasad. | [9] |
| **Sandeep** | Add Ashish to the monthly **Leads Forum** with Satish. | [37, 38] |
| **Sandeep** | Set up an introductory call between Ashish and **Rup** (if helpful) and notify Ashish when Satish visits Bangalore. | [35, 39] |
| **Sandeep** | Include Ashish as a main speaker in the **2027 AI L3 monthly reviews** with Satish. | [40] |
| **Ashish** | Research the autonomous agents POC files and build tailored presentation slides for developers and executives. | [6, 7] |
| **Ashish** | Refine the **SynthIQ** value-proposition PPT with specific LOB outreach details and current value delivered, then share with Sandeep. | [17] |
| **Ashish** | Connect with **Rup**, **Buu**, **Arun Kuru**, and **Savani**, and avoid the two Hyderabad PEs flagged by Sandeep. | [33-35] |
| **Ashish** | Mold and train the Bangalore team (**Gori Nagre** and **Priya Sharma**) and share any stretch-assignment interests with Sandeep. | [22, 38] |
| **Ashish** | Schedule a **1-on-1 with Satish** when he next visits Bangalore. | [39] |

---

