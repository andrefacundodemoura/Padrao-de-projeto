# Software Project Development Standard

> A practical reference for defining, planning, building, testing, releasing, and maintaining software consistently.

This repository defines **how projects are conceived and developed**. Consult it whenever a new project starts.

The rule is simple: **do not start with code**. First understand the problem, define the solution, record product, brand, and technical decisions, and only then implement it.

This standard provides a repeatable process without forcing every project to use the same technology. Choices may vary as long as they are justified and documented.

**Language policy:** every project must provide its main `README.md` in English and a Brazilian Portuguese version in `README.pt-BR.md`. The project documentation must also be available in both languages whenever it is part of the project's maintained documentation.

## Goals

- Establish a repeatable process for every project.
- Avoid improvised decisions and preventable rework.
- Define the product, scope, visual identity, and architecture before implementation.
- Select technologies based on the problem, not trends or habit.
- Document decisions, costs, security, and operations.
- Make maintenance, continuity, and public presentation easier.

## Official workflow

Follow these stages in order. Revisit a stage when new information emerges, and record what changed and why.

| Stage | Minimum deliverable |
|---|---|
| 01. Idea | Problem, opportunity, and solution hypothesis |
| 02. Product definition | Goal, audience, value proposition, and scope |
| 03. Name and positioning | Name, short description, and desired domain/identifiers |
| 04. Visual identity | Logo, color palette, typography, and usage rules |
| 05. Requirements and experience | Features, user flows, screens, and acceptance criteria |
| 06. Architecture | Components, integrations, communication, and technical decisions |
| 07. Data and access | Database, data model, authentication, and authorization |
| 08. Infrastructure and costs | Hosting, services, domain, limits, and cost estimate |
| 09. Planning | Structure, tasks, priorities, and milestones |
| 10. Implementation | Code, version control, review, and documentation |
| 11. Testing and quality | Tests, security, accessibility, and validation |
| 12. Release | Environments, deployment, monitoring, and rollback procedure |
| 13. Operations and evolution | Backups, support, maintenance, and roadmap |

## Starting a new project

1. Consult this repository before creating the application.
2. Create the new project's repository and copy the files from `templates/` into its documentation.
3. Complete `CHECKLIST-PROJETO.md` and `DEFINICAO-DO-PROJETO.md` first.
4. Record architecture and technical choices in `ARQUITETURA-TECNICA.md`.
5. Do not mark a decision as complete without recording its rationale and, when relevant, the alternatives considered.
6. Start implementation only after defining the initial scope, the architecture needed for the first release, and acceptance criteria.
7. Keep documentation up to date as the project changes.
8. Create and maintain both README files: `README.md` in English and `README.pt-BR.md` in Brazilian Portuguese. Keep their information consistent.

## Mandatory principles

- **Problem before technology:** the stack must serve the product.
- **Intentional simplicity:** do not add services, layers, or dependencies without a reason.
- **Security from the start:** least privilege, input validation, secret protection, and access rules.
- **Data integrity:** plan migrations and structural changes; never change customer data without a safe strategy.
- **Transparent costs:** identify paid services, free-tier limits, variable billing, and external dependencies.
- **Living documentation:** README files, configuration, decisions, and instructions must reflect the actual system.
- **Conservative changes in active systems:** preserve compatibility, routes, data, and existing workflows.
- **Accessibility and responsiveness:** consider different devices and interaction methods.
- **Verifiable delivery:** every feature must have clear acceptance criteria and be tested.
- **Bilingual documentation:** maintain English and Brazilian Portuguese README files and keep both versions aligned.

## Technology selection criteria

Before choosing a tool, evaluate:

1. Fit with requirements and the intended user experience.
2. Team knowledge and ease of maintenance.
3. Security, reliability, and maturity.
4. Integration with the existing architecture.
5. Current cost and likely cost as usage grows.
6. Limits, vendor lock-in, and migration options.
7. Documentation, community, and support.
8. Hosting and operational compatibility.

There is no universal stack. The [technology catalog](en/catalog/README.md) lists tools already used and provides guidance for evaluating them.

## Standard documentation

### Methodology
- [Development workflow](en/methodology/development-workflow.md)
- [Visual identity](en/methodology/visual-identity.md)
- [Architecture and technical decisions](en/methodology/architecture.md)
- [Database and authentication](en/methodology/database.md)
- [Security](en/methodology/security.md)
- [Infrastructure, release, and maintenance](en/methodology/release-and-maintenance.md)

### Technology catalog
- [Catalog overview](en/catalog/README.md)
- [Languages and frameworks](en/catalog/languages-and-frameworks.md)
- [Databases and data services](en/catalog/databases.md)
- [Infrastructure and tools](en/catalog/infrastructure-and-tools.md)

### Templates to copy into each project
- [Project checklist](en/templates/PROJECT-CHECKLIST.md)
- [Project definition](en/templates/PROJECT-DEFINITION.md)
- [Technical architecture](en/templates/TECHNICAL-ARCHITECTURE.md)

### Portuguese documentation
See [README.pt-BR.md](README.pt-BR.md) for the Brazilian Portuguese version and links to the original Portuguese documents.

## Definition of Ready — ready to start implementation

The first version may enter implementation when:

- [ ] The problem and audience are defined.
- [ ] The goal and initial scope are documented.
- [ ] Priority features are identified.
- [ ] A provisional or final name is recorded.
- [ ] The visual direction is defined or explicitly deferred.
- [ ] The initial architecture is documented.
- [ ] Database and authentication needs have been evaluated, including a decision not to use them.
- [ ] Hosting, integrations, and known costs have been evaluated.
- [ ] Risks, sensitive data, and security requirements are identified.
- [ ] Acceptance criteria exist for priority features.

## Definition of Done — ready to release a version

- [ ] Delivered features meet their acceptance criteria.
- [ ] Relevant tests have been run.
- [ ] No secrets or credentials are stored in the repository.
- [ ] Access rules and validations have been checked.
- [ ] The interface has been checked at relevant screen sizes.
- [ ] English and Brazilian Portuguese README files and execution instructions are up to date.
- [ ] Environment and deployment configuration is documented.
- [ ] Backups, monitoring, and recovery procedures have been evaluated.
- [ ] Known limitations have been recorded.

## Governance

This standard is a living reference. When adding a technology to the catalog, record its purpose, strengths, limitations, relevant costs, and usage examples. When changing the workflow, update the templates as well so new projects receive the current standard.

**Version:** 1.1  
**Primary repository language:** English, with a complete Brazilian Portuguese version  
**Scope:** web, mobile, API, automation, and internal-tool software projects.
