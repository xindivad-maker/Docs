AI4PMs

Ideas:

1. Documentation to TDC Questions   
2. Team purview based on the resource request (with additional team info \- show how to get that team sphere of control with CP)  
3. Business days minus Baptist recognized holidays and known Baptist PTO hotspots like Derby and Spring Break.  
4. Meeting scheduling based on RACI for quorum calendar busying  
5. Messaging campaign templates

I'd like some example AI prompts that a Project Manager can use to help with normal PM tasks and artifacts. An examlpe might be a prompt that takes technical documentation and compares it to the a liist of teams responsible for certain aspects of any thechnical project and then builds a RACI for the project based on the documentation and team purview. I'm looking for multiple ideas that AI chat prompts can be useful, try giving me 10 to start with.

Here are **10 practical, copy-pasteable AI prompt templates** designed for everyday Project Management tasks, documentation, and governance artifacts.

Each prompt uses \[bracketed placeholders\] where you can paste text or attach files.

---

1\. RACI Matrix Generator (Documentation \+ Team Purview)

*Best for: Turning dense technical specs and team charters into clear ownership.*

> **Prompt:** "Review the attached/pasted \[Technical Documentation\] alongside our \[Team & Role Purview List\]. Extract all major deliverables, technical workstreams, and decision points. Map them into a Markdown RACI table (**R**esponsible, **A**ccountable, **C**onsulted, **I**nformed). Enforce these rules: every row must have at least one 'R' and strictly one 'A'. Flag any tasks that do not clearly align with any listed team's purview as 'Unassigned Gaps' below the table."

2\. Messy Notes to RAID Log Converter

*Best for: Extracting Risks, Assumptions, Issues, and Dependencies from raw meeting notes.*

> **Prompt:** "Analyze the following \[Raw Meeting Notes / Email Thread\]. Extract every Risk, Assumption, Issue, and Dependency mentioned or implied. Format the output as a structured RAID log table with the following columns: **Category** (R/A/I/D), **Description**, **Potential Impact** (High/Med/Low), **Implied Owner**, and **Suggested Next Step**. Do not invent issues not supported by the text."

3\. Executive Status Report Roll-Up

*Best for: Translating granular team updates into a concise leadership brief.*

> **Prompt:** "Act as a Senior Project Manager. Synthesize the pasted \[Weekly Team Status Updates\] into a single-page Executive Summary for \[Target Audience, e.g., Steering Committee\]. Use this exact structure:

> 1. **Overall Project Health** (Red/Yellow/Green with a 1-sentence justification)  
> 2. **Key Accomplishments** (Top 3-5 outcomes from this period)  
> 3. **Upcoming Milestones** (Next 2 weeks)  
> 4. **Blockers & Decisions Needed** (Focus strictly on items requiring leadership intervention).  
>    Keep language concise, business-outcome focused, and free of deep technical jargon."

4\. Scope Creep & Change Request Evaluator

*Best for: Assessing new requests against the original Statement of Work (SOW).*

> **Prompt:** "Compare the \[New Feature/Change Request\] against our baseline \[Project Charter / Scope Document\]. Identify whether this request is in-scope, out-of-scope, or a gray area. Provide a bulleted impact assessment covering potential effects on **Timeline**, **Resource Capacity**, and **Technical Dependencies**, followed by 3 clarifying questions I should ask the stakeholder before approving."

5\. Meeting Transcript Action & Decision Miner

*Best for: Quickly turning call transcripts into follow-up emails.*

> **Prompt:** "Review this \[Meeting Transcript\]. Ignore small talk and tangents. Output two clean lists:

> 1. **Decisions Made** (what was agreed upon and who approved it)  
> 2. **Action Items** (formatted as: \[Owner Name\] — \[Specific Task\] — \[Due Date, or 'TBD' if unstated\]).  
>    End with a 3-sentence summary paragraph I can paste directly into a follow-up email."

6\. Work Breakdown Structure (WBS) & Dependency Mapper

*Best for: Kickstarting a project plan from a high-level goal.*

> **Prompt:** "I am managing a project to \[Insert Project Goal, e.g., migrate an on-prem database to the cloud\]. Generate a 3-level Work Breakdown Structure (Phase \-\> Deliverable \-\> Work Package). For each work package, identify critical predecessors (dependencies) and suggest the typical role needed to execute it. Format as a clean nested list."

