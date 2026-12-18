# Provenance

This repository is a maintained copy of [meabed/select-runner](https://github.com/meabed/select-runner), published under the MIT license (copyright Mohamed Meabed, see `LICENSE`).

## Source

|                                   |                                                                                             |
| --------------------------------- | ------------------------------------------------------------------------------------------- |
| Upstream repository               | https://github.com/meabed/select-runner                                                     |
| Upstream commit                   | `3ca913ac6067da12e02b01cf4b522178f258bf29` (v3.0.0, 2026-11-20)                             |
| Reference in this repository      | branch `upstream` and tag `upstream-v3.0.0` (unmodified upstream history up to that commit) |
| Upstream `dist/index.mjs` SHA-256 | `30777b1efef2079db93957289b0ad08be24926051fab65daad943b20f6a81cf0`                          |

This copy does not track upstream. Upstream changes are not merged automatically.

## What was checked on the upstream commit (2026-12-17)

- `dist/index.mjs` is byte-identical to the bundle rebuilt from `src/` and `bun.lock` (`bun install --frozen-lockfile --ignore-scripts`, then `bun run build`, in a throwaway container). It is also identical when rebuilt from the `yaml` and `zod` tarballs fetched from the npm registry, whose integrity hashes match `bun.lock`.
- All 543 lockfile entries match the npm registry: no difference, no source outside the registry, no install scripts.
- 64 tests pass; lint, format and type checks pass.
- Trivy filesystem scan on `bun.lock` (Trivy 0.74.0): no vulnerability found. No known vulnerability for `yaml@2.9.1` and `zod@4.6.7` in OSV.
- Full read of `src/` (about 825 lines) and adversarial runs against a simulated GitHub API in a container without network access. The only network destination is the configured GitHub API URL. No process is spawned and no code is downloaded.
- An independent AI-assisted security review found no malicious code and no flaw exploitable by the author of a fork pull request. It listed conditions for safe use, which are the rules at the end of this file.

## Changes made in this repository

1. Removed upstream files that should not be carried over: `AGENTS.md`, `CLAUDE.md`, `llms.txt` (text aimed at coding agents), `release.yml` and `.releaserc.json` (publish and force-move tags with `contents: write`), `renovate.json` (automatic merging of dependencies), and the `release` script of `package.json`.
2. Replaced the upstream CI with one `verify` job: read-only token, actions pinned by commit SHA, dependency install without scripts, `bun run verify` (which fails if `dist/` differs from a fresh build). The upstream secret scan (gitleaks action) and the `self-test` jobs that ran the action from `action.yml` are not carried over: GitHub secret scanning and push protection are enabled on this repository instead, and the entry-point tests run through `bun test`.
3. README: replaced the upstream badges with this repository's `ci` badge, removed the release text and the section for coding agents; usage examples call the action by full commit SHA. `package.json` links (`homepage`, `bugs`, `repository`) point to this repository; the author and the license stay as upstream.
4. Added `PROVENANCE.md`, `SECURITY.md` and `CODEOWNERS`.

`src/`, `action.yml`, `dist/` and the tests were unchanged in this first step. The release tooling devDependencies (semantic-release and its tree) stayed in `package.json` and `bun.lock` at that step, because removing them changes the lockfile. The second step removes them. Updates of the pinned actions are manual for now.

## Changes made in the second step

1. Event allowlist in `src/context.ts` (and the rebuilt `dist/index.mjs`): only `push`, `pull_request`, `merge_group`, `workflow_dispatch` and `schedule` can reach self-hosted runners. Upstream treated every event it did not list as dangerous (`pull_request_target`, Dependabot, fork pull requests) as trusted, for example `issue_comment` and `workflow_run`. An empty event name is also untrusted. `untrusted: allow` still switches the guard off.
2. Removed `semantic-release` and its three `@semantic-release/*` plugins from `devDependencies`. The lockfile went from 543 to 59 entries. No remaining package changed version or integrity hash, and the runtime dependencies `yaml` and `zod` are unchanged.

## Changes made to the log lines

1. `src/main.ts`: plain log lines and job summary cells now replace control characters and line separators with a space (`log` and `oneLine`). Before, the retry messages (owner, path and API error text), the decision line (tier names and reasons) and the notes for skipped runner groups and deprecated runners (group and runner names) were printed as they were, so a newline followed by `::`, or `##[` anywhere, in one of these values could start a workflow command. The runner reads `##[` anywhere in a line. Plain log lines now write it as `## [`. Workflow command lines were already escaped. Action outputs keep the original values. `dist/index.mjs` is rebuilt.

## Rules for using and updating this copy

- Call the action by full 40-character commit SHA. This repository does not publish tags, and its rules forbid creating them. Check that the SHA is a commit of `main` of this repository (on a clone, `git branch -r --contains <sha>` must list `origin/main`): GitHub also resolves the commit SHAs of forks under the parent's name.
- Call it from workflows triggered by `push`, `pull_request`, `merge_group`, `workflow_dispatch` or `schedule`. The action sends every other event to the fallback tier. Do not set `untrusted: allow`.
- Do not use `config-file`. Use only cloud runner labels in the `runs-on` fallback tiers.
- The action does not protect self-hosted runners from a fork pull request that rewrites its own `runs-on`. Use repository and organization settings for that.
- Every change to `src/` or `dist/` needs a new review: rebuild `dist/` and compare byte for byte, run the tests, and review security again.
- Never merge upstream automatically. To adopt an upstream change, diff it against the `upstream` branch, review it, then apply it as a normal pull request.
