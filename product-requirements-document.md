# Product Requirements Document (PRD)

**Title:** Employee Onboarding AI Agent  
**Date:** 2026-05-15  
**Owner:** HR Technology / People Operations  
**Solution Category:** AI Agent

---

## Product Purpose & Value Proposition

**Elevator Pitch:**  
New hires waste time hunting for onboarding information across multiple systems and asking HR the same questions repeatedly. This AI agent gives employees instant, accurate answers about their onboarding tasks and company policies — and can take action on their behalf directly in SAP SuccessFactors.

**Business Need:**  
New hires frequently struggle to understand what onboarding steps they need to complete, where to find company policies, and who to contact for help — resulting in slow time-to-productivity and a high volume of repetitive HR inquiries. HR coordinators lack a scalable way to guide many new hires simultaneously without becoming a bottleneck.

**Expected Value:**  
- Reduced HR workload from repetitive onboarding inquiries  
- Faster new hire time-to-productivity through self-service guidance  
- Improved employee experience during the critical first weeks  
- Higher onboarding task completion rates via agent-assisted task management  

**Product Objectives (Prioritized):**
1. Provide accurate, instant answers to employee questions about onboarding tasks and company policies
2. Enable employees to mark onboarding tasks as complete through the agent without navigating SuccessFactors
3. Escalate unresolved issues or explicit requests to HR coordinators automatically
4. Serve both new hires and HR staff through a unified conversational interface

---

## User Profiles & Personas

### Primary Persona: Alex — New Hire

Alex is a 27-year-old analyst joining the company in a hybrid role. It is their first week and they have received a long list of onboarding tasks in SAP SuccessFactors, a welcome email, and several PDFs about company policies — but no clear picture of what to do first or who to ask. Alex is comfortable with technology and uses chat apps daily. They are frustrated by having to jump between SuccessFactors, email, and shared drives just to answer basic questions. They need a single point of contact that can tell them what to do next and confirm when tasks are done.

### Secondary Persona: Maria — HR Onboarding Coordinator

Maria is a 35-year-old HR specialist managing onboarding for 15–30 new hires per month. She spends a significant portion of each week answering the same questions via email ("When is the IT equipment arriving?", "Which benefits form do I sign first?"). She needs visibility into where each new hire is in the onboarding journey and a mechanism to be notified when someone is stuck — without being the first line of support for routine questions.

---

## User Goals & Tasks

### For Alex (New Hire):

**Goals:**
- Understand what onboarding steps are outstanding and complete them efficiently
- Get answers to policy questions without waiting for HR
- Confirm task completion without navigating SuccessFactors manually

**Key Tasks:**
- Ask the agent "What tasks do I still need to complete?"
- Ask policy questions (e.g., "How many vacation days do I have in my first year?")
- Say "I've completed the benefits enrollment" and have the agent mark the task done
- Report a blocker and have the agent escalate it to HR

### For Maria (HR Onboarding Coordinator):

**Goals:**
- Reduce volume of routine onboarding questions handled manually
- Be notified promptly when a new hire is stuck or needs HR intervention

**Key Tasks:**
- Receive escalation notifications from the agent with context about the issue
- Trust that the agent is giving new hires accurate, up-to-date information

---

## Product Principles

1. **Accuracy first**: The agent only answers based on verified sources (SuccessFactors data or approved uploaded documents). It never speculates.
2. **Action with confirmation**: The agent confirms with the user before marking tasks complete or triggering escalations.
3. **Transparent sourcing**: The agent tells users whether information came from SuccessFactors or a policy document, so they can verify if needed.
4. **Escalation as a safety net**: When the agent cannot confidently answer, it routes to a human rather than guessing.

---

## Business Context

**Current State:**  
Onboarding is managed in SAP SuccessFactors (tasks, journeys) supplemented by policy documents distributed as PDFs and Word files. New hires must navigate SuccessFactors to track tasks and search email or file shares for policies. HR coordinators serve as the primary support channel for routine questions.

