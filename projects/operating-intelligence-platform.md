# Operating Intelligence Platform — IFP OS

**Status:** Internal product in development; manual validation and AI-assisted development. The target AI architecture described below is a design proposal, not a deployed agent system.

## Problem

Commercial and operational teams need a reliable, actionable view of fragmented data. Manual reconciliation makes it difficult to distinguish repeated records, source corrections and genuine business changes. The objective is to improve decision quality and reduce operational friction without sacrificing traceability or human accountability.

## My role

As a Product Manager with functional business leadership responsibilities, I define the problem, product vision, operating rules, priorities, acceptance criteria and manual review scenarios. I use AI-assisted development to help design and build prototypes, iterate on interfaces and reason about architecture. Engineering capabilities are developed collaboratively and with AI assistance; I do not claim independent ownership of production software engineering.

## 1. Current architecture — data and workflow foundation

The current work focuses on file-based data ingestion, validation, reconciliation, structured information, review workflows and management views.

```mermaid
flowchart LR
    A[File-based inputs] --> B[Validation and staging]
    B --> C[Normalization and reconciliation]
    C --> D[Structured historical data]
    D --> E[Exception review]
    E --> H{Human approval}
    H -->|Approved| F[Published management views]
    H -->|Needs correction| B
    F --> G[Business decisions]
```

Design principles:

- Keep business rules and calculations deterministic wherever they can be expressed reliably in code.
- Preserve historical evidence; distinguish repeated data, new information and corrections.
- Review material exceptions before publication. Do not let an LLM determine financial truth or approve changes.
- Provide traceable information and useful management views before introducing a conversational decision-support layer.

AI currently supports the development process. A user-facing decision-support assistant is a future direction, not a deployed feature.

## 2. Target architecture — AI-assisted operating intelligence

The architectural proposal separates reliable data processing, workflow orchestration and bounded model-assisted reasoning. It applies a key principle from *Building Effective Agents*: choose the simplest architecture capable of meeting the task requirements, rather than treating every problem as an agent problem.

```mermaid
flowchart TD
    UI[Unified user interface] --> API[Application backend]
    API --> AUTH[Authorization and request validation]
    AUTH --> R{Task router}
    R -->|Known rules or simple queries| FAST[Deterministic fast path]
    R -->|Defined language tasks| WF[Workflow engine]
    R -.->|Dynamic tasks if justified| AG[Bounded agent orchestration]
    WF --> CTX[Context manager]
    AG --> CTX
    CTX --> RET[Permission-aware retrieval]
    CTX --> GW[LLM gateway]
    RET --> DATA[(Approved data and knowledge)]
    FAST --> DATA
    WF --> OUT[Output validation and evidence]
    AG --> OUT
    FAST --> OUT
    OUT --> GATE{Risk and action policy}
    GATE -->|Read-only answer| RESP[Response with evidence]
    GATE -->|Material change| HUMAN[Human review and approval]
    HUMAN -->|Approved| EXEC[Authorized deterministic execution]
    HUMAN -->|Rejected or insufficient evidence| RESP
    EXEC --> RESP
    API --- STATE[(Workflow state and audit records)]
    WF --- STATE
    AG --- STATE
    EXEC --- STATE
    GW --- OBS[Evaluation and cost telemetry]
    OUT --- OBS
    RESP --> UI
```

This is a generalized target architecture, not a diagram of an employer's internal infrastructure. The dashed route denotes an optional capability that must earn its complexity through evaluation.

### Core components and boundaries

| Component | Responsibility |
| --- | --- |
| Application backend and router | Authenticate requests, enforce permissions and choose the simplest appropriate execution path. |
| Deterministic services | Apply known validation, reconciliation, calculation and publication rules; return reproducible results. |
| Workflow engine | Execute predefined steps, dependencies, retries and checkpoints; preserve recoverable state. |
| Context manager and retrieval | Select relevant, authorized data and knowledge for the task. Retrieve structured facts through controlled queries and documents through appropriate search; include provenance and version information. |
| LLM gateway | Centralize model access, structured response contracts, timeouts, token budgets and usage tracking. |
| Output validation | Check schema, required evidence, consistency and action eligibility; abstain or escalate when support is insufficient. |
| Human review and execution | Separate suggestions from authorized actions. The human approves material changes; a deterministic service applies approved operations. |
| State and observability | Record workflow progress, decisions, errors, evidence references and cost without exposing sensitive contents unnecessarily. |

