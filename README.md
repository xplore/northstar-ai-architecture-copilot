# Northstar - AI Architecture Modernisation Copilot

Northstar is a portfolio demo for exploring how evidence-grounded AI can support enterprise architecture discovery in a regulated financial-services setting.

**Scenario:** a fictional commercial bank is modernising its Orion lending CRM. The demo brings together a synthetic evidence library, current-state assessment, target architecture, phased roadmap, and governance view. It is designed to support architects and delivery leaders; it does not make or approve architecture decisions.

**Live demo:** https://xplore.github.io/northstar-ai-architecture-copilot/

## Run the demo

Open `index.html` in a modern browser. The prototype is static and has no build step, account setup, or external service dependency. The controls let you navigate the workbench, inspect source records, explore architecture and roadmap views, and try a few sample copilot questions.

All displayed responses are deterministic demo fixtures. The current prototype does not call an LLM, persist documents, or connect to a bank system. The synthetic scenario and evidence are fictional.

## What this demonstrates

- Product framing for a high-value, bounded AI use case
- Evidence-first retrieval and citations as part of the user experience
- Enterprise architecture reasoning across applications, APIs, data, controls, and delivery sequencing
- Human approval boundaries and responsible AI evaluation design
- A practical path from discovery to a controlled pilot

## Project files

- [`PRODUCT_BRIEF.md`](PRODUCT_BRIEF.md) - users, objectives, scope, success measures, assumptions, and delivery plan
- [`RESOURCES_AND_OBJECTIVES.md`](RESOURCES_AND_OBJECTIVES.md) - roles, information, tooling, and workshops needed to set and validate objectives
- [`AI_SYSTEM_DESIGN.md`](AI_SYSTEM_DESIGN.md) - proposed retrieval, response, security, and audit design for a real pilot
- [`EVALUATION_PLAN.md`](EVALUATION_PLAN.md) - proposed test set, quality measures, and go/no-go gates
- [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md) - a short portfolio walkthrough
- [`LINKEDIN_DRAFT.md`](LINKEDIN_DRAFT.md) - profile and post copy ready to adapt

## Proposed next step

Run a four-week discovery and prototype with architecture, lending operations, security, data governance, and engineering representatives. Validate the objectives and pilot targets against a measured baseline before using real documents or connecting any production model service.

## License

MIT. See [`LICENSE`](LICENSE).