**Strategic Alignment:**  
Reducing HR operational overhead while improving the employee experience in the first weeks aligns with workforce engagement and digital HR transformation goals.

**Success Criteria:**
- 80% of onboarding questions resolved by the agent without human escalation
- Onboarding task completion rate improves measurably within 30 days of deployment
- HR escalation volume for routine questions drops significantly
- New hire satisfaction with the onboarding process improves

---

## Goals and Non-Goals

### Goals (In Scope)

- Answer natural language questions about onboarding tasks and steps from SuccessFactors
- Answer natural language questions about company policies from uploaded documents
- Mark onboarding tasks as complete in SuccessFactors via conversational confirmation
- Escalate unresolved issues or explicit help requests to HR coordinators
- Serve both new hire and HR coordinator user personas

### Non-Goals (Out of Scope)

- Replacing the SAP SuccessFactors onboarding UI entirely
- Managing or authoring policy documents (the agent consumes, not creates)
- Handling payroll, benefits enrollment transactions, or legal compliance filings
- Integration with non-SuccessFactors HR systems
- Building a custom HR portal or dashboard UI

---

## Requirements

### Must-Have Requirements

**R1: Onboarding Task Q&A**

- **Problem to Solve**: New hires do not know which tasks are pending, what each task requires, or in what order to complete them.
- **User Story**: As a new hire, I need to ask the agent about my onboarding tasks so that I understand what to do and when.
- **Acceptance Criteria**:
  - Given the agent has access to SuccessFactors, when a new hire asks "What tasks do I have left?", then the agent returns a clear list of outstanding tasks from their onboarding journey.
  - Given a task exists in SuccessFactors, when the new hire asks for details about a specific task, then the agent provides a clear description.
- **Maps to Objective**: Objective 1
- **Priority Rank**: 1

**R2: Company Policy Q&A**

- **Problem to Solve**: New hires cannot quickly find answers in large policy documents distributed across file shares and email.
- **User Story**: As a new hire, I need to ask policy questions in plain language so that I get immediate answers without searching through documents.
- **Acceptance Criteria**:
  - Given policy documents have been uploaded, when a user asks a policy question, then the agent returns a relevant, grounded answer citing the source document.
  - When the answer cannot be found in any document, the agent acknowledges this and offers to escalate to HR.
- **Maps to Objective**: Objective 1
- **Priority Rank**: 2

**R3: Task Completion via Agent**

- **Problem to Solve**: New hires must navigate SuccessFactors to mark tasks complete, which creates unnecessary friction.
- **User Story**: As a new hire, I need to tell the agent when I've completed an onboarding task so that my progress is updated in SuccessFactors without me logging in separately.
- **Acceptance Criteria**:
  - Given an onboarding task exists, when the user confirms they have completed it, then the agent calls the SuccessFactors Custom Tasks API and marks it complete.
  - The agent confirms the update to the user after the API call succeeds.
- **Maps to Objective**: Objective 2
- **Priority Rank**: 3

**R4: HR Escalation**

- **Problem to Solve**: New hires have no clear channel to reach HR when they encounter blockers or unresolved issues.
- **User Story**: As a new hire, I need the agent to alert HR on my behalf when I have a problem I can't resolve so that I get help without knowing who to contact.
- **Acceptance Criteria**:
  - When a user explicitly requests HR help or the agent cannot resolve a question after one retry, the agent sends a notification to the assigned HR coordinator.
  - The agent informs the user that the escalation has been sent and provides an expected response timeframe.
- **Maps to Objective**: Objective 3
- **Priority Rank**: 4

### High-Want Requirements

**R5: HR Coordinator Status Query**

- **Problem to Solve**: HR coordinators cannot easily check how a specific new hire's onboarding is progressing without logging into SuccessFactors.
- **User Story**: As an HR coordinator, I need to ask the agent about a new hire's onboarding status so that I can quickly identify who needs follow-up.
- **Priority Rank**: 1

---

## Non-Functional Requirements

