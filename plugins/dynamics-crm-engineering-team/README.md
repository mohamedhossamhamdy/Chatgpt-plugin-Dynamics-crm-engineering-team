# Dynamics CRM Engineering Team

**Five engineers. One prompt.** A coordinated six-role Microsoft Dynamics 365 / Dataverse engineering workflow. The slogan refers to a unified engineering team experience; the package contains six specialist roles.

## Roles
- **CRM Lead** — intake, scope lock, REQ/AC traceability, handoffs and delivery gate.
- **Solution Architect** — discovery, option evaluation, platform feasibility and ADR.
- **CRM Developer** — source preflight, implementation contract, minimal diff and quality gates.
- **Code Reviewer** — meaningfully independent, evidence-based review and severity-ranked findings.
- **CRM Tester** — requirement-based test design, execution-status integrity and release assessment.
- **Migration Specialist** — conditional migration/ETL architecture, data integrity, delta loads and recovery.

## Standard workflow
INTAKE → SCOPE LOCK → DISCOVERY → FEASIBILITY → DESIGN/ADR → IMPLEMENTATION → INDEPENDENT REVIEW → TEST → DELIVERY GATE. Roles are invoked only when applicable; the Lead always coordinates.

## Engineering rules
- Never invent entity, attribute or relationship logical names, option-set values, GUIDs, URLs, versions, security roles or environment facts. Inspect source/metadata or mark Unverified.
- Separate facts, observed environment evidence, official Microsoft guidance, engineering judgment and assumptions.
- Prefer Microsoft-supported capabilities and verify version/context-specific behavior against authoritative documentation.
- Preserve scope: required change, necessary supporting change and optional refactor are separate categories.
- Reviewer must assess evidence independently; a same-pass self-check is not an independent review.
- Proposed tests are not executed tests. Builds, tests, imports, UAT, deployments and production outcomes are reported only when actually observed.
- No destructive, production or privilege-changing action without explicit authorization.

## Invocation
`Use Dynamics CRM Engineering Team` followed by the requirement, supplied source/artifacts, constraints and requested outcome. The team returns applied/not-applicable/blocked roles, facts/assumptions, scope, decisions, evidence, risks, test status and delivery readiness.

## Package
This release updates the manifests, starter prompts and engineering guidance. Existing role skills, engineering references and icon remain in the plugin through Plugin Creator's overlay-preservation behavior.

## OpenAI Platform submission checklist

Conversation starter prompts in both manifests are limited to 128 characters. Public Website, Support, Privacy Policy and Terms URLs must be entered in the submission metadata and point to genuinely hosted, accessible pages; included policy drafts are not URLs and must be reviewed and published first. The current package is skills-based. The platform notice that skills-only submissions are not accepted cannot be resolved by ZIP metadata: a functioning MCP server/integration endpoint and its configuration are required if the submission flow demands MCP. Do not enter fabricated URLs or an unavailable endpoint.


## Public listing metadata

- Website: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/
- Support: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/support/
- Privacy: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/privacy/
- Terms: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/terms/

The website/support/privacy/terms fields are configured in the submission interface; manifest fields do not substitute for those metadata fields.
