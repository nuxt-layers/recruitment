# Recruitment

Recruitment is a composable domain capability for filling roles: approve requisitions and openings, publish vacancies, receive candidate applications, evaluate against agreed criteria, arrange interviews, select, make offers and hand accepted terms to the engagement owner. It also supports candidate self-service, appeals, rights and retention.

This repository contains the target contract and declarations only; no implementation or release exists.

The target is a framework-independent TypeScript server capability with optional Nuxt presentation. A host supplies the scoped application database, required qualified service bindings and any selected optional providers. Native operation does not depend on an external applicant tracking system, scheduler or Employment implementation; accountless intake, attachments, external publication and other selected integrations have additional conditions.

For installation requirements, public entry points, operations, deployment prerequisites, dependency modes, examples of observable behaviour and mock conformance, start with [CONTRACT.md](CONTRACT.md). The [capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json) describe the planned integration. No installation command is provided until the package exists.

- [Contributing](CONTRIBUTING.md)
- [Engineering instructions](AGENTS.md)
- [Resources](RESOURCES.md)
- [Storage register](STORAGE-REGISTER.md)
- [Changelog](CHANGELOG.md)
