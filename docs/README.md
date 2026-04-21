# OctoAcme Project Management Process Overview

This repository centralizes project management knowledge for OctoAcme, enabling team members to access structured, standardized workflows and decision-making rationale. The following summarizes how projects are initiated, planned, executed, and continuously improved at OctoAcme.

---

## Principles

- **Customer-first:** Prioritize customer value, usability, and impact.
- **Iterative delivery:** Build and deliver in small, testable increments.
- **Clear ownership:** Every project has a named Project Manager (PM) and Product Lead.
- **Data-informed decisions:** Use metrics and evidence to guide actions.
- **Psychological safety:** Encourage learning, improvement, and honest feedback.

---

## Key Roles

- **Project Manager (PM):** Coordinates delivery, communicates status, and manages risks.
- **Product Manager (PdM):** Defines outcomes, prioritizes the backlog, and measures success.
- **Developers:** Design, implement, test, and document features.
- **QA/Testing:** Ensure quality and acceptance criteria are met.
- **Stakeholders:** Provide input, approve decisions, and receive updates.

For detailed persona definitions and responsibilities, see [octoacme-roles-and-personas.md](octoacme-roles-and-personas.md).

---

## Process Lifecycle

### 1. Initiation
Define the problem, identify stakeholders, and outline success metrics.
- **Deliverable:** Project One-pager with problem statement, goals, and success metrics
- **Decision Gate:** Stakeholder alignment and approval to proceed to planning
- See: [octoacme-project-initiation.md](octoacme-project-initiation.md)

### 2. Planning
Break the initiative into shippable increments, create the backlog, and align resources.
- **Deliverables:** Prioritized backlog, Definition of Done, release timeline, risk register
- **Activities:** Kickoff, backlog creation, estimation, dependency mapping
- See: [octoacme-project-planning.md](octoacme-project-planning.md)

### 3. Execution & Tracking
Execute work through sprints or milestones while tracking progress and managing risks.
- **Cadence:** Daily standups, weekly delivery syncs, sprint/milestone reviews
- **Practices:** PR reviews, CI/CD testing, risk monitoring, blocker escalation
- See: [octoacme-execution-and-tracking.md](octoacme-execution-and-tracking.md)

### 4. Release & Deployment
Follow standardized pre-release and deployment checklists; communicate changes to stakeholders.
- **Pre-release Requirements:** Acceptance criteria met, CI/security scans passing, rollback plan documented
- **Release Types:** Patch, Minor, Major
- See: [octoacme-release-and-deployment.md](octoacme-release-and-deployment.md)

### 5. Retrospective & Continuous Improvement
After each sprint, release, or incident, review what went well and capture action items for improvement.
- **Frequency:** Post-sprint, post-release, post-incident
- **Tracking:** Action items tracked in backlog with owners and due dates
- See: [octoacme-retrospective-and-continuous-improvement.md](octoacme-retrospective-and-continuous-improvement.md)

---

## Core Artifacts

| Artifact | Purpose | Owner |
|----------|---------|-------|
| **Project Charter / One-pager** | Problem, objectives, success metrics, team | Product Manager |
| **Backlog** | Prioritized work items with acceptance criteria | Product Manager / Team |
| **Risk Register** | Tracked risks, impacts, owners, mitigation plans | Project Manager |
| **Release Notes** | Summary of changes, migration steps, known issues | Product Manager / Tech Lead |
| **Decision Logs** | Project decisions and their rationale | Project Manager |
| **Retrospective Notes** | Lessons learned and action items | Project Manager / Team |

---

## Risk Management & Communication

### Risk Lifecycle
- **Identify:** During planning and ongoing execution
- **Assess:** Estimate impact and likelihood
- **Mitigate:** Reduce via actions and contingency plans
- **Monitor:** Review in weekly syncs and update status

### Escalation Paths
- **Team-level** → **PM** → **Product Lead** → **Sponsor**
- **Security incidents:** Follow security incident runbook; notify Security on-call

See: [octoacme-risks-and-communication.md](octoacme-risks-and-communication.md)

---

## Communication Cadence

- **Daily Standups:** 15 minutes; focus on progress, blockers, dependencies
- **Weekly PM/PdM Sync:** Status, priorities, risks, decisions
- **Weekly Delivery Sync:** Progress review, flagged issues, updated timeline
- **Monthly Stakeholder Updates:** Status summary, milestones achieved, upcoming priorities
- **Ad-hoc Escalations:** Incidents, blockers, or critical decisions

---

## Contributing & Maintaining Process Docs

To propose changes or add content to project management processes:

1. **Review:** Check the existing document you want to update in `docs/`
2. **Create an Issue:** Use the template in `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`
3. **Submit a PR:** Include your proposed changes with clear rationale
4. **Get Reviews:** Ensure the update aligns with existing processes and team feedback
5. **Merge & Update:** Once approved, the document becomes part of living documentation

---

## How These Docs Are Used

- **Onboarding:** New team members reference these docs to understand OctoAcme processes
- **Project Setup:** Copy templates and checklists into new project repos
- **Copilot Spaces:** Reference these docs as context to get role-specific guidance and process-aligned feedback
- **Continuous Improvement:** Updates to these docs are tracked and versioned in Git

---

*For detailed process steps, templates, checklists, and persona definitions, see the individual documents in this `docs/` directory.*
