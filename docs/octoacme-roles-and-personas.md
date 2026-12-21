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

## Scrum Masters / Delivery Facilitators

### Role Summary
Scrum Masters or Delivery Facilitators help delivery teams maintain healthy flow, follow agreed team practices, and remove impediments.

### Responsibilities
- Facilitate planning, standups, reviews, retrospectives, and other agreed ceremonies
- Identify and remove delivery impediments or escalate persistent blockers
- Coach the team on process agreements, prioritization, and continuous improvement
- Help maintain realistic sprint commitments and visible progress

### Goals
- Improve delivery flow and predictability
- Reduce avoidable interruptions and unresolved blockers
- Strengthen team collaboration and continuous improvement

### Typical Communication
- Daily team facilitation and impediment follow-up
- Sprint and retrospective planning
- Delivery and escalation updates with Project Managers

### Interactions with Existing Roles
- Works with the **Project Manager** to align process issues, delivery risks, schedules, and escalations.
- Works with **Developers** to surface blockers, clarify capacity, and support healthy sprint commitments.
- Works with **Product Managers** to keep priorities clear and ensure the team can plan around agreed outcomes.
- Coordinates with **QA/Testing** on readiness, review coverage, and acceptance planning.
- Engages **Stakeholders** when their decisions or dependencies are needed to unblock delivery.

---

## QA / Test Leads

### Role Summary
QA / Test Leads define and coordinate quality practices across unit, integration, end-to-end, and manual testing.

### Responsibilities
- Define test strategy, quality gates, automation coverage, and release-entry criteria
- Coordinate defect triage and track quality risks
- Review acceptance criteria for testability and completeness
- Prepare smoke tests and other verification needed for releases

### Goals
- Prevent defects from reaching production
- Provide consistent, evidence-based release readiness
- Improve test coverage and feedback speed

### Typical Communication
- Test-plan reviews and defect triage
- Quality-risk updates in delivery and release syncs
- Acceptance and release-readiness reports

### Interactions with Existing Roles
- Partners with **Developers** on testability, test automation, debugging, and defect resolution.
- Clarifies acceptance criteria with **Product Managers** and validates feature behavior against agreed outcomes.
- Raises quality risks and release constraints to the **Project Manager**.
- Coordinates with **Scrum Masters / Delivery Facilitators** on sprint readiness and testing capacity.
- Collaborates with Security, Release, and Support roles on security testing, smoke testing, and production feedback.

---

## UX Researchers / Designers

### Role Summary
UX Researchers and Designers turn customer and stakeholder insights into usable, accessible, and testable product experiences.

### Responsibilities
- Plan and conduct user research, usability testing, and experience validation
- Create workflows, prototypes, interaction designs, and accessibility guidance
- Evaluate designs against customer needs and established usability principles
- Communicate findings and design decisions to delivery teams

### Goals
- Improve usability and customer satisfaction
- Reduce product risk through early validation
- Ensure accessibility and consistent interaction patterns

### Typical Communication
- Discovery interviews and usability sessions
- Design reviews and prototype walkthroughs
- Customer-insight and usability updates

### Interactions with Existing Roles
- Works with **Product Managers** to frame problems, validate outcomes, and prioritize customer needs.
- Collaborates with **Developers** on feasible implementation, interaction details, and edge cases.
- Works with **QA / Test Leads** to define usability acceptance checks and accessibility tests.
- Shares findings and trade-offs with **Stakeholders** and customer-facing teams.
- May surface delivery dependencies or major design risks to the **Project Manager**.

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects set technical direction, manage architectural risk, and help teams deliver maintainable and secure solutions.

### Responsibilities
- Guide system design, integration, and technology decisions
- Identify architectural dependencies and significant technical trade-offs
- Review implementation patterns and promote maintainability
- Support security, reliability, observability, and scalability planning

### Goals
- Maintain a coherent and evolvable system
- Reduce technical and operational risk
- Improve engineering quality and decision traceability

### Typical Communication
- Technical design reviews and architecture discussions
- Code and implementation guidance
- Technical-risk updates in planning and delivery reviews

