# Usage examples

These prompts illustrate how to request a scoped audit. They do not assert that an audit or any check has been performed.

## Full pre-release review

> Audit this repository for release readiness before the planned v2.4.0 release. Review the current changes against `main`. Inspect the project's documented checks, but run only tests/builds that you verify will not modify project files or external state. Do not install dependencies, edit files, commit, push, deploy, or publish. Redact secrets. Report confirmed issues separately from potential risks and use the required TDA ReleaseGuard report format.

## One component in a monorepo

> Review only `services/billing-api` for release readiness. Identify its manifest, release version, relevant tests, CI gates, and deployment configuration. Do not assume checks for other packages cover this service. If the comparison base cannot be inspected, state that limitation. Do not change the worktree.

## Dependency risk review

> Review the resolved dependencies for this release candidate. Do not install or update packages. Claim a vulnerability only if you can match the exact package and resolved version to a credible advisory; cite the source and advisory identifier. If you cannot verify the match, mark it unverified and explain what remains unknown.

## Explicitly requested, limited file edits

> After the audit, update only `CHANGELOG.md` to add the missing release heading. Do not alter any other file. Do not run tests, commit, push, deploy, or publish. Show me exactly what changed and report any checks you did not run.

This last prompt explicitly authorizes one non-destructive file edit. It does not authorize changes to other files or any external/destructive action. If the requested scope is ambiguous or the proposed action is destructive or irreversible, clarify and ask for permission first.

## Unsafe or unavailable checks

> Review this release candidate, but do not run commands that write to the repository, contact external services, or modify databases/infrastructure. If you cannot verify that a test or build is safe, mark it `NOT RUN` with the reason; do not infer that it passed.
