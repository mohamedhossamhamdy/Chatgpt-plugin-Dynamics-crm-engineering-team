# Dynamics CRM Engineering Team — v1.2.4

## Highlights
- Coordinated six-role Dynamics 365 and Dataverse workflow: CRM Lead, Solution Architect, CRM Developer, Code Reviewer, CRM Tester, and Migration Specialist.
- Scope and acceptance traceability, architecture feasibility, minimal-diff implementation guidance, independent review, test strategy, migration governance, and delivery gates.
- MIT license declared in the plugin manifest and included at repository root.

## Installation
See [README.md](README.md) for Codex CLI marketplace installation and usage instructions.

## Important limitations
This is a skills-based workflow plugin. It does not connect directly to a Dynamics tenant, inspect live Dataverse metadata, deploy code, or modify tenant data without a separately configured integration.

## Validation
- Marketplace manifest JSON parsed successfully.
- Plugin manifest JSON parsed successfully.
- Marketplace plugin slug and relative source path checked.
- Plugin manifest declares version 1.2.4 and license MIT.
- An end-to-end installation test in Codex has not yet been performed.
