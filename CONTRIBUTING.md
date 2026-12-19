# Contributing

Report a reproducible problem or propose one bounded change in a GitHub issue.
Include expected and observed behavior, Python version, and minimal synthetic
examples; do not include credentials or confidential issue content.

For a change, run the offline checks:

```sh
python3 -m compileall -q src/issuebrief
python3 src/issuebrief/slice.py
python3 src/issuebrief/acceptance.py
```

Add a regression check when changing validation or provider boundaries. Keep the
target GitHub repository read-only and keep live API calls opt-in. Contributions
are provided under the repository's MIT license.