### Performance
- **Latency**: 95th percentile response time under 5 seconds for Q&A interactions
- **Throughput**: Support at least 50 concurrent conversations

### Reliability
- **Availability**: 99% uptime during business hours
- **Fallback**: When SuccessFactors API is unavailable, the agent answers from the document knowledge base only and informs the user that live task data is temporarily unavailable

### Explainability
- **Traceability**: All answers cite their source (document name or SuccessFactors)
- **Decision Logging**: All tool calls (SuccessFactors API, task completion, escalation triggers) are logged with input and output
- **Uncertainty Communication**: When confidence is low, the agent states it is unsure and offers to escalate

---

## Solution Architecture

**Architecture Overview:**  
A Python-based AI agent (A2A protocol) deployed on SAP BTP. The agent uses a large language model via SAP Generative AI Hub for reasoning and natural language generation. It integrates with SAP SuccessFactors via REST/OData APIs for live task and journey data, and with a vector-based RAG pipeline for policy document Q&A. Escalations are sent via an email or notification service.

**Key Components:**

- **AI Agent (Python, A2A)**: Core reasoning and orchestration logic, deployed on BTP
- **SAP Generative AI Hub**: LLM provider for natural language understanding and response generation
- **SuccessFactors Integration Layer**: Wraps the Onboarding OBX, New Hire Journey, and Custom Tasks APIs
- **Document Knowledge Base (RAG)**: Vector store over uploaded PDF/Word policy documents
- **Notification Service**: Sends escalation alerts to HR coordinators (email or SuccessFactors notification)

**Integration Points:**

- **SAP SuccessFactors Onboarding API** (`sap.sf:apiResource:OnboardingOBX:v1`): Read onboarding task and journey data; direction: read
- **SAP SuccessFactors New Hire Journey API** (`sap.sf:apiResource:newhirejourney:v1`): Read new hire journey progress; direction: read
- **SAP SuccessFactors Custom Tasks API** (`sap.sf:apiResource:customTasks:v2`): Mark onboarding tasks complete; direction: write
- **Document knowledge base**: Ingestion of PDF/Word files; vector search at query time

### Agent Extensibility & Instrumentation

**Agent Extensibility:**
- The agent is designed with extension points to allow future addition of tools (e.g., IT equipment tracking, benefits enrollment queries) without modifying core agent logic.
- HR administrators should be able to add new document sources to the knowledge base without code changes.
- The agent's system instructions and tool list should be extensible via configuration to support department-specific onboarding variants.

**Business Step Instrumentation:**
- All five key business milestones (see Milestones section) must emit structured log statements on achievement and on miss.
- Log format: `[MILESTONE_ID].[achieved|missed]: [description]`
- All SuccessFactors API calls must be traced with request/response metadata for debugging.
- Escalation events must be logged with the triggering condition and recipient.

### Automation & Agent Behaviour

**Automation Level:** Autonomous agent with confirmation checkpoints for write actions

**Actions the system performs without human approval:**
- Retrieve and display onboarding task lists from SuccessFactors
- Answer policy questions from the document knowledge base
- Retrieve new hire journey progress

**Actions that require human review or approval (user confirmation):**
- Mark an onboarding task as complete (agent asks for explicit confirmation before writing to SuccessFactors)
- Trigger an HR escalation (agent informs the user and confirms before sending)

**Model or engine used:** LLM via SAP Generative AI Hub (e.g., GPT-4o or equivalent)

**Knowledge & data sources accessed:**

- **SAP SuccessFactors Onboarding**: Live onboarding tasks and journey steps per employee; owned by HR
- **Policy Document Knowledge Base**: Uploaded PDF/Word files (e.g., employee handbook, benefits guide, IT policies); owned by HR/Legal

**Tools or connectors invoked:**

- **get_onboarding_tasks**: Fetches pending and completed onboarding tasks for the authenticated user from SuccessFactors (read-only)
- **get_new_hire_journey**: Fetches the new hire journey progress from SuccessFactors (read-only)
- **complete_onboarding_task**: Marks a specific onboarding task as complete in SuccessFactors (write — requires user confirmation)
- **search_policy_documents**: Performs vector search over the uploaded policy document knowledge base (read-only)
- **escalate_to_hr**: Sends a notification to the HR coordinator with issue context (write — requires user confirmation)

