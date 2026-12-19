# Current MVP limitations

IssueBrief CLI is a bounded, reviewable MVP with these current limitations:

- It processes one issue from one repository per run. There is no batch or multi-repository mode.
- GitHub access is read-only. IssueBrief does not create or change pull requests, issues, comments, labels, projects, or repository content.
- There is no web UI, service, daemon, or background workflow.
- Offline acceptance uses injected fake GitHub and analysis-provider boundaries. It proves deterministic behavior without making real network calls, but it is not a live integration test.
- The live path requires the operator's authenticated `gh` access and analysis-provider credentials. Those credentials are not needed for offline acceptance.
- IssueBrief does not automatically commit, push, create branches, or create tags.
- Analysis is schema-validated and forbidden top-level factual/accounting fields are rejected. The content of free-text analysis still needs human review; a valid schema does not establish factual truth.
- The provider is instructed to treat issue content as untrusted data. This is not proof of immunity to prompt injection.
- The endpoint contract is tested with a mock. No live provider check has been performed for this candidate.
- Output is limited to `issue.json`, `brief.json`, and `ISSUE_BRIEF.md` in the caller-selected empty output directory.
