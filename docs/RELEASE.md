# Release-candidate playbook

This playbook prepares a reviewable IssueBrief MVP candidate. It does not require a public release or an invented version number.

## Pre-release checks

Run these checks from the repository root:

```sh
python3 -m compileall -q src/issuebrief
python3 src/issuebrief/slice.py
python3 src/issuebrief/acceptance.py
git diff --check
git status --short
```

The slice self-check and offline acceptance must print:

```text
VS-001 ISSUEBRIEF SUCCESS
```

Inspect `git status --short` and the diff. Confirm that the intended candidate scope is clean, reviewable, and limited to the agreed files.

## Reviewable-candidate criteria

A candidate is ready for human review when:

- `src/issuebrief/__init__.py`, `src/issuebrief/slice.py`, and `src/issuebrief/acceptance.py` are present.
- `docs/INSTALL.md`, `docs/LIMITATIONS.md`, and `docs/RELEASE.md` are present.
- Python compilation succeeds.
- The offline slice self-check prints the exact success marker.
- Offline acceptance passes and prints the exact success marker.
- `git diff --check` succeeds.
- The inspected diff contains only the intended scope and no secrets.

Do not create or push a Git tag unless a separate, exact product contract requires a named tag and confirms that it does not already exist. This playbook intentionally supplies no version number. Do not commit or push as part of these checks.

## Operator feedback loop

After a human operator runs offline acceptance, record only factual results: command, environment details relevant to reproduction, observed output, pass or failure status, and any actionable error. The operator may optionally run one live analysis using their own authenticated `gh` session and provider credentials. Record whether the three expected artifacts were produced and whether their contents were useful; do not record credentials or other secrets.

Use verified feedback to propose a separately reviewed follow-up. Do not silently expand the release-candidate scope.

## Stop conditions

Stop the release-candidate process if:

- unrelated dirty-worktree changes appear;
- credentials, tokens, private keys, or other secrets are found in the tree or diff;
- the work expands beyond the agreed release-readiness scope.

Report the factual condition and obtain human direction before continuing.
