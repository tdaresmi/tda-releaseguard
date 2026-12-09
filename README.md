# TDA ReleaseGuard

A read-only, evidence-based Agent Skill for checking software release readiness before deployment, publication, packaging, or a release cut. It reviews project structure, changes, configuration, dependencies, release documentation, tests/builds, and security signals, then reports blockers, warnings, evidence, and next steps.

## Use it

Add the skill to a compatible Agent Skills client such as Claude Code, then ask for a pre-release audit. Example prompts:

- “Audit this repository for release readiness. Review changes against `main`; run only tests and builds you verify will not modify files or external state.”
- “Check the API service before publishing. Verify dependency advisories if a trustworthy source is available, and mark anything unverified.”
- “Review this release candidate read-only. Do not deploy, change files, or expose any secrets.”

## Safety and reporting

The skill never edits project files, installs or updates dependencies, deploys, or publishes. It runs tests/builds only when their safety is verified; otherwise, it reports `NOT RUN` with the reason. It does not expose secret values and distinguishes confirmed issues from potential risks. Its report uses the required status (`READY`, `NEEDS REVIEW`, or `BLOCKED`) and sections for critical issues, warnings, documentation, tests, builds, security, and next steps.

See the [release-readiness checklist](references/release-readiness-checklist.md) and [illustrative test scenarios](tests/scenarios.md). These scenarios are examples, not claims that tests were run.