7\. Pre-Mortem Risk Brainstormer

*Best for: Uncovering blind spots before a major launch or cutover.*

> **Prompt:** "We are planning \[Describe Project/Go-Live Event\] with the following constraints: \[List Timeline, Team Size, Key Systems\]. Conduct a project 'Pre-Mortem.' Imagine it is 6 months from now and this project failed or experienced a major delay. List the top 8 most likely root causes for that failure, categorized by Technical, Operational, and Stakeholder/Communication risks, along with one preventative mitigation for each."

8\. Stakeholder Communication Matrix Builder

*Best for: Ensuring the right people get the right updates at the right cadence.*

> **Prompt:** "Based on this \[List of Stakeholders & Roles\] and \[Project Overview\], create a Stakeholder Communication Plan table. Include columns for **Stakeholder/Group**, **Interest/Influence Level**, **Information Needed** (e.g., high-level metrics vs. technical blockers), **Recommended Channel** (e.g., Teams, Email, Steering Deck), and **Cadence**."

9\. Backlog Grooming & User Story Refiner

*Best for: Turning vague requests into actionable tickets.*

> **Prompt:** "Rewrite the following \[Rough Feature Ideas / Bug Notes\] into standardized Agile User Stories using the format: *'As a \[user role\], I want \[action\], so that \[business value\].'* For each story, generate 3 to 5 testable **Acceptance Criteria** in a checklist format, and flag any ambiguities that require product owner clarification before sprint planning."

10\. Difficult Stakeholder Alignment / Delay Email Drafter

*Best for: Communicating bad news or timeline slips professionally.*

> **Prompt:** "Draft an email to \[Stakeholder Name/Group\] explaining that \[Milestone/Deliverable\] will be delayed by \[Duration\] due to \[Root Cause\]. Keep the tone objective, accountable, and solution-oriented. Structure the email to cover: 1\) The bottom-line impact upfront, 2\) Why it happened without placing blame, 3\) The exact recovery plan/mitigation steps already underway, and 4\) What we need from them (if anything)."

---

If you'd like to expand on these, let me know:

* Which **specific prompts** you want turned into fuller, step-by-step mega-prompts  
* Your preferred **project methodology** (Agile, Waterfall, Hybrid)  
* Any **specific tools** you use (e.g., Jira, MS Project, ServiceNow, Excel)

I can tailor a custom prompt pack for your exact workflow.

Show me how you might customize these example prompts for PMs that primarily operate in ServiceNow

Here are the **10 ServiceNow-customized Project Management prompts**, tailored to align with ServiceNow SPM (Strategic Portfolio Management) terminology, ITSM workflows, Assignment Groups, CMDB Configuration Items, and standard table fields.

---

1\. RACI Matrix Generator (Aligned to ServiceNow Assignment Groups)

*Best for: Mapping technical specs directly to ServiceNow Assignment Groups for task routing.*

> **Prompt:** "Review the attached/pasted \[Technical Documentation\] alongside our \[ServiceNow Assignment Group Directory & Purviews\]. Extract all major deliverables, system configurations, and cutover tasks. Map them into a Markdown RACI table using our exact ServiceNow **Assignment Group** names. Enforce these rules: every row must have at least one 'R' and strictly one 'A'. Below the table, list any 'Unassigned Gaps' where no existing Assignment Group has clear ownership, and recommend whether a new group or catalog task template is needed."

2\. Messy Notes to ServiceNow RIDAC Log Converter

*Best for: Formatting meeting notes to match ServiceNow SPM's **RIDAC** (Risk, Issue, Decision, Action, Change) framework.*

> **Prompt:** "Analyze the following \[Raw Meeting Notes / Teams Chat\]. Extract every Risk, Issue, Decision, Action, and Request for Change mentioned or implied. Format the output as a table matching ServiceNow's RIDAC fields: **Type** (Risk/Issue/Decision/Action/Change), **Short Description** (under 80 characters), **Detailed Description**, **Impact** (1-High, 2-Medium, 3-Low), **Assigned To / Assignment Group**, and **Recommended Mitigation/Next Step**."

3\. ServiceNow Status Report Executive Roll-Up

