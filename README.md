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

## Install in Codex Desktop / Codex CLI

### Option A — Codex CLI (quickest)

Prerequisites: Codex CLI installed and authenticated; Git available.

1. Register this GitHub repository as a marketplace:

   ```bash
   codex plugin marketplace add mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team
   ```

2. Inspect available plugins:

   ```bash
   codex plugin list --available --json
   ```

3. Install the plugin using its marketplace-qualified name:

   ```bash
   codex plugin add dynamics-crm-engineering-team@dynamics-crm-engineering-team-marketplace
   ```

4. Open the plugin browser:

   ```text
   /plugins
   ```

   Verify it appears and is enabled. Start a **new Codex session** after installation so the bundled skills are loaded.

5. Confirm installation:

   ```bash
   codex plugin list
   ```

### Option B — ChatGPT Desktop app

1. Install/open the ChatGPT desktop app and sign in.
2. Open **Plugins** (or the plugin marketplace/browser in the app).
3. Add a marketplace from GitHub using this repository URL:
   `https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team`
4. Select the marketplace entry **dynamics-crm-engineering-team-marketplace**.
5. Install **Dynamics CRM Engineering Team**.
6. Open a new chat/session and invoke the plugin/skill.

The desktop UI labels may vary by app version. If adding a GitHub marketplace is not exposed in the UI, use the Codex CLI steps above.

### Example prompt

```text
Use Dynamics CRM Engineering Team.

Analyze this requirement:
[describe the Dynamics 365 / Dataverse task]

Run the role-based workflow: scope, architecture, implementation approach,
independent review, test strategy, migration applicability, and delivery assessment.

Do not invent logical names, attribute names, option-set values, or GUIDs.
Clearly separate confirmed facts, unknowns, assumptions, and recommendations.
```

### Troubleshooting / removal

- If the marketplace was already registered, skip the add command and run `codex plugin marketplace list`.
- If the plugin isn't listed, run `codex plugin marketplace upgrade dynamics-crm-engineering-team-marketplace`, then `codex plugin list --available --json`.
- Remove the installed plugin with `codex plugin remove dynamics-crm-engineering-team@dynamics-crm-engineering-team-marketplace`.
- Remove the marketplace source with `codex plugin marketplace remove dynamics-crm-engineering-team-marketplace`.

## Public information
- Website: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/
- Privacy: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/privacy/
- Support: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/support/
- Terms: https://mohamedhossamhamdy.github.io/Chatgpt-plugin-Dynamics-crm-engineering-team/terms/

## Scope and limitations
This is a skills-based Codex plugin; it does not include an MCP server or API service. The role-guidance experience works from information supplied in the conversation. It has no direct connection to a Dynamics environment and cannot inspect live Dataverse metadata, deploy code, or change a tenant unless a separately configured integration provides those capabilities.

Validate technical recommendations against your target environment and current Microsoft documentation before implementation.

## Support
Open an issue in [this repository](https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team/issues). Do not include credentials, tokens, or production customer data.