### Choosing the execution pattern

| Task characteristics | Proposed pattern |
| --- | --- |
| Known business rule, calculation or exact lookup | Deterministic code / fast path; no model required. |
| Question about approved information or documented procedures | Augmented LLM with scoped retrieval or read-only tools, grounded in evidence. |
| Fixed sequence of language tasks with clear intermediate outputs | Prompt chaining with schema checks and stop conditions. |
| Independent aspects of an analysis | Parallelization / sectioning; combine results after required dependencies are met. Use a DAG when some tasks depend on others. |
| Independent judgments on the same difficult question | Voting only when evaluations show that multiple judgments improve reliability enough to justify additional cost. Agreement is not proof. |
| Unknown subtasks that cannot be specified in advance | Orchestrator-workers only if a simpler predefined workflow cannot meet the need; constrain tools, iterations, time and permissions. |
| Iterative refinement against an explicit rubric | Evaluator-optimizer, with a bounded number of iterations and a clear acceptance threshold. |

These are candidate patterns, not an inventory of implemented features. Complexity and risk are separate dimensions: a simple high-impact action may still require approval, while a complex read-only analysis may not. Authorization and action restrictions are enforced in the application and tool layer, not merely in prompts.

## 3. Industrialization proposal

Start with a modular monolith rather than immediately introducing distributed services or multiple agents. Keep the user experience unified and define clear boundaries between deterministic business services, workflow orchestration, context management, model access and persisted state.

A possible future reference stack for an independent implementation is React/TypeScript for the interface, Python/FastAPI for the backend and PostgreSQL/Supabase for persistence. These are candidate technologies to validate against deployment constraints, security, cost and maintainability; they are not claims about the current internal stack.

Migration sequence:

1. Audit existing functions and classify them as deterministic code, predefined workflow, augmented LLM candidate or genuinely dynamic agent task.
2. Stabilize data quality, authorization, publication boundaries, error handling and workflow state.
3. Introduce a read-only assistant over approved data and scoped knowledge; evaluate against a deterministic or manual baseline.
4. Add narrowly defined model-assisted workflows where they deliver measurable incremental value.
5. Consider bounded autonomous orchestration only after simpler patterns fail to meet validated requirements.

## 4. Evaluation and economics

The proposed evaluation strategy distinguishes a runtime evaluator-optimizer (which refines an individual output) from system-level AI evaluations (which measure quality across a representative test set). Neither model confidence nor agreement between models replaces independent evidence.

| Evaluation area | Proposed measure or test |
| --- | --- |
| Deterministic correctness | Reconciliation accuracy, duplicate handling, preservation of history and expected rule outputs. |
| Routing | Correct path selection on labeled requests; unnecessary LLM calls; handling of ambiguous requests. |
| Grounding and context | Evidence-supported answer rate, appropriate abstention, retrieval relevance, permission enforcement and cross-context leakage tests. |
| Workflow reliability | Task success, schema validity, bounded retries, recovery after interruption and duplicate-execution prevention. |
| Safety and approval | Attempts to bypass approval, unauthorized tool calls, unapproved state changes and correct escalation. |
| Economics | End-to-end latency, token usage, model/tool costs and cost per successful task. |
| Business outcomes | Manual effort, unresolved exceptions, task completion time, adoption and decision quality versus an established baseline. |

Define representative test cases using synthetic or authorized information, explicit acceptance criteria and a comparison baseline. Add more expensive models or agentic patterns only if their incremental value justifies the cost and risk.

**Evidence boundary:** This is a product architecture case study and an evolution proposal. The proposed routing, assistant, orchestration, evaluation suite and future stack have not been demonstrated as deployed. No measured AI-driven business impact is claimed.

No proprietary source code, internal schemas, business rules, financial figures, customer records, prompts or credentials are published.
