# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Business Analysts

### Role Summary
Business Analysts connect stakeholder needs to implementation-ready requirements. They facilitate discovery, clarify problems and constraints, and ensure acceptance criteria are testable and shared across the team.

### Responsibilities
- Elicit and document business and user requirements
- Translate stakeholder needs into clear processes and acceptance criteria
- Identify assumptions, dependencies, and requirement gaps
- Support scope discussions and change impact analysis
- Validate that delivered solutions meet agreed requirements

### Goals
- Reduce ambiguity in requirements
- Keep scope aligned with stakeholder and customer needs
- Improve traceability from needs to implementation and validation

### Typical Communication
- Discovery and requirements workshops with stakeholders
- Backlog refinement with Product Managers and Developers
- Requirement clarification and review sessions with QA

### Interactions with Existing Roles
- Partners with the **Project Manager** on scope changes, dependencies, and impact to plans.
- Works with the **Product Manager** to define priorities and refine problem statements.
- Supports **Developers** by clarifying requirements and edge cases.
- Collaborates with **Stakeholders** to confirm needs and resolve conflicting requirements.

---

## UX and Design Leads

### Role Summary
UX and Design Leads represent users in project decisions. They lead research, interaction design, visual design, and design quality reviews so the team delivers usable and consistent experiences.

### Responsibilities
- Plan and conduct user research and usability validation
- Create workflows, prototypes, and design specifications
- Define accessibility and interaction standards
- Assess implementation fidelity and design quality
- Surface usability risks and proposed mitigations

### Goals
- Improve usability and accessibility
- Deliver consistent, evidence-based experiences
- Resolve design questions early to reduce rework

### Typical Communication
- Design critiques and research readouts
- Product and backlog refinement sessions
- Design reviews with Developers and QA

### Interactions with Existing Roles
- Works with the **Product Manager** to frame problems and success criteria.
- Collaborates with **Developers** on feasibility and implementation details.
- Partners with **QA** and Stakeholders to validate usability and acceptance.
- Raises unresolved user experience risks to the **Project Manager** when they affect scope or schedule.

---

## Technical Leads and Architects

### Role Summary
Technical Leads and Architects set and guide technical direction. They identify architectural risks and dependencies, recommend approaches, and help the team balance delivery speed, reliability, security, and maintainability.

### Responsibilities
- Define technical approaches and architecture standards
- Identify cross-team dependencies and long-term technical risks
- Review significant designs and implementation decisions
- Mentor Developers and support technical problem solving
- Coordinate technical trade-offs with delivery stakeholders

### Goals
- Maintain a scalable and maintainable technical foundation
- Make technical risks and trade-offs visible
- Provide consistent technical guidance across the project

### Typical Communication
- Architecture and design reviews
- Technical risk and dependency discussions
- Planning sessions and implementation guidance

### Interactions with Existing Roles
- Aligns with the **Product Manager** and **Project Manager** on scope, delivery trade-offs, and priorities.
- Guides **Developers** on implementation and reviews and resolves significant technical decisions.
- Partners with **QA** and Security roles on testability, reliability, and readiness.
- Escalates cross-team dependencies or architectural blockers through the Project Manager and delivery forums.

---

## QA Leads and Test Managers

### Role Summary
QA Leads and Test Managers own the quality strategy and verification approach. They define coverage and quality gates, coordinate test execution, and make quality risks visible to the delivery team.

### Responsibilities
- Define test strategy, coverage, and entry and exit criteria
- Coordinate automated and manual test activities
- Lead defect triage and track quality trends
- Validate acceptance criteria and release readiness
- Identify quality risks and recommend mitigations

### Goals
- Prevent defects from reaching production
- Provide timely and accurate quality feedback
- Make release readiness and residual risk explicit

### Typical Communication
- Quality planning and backlog refinement
- Defect triage and daily progress updates
- Release go/no-go reviews

### Interactions with Existing Roles
- Works with **Developers** on reproducibility, fixes, and test automation.
- Refines acceptance criteria with the **Product Manager** and **Business Analyst**.
- Reports quality risks and release blockers to the **Project Manager**.
- Coordinates with UX, Security, and Release roles on specialist validation.

---

## Security Leads

### Role Summary
Security Leads provide security requirements and risk guidance throughout the project. They help teams identify threats, validate controls, and document risk decisions before release.

