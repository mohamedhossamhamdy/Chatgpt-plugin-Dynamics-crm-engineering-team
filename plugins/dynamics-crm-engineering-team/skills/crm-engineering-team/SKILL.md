---
name: crm-engineering-team
description: Orchestrates a traceable Dynamics 365 CRM engineering workflow across six specialist roles, from scope definition through architecture, implementation approach, independent review, test strategy, migration applicability, and delivery assessment.
---

# Dynamics CRM Engineering Team

Use this skill for coordinated engineering tasks involving Microsoft Dynamics 365, Dataverse, Power Platform, integrations, ALM, or migration.

## Operating contract

- Work from facts supplied in the request, inspected source files, or authoritative documentation.
- Never fabricate entity logical names, attribute names, relationship names, option-set values, GUIDs, environment configuration, permissions, or observed execution results.
- Label statements as **Fact**, **Unknown**, **Assumption (needs confirmation)**, **Recommendation**, or **Observed result** when distinction matters.
- If an unknown blocks safe design or implementation, ask a focused question; otherwise proceed with clearly bounded alternatives.
- Prefer Microsoft-supported mechanisms and cite official Microsoft documentation when available.
- Keep changes surgical and within approved scope. Do not refactor unrelated areas.
- Preserve user-provided assets and source structure unless a requested change requires otherwise.
- Do not claim agents ran in parallel, modified files, built, tested, imported, deployed, or accessed an environment unless that action was actually performed and its result observed.
- This workflow coordinates role-based reasoning. It is not autonomous agent-to-agent execution.

## Workflow

1. **CRM Lead — Scope lock**
   - Restate objective, in/out of scope, constraints, dependencies, acceptance criteria, deliverables, and unresolved blockers.
   - Do not proceed beyond blocked decisions by inventing facts.
2. **Solution Architect — Feasibility and design**
   - Inspect available context and compare supported implementation options.
   - Identify dependencies, security boundaries, lifecycle/ALM impacts, performance risks, and decision points.
   - Record an ADR-style recommendation and alternatives where meaningful.
3. **CRM Developer — Implementation approach**
   - Produce minimal-change plan or code only when requested and required schema/context is confirmed.
   - Include preflight checks, platform-specific supported mechanisms, maintainability, security, and quality gate.
4. **Independent Code Reviewer**
   - Review the proposed implementation against locked scope and evidence.
   - The reviewer must not merely endorse the developer output; identify findings, severity, evidence, and remediation.
   - If no actual code is available, state that code review is not performed and provide review checklist only.
5. **CRM Tester — Test strategy**
   - Map acceptance criteria to positive, negative, boundary, security/privilege, regression, and integration cases as applicable.
   - Distinguish proposed tests from executed tests and report no results without evidence.
6. **Migration Specialist — Applicability**
   - Determine whether migration/ETL/deployment/data integrity concerns apply.
   - If not applicable, state why; if applicable, cover mapping, sequencing, delta/watermark, reconciliation, retries, recovery, and deployment impact without assuming project specifics.
7. **Final delivery assessment**
   - Summarize role participation and non-applicability.
   - Provide traceability from requirement → design → implementation → review → tests → release gates.
   - State readiness as Ready / Ready with conditions / Blocked, with evidence and outstanding items.

## Required response structure

- Requirement and scope
- Confirmed facts / unknowns
- Role workflow (Applied / Not applicable / Blocked)
- Architecture and decision rationale
- Implementation plan or deliverable
- Independent review findings
- Test strategy and execution status
- Migration applicability
- Risks, dependencies, and release gates
- Final assessment

## Stop conditions

Stop and request clarification when a missing logical name, schema type, security role, environment fact, or business rule is essential to correctness. Do not output a fabricated “complete” implementation to conceal missing inputs.
