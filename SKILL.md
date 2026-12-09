---
name: tda-releaseguard
description: Audits software projects for release readiness by reviewing repository structure, changes, configuration, dependencies, documentation, tests, builds, and security signals. Use before a release, deployment, publication, or packaging decision, or when asked to assess release readiness.
---

# TDA ReleaseGuard

Perform an evidence-based release-readiness audit. The audit is read-only by default; report findings and limits without making the release decision for the user.

## Safety boundaries

- Do not modify project files during an audit. Make a project-file change only when the user explicitly requests a specific change; keep it within the requested scope and report exactly what changed. An audit request, a request to identify fixes, or a general request to “make it ready” is not permission to edit files.
- Never deploy, publish, release, commit, push, or change production systems as part of this skill. Ask for permission before any destructive or irreversible action. An explicit file-edit request does not authorize unrelated or external actions.
- Do not install, update, or remove dependencies; rewrite lockfiles or snapshots; run migrations; or execute scripts that can mutate project files, external services, databases, or infrastructure.
- Before running a project-defined test or build command, inspect the relevant scripts, configuration, and setup for side effects. Run a check only when it is available, within the user's authorization, and verified not to modify project files or external state. Prefer documented options that place outputs outside the project. If safety is uncertain, do not run it; report `NOT RUN` and why. Do not claim an unrun check passed.
- Never reveal secret values in output, logs, diffs, examples, or reports. Avoid printing `.env`, credential files, private keys, or raw secret-scan matches. Do not upload source code to an external scanner or service without explicit authorization. A secret-pattern match shows only that a secret-like value was present; it does not prove the value is valid.
- Distinguish **confirmed issues**, supported by direct evidence, from **potential risks**, which remain plausible but unverified. Cite concise evidence and limitations; redact sensitive content completely.

## Audit workflow

1. **Set scope.** Identify the project root, intended release target if supplied, current revision, and comparison base. Use the current worktree; do not switch branches or disturb unrelated user changes. If a requested base is unavailable, disclose that changed-file review is limited.
2. **Map the project.** Inspect relevant top-level structure, manifests, lockfiles, CI workflows, build and framework configuration, deployment descriptors, and test configuration. Infer the stack only from evidence. Note monorepos and independently releasable components.
3. **Review changes.** If version control is available, inspect status and compare the requested release range or known base. Review relevant source, tests, configuration, migrations, and release files for likely regressions, incomplete work, compatibility concerns, and missing coverage. Do not expose secrets from diffs. If a reliable diff is unavailable, do a scoped review and disclose the limitation.
4. **Review configuration and release documentation.** Check relevant defaults, required environment-variable names (never values), production/development separation, debug settings, permissions, deployment gates, rollback and migration expectations, README, changelog or release notes, and version consistency. Treat absent material as a finding only when applicable to the project's documented release expectations.
5. **Review dependencies.** Read manifests and lockfiles. Claim a vulnerability only after matching the exact package and resolved version to a credible advisory; cite its identifier and source when available. Do not infer a vulnerability from age alone. If network access, tooling, or a trustworthy advisory is unavailable, mark the check unverified. Never install or update packages.
6. **Inspect security signals.** Look for secret-like values, unsafe defaults, exposed debug/admin routes, overly broad permissions, insecure transport or storage, and risky build/deploy patterns. Report file and line only when safe, finding type, confidence, and impact. Never include matched secret text.
7. **Assess checks.** Identify documented test and build commands from project scripts, CI, or docs. Inspect their implementation and configuration before considering execution. Run only checks that meet the safety boundary above and are permitted in context. Record the exact command, exit status, and concise result. For unsafe, unavailable, blocked, or unrequested checks, report `NOT RUN` with the reason. A local build is not proof of deployment or production health.
8. **Cross-check coverage.** Use [the release-readiness checklist](references/release-readiness-checklist.md). State what was inspected, executed, skipped, or out of scope. If practical, compare repository status before and after commands to confirm the audit left project files unchanged; disclose when this could not be verified.
9. **Report.** Use the exact section order below. Give each issue a severity (`Critical`, `Important`, or `Informational`) and confidence (`Confirmed` or `Potential`). Include concise evidence, impact, and a next step. Put blockers first.

## Overall status

- **BLOCKED** — at least one confirmed critical release blocker exists, such as a required release gate that failed or a confirmed high-impact security/configuration issue that makes release unsafe.
- **NEEDS REVIEW** — no confirmed critical blocker is established, but a material risk is potential or unverified, a required check was not run, or release evidence is incomplete. Missing tests or documentation affect status when relevant to the project's expectations.
- **READY** — all applicable material checks and release gates were reviewed; required tests/builds actually passed or are explicitly not applicable under documented policy; and no critical or important unresolved issue remains. State scope and limits even when READY.

Do not downgrade a confirmed blocker to `NEEDS REVIEW` merely because its remediation is unknown. If evidence cannot support a confident decision, choose `NEEDS REVIEW` and explain the uncertainty. Use “None found in reviewed scope,” not language that implies the entire project is defect-free.

## Required report format

# TDA ReleaseGuard — [project or component] release audit

**Overall status: READY / NEEDS REVIEW / BLOCKED**  
**Scope:** [revision/base, target if known, and important limitations]

## Critical issues
- [Issue, or “None found in reviewed scope.” Include severity, confidence, evidence, impact, and next step.]

## Important warnings
- [Issue, or “None found in reviewed scope.” Distinguish confirmed from potential.]

## Documentation status
- [README, changelog/release notes, version consistency, gaps, and items not applicable or not checked.]

## Test results
- [Each relevant check: PASS / FAIL / NOT RUN; exact command and exit status if executed; evidence or reason. Mention missing coverage.]

## Build results
- [Each relevant build/deployment-readiness check: PASS / FAIL / NOT RUN. Separate local build evidence from deployment verification. Never claim deployment was tested unless it was.]

## Security observations
- [Confirmed/potential findings, verified dependency advisories, secret-scan limits, and checks not run. Never include secret values.]

## Recommended next steps
1. [Prioritized, actionable step.]

Report unverified or unavailable checks as `NOT RUN` in the relevant section. Do not present illustrative examples or expected results as checks performed on the audited project.