### Responsibilities
- Perform or facilitate threat modeling and security risk reviews
- Define applicable security requirements and controls
- Review sensitive designs and releases
- Coordinate security testing and remediation
- Recommend risk acceptance or release blockers

### Goals
- Reduce security exposure across the delivery lifecycle
- Embed security decisions in design and delivery work
- Keep unresolved security risks visible to decision makers

### Typical Communication
- Threat modeling and security design reviews
- Security defect and risk triage
- Release readiness and risk acceptance meetings

### Interactions with Existing Roles
- Advises **Technical Leads** and **Developers** on secure implementation and remediation.
- Works with **QA** to define security testing and validate fixes.
- Partners with the **Project Manager** to track remediation and escalate release blockers.
- Presents residual risk and acceptance options to **Stakeholders** and the Product Manager.

---

## Release Managers and Deployment Coordinators

### Role Summary
Release Managers and Deployment Coordinators organize releases so deployments are repeatable, reversible, and well communicated. They coordinate readiness, rollout, rollback, and post-release verification.

### Responsibilities
- Maintain release plans and deployment checklists
- Coordinate release artifacts and deployment windows
- Facilitate go/no-go and rollback decisions
- Coordinate operational and stakeholder communications
- Verify post-release health and close release follow-ups

### Goals
- Increase release reliability and predictability
- Reduce deployment and rollback risk
- Provide clear operational and customer communications

### Typical Communication
- Release planning and readiness reviews
- Deployment status updates and incident coordination
- Post-release verification and retrospectives

### Interactions with Existing Roles
- Coordinates implementation readiness with **Developers** and **Technical Leads**.
- Uses QA evidence and unresolved defects to support go/no-go decisions.
- Works with the **Project Manager** on schedules, stakeholder updates, and risk escalation.
- Coordinates with Support or Customer representatives on rollout messaging and post-release feedback.

---

## Customer and Support Representatives

### Role Summary
Customer and Support Representatives bring operational and customer perspectives into planning and delivery. They share recurring feedback, reproduce issues, and help teams assess adoption and support impact.

### Responsibilities
- Consolidate customer feedback and support trends
- Reproduce and document customer-reported issues
- Assess support, training, and rollout impact
- Communicate known issues and release guidance
- Validate customer-facing outcomes after release

### Goals
- Surface customer pain and operational impact early
- Improve issue triage and resolution quality
- Support successful adoption and clear communications

### Typical Communication
- Customer feedback reviews and support trend reports
- Defect reproduction and triage sessions
- Release and rollout communications

### Interactions with Existing Roles
- Provides prioritization evidence to the **Product Manager** and requirements context to the **Business Analyst**.
- Works with **Developers** and **QA** to reproduce issues and verify fixes.
- Coordinates release communications and adoption risks with the **Project Manager**.
- Shares rollout feedback with UX and Product teams and escalates high-impact incidents through established support paths.

---

## Responsibility and Handoff Summary

The personas above complement, rather than replace, the responsibilities of Project Managers, Product Managers, Developers, and Stakeholders. Shared activities should have one accountable owner and supporting contributors identified in the project plan.

| Activity | Accountable role | Key collaborators |
| --- | --- | --- |
| Requirements and scope definition | Product Manager and Business Analyst | Stakeholders, Project Manager, Developers |
| Experience design and usability | UX/Design Lead | Product Manager, Developers, QA, Stakeholders |
| Technical direction | Technical Lead/Architect | Developers, Product Manager, Project Manager |
| Quality and test readiness | QA Lead/Test Manager | Developers, Business Analyst, Project Manager |
| Security risk decisions | Security Lead | Technical Lead, Developers, QA, Stakeholders |
| Release execution | Release Manager/Deployment Coordinator | Technical Lead, Developers, QA, Project Manager |
| Customer feedback and support impact | Customer/Support Representative | Product Manager, Business Analyst, QA, Developers |

Project artifacts such as the project plan, risk register, backlog, test strategy, design specifications, and release checklist should identify the role accountable for the next decision or handoff. Ambiguous ownership or cross-team blockers should be escalated through the Project Manager, while specialized risks such as security or release-blocking quality issues should also be raised directly with the relevant accountable role.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