### Interactions with Existing Roles
- Guides **Developers** on implementation approaches and resolves high-impact technical questions.
- Partners with **QA / Test Leads** on testability, reliability, performance, and observability.
- Advises **Product Managers** on technical feasibility, effort, constraints, and sequencing.
- Raises architectural dependencies and risks to the **Project Manager**.
- Works with Security Leads and DevOps / Release Managers on secure delivery and operational readiness.

---

## DevOps / Release Managers

### Role Summary
DevOps / Release Managers coordinate reliable builds, environments, deployments, observability, and operational handoff.

### Responsibilities
- Maintain CI/CD pipelines and deployment automation
- Coordinate environments and release windows
- Prepare rollback and mitigation procedures
- Establish observability and post-release verification
- Support operational handoff and incident readiness

### Goals
- Deliver releases safely and repeatedly
- Reduce deployment lead time and recovery time
- Improve operational visibility and rollback readiness

### Typical Communication
- Release planning and deployment readiness reviews
- Pipeline and environment status updates
- Post-deployment verification and operational handoff

### Interactions with Existing Roles
- Supports **Developers** with build, environment, deployment, and observability needs.
- Works with **QA / Test Leads** on test environments, smoke tests, and release verification.
- Coordinates release plans and risks with the **Project Manager**.
- Collaborates with **Technical Leads / Architects** on platform constraints and operational design.
- Works with Security Leads and Support Representatives on secure releases and production readiness.

---

## Security Leads

### Role Summary
Security Leads ensure project decisions address security requirements, threat exposure, vulnerability response, and operational incident readiness.

### Responsibilities
- Guide threat modeling and security requirements
- Review sensitive designs and integration risks
- Coordinate vulnerability remediation and security testing
- Support incident response and security escalation

### Goals
- Reduce security risk in delivered products
- Establish clear ownership for security findings
- Improve secure-by-default implementation and incident readiness

### Typical Communication
- Threat-model and security-review sessions
- Vulnerability triage and remediation updates
- Security-risk escalations and incident coordination

### Interactions with Existing Roles
- Advises **Technical Leads / Architects** and **Developers** on secure design and implementation.
- Works with **QA / Test Leads** to define security tests and validate remediation.
- Coordinates with **DevOps / Release Managers** on secure deployment, secrets, and operational controls.
- Raises unresolved risk and release concerns to the **Project Manager** and appropriate stakeholders.
- Supports **Product Managers** in making informed trade-offs for security requirements.

---

## Customer Success / Support Representatives

### Role Summary
Customer Success / Support Representatives represent customer impact, support readiness, product feedback, and operational knowledge.

### Responsibilities
- Collect and summarize customer feedback and recurring issues
- Prepare support teams for new features and known limitations
- Assess customer and support impact during defect triage
- Communicate adoption concerns and production issues

### Goals
- Improve customer experience and adoption
- Reduce confusion and support demand during releases
- Bring real customer impact into prioritization decisions

### Typical Communication
- Customer-feedback and support-readiness updates
- Defect-impact and known-issue reviews
- Release announcements and stakeholder briefings

### Interactions with Existing Roles
- Shares customer insights and support trends with **Product Managers** to inform prioritization.
- Works with **QA / Test Leads** to assess defect severity, reproduce issues, and define support workarounds.
- Helps the **Project Manager** communicate release impacts and stakeholder dependencies.
- Coordinates with **Developers** and **DevOps / Release Managers** on production issues and mitigations.
- Works with **UX Researchers / Designers** to validate pain points and understand customer behavior.

---

## Lifecycle Interactions

- **Initiation:** Product Managers define outcomes, UX roles validate customer needs, Technical Leads identify feasibility, Security Leads flag high-level risk, and Project Managers align stakeholders and resources.
- **Planning:** Scrum / Delivery Facilitators help establish flow, QA / Test Leads define quality gates, DevOps / Release Managers identify deployment constraints, and Customer Success / Support Representatives assess adoption and support needs.
- **Execution:** Developers implement, QA validates, UX gathers feedback, Technical Leads guide trade-offs, Delivery Facilitators remove impediments, and Project Managers track dependencies and risks.
- **Release:** QA confirms readiness, DevOps / Release Managers coordinate deployment and rollback, Security Leads confirm risk treatment, and Customer Success / Support Representatives prepare communications and support.
- **Retrospective:** Delivery Facilitators lead improvement discussions, Project and Product Managers review outcomes and risks, and all roles share lessons that become owned action items.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

