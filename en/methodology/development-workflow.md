# Development Workflow

This document describes each stage of the standard. Deliverables may be scaled to the size and risk of the project, but important decisions must never remain implicit.

## 1. Idea and opportunity
- Describe the problem in plain language.
- Identify who experiences it and in what context.
- Record how people solve it today.
- Explain why the proposed solution may be better.
- Separate facts, assumptions, and questions to validate.

**Output:** idea summary and value hypothesis.

## 2. Product definition
- Define the goal, target audience, and value proposition.
- List essential and desirable features.
- Define what is outside the first release.
- Identify business rules and constraints.
- Define success indicators when applicable.

**Output:** project definition and first-release scope.

## 3. Name and positioning
- Generate alternatives and choose a name.
- Check relevant conflicts and domain/social-handle availability.
- Define a short description, positioning, and communication tone.
- Record whether the name is provisional or final.

**Output:** project name and introduction.

## 4. Visual identity
- Define the concept and visual references.
- Create the logo and required variants.
- Define primary, secondary, tertiary, neutral, and status colors.
- Define typography, icons, spacing, and component style.
- Test contrast, readability, and small-screen use.
- Document HEX/RGB values and usage rules.

**Output:** visual identity guide.

## 5. Requirements and user experience
- Map user journeys and user profiles.
- Describe screens, empty states, errors, and loading states.
- Prioritize functional and non-functional requirements.
- Define permissions by role.
- Write testable acceptance criteria.

**Output:** prioritized backlog and main user flows.

## 6. Architecture
- Define the application type and component boundaries.
- Identify frontend, backend, APIs, integrations, and background tasks.
- Choose the language, framework, and essential libraries.
- Define folder structure, coding conventions, and error handling.
- Record alternatives and reasons for the choice.

**Output:** initial technical architecture.

## 7. Data, authentication, and authorization
- Identify what data will be stored and why.
- Evaluate relational, document, local storage, or no persistence.
- Model entities, relationships, indexes, and data lifecycle.
- Define authentication and authorization separately.
- Plan backup, retention, export, and data deletion.
- Define migrations and schema-change strategy.

**Output:** data model and access policy.

## 8. Infrastructure and costs
- Choose hosting and environments (development, test/preview, and production).
- Map external services, limits, dependencies, and costs.
- Define domain, DNS, storage, and messaging services if needed.
- Plan environment variables and secret management.
- Define monitoring and alerts proportional to risk.

**Output:** infrastructure map and cost estimate.

## 9. Planning
- Create the repository and initial documentation.
- Define branch and commit conventions appropriate to the project.
- Break work into small deliverables.
- Prioritize technical risks and validate critical integrations early.
- Define milestones and completion criteria.

**Output:** actionable backlog.

## 10. Implementation
- Develop in small increments.
- Keep code readable and modular.
- Avoid duplication and premature abstractions.
- Review dependencies and permissions.
- Update documentation alongside changes.
- Never include real data or secrets in examples and commits.

**Output:** implemented features ready for review.

## 11. Testing and quality
- Test business rules and critical flows.
- Test permissions and isolation between users/accounts.
- Test input validation, errors, and network states.
- Check responsiveness, accessibility, and relevant performance.
- Fix regressions before release.

**Output:** validation evidence and known limitations.

## 12. Release
- Review production settings.
- Configure domain, HTTPS, variables, and services.
- Deploy and run smoke tests.
- Confirm logs, monitoring, and rollback procedure.
- Record the version and released changes.

**Output:** released version and operational instructions.

## 13. Operations and evolution
- Monitor errors, costs, availability, and feedback.
- Update dependencies carefully.
- Test backup restoration when applicable.
- Prioritize fixes and improvements.
- Document architectural changes and relevant decisions.

**Output:** evolution history and maintenance plan.
