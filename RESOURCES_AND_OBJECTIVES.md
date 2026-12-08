# Resources needed to define objectives and run the pilot

## Decisions and people required

| Resource | Suggested involvement | Why it is needed |
| --- | --- | --- |
| Executive sponsor (Technology / Transformation) | 1 x 60-minute kickoff; fortnightly decisions | Confirms business outcome, scope, and risk appetite |
| Product owner / delivery lead | 0.5-1 FTE during discovery and pilot | Owns workflow, prioritisation, measures, and adoption |
| Enterprise architect and solution architect | 2 people, 2-3 sessions weekly | Define assessment quality, architecture boundaries, and reference answers |
| Lending operations SME | 1-2 people, 2 x 90-minute workshops plus reviews | Validates real work, terminology, and value baseline |
| Security, privacy, data governance, model risk | Named reviewers; early design review and gate reviews | Approves data handling, model use, threat controls, retention, and oversight |
| Platform / cloud engineer | 0.5 FTE for prototype period | Sets up identity, network, runtime, secrets, monitoring, and deployment |
| AI / data engineer | 1 FTE for retrieval, orchestration, evaluation, and telemetry | Builds grounded retrieval and measures behavior |
| UX / frontend engineer | 0.5-1 FTE for review experience and accessibility | Makes citations, confidence, review, and correction usable |
| Test / evaluation lead | 0.5 FTE during dataset and pilot review | Creates challenge cases, runs scoring, and manages failure triage |

For the portfolio demo, these functions are represented through a fictional case study and static fixtures. The table is a planning estimate, not a staffing commitment.

## Information needed before objectives can be locked

1. **Baseline:** current elapsed time and effort to produce an architecture assessment, number of systems/documents involved, and rework rate.
2. **Priority workflow:** which architecture task is frequent, painful, and bounded enough to pilot (e.g., current-state synthesis, dependency discovery, or impact assessment).
3. **Reference quality:** examples of accepted assessment outputs and named experts able to judge answers.
4. **Source inventory:** document types, owners, versions, formats, permissions, freshness, sensitivity, and known quality gaps.
5. **Risk boundaries:** data classes allowed, model service approval, retention, residency, audit needs, prompt-injection threat model, and incident process.
6. **Success threshold:** sponsor's minimum time benefit and control quality required to continue.
7. **Adoption:** pilot cohort, training needs, user feedback route, and who owns outputs after the trial.

## Workshops to define measurable objectives

### 1. Outcome and workflow mapping (90 minutes)

Map the present assessment flow, handoffs, evidence sources, wait time, rework, decision points, and pain points. Pick one measurable task and define the unit of work. Capture a baseline with at least five representative tasks if feasible.

### 2. Evidence and controls review (90 minutes)

Classify source material, agree system boundaries, permission rules, approved model/runtime, retention, audit events, human approval points, and prohibited actions. Resolve whether any real data can be used at all.

### 3. Evaluation calibration (90 minutes)

Select representative questions, draft reference responses and required citations, and label missing/conflicting evidence scenarios. Define scoring and severity levels before reviewing model output.

### 4. Pilot gate (60 minutes)

Review baseline, objectives, dataset, evaluation thresholds, residual risks, support model, and go/no-go criteria. Record decision owner and date.

## Minimum portfolio-demo dataset

Use only synthetic, non-identifying material: 8-12 short records (system context, API inventory, data glossary, service-level notes, controls, delivery backlog, incident themes, and a target-state principle), plus 20-30 evaluation questions. Include explicit contradictions and missing evidence so the demo can show abstention rather than overconfident completion.

## Environments and tooling to plan for a real pilot

- Approved cloud or internal runtime with separate development and pilot environments.
- SSO / role-based access, secrets management, encryption, network controls, and approved model endpoint.
- Document parsing and malware scanning; access-aware index and metadata store; optional vector and keyword search.
- Model gateway with versioned prompts, structured output validation, rate and cost limits, and safety filters.
- Evaluation harness, audit logs, monitoring, feedback capture, and retention controls.
- Architecture repository / document-source integrations only after permissions and data boundaries are approved.

## Objective definition template

> For **[named user]**, reduce **[measured task]** from **[baseline]** to **[target]** over **[pilot period]**, while maintaining **[citation / safety / quality threshold]**, measured using **[method and sample]**, with **[human owner]** approving every consequential output. Stop or redesign if **[critical risk threshold]** is crossed.

