# MIDAS — AI-assisted product discovery

**Status:** Functional personal prototype, self-tested in 2026. Not a production service or externally validated product.

## Problem and product hypothesis

Early-stage product ideas are often expressed as solutions rather than testable assumptions. MIDAS explores whether an LLM-powered workflow can help a product practitioner turn an initial idea into structured hypotheses, proposed experiments and measurable success criteria.

## My contribution

I defined the problem, user journey, expected output, orchestration and human decision point, and built a working end-to-end prototype using low-code and AI-assisted development. I tested the workflow myself.

## Implemented flow

```mermaid
flowchart TD
    A[Idea entered in Lovable] --> B[Webhook and n8n workflow]
    B --> C[OpenAI agent]
    C --> D[JavaScript parsing and validation]
    D --> E[Supabase persistence]
    E --> F[Dashboard and human review]
```

The model generates a market brief, hypotheses, risks, proposed experiments, KPIs and next actions. These are suggestions, not independently verified market facts. The human retains the final go-to-market decision.

## Product and engineering decisions

- Separate structured generation from validation and persistence.
- Make uncertainty and assumptions visible rather than treating model confidence as evidence.
- Keep a human review step before acting on recommendations.
- Use a low-code stack to test feasibility before investing in a larger implementation.

## Evidence and limitations

The prototype exercised the end-to-end workflow with personal testing. It did not run the proposed experiments, establish product-market fit, serve external users, or demonstrate production reliability.

## Next evaluation plan (proposed, not executed)

Compare the workflow with a manual discovery brief on synthetic ideas. Review output schema validity, unsupported factual claims, hypothesis testability, relevance of metrics, human editing effort, latency and cost. Include malformed responses and ambiguous inputs. Do not ship automatically on the basis of model confidence.

**Tools used:** Lovable, n8n, OpenAI, JavaScript validation, Supabase.

This is a public retrospective. Original assessment materials, credentials, prompts containing private information and source code are not included.
