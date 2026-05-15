# Employee Onboarding AI Agent

## Business challenge

New hires and HR staff need a conversational AI agent that can answer questions about onboarding steps and company policies. The agent should draw from both SAP SuccessFactors onboarding data (tasks, journeys) and uploaded policy documents (PDF, Word). Beyond Q&A, the agent must also be able to mark onboarding tasks as complete in SuccessFactors and escalate or notify HR when issues arise.

## Key Milestones

1. **Question Received** – Employee or HR staff submits an onboarding question to the agent.
2. **Information Retrieved** – Agent fetches relevant data from SuccessFactors (tasks, journeys) and/or the document knowledge base (policies, guides).
3. **Answer Delivered** – Agent responds with accurate, contextual guidance to the user.
4. **Task Completed** – Agent marks an onboarding task as complete in SuccessFactors upon confirmation from the user.
5. **HR Escalated** – Agent detects unresolved issues or explicit requests and notifies/escalates to an HR coordinator.

## Business Architecture (RBA)

### End-to-End Process

Recruit to Retire

### Process Hierarchy

```
Recruit to Retire
└── Recruit to Onboard (generic)
    └── Onboard talent (generic) [BPS-387]
        └── Onboard workforce
└── Plan to Optimize Workforce (generic)
    └── Develop HR strategy and plans (generic) [BPS-384]
        └── Manage workforce strategy and policies
└── Develop to Grow (generic)
    └── Identify and grow talent (generic) [BPS-389]
        └── Manage employee performance
```

### Summary

The onboarding agent maps primarily to the "Recruit to Onboard" phase of the Recruit to Retire E2E process, specifically "Onboard talent" (BPS-387). Policy guidance draws on "Develop HR strategy and plans" (BPS-384), with future growth context from "Identify and grow talent" (BPS-389).

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | API ORD ID | MCP Server ORD ID | Gap? | Notes / assumptions |
| ---------------------- | ----------------------- | ---------- | ----------------- | ---- | ------------------- |
| Retrieve onboarding tasks and journeys from SuccessFactors | SAP SuccessFactors Onboarding (consumption edition) | `sap.sf:apiResource:OnboardingOBX:v1` | — | No | REST/OData API available; no MCP server found — must integrate via direct API calls |
| Retrieve new hire journey progress | SAP SuccessFactors Onboarding | `sap.sf:apiResource:newhirejourney:v1` | — | No | REST API available |
| Mark onboarding tasks as complete | SAP SuccessFactors Onboarding Custom Tasks | `sap.sf:apiResource:customTasks:v2` | — | No | REST API available |
| Answer questions from company policy documents (PDF, Word) | — | — | — | Yes | No standard SAP asset; requires custom RAG/vector search over uploaded documents |
| Escalate / notify HR coordinator | — | — | — | Yes | No standard notification API found; requires custom notification logic (email or SuccessFactors workflow) |

### Key findings

- SAP SuccessFactors is the HR system of record; three relevant REST/OData APIs were found covering onboarding tasks, journeys, and custom task management — no MCP servers are available, requiring direct API integration.
- The document Q&A capability (PDF/Word policies) is a gap that requires a custom RAG pipeline with a vector store.
- Task completion and HR escalation are partially covered by SuccessFactors APIs but need custom orchestration logic.
- No applications were found linked to the Workforce Onboarding business capability in the enterprise landscape, suggesting this is a net-new capability being built.
- The agent must serve two personas (new hires and HR coordinators) with distinct interaction patterns — new hires ask exploratory questions; HR staff need status visibility and escalation handling.
- Fieldglass-based capabilities are not relevant here (internal workforce scenario).

## Recommendations

### Employee Onboarding AI Agent on SAP BTP

#### Executive Summary

Pro-code Python AI agent integrating SuccessFactors and a policy document knowledge base

#### Recommended Solution

Build a Python-based AI agent (A2A protocol) hosted on SAP BTP. The agent integrates with SAP SuccessFactors via its REST/OData Onboarding APIs to fetch onboarding tasks and journeys, and uses a vector-based RAG pipeline to answer questions from uploaded company policy documents (PDF/Word). The agent can mark tasks as complete in SuccessFactors and send escalation notifications to HR coordinators. It serves both new hires (conversational Q&A and task tracking) and HR staff (status queries and escalation triggers).

#### Problem Statement

New hires frequently struggle to understand what onboarding steps they need to complete, where to find company policies, and who to contact for help — resulting in slow time-to-productivity and high volume of repetitive HR inquiries. HR coordinators lack a scalable way to monitor onboarding progress across many new hires simultaneously.

#### Affected User Roles

- New hires (employees in their first weeks)
- HR managers and onboarding coordinators

#### Important factors

##### Reduces repetitive HR workload through self-service

An AI agent available 24/7 for onboarding questions reduces the burden on HR coordinators to answer the same questions repeatedly across new hire cohorts.

##### Combines structured and unstructured data sources

The agent bridges SuccessFactors (structured task/journey data) with unstructured policy documents via RAG, providing a unified conversational interface that neither system alone can offer.

##### Action-capable beyond Q&A

Task completion and escalation capabilities increase the agent's practical utility, reducing context-switching for new hires who would otherwise need to navigate SuccessFactors directly.

#### Potential risks

##### No MCP servers available for SuccessFactors APIs

Direct REST/OData API integration requires credential management, error handling, and schema maintenance — adding implementation complexity compared to pre-built MCP connectors.

##### Policy document quality and freshness

RAG quality depends entirely on the accuracy and timeliness of uploaded documents. Stale or incomplete policy files will lead to incorrect answers.

#### Recommended solution category

AI Agent

#### Intent fit
85%
