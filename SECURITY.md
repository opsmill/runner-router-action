# Security policy

## Supported versions

Only the commit currently pinned by OpsMill workflows is supported. This repository does not publish moving tags: consumers must call the action by full commit SHA.

## Reporting a vulnerability

Please use GitHub private vulnerability reporting for this repository (Security tab, "Report a vulnerability"). Do not open a public issue for a security problem.

## Scope notes

- The action only calls the GitHub REST API at the URL given by the workflow. It does not execute commands or download code.
- It is not an isolation boundary. A pull request from a fork runs the workflow file of the fork, so it can write its own `runs-on`. Protect self-hosted runners with repository and organization settings (approval of fork workflows, runner group restrictions), not with this action alone.
- A run that uses this action gets a self-hosted tier only if its event is `push`, `pull_request`, `merge_group`, `workflow_dispatch` or `schedule`. The action sends every other event to the fallback tier unless `untrusted: allow` is set. Do not set it. A workflow that does not call the action, or that writes its own `runs-on`, is not covered.
