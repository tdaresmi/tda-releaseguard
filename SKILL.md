---
name: tda-releaseguard
description: Audits software projects for release readiness by inspecting project structure, changes, configuration, dependencies, documentation, tests, builds, and security signals. Use before deploying, publishing, packaging, or cutting a software release, or when asked for a pre-release audit.
metadata:
  author: TDA
  version: "1.0.0"
---

# TDA ReleaseGuard

Perform an evidence-based, read-only release readiness audit. Identify blockers and material risks; do not make release decisions on the user's behalf.

## Safety boundaries

- Never edit, create, delete, format, regenerate, or otherwise modify project files unless the user explicitly requests that change. Do not deploy, publish, release, commit, push, or alter production systems.
- Do not install, update, or remove dependencies; rewrite lockfiles or snapshots; run migrations; or invoke scripts that can mutate project files, external services, databases, or infrastructure.
- Inspect a command's project-defined script, configuration, and likely side effects before running it. Run tests or builds only when they are available and their execution is verified not to modify project files or external state. Prefer documented options that put outputs outside the project. If safety is uncertain, do not run the command; mark it `NOT RUN` and explain why. Ask before any destructive or irreversible action.
- Never reveal secret values in output, logs, diffs, examples, or reports. Do not upload source code to external scanners or services unless the user explicitly authorizes it. Avoid printing `.env`, credential files, private keys, or raw matches from secret scans.
- Separate **confirmed issues** (direct evidence, such as an executed required check failing or an exact package/version matched to a published advisory) from **potential risks** (plausible but unverified). State evidence and limitations. Never invent results or describe an unexecuted check as passed.

## Audit workflow

1. **Set scope.** Identify the project root, intended release/deployment target if provided, current revision, and the comparison base if one is known. Use the existing repository state; do not switch branches or alter the worktree. If the base is unavailable, say changed-file review is limited. Keep unrelated user changes untouched.
2. **Map the project.** Inspect top-level structure and relevant manifests, lockfiles, CI workflows, build files, framework/config files, deployment descriptors, and test configuration. Infer the stack only from evidence; note monorepos and separately releasable components.
3. **Review changes.** When version control is available, inspect status and compare the requested release range or known base. Review changed source, tests, configuration, migrations, and release files for likely regressions, incomplete changes, compatibility issues, and missing coverage. Do not expose secrets that appear in diffs. If no reliable diff is available, perform a scoped project review and disclose that limitation.
4. **Check configuration and release documentation.** Review relevant defaults, required environment-variable *names* (never values), production/development separation, debug settings, permissions, deployment gates, rollback/migration expectations, README, CHANGELOG or equivalent, release notes, and version consistency. Treat a missing file as a finding only if the project/release convention makes it applicable.
5. **Review dependencies.** Read manifests and lockfiles. Flag unsupported, stale, or vulnerable packages only when verifiable. For vulnerability claims, match the exact package and resolved version to a credible, current advisory source and cite its identifier/source when available. If network access, tooling, or a trustworthy advisory is unavailable, report the check as unverified; do not infer vulnerability from age alone. Never install or update packages.
6. **Inspect security signals.** Look for secret-like values, unsafe defaults, exposed debug/admin routes, overly broad permissions, insecure transport/storage, and risky build/deploy patterns. Report the file and line (when safe), type, and whether the signal is confirmed or potential; redact values completely. A pattern match confirms a secret-like value was found, not that it is valid. Do not print the matched text.
7. **Assess and, when safe, run checks.** Identify the project's documented test/build commands from its own scripts, CI, or docs. Inspect their implementation/configuration before execution. Run only checks that can be completed without project-file or external-state mutation and that are permitted in context. Record the exact command, exit status, and concise result. If a check is unsafe, unavailable, blocked, or not requested, mark `NOT RUN` and state why. A local build does not prove deployment or production health.
8. **Cross-check coverage.** Use [the release-readiness checklist](references/release-readiness-checklist.md). Confirm what was inspected, executed, skipped, or outside scope. If practical, compare repository status before and after commands to confirm the audit left project files unchanged; disclose if this could not be verified.
9. **Report.** Use the exact section order below. Give each issue a severity (`Critical`, `Important`, or `Informational`) and confidence (`Confirmed` or `Potential`). Include concise evidence, impact, and a next step. Do not bury blockers under general advice.

## Overall status rules

- **BLOCKED** — at least one confirmed critical release blocker, such as a required release gate that failed or a confirmed high-impact security/configuration issue that makes release unsafe.
- **NEEDS REVIEW** — no confirmed critical blocker, but a material risk is potential/unverified, a required check was not run, or release evidence is incomplete. Missing tests or docs should affect status when applicable to the project's release expectations.
- **READY** — all applicable release gates and material checks were reviewed; required tests/builds have actually passed or are explicitly not applicable under documented project policy; no critical or important unresolved issue remains. State the scope and any limits even when READY.

Do not downgrade a confirmed blocker to NEEDS REVIEW merely because its remediation is unknown. If the evidence does not support a confident status, choose NEEDS REVIEW and explain the uncertainty.

## Required report format

# TDA ReleaseGuard — [project or component] release audit

**Overall status: READY / NEEDS REVIEW / BLOCKED**  
**Scope:** [revision/base, target if known, and important limitations]

## Critical issues
- [Issue or “None found in reviewed scope.” Include severity, confidence, evidence, impact, and next step.]

## Important warnings
- [Issue or “None found in reviewed scope.” Distinguish confirmed from potential.]

## Documentation status
- [README, changelog/release notes, version consistency, and gaps; say what was not applicable or not checked.]

## Test results
- [Each relevant check: PASS / FAIL / NOT RUN, exact command if executed, exit status, and reason/evidence. Mention missing test coverage.]

## Build results
- [Each relevant build/deployment-readiness check: PASS / FAIL / NOT RUN. Separate local build evidence from deployment verification; never claim deployment was tested unless it was.]

## Security observations
- [Confirmed/potential findings, verified dependency advisories, secret-scan limits, and any checks not run. Never include secret values.]

## Recommended next steps
1. [Prioritized, actionable step.]

Use `None found in reviewed scope` rather than implying the entire project is defect-free. Put unverified or unavailable checks under the relevant section as `NOT RUN`.