**Guardrails & fail-safes:**

- The agent never modifies SuccessFactors data without explicit user confirmation in the same conversational turn
- When SuccessFactors API returns an error, the agent surfaces a human-readable message and logs the error; it does not retry silently
- When a policy question cannot be grounded in the knowledge base, the agent acknowledges the gap and offers to escalate rather than hallucinating an answer
- The agent does not answer questions outside the onboarding domain; it redirects to appropriate channels

---

## Milestones

### M1: Question Received

- **Description**: The agent receives and classifies an incoming user question
- **Achieved when**: The user's message has been received and the agent has determined the question type (task query, policy query, task completion, escalation request)
- **Log on achievement**: `M1.achieved: question received and classified — type={question_type}, user={user_id}`
- **Log on miss**: `M1.missed: question classification failed or no input received`

### M2: Information Retrieved

- **Description**: The agent retrieves relevant information from SuccessFactors or the document knowledge base
- **Achieved when**: At least one tool call returns a result with relevant content (tasks, journey data, or document passage)
- **Log on achievement**: `M2.achieved: information retrieved — source={source}, result_count={n}`
- **Log on miss**: `M2.missed: no relevant information found — source={source}, query={query}`

### M3: Answer Delivered

- **Description**: The agent delivers a grounded answer to the user
- **Achieved when**: The agent returns a response citing at least one source and the user acknowledges or asks a follow-up
- **Log on achievement**: `M3.achieved: answer delivered — source={source}, confidence={level}`
- **Log on miss**: `M3.missed: agent could not generate a grounded answer`

### M4: Task Completed

- **Description**: An onboarding task is marked complete in SuccessFactors
- **Achieved when**: The SuccessFactors Custom Tasks API confirms the task status update
- **Log on achievement**: `M4.achieved: task marked complete — task_id={task_id}, user={user_id}`
- **Log on miss**: `M4.missed: task completion failed or was cancelled by user — task_id={task_id}, reason={reason}`

### M5: HR Escalated

- **Description**: An unresolved issue or explicit request is escalated to an HR coordinator
- **Achieved when**: The notification service confirms delivery of the escalation to the HR coordinator
- **Log on achievement**: `M5.achieved: escalation sent to HR — coordinator={hr_id}, issue_summary={summary}`
- **Log on miss**: `M5.missed: escalation failed or was cancelled — reason={reason}`

---

## Risks, Assumptions, and Dependencies

### Risks

- **No MCP servers for SuccessFactors APIs**: Direct REST/OData integration requires credential management and schema maintenance; more implementation effort than pre-built connectors.
- **Policy document freshness**: Stale or inaccurate uploaded documents will result in incorrect agent answers. Requires an HR-owned process for document updates.
- **SuccessFactors API authentication**: OAuth/SAML credential management for each new hire session adds complexity to identity and access management.

### Assumptions

- SAP SuccessFactors Onboarding is actively used and tasks/journeys are configured per employee
- HR will maintain uploaded policy documents and refresh them when policies change
- An LLM is available via SAP Generative AI Hub with sufficient quota for expected usage

### Dependencies

- SAP SuccessFactors tenant with Onboarding module active and APIs accessible
- SAP Generative AI Hub subscription for LLM inference
- SAP BTP environment for agent hosting
- HR team to provide and maintain policy documents for the knowledge base

---

## References

- SAP SuccessFactors Onboarding API: `sap.sf:apiResource:OnboardingOBX:v1`
- SAP SuccessFactors New Hire Journey API: `sap.sf:apiResource:newhirejourney:v1`
- SAP SuccessFactors Custom Tasks API: `sap.sf:apiResource:customTasks:v2`
- SAP BTP AI Agent development (A2A protocol)
- SAP Generative AI Hub documentation
