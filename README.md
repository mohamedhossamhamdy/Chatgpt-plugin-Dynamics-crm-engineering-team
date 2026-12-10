# Dynamics CRM Engineering Team

A structured, role-based engineering workflow for Microsoft Dynamics 365 and Dataverse.

## Specialist roles
1. **CRM Lead** — requirements intake, scope lock, acceptance criteria and coordination.
2. **Solution Architect** — feasibility, options, dependencies and architecture decisions.
3. **CRM Developer** — implementation approach and maintainable Dynamics/Dataverse patterns.
4. **Code Reviewer** — independent review and evidence-based findings.
5. **CRM Tester** — test strategy, regression, permissions and data integrity.
6. **Migration Specialist** — ETL, delta strategy, reconciliation and release risks.

## Operating principles
- Confirm facts and schema before implementation. Never invent logical names, attributes, IDs or option-set values.
- Prefer minimal, surgical changes over broad refactoring.
- Keep implementation and independent review separate.
- Mark assumptions, unknowns, blocked items and non-applicable roles explicitly.
- Treat recommendations as plans until execution evidence exists.

## Public information
- Website: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/
- Privacy: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/privacy/
- Support: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/support/
- Terms: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/terms/

## Repository contents and limitations
This repository currently hosts public information pages and the Pages deployment workflow. It is not the installable plugin package: it currently contains no `plugin.json` manifest, skills source, MCP server, or API service.

The role-guidance experience works from information provided in the conversation. It has no connection to a Dynamics environment and cannot inspect live Dataverse metadata, deploy code, or change a tenant unless a separately configured integration provides those capabilities.

Validate technical recommendations against your target environment and current Microsoft documentation before implementation.

## Support
Open an issue in [this repository](https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team/issues). Do not include credentials, tokens, or production customer data.