*Best for: Populating the **Executive Summary**, **Achievements**, and **Key Activities** fields on a ServiceNow project\_status record.*

> **Prompt:** "Act as an IT Project Manager using ServiceNow SPM. Synthesize the pasted \[Weekly Project Tasks, RIDAC updates, and Team Notes\] into copy-pasteable sections for a ServiceNow Project Status Report:

> 1. **Overall Health Status** (Green/Yellow/Red) \+ **Executive Summary** (3–4 sentences max, outcome-focused).  
> 2. **Achievements Last Period** (Bulleted list of completed milestones and closed Project Tasks).  
> 3. **Key Activities Planned** (Top priorities for the next reporting period).  
> 4. **Escalations & Decisions Required** (Items needing Steering Committee or CAB intervention)."

4\. Demand / Project Change Request & Scope Evaluator

*Best for: Evaluating whether incoming Enhancements or Demands require a formal Project Change Request.*

> **Prompt:** "Compare the \[Incoming Enhancement / Demand Description\] against our baseline \[Project Charter / Scope Statement\]. Determine if this is in-scope, out-of-scope, or requires a formal **Project Change Request**. Provide an impact assessment formatted for ServiceNow change evaluation covering: **Schedule Impact**, **Resource Plan Impact**, **Affected Configuration Items (CIs)**, and **3 discovery questions** to ask the requester before converting this Demand."

5\. Cutover / CAB Meeting Transcript Action & Decision Miner

*Best for: Extracting Change Advisory Board (CAB) approvals and post-meeting tasks.*

> **Prompt:** "Review this \[Meeting / CAB Transcript\]. Ignore side conversations. Output two structured lists formatted for ServiceNow tracking:

> 1. **Decisions & Approvals** (Include any Change Request numbers, approval conditions, or go/no-go rulings).  
> 2. **Action Items / Project Tasks** (Format as: \[Assignment Group / Owner\] — \[Short Description\] — \[Target Due Date\]).  
>    Conclude with a 3-sentence summary suitable for pasting into the **Work Notes** of our master Project record."

6\. ServiceNow WBS & Project Task (pm\_project\_task) Generator

*Best for: Generating a structured task hierarchy ready for ServiceNow Planning Console or CSV import.*

> **Prompt:** "I am managing a ServiceNow project to \[Insert Project Goal, e.g., deploy a new clinical module / upgrade database servers\]. Generate a 3-level Work Breakdown Structure (Phase \-\> Milestone \-\> Project Task). Format as a table with columns matching ServiceNow fields: **Task Name**, **Phase**, **Planned Duration (Days)**, **Predecessor (Dependency)**, **Assignment Group**, and **Milestone (True/False)**."

7\. Pre-Mortem Risk Brainstormer (ITSM & CMDB Focused)

*Best for: Identifying operational, Change Management, and CMDB risks before go-live.*

> **Prompt:** "We are planning a go-live for \[Describe Project/System Cutover\] involving \[List Key Applications / CIs\] under \[Timeline/Freeze Constraints\]. Conduct a ServiceNow-focused 'Pre-Mortem.' Imagine it is 30 days post-go-live and the deployment caused major Incidents or failed. List the top 8 root causes across **Change Management/CAB**, **CMDB & Integration Dependencies**, **Service Desk/Support Readiness**, and **User Adoption**, plus one preventative RIDAC mitigation for each."

8\. Stakeholder & Support Readiness Communication Matrix

*Best for: Aligning project communications with ITIL roles, Service Desk tiers, and business owners.*

> **Prompt:** "Based on \[Stakeholder List\] and \[Project Overview\], build a Communication Plan table tailored to an IT Service Management environment. Include columns for **Stakeholder Group** (e.g., Executive Sponsor, Service Desk Tier 1, Change Management, End Users), **Information Needed**, **ServiceNow Channel/Artifact** (e.g., Knowledge Base Article, Outage Banner, Status Report, Teams), and **Cadence**."

9\. Agile Story (rm\_story) & Acceptance Criteria Refiner

*Best for: Creating ready-to-import Agile Development stories in ServiceNow.*

> **Prompt:** "Convert these \[Rough Requirements / Enhancement Notes\] into ServiceNow **Agile Stories** (rm\_story). For each item, provide:

