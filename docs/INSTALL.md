# Install and run IssueBrief CLI

IssueBrief can run directly from a clean Linux checkout. This MVP does not require `sudo`, an installed package version, or a package registry.

## Prerequisites

- Python 3.11 or newer, available as `python3`.
- For a live issue fetch, the optional GitHub CLI (`gh`) authenticated for the repository being read.
- For live analysis, an `OPENAI_API_KEY` supplied by the operator. The current live analyzer supports the configured MVP model only.

Clone the repository and enter the checkout:

```sh
git clone https://github.com/angelinaasx83-ai/issuebrief-cli-oss.git
cd issuebrief-cli-oss
```

## Offline self-check

From the repository root, run:

```sh
python3 src/issuebrief/slice.py
```

A successful self-check prints exactly:

```text
VS-001 ISSUEBRIEF SUCCESS
```

## Offline acceptance

Run the deterministic acceptance suite:

```sh
python3 src/issuebrief/acceptance.py
```

Offline acceptance uses injected fake GitHub and analysis-provider boundaries. It requires neither access to real GitHub nor an external analysis provider, and it does not require live credentials.

## Live analysis

Authenticate `gh`, provide `OPENAI_API_KEY` in the process environment, and select an output path that does not exist or is an empty directory. Then run:

```sh
python3 src/issuebrief/slice.py --repository owner/name --issue N --output ./issuebrief-output
```

Replace `owner/name` with the GitHub repository and `N` with a positive issue number. A successful run writes these artifacts under the selected output directory:

- `issue.json`
- `brief.json`
- `ISSUE_BRIEF.md`

The live path reads one GitHub issue through `gh` and sends only its title, body and label names to OpenAI. Author, URL and source metadata remain in the local artifact rather than the analysis request. Do not submit confidential issue content unless authorized; live API usage may be charged separately. The request sets `store: false`, which is not a promise of zero data retention. It does not mutate GitHub or the target repository.
