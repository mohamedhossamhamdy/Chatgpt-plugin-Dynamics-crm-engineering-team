# Skill Registry

Registry schema version: 1.0.0  
Last verified: 2026-12-18  
Purpose: discovery and routing only. Read the source `SKILL.md` before applying a skill.

## Registry rules

- Entries are independent; similar names do not imply aliases.
- A source summary does not replace the source instructions.
- `verified` means the referenced file was inspected during the recorded verification, not that every dependency or external integration was tested.
- For remote repositories, re-check the current source before use.
- Future local/uploaded skills must receive unique IDs and explicit provenance.

## Source A — Matt Pocock

- Owner: Matt Pocock
- Repository: https://github.com/mattpocock/skills
- Plugin manifest version observed: `1.3.2`
- Original router: `skills/engineering/ask-matt/SKILL.md`
- Original router behavior: manually invoked in its native skill environment (`disable-model-invocation: true`); this ChatGPT adaptation is a separate user-facing router and does not reproduce native slash-command behavior.
- Source manifest: https://github.com/mattpocock/skills/blob/main/.claude-plugin/plugin.json
- Router source: https://github.com/mattpocock/skills/blob/main/skills/engineering/ask-matt/SKILL.md
- Verification: manifest and router source inspected on 2026-12-18.

| ID | Skill | Category | Source path | Routing purpose |
|---|---|---|---|---|
| matt.ask-matt | ask-matt | Router | `skills/engineering/ask-matt` | Original Matt skill router; reference only, not the ChatGPT router entry point |
| matt.diagnosing-bugs | diagnosing-bugs | Debugging | `skills/engineering/diagnosing-bugs` | Difficult, intermittent, or regression defects |
| matt.grill-with-docs | grill-with-docs | Discovery | `skills/engineering/grill-with-docs` | Stateful requirements interview in a working directory |
| matt.triage | triage | Intake | `skills/engineering/triage` | Raw incoming bugs and feature requests |
| matt.improve-codebase-architecture | improve-codebase-architecture | Architecture health | `skills/engineering/improve-codebase-architecture` | Find structural improvements in an existing codebase |
| matt.setup-matt-pocock-skills | setup-matt-pocock-skills | Setup | `skills/engineering/setup-matt-pocock-skills` | Configure tracker, labels, and documentation layout expected by Matt flows |
| matt.tdd | tdd | Testing / implementation | `skills/engineering/tdd` | Test-driven development for a concrete behavior |
| matt.to-spec | to-spec | Specification | `skills/engineering/to-spec` | Convert a clarified idea into a specification |
| matt.to-tickets | to-tickets | Planning | `skills/engineering/to-tickets` | Decompose a spec into tracer-bullet tickets and blockers |
| matt.wayfinder | wayfinder | Discovery / planning | `skills/engineering/wayfinder` | Map large, uncertain efforts through decision tickets |
| matt.implement | implement | Implementation | `skills/engineering/implement` | Implement an individual ticket |
| matt.implement-spec | implement-spec | Implementation orchestration | `skills/engineering/implement-spec` | Implement a multi-ticket spec using a task graph and integration branch |
| matt.prototype | prototype | Prototyping | `skills/engineering/prototype` | Throwaway prototype to answer a design question |
| matt.research | research | Research | `skills/engineering/research` | Delegate source-based research and leave cited findings |
| matt.domain-modeling | domain-modeling | Domain modelling | `skills/engineering/domain-modeling` | Clarify domain language and record durable decisions |
| matt.codebase-design | codebase-design | Architecture vocabulary | `skills/engineering/codebase-design` | Deep modules, interfaces, seams, and module shape |
| matt.code-review | code-review | Code review | `skills/engineering/code-review` | Review a branch or PR against standards and specification |
| matt.pr | pr | Pull request | `skills/engineering/pr` | Shape a PR description with evidence and decision framing |
| matt.retro | retro | Retrospective | `skills/engineering/retro` | Improve the agent environment after a build or incident |
| matt.wizard | wizard | Human-in-the-loop setup | `skills/engineering/wizard` | Guide steps that require human interaction or credentials |
| matt.grill-me | grill-me | Discovery | `skills/productivity/grill-me` | Stateless requirements interview without a working directory |
| matt.grilling | grilling | Interview primitive | `skills/productivity/grilling` | Core interview process used by several discovery flows |
| matt.handoff | handoff | Context transfer | `skills/productivity/handoff` | Portable Markdown handoff between contexts/directories/people |
| matt.teach | teach | Learning | `skills/productivity/teach` | Stateful learning across sessions |
| matt.to-questionnaire | to-questionnaire | Communication | `skills/productivity/to-questionnaire` | Create a questionnaire to obtain information from another person |
| matt.wait-what | wait-what | Explanation | `skills/productivity/wait-what` | Re-explain a prior answer in clearer language |
| matt.writing-for-agents | writing-for-agents | Documentation | `skills/productivity/writing-for-agents` | Write agent-consumed documents such as skills and AGENTS.md |

