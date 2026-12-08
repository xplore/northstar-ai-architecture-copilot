# AI system design - proposed pilot architecture

This document describes a future controlled implementation. The current front end is a static portfolio demo and does not execute this pipeline.

## Core request flow

```mermaid
flowchart LR
  A[Approved source] --> B[Parse and classify]
  B --> C[Access-aware index]
  D[Architect question] --> E[Permission-filtered retrieval]
  C --> E
  E --> F[Evidence pack]
  F --> G[Model with typed response]
  G --> H[Citation and policy checks]
  H --> I[Human review]
  I --> J[Approved assessment and audit]
```

## Component responsibilities

1. **Ingestion:** accept approved formats, scan and classify content, preserve owner/version/source URI, and reject files outside the pilot boundary.
2. **Parsing and chunking:** retain headings, tables, page/section anchors, and document version. Chunk around semantic boundaries; store provenance with every passage.
3. **Access-aware index:** apply source permissions at query time and before context reaches the model. Re-check permissions when rendering a citation.
4. **Retrieval:** combine exact keyword search with semantic retrieval, apply metadata filters, de-duplicate passages, and return a bounded evidence pack. A graph or dependency store can be added later if pilot questions need multi-hop relationships.
5. **Orchestration:** send only the minimum relevant passages, task instruction, and output schema. Treat retrieved documents as untrusted data rather than instructions.
6. **Validation:** validate the typed response, citation IDs, source versions, support coverage, prohibited content, and uncertainty state. Withhold answers that fail hard checks.
7. **Review UI:** show claims next to passages, gaps/conflicts, version age, and an explicit draft/approved state. Capture architect edits and decision ownership.
8. **Audit and monitoring:** retain model/prompt versions, user, run time, retrieval IDs and scores, validation decisions, review status, latency, and cost, consistent with approved retention.

## Draft response contract

```json
{
  "status": "answered | needs_evidence | conflict | access_denied",
  "summary": "Short answer for the architecture question",
  "claims": [
    {
      "text": "One factual or recommendation claim",
      "citations": [
        { "source_id": "SRC-02", "version": "v0.9", "passage_id": "p-014" }
      ],
      "claim_type": "fact | inference | recommendation",
      "confidence": "high | medium | low"
    }
  ],
  "gaps": ["Named evidence gap or unresolved conflict"],
  "human_review_required": true,
  "decision_owner": null
}
```

The UI should label facts, inferences, and recommendations separately. Confidence is an aid to review, not a substitute for evidence checks or a calibrated probability unless calibration has been measured.

## Control points

- **Before indexing:** confirm the source is approved and its classification, access rules, retention, owner, and permitted purpose are known.
- **Before retrieval:** enforce identity and source-level permissions; exclude revoked or stale records according to policy.
- **Before generation:** remove unnecessary sensitive fields and apply a bounded evidence budget.
- **After generation:** verify each citation exists, is accessible, and supports the adjacent claim; validate schema and block unauthorized actions.
- **Before export:** obtain explicit architect approval; preserve the reviewed version and audit record.

## Threats and mitigations to validate

| Threat | Initial mitigation |
| --- | --- |
| Prompt injection in a source | Treat all retrieved text as untrusted; isolate it from system policy; evaluate injected instructions |
| Cross-user information leakage | Apply permissions before retrieval and before citation display; test with separate role fixtures |
| Unsupported architecture recommendation | Require claim-level citations, explicit inference labels, SME scoring, and abstention when evidence is weak |
| Stale or conflicting source records | Carry versions and dates into context; expose conflicts; never silently choose a winner |
| Sensitive data leakage | Minimise input, classify documents, use approved service/region/retention, redact or block prohibited classes |
| Untracked decision use | Keep draft state by default, require named human approval, and log export and review events |
| Model or prompt regression | Version the full run configuration and rerun the evaluation set before release |

## Implementation choices to settle in discovery

- Approved model provider and deployment mode; data residency, retention, and no-training terms.
- Source systems and identity propagation approach.
- Keyword/vector search products and index isolation model.
- Evaluation tooling and sampling cadence.
- Logging retention, redaction, incident response, cost limits, and rollback approach.
- Whether the use case needs graph-based dependency traversal or whether cited search is sufficient for the first pilot.

