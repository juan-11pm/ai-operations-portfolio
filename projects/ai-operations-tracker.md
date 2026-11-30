# AI-assisted Operations Tracker

**Status:** Functional workflow prototype undergoing refinement. AI-based extraction and routing are future enhancements, not deployed capabilities.

## Problem

Requests arrive through multiple communication channels. Without a common case model, ownership, follow-up and visibility depend on individual memory.

## My contribution and iterations

I defined the problem and designed a centralized request-tracking workflow. An initial spreadsheet-based solution did not meet user expectations. I evolved the design into a Google Apps Script-based Kanban interface with received, in-progress and completed states. The functional prototype still requires refinement; adoption and impact have not been quantified.

## Generalized case model

Case identifier, source, request category, owner, status, relevant context, next action and follow-up state.

```mermaid
flowchart LR
    A[Incoming request] --> B[Structured case]
    B --> C[Owner and status]
    C --> D[Follow-up]
    D --> E[Operational visibility]
```

## AI roadmap (proposed)

Explore extracting structured information, recommending classifications, detecting missing context and surfacing stalled cases. Keep consequential routing and decisions under human control until quality and risk are understood.

## Evaluation plan (proposed)

Compare against the existing process using overdue requests, resolution time, missed follow-ups, manual effort and user adoption. For AI-assisted classification, evaluate accuracy, abstention behavior, correction effort and cost on synthetic or authorized test cases.

No internal source code, messages, customer information or operational volumes are published.
