# Awesome Agentic Copilot

A curated collection of production-ready **GitHub Agentic Workflows** focused on AWS integration, Copilot-powered automation, and reusable patterns.

## Features
- Secure AWS OIDC authentication via `pre-agent-steps`
- Shared components for DRY workflows
- Network firewall best practices
- Safe outputs and guardrails

## Workflows

### AWS Daily Resource Health & Cost Report
`.github/workflows/aws-daily-report.md`

## Shared Components
`shared/aws-oidc-auth.md`

## Getting Started
1. `gh extension install github/gh-aw`
2. Customize the AWS role ARN in `shared/aws-oidc-auth.md`
3. `gh aw compile`
4. Commit & push the `.md` + generated `.lock.yml`

Contribute more workflows via PRs!