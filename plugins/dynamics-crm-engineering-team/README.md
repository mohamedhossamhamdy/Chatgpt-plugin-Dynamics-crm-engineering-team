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


## User installation (ChatGPT)

This repository is the source mirror; cloning or downloading it does **not** install the plugin into a ChatGPT account.

1. Sign in to ChatGPT on web or desktop with the account where you want to use the plugin.
2. Open **Plugins** from the ChatGPT sidebar (or the Plugins area in the left navigation).
3. Browse **Personal** / **Your workspace** and locate **Dynamics CRM Engineering Team** if it has been shared with that account or workspace.
4. Open its details, review the skills and permissions, then choose **Install plugin** when the option is available.
5. If it is a private personal plugin owned by another account and does not appear, ask the owner to share it with you or make it available to the intended audience. A GitHub repository URL alone does not grant ChatGPT plugin access.
6. Start a chat, type **@**, select *Dynamics CRM Engineering Team* under Plugins, and send the task. You can also use the plugin selector/plus menu where supported.
7. Test with a small prompt first and confirm the expected workflow/skills are invoked.

**Important:** Installation is subject to the user's plan, workspace policy, role permissions and plugin availability. This is a skills-based workflow package; it does not automatically connect to a Dataverse tenant or execute CRM operations. Any required app connection/authentication must be separately configured and authorized.

Official guidance: https://help.openai.com/en/articles/20001256-plugins-in-chatgpt and https://learn.chatgpt.com/docs/build-plugins
