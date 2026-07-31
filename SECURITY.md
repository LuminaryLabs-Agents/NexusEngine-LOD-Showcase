# Security Policy

## Scope

This policy concerns security issues in repository-controlled code and configuration, including:

- The static loader in `index.html` and the browser payload in `payload/`
- Client-side loading and processing of catalog, URL-based, and local GLB assets
- The asset catalog at `assets/objaverse/catalog.json`
- The GitHub Pages deployment workflow at `.github/workflows/pages.yml`

Reports should describe a security impact caused by this repository's code or configuration. Reports about untrusted GLB files or URLs are useful when they identify unsafe handling by the application.

## Reporting a vulnerability

Do not disclose vulnerability details in a public issue, pull request, or other public discussion.

This repository does not document a security contact or private reporting channel. Send the report through a private, maintainer-controlled channel available to you. If no private route is known, ask a maintainer for one without including exploit details publicly.

Include, where possible:

- A concise description of the issue and its impact
- A minimal reproduction or proof of concept
- The affected repository revision and browser or runtime details
- Any relevant GLB asset, URL, or deployment configuration details
- Suggested mitigation, if known

Do not include credentials, tokens, or other sensitive data in a report.

## Current policy status

The repository does not document supported versions, a security release process, an acknowledgment target, or remediation timelines. Reporters should not rely on a response-time commitment. Maintainers should establish a private reporting contact and version-support policy before treating this draft as a final disclosure policy.