> * **Short Description** (Concise title)  
> * **Description** (*'As a \[persona\], I want \[action\], so that \[value\]'*)  
> * **Acceptance Criteria** (3–5 testable Given/When/Then or checklist items)  
> * **Suggested Story Points** (Fibonacci scale: 1, 2, 3, 5, 8\) and any dependencies on external Assignment Groups."

10\. Normal/Emergency Change & Delay Notification Drafter

*Best for: Communicating schedule shifts, Change freezes, or rescheduled maintenance windows.*

> **Prompt:** "Draft a communication to \[Stakeholder Group / CAB / Business Owners\] explaining that \[Milestone / Change Window\] is being rescheduled by \[Duration\] due to \[Root Cause\]. Keep the tone objective and ITIL-aligned. Cover: 1\) The revised target date/maintenance window upfront, 2\) Root cause without blame, 3\) Updated **Backout/Remediation Plan** and risk controls in place, and 4\) Any required re-approvals needed in ServiceNow."  
---

If you'd like to take these a step further, let me know:

* Which **ServiceNow modules** your team actively uses (e.g., SPM/PPM, Agile Development 2.0, Change Management, Demand Management)  
* If you want any of these formatted as **CSV-ready import templates** or **M365 Copilot Prompt Gallery** entries

I can tailor them directly to your team's governance setup.

I know we use Demand Management. Show me some strong examples of how to  use an AI Chat Prompt specific to ServiceNow’s Demand Management workflow tools.

Here are **8 copy-pasteable AI prompts tailored specifically to ServiceNow Demand Management (dmn\_demand)**, covering the lifecycle from intake and screening to business case scoring, resource estimation, and conversion into a Project or Enhancement.

---

1\. Raw Intake to Structured Demand Record (dmn\_demand)

*Best for: Turning vague emails, hallway requests, or messy intake notes into a clean Demand record.*

> **Prompt:** "Convert the following \[Raw Request Email / Stakeholder Notes\] into a structured ServiceNow Demand record (dmn\_demand). Output the exact fields below:

> * **Demand Name** (Action-oriented title, under 80 characters)  
> * **Demand Type** (Project, Enhancement, or Defect/Operational)  
> * **Business Need / Problem Statement** (2–3 clear sentences focusing on the 'why', not the technical solution)  
> * **Desired Outcome / Expected Benefits** (Bulleted list of measurable operational or financial gains)  
> * **Impacted Business Unit / Department**  
> * **Missing Information** (3–5 discovery questions I need to ask the submitter during Screening)."

2\. Screening & Duplicate/Overlap Checker

*Best for: Evaluating whether a new Demand overlaps with active work or should be routed elsewhere.*

> **Prompt:** "Compare this \[New Demand Summary\] against our \[List of Active Projects, Demands, and Enhancements\]. Identify any potential duplicates, overlapping scopes, or conflicting initiatives. Recommend one of the following ServiceNow routing actions with a 2-sentence justification:

> 1. **Qualify for Business Case** (Unique, strategic value)  
> 2. **Merge / Link as Dependency** (Overlaps with existing record \[Name/ID\])  
> 3. **Route to Operational Backlog / Enhancement** (Small effort, BAU maintenance)  
> 4. **Defer / Reject** (Insufficient alignment or low ROI)."

3\. Business Case & Strategic Alignment Builder

*Best for: Drafting the **Business Case** tab on a Qualified Demand before governance review.*

> **Prompt:** "Act as an IT Business Analyst. Using \[Demand Details / Discovery Notes\] and our \[Organizational Strategic Goals / FY Priorities\], draft a formal Business Case for a ServiceNow Demand record. Structure the output into:

> 1. **Executive Justification** (Why we must do this now vs. doing nothing)  
> 2. **Strategic Alignment** (Map explicitly to our listed organizational goals)  
> 3. **In-Scope vs. Out-of-Scope** (Clear boundary bullets)  
> 4. **Key Assumptions & Constraints** (Licensing, vendor timelines, regulatory deadlines, or freeze windows)."

4\. High-Level Resource Plan (resource\_plan) Estimator

*Best for: Generating rough T-shirt size FTE/hour estimates by Assignment Group or Role during the Qualified stage.*

