# trivy-pr-report

Fail the build if security vulnerabilities of HIGH or CRITICAL severity is discovered in the code, and adds a Trivy report as a comment to the pull request. For example:

![](trivy-pr-report_failed.png)

Input parameters are intentionally limited. Use Trivy configuration files along with `.trivyignore` for controlling Trivy operation.

The action can also run outside pull requests, for example on a push or a schedule. It skips PR comments when the event has no pull request; the scan still fails if vulnerabilities are found. The `github_token` input remains required.

## Usage

```yaml
on:
  pull_request:
    branches: [ main ]
…
permissions:
  contents: read # for actions/checkout to fetch code
  pull-requests: write # required for adding pull request comments
…
steps:
- name: Trivy Scan and Report to PR
  uses: domstolene/trivy-pr-report@v1
  with:
    github_token: ${{ github.token }}
```

## Code Scanning

Set `upload_sarif: 'true'` to upload the same HIGH and CRITICAL findings to GitHub code scanning. The upload targets the repository running the workflow, not the repository containing this action.

```yaml
permissions:
  actions: read # required for SARIF uploads in private repositories
  contents: read
  pull-requests: write
  security-events: write

steps:
- name: Trivy Scan and Report to PR
  uses: domstolene/trivy-pr-report@v1
  with:
    github_token: ${{ github.token }}
    upload_sarif: 'true'
```

Code scanning must be available and enabled for the calling repository. GitHub permits code scanning uploads from `pull_request` workflows even when the token lacks `security-events: write`, but fork PRs have a read-only token and may not be able to post the PR comment. The upload uses the workflow's built-in `github.token`, not the `github_token` input used for comments.

The SARIF upload is attempted after both clean scans and scans that find vulnerabilities. A scan that finds vulnerabilities still fails the action. A PR scan is associated with the PR merge ref; a separate scan on the default branch is needed for a default-branch baseline.

For a default-branch scan, trigger the action on a push to that branch and grant `contents: read` and `security-events: write`. Private repositories also need `actions: read` for SARIF uploads. The `pull-requests: write` permission is only needed when posting PR comments.