**Matt source verification limitation:** The manifest and router were inspected. Individual skill bodies were not all re-read during this registry build; each must be fetched from its exact path before application.

## Source B — User's Dynamics CRM Engineering Team

- Owner: Mohamed Hossam
- Repository: https://github.com/mohamedhossamhamdy/Chatgpt-plugin-Dynamics-crm-engineering-team
- Plugin path: `plugins/dynamics-crm-engineering-team/`
- Plugin version observed: `1.2.5`
- License observed: MIT
- Verification: all eight listed `SKILL.md` files were inspected in the prior repository audit; plugin manifest and README were rechecked on 2026-12-18.

| ID | Skill | Category | Source path | Routing purpose |
|---|---|---|---|---|
| user.crm-lead | crm-lead | Coordination / scope | `plugins/dynamics-crm-engineering-team/skills/crm-lead/SKILL.md` | Intake, requirements, scope lock, acceptance, dependencies |
| user.crm-architect | crm-architect | Architecture | `plugins/dynamics-crm-engineering-team/skills/crm-architect/SKILL.md` | Dynamics / Dataverse design, feasibility, options |
| user.crm-developer | crm-developer | Implementation | `plugins/dynamics-crm-engineering-team/skills/crm-developer/SKILL.md` | Plugins, JavaScript, Web API, workflows, Power Platform implementation |
| user.crm-code-reviewer | crm-code-reviewer | Code review | `plugins/dynamics-crm-engineering-team/skills/crm-code-reviewer/SKILL.md` | Independent correctness, security, performance, maintainability review |
| user.crm-tester | crm-tester | Testing | `plugins/dynamics-crm-engineering-team/skills/crm-tester/SKILL.md` | Functional, integration, regression, security, migration validation |
| user.crm-migration-specialist | crm-migration-specialist | Migration / ETL | `plugins/dynamics-crm-engineering-team/skills/crm-migration-specialist/SKILL.md` | Mapping, batching, delta/watermark, reconciliation, recovery |
| user.crm-engineering-team | crm-engineering-team | Orchestration | `plugins/dynamics-crm-engineering-team/skills/crm-engineering-team/SKILL.md` | Role-based six-role Dynamics engineering workflow |
| user.dynamics-crm-engineering-team | dynamics-crm-engineering-team | Orchestration | `plugins/dynamics-crm-engineering-team/skills/dynamics-crm-engineering-team/SKILL.md` | Dynamics-specific role-based engineering orchestration |

### Known overlap

The two orchestrators above are related but not verified as identical. Keep both entries. Inspect both source files and choose based on the current task. Do not rename, alias, merge, or delete either without explicit user approval.

### Shared guardrails observed in the user's skills

- Do not invent logical names, attribute names, option-set values, GUIDs, or environment details.
- Ask for missing critical facts rather than guessing.
- Prefer surgical changes over broad refactoring.
- Separate implementation from independent review.
- Keep recommendations distinct from completed actions.
- Use authoritative Microsoft guidance for platform-specific decisions.

## Source C — Future local or uploaded skills

No local/uploaded skill entries are registered yet.

Add each future skill using this template:

| Field | Required value |
|---|---|
| ID | Unique stable identifier, e.g. `local.<skill-name>` |
| Name | Exact skill name from frontmatter or source |
| Owner | User, team, or original author |
| Source | `local-uploaded`, `library`, or repository |
| Repository | URL, if applicable |
| Path | Exact file path or uploaded file reference |
| Category | Main task category |
| Triggers | User intents that should route to it |
| Dependencies | Explicit prerequisites only |
| Invocation | Manual, model-invoked, or unknown |
| Version / commit | Exact value if available; otherwise `not recorded` |
| Verified at | Date the actual source was read |
| Status | `verified`, `not verified`, or `unavailable` |

## Invocation and availability notes

This registry is a Markdown catalogue, not a runtime plugin registry. On ChatGPT Go, use it by attaching the router and registry to a Project or conversation. A selected source skill's full content must also be made available or fetched from its source before claiming to apply it.