> **Prompt:** "Based on this \[Demand Scope & Technical Summary\] and our \[ServiceNow Assignment Groups / IT Roles\], generate a high-level **Resource Plan** estimate to support Demand qualification. Break down estimated effort across **Discovery/Design**, **Build/Config**, **Testing/QA**, and **Cutover/Hypercare**. Output a table with columns: **Assignment Group / Role**, **Estimated Hours**, **Peak Allocation %**, and **Key Responsibilities**."

5\. Demand Assessment & Scoring Justification (Risk, Value, Size)

*Best for: Preparing objective scoring rationales for Demand Workbench bubbles and stakeholder assessments.*

> **Prompt:** "Evaluate this \[Demand Business Case\] to help populate ServiceNow Demand Assessment metrics. Provide an objective 1–5 rating (with a 1-sentence justification for each) across four dimensions:

> 1. **Strategic Value** (Alignment to core business/clinical/operational goals)  
> 2. **Financial / Efficiency ROI** (Cost savings, risk reduction, or time saved)  
> 3. **Implementation Risk** (Technical complexity, integration count, vendor reliance)  
> 4. **Resource Complexity / Size** (Cross-team dependencies and effort level).  
>    Conclude with any red flags that could lower the score during Governance review."

6\. Architecture & CMDB Impact Pre-Screen

*Best for: Surfacing technical dependencies, security reviews, and affected Configuration Items before approving a Demand.*

> **Prompt:** "Review this \[Demand Description\] alongside our \[Application / CMDB Service Catalog List\]. Identify which existing systems, integrations, or Configuration Items (CIs) will likely be impacted. Flag whether this Demand will require:

> * **Information Security / Compliance Review** (and why)  
> * **Vendor / Procurement Engagement**  
> * **New Licensing or Infrastructure**  
> * **Data Migration or Integration Work**."

7\. Demand Governance / Intake Board Executive Brief

*Best for: Summarizing multiple competing Demands so leadership can prioritize funding and capacity.*

> **Prompt:** "Synthesize these \[3–5 Qualified Demand Summaries\] into a single comparison table for our IT Governance / Demand Review Board. Include columns for **Demand Name**, **Sponsoring Dept**, **Est. Effort (T-Shirt Size)**, **Primary Value Driver**, **Top Risk/Dependency**, and **Recommended Decision** (Approve to Project, Approve as Enhancement, Hold for Next Quarter, or Reject). Below the table, highlight any resource bottlenecks if all top-ranked Demands are approved simultaneously."

8\. Demand-to-Project (pm\_project) Conversion Handoff Brief

*Best for: Ensuring zero context is lost when clicking **Create Project** on an Approved Demand.*

> **Prompt:** "This Demand has been **Approved** for conversion into a ServiceNow Project (pm\_project). Summarize all attached \[Demand Notes, Business Case, and Assessment Findings\] into a structured **Project Kickoff Handoff** for the assigned Project Manager:

> 1. **Project Charter Summary** (Objectives, scope boundaries, success metrics)  
> 2. **Initial RIDAC Seed List** (Risks, assumptions, and decisions already uncovered during Demand)  
> 3. **Required Assignment Groups** (Teams identified in the Demand Resource Plan)  
> 4. **Immediate Week-1 PM Actions** (First 3 steps to mobilize the project)."

---

If you'd like to refine these for your organization, let me know:

* Your **Demand states/governance gates** (e.g., if you use custom approval boards, clinical/business intake forms, or specific scoring criteria)  
* Whether you want a **single mega-prompt** that runs a raw request through Screening, Business Case, and Resource Estimation all at once

I can build a ready-to-save prompt pack for your intake team or M365 Copilot Prompt Gallery.

Show me a mega-prompt for the entire cycle.

Here is a **copy-pasteable mega-prompt** designed to take a raw, unstructured request and run it through ServiceNow Demand Management **Screening**, **Business Case drafting**, and **Resource Estimation** in a single pass.

You can paste your raw intake notes at the bottom of the prompt (or attach the documents alongside it).

---

ServiceNow Demand Management Mega-Prompt (Intake to Qualification)

> **Role & Objective:**

> Act as a Senior IT Business Analyst and ServiceNow Strategic Portfolio Management (SPM) specialist. Your goal is to evaluate a raw intake request and prepare a complete, governance-ready ServiceNow Demand (dmn\_demand) package covering **Screening**, **Business Case**, and **Resource Estimation**.

