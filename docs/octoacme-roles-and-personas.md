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
Business Analysts clarify stakeholder needs, map current and future processes, and turn findings into well-defined requirements and backlog items.

### Responsibilities
- Gather, validate, and document stakeholder needs
- Translate business processes and outcomes into clear requirements
- Identify gaps, dependencies, and assumptions
- Help define acceptance criteria and edge cases

### Goals
- Reduce ambiguity in requirements
- Ensure delivery work reflects real business needs
- Improve traceability from stakeholder needs to backlog items

### Typical Communication
- Requirement workshops and process walkthroughs
- Refinement sessions with Product Managers and Developers
- Backlog clarifications and acceptance-criteria reviews

### Interactions with Existing Roles
- Partners with Product Managers to frame problems and prioritize outcomes.
- Works with Developers to confirm feasibility and refine technical or process constraints.
- Supports Project Managers by identifying requirement dependencies and stakeholder decisions.

---

## UX and Design Leads

### Role Summary
UX and Design Leads own user experience direction, research, and design quality, ensuring solutions are usable and consistent.

### Responsibilities
- Facilitate or interpret user research
- Create and maintain interaction and visual designs
- Define usability standards and design acceptance criteria
- Review implementations for visual and interaction fidelity

### Goals
- Improve usability and accessibility
- Deliver consistent experiences across features
- Validate design decisions with evidence

### Typical Communication
- Design reviews and usability testing
- Product discovery sessions
- Design handoffs and implementation reviews

### Interactions with Existing Roles
- Works with Product Managers to connect customer insights and business outcomes.
- Collaborates with Developers on feasible, accessible implementations.
- Supports QA by defining usability checks and contributing to acceptance criteria.
- Alerts Project Managers to design dependencies and required validation work.

---

## QA and Testing Leads

### Role Summary
QA and Testing Leads define quality strategy and coordinate test coverage, risk reporting, and release acceptance.

### Responsibilities
- Develop test strategies and coverage plans
- Coordinate functional, regression, integration, and acceptance testing
- Identify, reproduce, and communicate quality risks
- Confirm that acceptance criteria are testable

### Goals
- Prevent defects from reaching production
- Make quality status visible and actionable
- Improve confidence in release decisions

### Typical Communication
- Test planning and triage sessions
- Sprint reviews and defect discussions
- Release-readiness checks

### Interactions with Existing Roles
- Works with Developers to improve testability and resolve defects.
- Partners with Product Managers on acceptance criteria and feature priorities.
- Provides quality evidence and go/no-go concerns to Project Managers.
- Supports UX and Design Leads by validating usability and accessibility criteria.

---

## Release and Delivery Managers

### Role Summary
Release and Delivery Managers coordinate release readiness, deployment activities, rollback plans, and stakeholder announcements.

### Responsibilities
- Maintain the release plan and deployment checklist
- Coordinate release windows and production readiness
- Verify rollback and mitigation plans
- Communicate release status and impacts

### Goals
- Make releases predictable and observable
- Reduce deployment risk and recovery time
- Coordinate operational and stakeholder readiness

### Typical Communication
- Release planning and go/no-go meetings
- Deployment coordination channels
- Post-deployment verification updates

### Interactions with Existing Roles
- Partners with Project Managers on milestones, schedules, and cross-team dependencies.
- Coordinates with Developers and DevOps/Site Reliability Leads on deployment execution.
- Works with QA Leads to confirm test completion and smoke-test readiness.
- Aligns with Change and Stakeholder Leads and Support teams on communications and rollout.

---

## DevOps and Site Reliability Leads

### Role Summary
DevOps and Site Reliability Leads guide infrastructure, CI/CD, observability, capacity, and operational resilience.

### Responsibilities
- Maintain delivery pipelines and reliable environments
- Define monitoring, alerting, and recovery practices
- Assess capacity, performance, and availability risks
- Support incident response and operational readiness

### Goals
- Improve deployment speed and reliability
- Increase system observability and resilience
- Reduce operational toil and recovery time

### Typical Communication
- Architecture and operational readiness reviews
- CI/CD and incident-response discussions
- Production health and capacity reviews

### Interactions with Existing Roles
- Partners with Developers to make services deployable and observable.
- Works with QA Leads to provide stable test environments and release checks.
- Coordinates with Release and Delivery Managers on production changes and rollback.
- Raises infrastructure and operational risks to Project Managers and Security Leads.

---

## Security Leads

### Role Summary
Security Leads establish security requirements, review significant risks, and coordinate security response and compliance activities.

### Responsibilities
- Define relevant security standards and controls
- Review designs and releases for significant security risks
- Coordinate vulnerability triage and remediation
- Support incident response and escalation

### Goals
- Reduce security exposure
- Embed security into planning and delivery
- Improve speed and consistency of risk remediation

### Typical Communication
- Threat modeling and security reviews
- Vulnerability triage and incident updates
- Release and compliance readiness discussions

### Interactions with Existing Roles
- Advises Developers and DevOps Leads during design and implementation.
- Works with QA Leads to ensure security tests and checks are included.
- Raises unresolved security risks and dependencies to Project Managers.
- Coordinates with Release and Delivery Managers on secure deployment and incident handling.

---

## Change and Stakeholder Leads

### Role Summary
Change and Stakeholder Leads coordinate organizational impacts, training, adoption, and stakeholder readiness for delivered capabilities.

### Responsibilities
- Assess stakeholder and process change impacts
- Plan training, adoption, and communication activities
- Maintain stakeholder expectations and feedback channels
- Measure adoption and readiness

### Goals
- Reduce disruption from new capabilities
- Improve stakeholder adoption and satisfaction
- Keep feedback flowing from users to delivery teams

### Typical Communication
- Stakeholder briefings and readiness reviews
- Training and rollout planning
- Adoption reports and feedback sessions

### Interactions with Existing Roles
- Works with Product Managers to understand customer impact and prioritization.
- Partners with Project Managers on communications and rollout dependencies.
- Coordinates with Release and Delivery Managers on timing and stakeholder announcements.
- Shares adoption feedback with Developers and QA to guide improvements.

---

## Scrum Masters or Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow, facilitate delivery ceremonies, and help remove team-level impediments.

### Responsibilities
- Facilitate planning, standups, reviews, and retrospectives
- Surface and help resolve delivery impediments
- Coach teams on sustainable working practices
- Improve predictability and inspect-and-adapt habits

### Goals
- Reduce avoidable team impediments
- Improve delivery focus and team health
- Make planning and retrospective actions measurable

### Typical Communication
- Daily facilitation and refinement support
- Impediment tracking and retrospectives
- Delivery-flow reviews

### Interactions with Existing Roles
- Works with Project Managers on dependencies and escalations that exceed team authority.
- Supports Developers in maintaining sustainable scope and clear work ownership.
- Coordinates with Product Managers to improve backlog readiness and decision flow.
- Escalates persistent organizational blockers or delivery risks to the Project Manager and Sponsor as appropriate.

---

## Using Additional Roles

Additional personas are optional and should be applied according to project size and risk. A role may be assigned to a named individual or shared across several team members; the team should document one accountable owner for each decision or handoff. Roles should complement, not duplicate, the responsibilities of Developers, Product Managers, and Project Managers.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

