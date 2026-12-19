# IssueBrief CLI

Turn one GitHub issue into a reviewable engineering brief for a human developer or coding agent. IssueBrief reads an issue, validates a structured analysis, and writes three local artifacts; it never implements the issue or modifies the target repository.

## Quick start (offline, no account or API key needed)

Requires Python 3.11+ on Linux. From a checkout:

```sh
python3 src/issuebrief/slice.py
python3 src/issuebrief/acceptance.py
```

The first command is a CLI smoke check; the second exercises the full offline analysis path using synthetic data and mocked transports. Both should print `VS-001 ISSUEBRIEF SUCCESS`.

## Analyze a real issue

Authenticate the GitHub CLI (`gh`) and configure your own OpenAI API key in the process environment. The current MVP uses `gpt-4.1-mini`.

```sh
python3 src/issuebrief/slice.py --repository owner/repository --issue 123 --output ./issuebrief-output
```

The destination must be absent or an empty directory.

| Artifact | Contents |
| --- | --- |
| `issue.json` | Factual issue and source metadata |
| `brief.json` | Structured summary, impact, acceptance criteria, risks, and generation metadata |
| `ISSUE_BRIEF.md` | Human-readable brief for review |

**Privacy and cost:** live analysis sends the issue title, body and label names to OpenAI. Do not submit confidential issue content without authorization. The API call may incur charges; a ChatGPT subscription does not by itself include API usage. No AI-generated brief should be treated as an independently verified specification.

## Status

Early open-source MVP candidate under the MIT license. Offline checks are available; a live integration run has not been verified for this candidate. See [installation](docs/INSTALL.md), [limitations](docs/LIMITATIONS.md), and [release checks](docs/RELEASE.md).

## Development

Contributions are welcome: see [contributing](CONTRIBUTING.md). The offline acceptance checks are the minimum regression gate.

## License

[MIT](LICENSE).
