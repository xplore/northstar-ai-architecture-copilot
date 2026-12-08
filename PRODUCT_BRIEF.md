# Product brief - Northstar

## Product intent

Help enterprise architects and transformation teams move from scattered architecture evidence to a reviewable modernisation assessment faster, while keeping every material claim traceable and every decision with a named human owner.

## The problem to test

In a fictional commercial bank, architecture evidence for the Orion lending CRM is distributed across inventories, interface specifications, operating procedures, risk reviews, and delivery backlogs. Architects spend time reconciling inconsistent descriptions before they can assess dependencies, options, and sequencing. The project will test whether an AI-assisted workflow can reduce that synthesis effort without increasing unsupported recommendations or control risk.

## Primary users

- **Enterprise / solution architect:** builds a source-backed current-state view and target-state options.
- **Transformation or platform lead:** understands dependencies, sequencing, and decisions needed to unblock delivery.
- **Risk, security, and data stakeholders:** review how evidence, data boundaries, controls, and approvals are handled.

## Target objectives

These are proposed pilot objectives to validate in discovery, not results or promises:

1. **Reduce assessment effort:** reduce time spent producing a first reviewable architecture assessment by at least 30% against a measured baseline.
2. **Keep outputs grounded:** at least 90% of factual claims in sampled answers have a valid, relevant source citation; 100% of high-impact claims are cited.
3. **Make uncertainty visible:** the assistant abstains or asks for clarification when evidence is missing, conflicting, or stale; target at least 90% correct handling on the agreed evaluation set.
4. **Preserve accountable decisions:** no target architecture, risk acceptance, or migration action is approved or executed by the assistant. Human owners review and sign off.
5. **Earn practitioner trust:** at least 4 of 5 pilot architects rate the output useful enough to accelerate discovery, with no unresolved critical control issue.

## Scope for a first controlled pilot

**In scope**

- Read-only ingestion of an agreed, access-controlled set of architecture and delivery documents.
- Source search, cited Q&A, evidence summaries, dependency and gap extraction.
- Draft current-state assessment, target-state options, decision records, and migration sequence.
- Review workflow showing source freshness, uncertainty, unresolved questions, and named human owners.
- Evaluation and audit records for prompts, retrieved sources, model version, and approved output.

**Out of scope**

- Autonomous approval, risk acceptance, code changes, production configuration, or ticket creation.
- Customer-level data, personal data, payment data, or confidential client documents in the portfolio demo.
- Replacing the enterprise architecture repository, CMDB, security review, or formal design authority.
- Treating generated target-state recommendations as authoritative without architect review.

## Pilot success measures

| Measure | Proposed target | How to measure |
| --- | --- | --- |
| Time to first reviewable assessment | at least 30% improvement vs. baseline | Timed matched tasks: current workflow vs. assisted workflow |
| Claim citation precision | at least 90%; 100% on high-impact claims | Expert sample review against cited source passages |
| Correct abstention / clarification | at least 90% on missing, conflicting, or stale evidence cases | Curated challenge set with expected behavior |
| Critical unsupported recommendations | 0 in pilot evaluation | Adversarial review by architecture and risk SMEs |
| Practitioner usefulness | at least 4/5 average and 4/5 pilot architects | Short post-task rating plus interview |
| Decision ownership | 100% of recommendations have human owner / approval state | Workflow and audit-log review |

Targets are hypotheses. Confirm thresholds, sampling, baseline, and acceptable risk with the sponsor and control owners before a live pilot.

## Product principles

- **Evidence before eloquence:** show sources and gaps beside the answer.
- **Draft, never decide:** outputs remain proposed until an accountable person approves them.
- **Least data needed:** use only approved, minimum-scope documents; do not send sensitive content to an unapproved model.
- **Explain uncertainty:** conflicting and missing evidence should be visible, not silently reconciled.
- **Trace every run:** record source IDs and versions, model and prompt versions, user, time, and review outcome.

## Proposed user journey

1. The architect selects a bounded system and approved document set.
2. Northstar indexes metadata and passages under the same access controls as source records.
3. The architect asks a question or requests a structured assessment.
4. Northstar retrieves relevant passages, drafts a response in a typed structure, and attaches citations and uncertainty.
5. The architect edits, rejects, or accepts the draft; unresolved issues become named review items.
6. The approved assessment is exported with its evidence and audit trail.

## Proposed technical shape

`Approved source systems  ->  ingestion / classification  ->  access-aware parsing and chunking  ->  hybrid retrieval  ->  model orchestration with structured outputs  ->  citation and policy validation  ->  architect review UI  ->  export / audit store`

Keep the model behind a replaceable service boundary. Use retrieval filters that enforce document permissions before context reaches the model. Apply prompt-injection handling to source content, output schema validation, citation existence checks, sensitive-data controls, and logging that avoids storing unnecessary document text.

## Delivery outline

- **Week 1 - discovery:** confirm users, baseline, source permissions, workflows, risk classification, and pilot boundaries.
- **Week 2 - evidence and evaluation design:** agree document corpus, metadata, question set, gold answers, and thresholds.
- **Weeks 3-4 - controlled prototype:** implement ingestion, retrieval, cited answers, review workflow, audit trail, and evaluation harness.
- **Week 5 - practitioner review:** run matched tasks, inspect failure cases, refine and report against gates.

This is an indicative plan. Access approvals, information classification, and SME availability determine the actual schedule.

