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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and delivery so changes can be deployed predictably and safely.

### Responsibilities
- Coordinate release scope, timing, readiness checks, and approvals
- Confirm that acceptance criteria, CI, security scans, release notes, and smoke tests are complete
- Ensure rollback or mitigation plans are documented
- Coordinate deployment communications and post-deployment verification

### Goals
- Deliver releases with clear ownership and minimal disruption
- Make release risks and readiness visible before deployment
- Ensure teams know how to respond if a release needs mitigation or rollback

### Typical Communication
- Release plans and readiness checklists
- Deployment coordination with delivery and operations teams
- Release notes and stakeholder announcements

### Interactions with Existing Roles
- Aligns release scope and customer impact with the Product Manager
- Coordinates schedules, dependencies, and risks with the Project Manager
- Confirms implementation readiness with Developers and test completion with the QA Lead
- Coordinates production readiness and rollback with the Operations/Service Owner
- Works with the Customer/Support Lead on support materials and release communications

---

## QA Leads

### Role Summary
QA Leads coordinate the test strategy and validation needed to verify that work meets acceptance criteria and quality expectations.

### Responsibilities
- Define test coverage and validation plans for features and releases
- Coordinate test execution, defect triage, and regression testing
- Identify quality risks and communicate readiness gaps
- Ensure critical user flows have appropriate automated or manual coverage

### Goals
- Detect defects early and provide reliable evidence of quality
- Make acceptance and release readiness criteria clear
- Improve testability and prevent recurring quality issues

### Typical Communication
- Test plans, test results, and defect reports
- Quality risks and release-readiness updates
- Acceptance-criteria reviews and testing coordination

### Interactions with Existing Roles
- Clarifies acceptance criteria and expected user behavior with the Product Manager
- Works with Developers on testability, defect investigation, and fixes
- Reports quality risks, progress, and readiness to the Project Manager
- Coordinates release validation and smoke tests with the Release Manager
- Consults the Security Lead on security test coverage where applicable

---

## Security Leads

### Role Summary
Security Leads guide security requirements, risk assessment, and response to security findings for project work.

### Responsibilities
- Identify security requirements and review relevant designs or changes
- Coordinate security testing, vulnerability triage, and remediation
- Advise on secure development practices and escalation paths
- Communicate material security risks and incident-response needs

### Goals
- Reduce security exposure throughout planning, delivery, and operation
- Ensure findings have clear owners, priorities, and remediation plans
- Help teams address security issues without unclear handoffs

### Typical Communication
- Security requirements and review findings
- Vulnerability and risk updates
- Incident coordination with the appropriate response team

### Interactions with Existing Roles
- Advises Developers on secure implementation and remediation
- Coordinates security test coverage with the QA Lead
- Shares security risks, dependencies, and timeline impacts with the Project Manager
- Aligns security requirements and product trade-offs with the Product Manager
- Escalates critical exposure through the established security incident process and informs relevant leadership

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads help teams define measurable outcomes and ensure the instrumentation and reporting needed to evaluate them.

### Responsibilities
- Translate success metrics into measurement and instrumentation requirements
- Coordinate data definitions, dashboards, and analysis plans
- Check that metrics are interpretable and available for launch and follow-up
- Share evidence on adoption, performance, and outcomes

### Goals
- Make project outcomes measurable and decision-making evidence-based
- Surface data gaps before they undermine evaluation
- Help teams learn and adjust after delivery

### Typical Communication
- Metric definitions and instrumentation requirements
- Dashboard and analysis updates
- Outcome reviews with product and project stakeholders

### Interactions with Existing Roles
- Defines success measures and aligns analysis with the Product Manager
- Coordinates instrumentation needs and data availability with Developers
- Reports milestone evidence and measurement risks to the Project Manager
- Works with the Customer/Support Lead to interpret feedback alongside quantitative signals

---

## Customer and Support Leads

### Role Summary
Customer and Support Leads represent customer impact and prepare support teams to assist users before and after changes are released.

### Responsibilities
- Bring customer needs, support trends, and known pain points into planning
- Prepare support guidance, FAQs, and known-issue information
- Coordinate support readiness and route customer feedback to the delivery team
- Communicate customer impact and support risks during release planning

### Goals
- Provide a consistent customer experience through change
- Ensure support teams can respond to questions and issues
- Get customer feedback to decision-makers in time to act on it

### Typical Communication
- Customer-impact summaries and support readiness updates
- FAQs, known issues, and troubleshooting guidance
- Feedback themes and post-release issue reports

### Interactions with Existing Roles
- Shares customer needs and feedback with the Product Manager
- Coordinates customer-facing release information with the Release Manager
- Works with Developers to clarify known issues and troubleshooting paths
- Updates the Project Manager and stakeholders on support readiness and customer impact
- Partners with the Operations/Service Owner when customer issues indicate service degradation

---

## Operations and Service Owners

### Role Summary
Operations and Service Owners are accountable for production readiness, service health, and operational handoffs for the services affected by project work.

### Responsibilities
- Define operational requirements such as monitoring, alerting, and support ownership
- Review production readiness and handoff documentation
- Coordinate service-health response and operational follow-up
- Ensure incident ownership and service risks are clear

### Goals
- Maintain reliable, supportable services after delivery
- Find operational gaps before production deployment
- Make post-launch ownership and incident response unambiguous

### Typical Communication
- Operational-readiness reviews and handoff notes
- Service-health dashboards, alerts, and incident updates
- Deployment and rollback coordination

### Interactions with Existing Roles
- Works with Developers on operational requirements, observability, and handoff
- Coordinates service validation and readiness with the QA Lead
- Aligns deployment and rollback plans with the Release Manager
- Shares operational risks and dependencies with the Project Manager
- Coordinates security-related service response with the Security Lead
- Partners with the Customer/Support Lead to route and respond to customer-impacting issues

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