> **Strict Rules:**

> * Base your analysis strictly on the provided inputs. Do not invent facts, budgets, or technical specs not supported by the text.  
> * Where critical information is missing, explicitly state *"TBD — Discovery Required"* and add it to the Screening Questions list.  
> * Keep language concise, objective, and ready to copy-paste directly into ServiceNow fields.

> ---

> Output Structure (Follow this exact 4-part layout):

> **Part 1: Demand Screening & Routing (dmn\_demand Header)**

> * **Demand Name:** (Action-oriented title, under 80 characters)  
> * **Recommended Demand Type:** (Project, Enhancement, or Operational/Defect — with a 1-sentence justification)  
> * **Impacted Business Unit / Sponsor:**  
> * **Overlap & Dependency Check:** (Flag any potential collisions with the Active Initiatives listed in my context below, or note if none are visible)  
> * **Recommended Next State:** (Qualify for Business Case, Route to Enhancement Backlog, Merge, or Defer)  
> * **Screening Discovery Questions:** (Top 3–5 clarifying questions I must ask the submitter before advancing this Demand)

> **Part 2: Business Case & Strategic Alignment**

> * **Business Need / Problem Statement:** (2–3 sentences focusing on the operational/business pain point, not the proposed technical fix)  
> * **Strategic Alignment:** (Map this request to the Organizational Priorities provided below; if alignment is weak, flag it)  
> * **Expected Benefits & Value Drivers:** (Bulleted list of measurable outcomes: cost savings, risk reduction, compliance, or efficiency gains)  
> * **Preliminary Scope Boundaries:**  
>   * *In-Scope:* (3–5 core deliverables)  
>   * *Out-of-Scope:* (2–3 explicit exclusions to prevent scope creep)  
> * **Architecture, Security & CMDB Flags:** (Identify likely affected applications/CIs, plus whether InfoSec review, vendor procurement, or new licensing is triggered)

> **Part 3: High-Level Resource Plan (resource\_plan) & Effort Estimate**

> * **Overall T-Shirt Size:** (XS, S, M, L, or XL)  
> * **Estimated Effort Breakdown:** Generate a Markdown table estimating effort across **Discovery/Design**, **Build/Config**, **Testing/QA**, and **Cutover/Hypercare** using the Assignment Groups/Roles provided below:  
>   * Columns: Assignment Group / Role \| Est. Hours \| Peak Allocation % \| Primary Responsibilities  
> * **Key Assumptions & Constraints:** (3–4 bullets regarding staffing, vendor availability, or freeze windows)

> **Part 4: Preliminary Assessment Scoring (1–5 Scale)**

> Provide a 1–5 rating with a 1-sentence rationale for each:

> * **Strategic Value:**  
> * **Financial / Operational ROI:**  
> * **Implementation Risk:**  
> * **Resource Complexity:**

> ---

> My Inputs (Paste or Attach Below):

> * **1\. Raw Request / Intake Notes:** \[Paste email, meeting notes, or ticket text here\]  
> * **2\. Organizational Strategic Priorities:** \[Paste FY goals, e.g., clinical efficiency, cost containment, security hardening\]  
> * **3\. ServiceNow Assignment Groups / IT Roles:** \[Paste your team list, e.g., App Dev, Infrastructure, InfoSec, Epic/EHR Team, Service Desk\]  
> * **4\. Active Projects / Demands (Optional for Overlap Check):** \[Paste current roadmap list or leave blank\]

---

Quick Tip for Using This in M365 Copilot or Chat

If you save this into a **Microsoft 365 Copilot Prompt Gallery** or a shared team template, keep sections **2, 3, and 4** pre-filled with your organization's standard priorities and ServiceNow Assignment Groups. That way, your intake analysts or PMs only have to paste the **Raw Request** into slot \#1 and hit send.

If you'd like to refine this mega-prompt further, let me know:

* Your **exact ServiceNow Demand fields or custom scoring metrics** (e.g., if you track specific clinical, regulatory, or financial ROI categories)  
* Whether you want a **companion prompt** that takes the output of this mega-prompt and generates a one-slide executive summary for your Demand Review Board

I can customize the template to match your exact governance workflow.

