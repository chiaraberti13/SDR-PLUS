# Security Policy

## Supported versions
Security fixes target the latest maintained revision of this repository. For upstream code, also consult the upstream project's supported versions and advisories.

## Scope
Fork-specific RFNM changes, build configuration, modules, hardware interfaces and integration points maintained in this fork. Vulnerabilities in unchanged upstream SDR++ code should also be coordinated with upstream.

## Reporting
Do not open a public issue for an unpatched vulnerability. Use GitHub private vulnerability reporting / Security Advisories when available. Include affected commit/version, impact, reproducible steps or minimal proof of concept, platform/hardware assumptions and possible mitigations. Remove unrelated sensitive data.

## Responsible and legal use
Use the project only with devices, systems and signals you own or are explicitly authorized to receive, analyze or modify. Applicable radio, privacy and communications law takes precedence over project documentation.

## Security requirements
Never commit secrets or private captures. Treat device input, paths, downloaded archives, package sources and configuration as untrusted. Verify upstream sources where practical, use least privilege, and carefully review commands that install system components or access hardware. Preserve upstream security fixes when rebasing/merging. Do not weaken device bounds or load untrusted modules/configuration without clear user control.

## Private reporting process

Use **Report a vulnerability** in the repository Security tab if private reporting is available. Otherwise use a verified private contact published by the repository owner. If no private contact is available, open a public issue asking only for a private contact, without vulnerability details. Do not publish exploit details, credentials, personal data or sensitive logs in public issues.

Include the affected revision, environment, impact and minimal synthetic reproduction. Coordinate disclosure with the maintainer. Acknowledgement and remediation depend on availability and severity; no fixed response deadline is guaranteed.
