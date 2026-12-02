# Changes from upstream

This repository is a copy of **[GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp)**, taken at upstream commit [`29e6d0603aa7`](https://github.com/GoogleCloudPlatform/cloud-run-mcp/commit/29e6d0603aa785e38a174bb64b18456370529bfe) (2026-12-02). It is maintained by Chaitanya Dhamdhere for [Agent Stack](https://github.com/chaitu0608/agent-stack). The original LICENSE and every copyright notice are kept.

Everything that differs from that commit is listed below. This list was generated from a file-by-file comparison: **86 files are identical to upstream**.

## Modified (2)

| File | Change |
|---|---|
| `CONTRIBUTING.md` | Replaced: contributions to the tool itself go upstream. |
| `README.md` | A short header was added at the top (maintainer, upstream link, license). The upstream README follows unchanged. |

## Added (6)

| File | Purpose |
|---|---|
| `.claude/skills/cloud-run-mcp/SKILL.md` | Claude Code skill for using this tool (written for Agent Stack). |
| `.github/CODEOWNERS` | Maintainer of this copy. |
| `.github/workflows/secret-scan.yml` | Report-only gitleaks secret scan on push and weekly. |
| `AGENT-STACK.md` | How this tool fits an agent swarm: install, quick start, wiring (written for Agent Stack). |
| `CHANGES-FROM-UPSTREAM.md` | This file. |
| `TESTING.md` | Results of running this repository's own build and tests. |

## Removed (4)

Only the upstream owners' own project setup was left out: their CI and release workflows (which need their secrets and accounts), issue and pull-request templates, funding and code-owner files, and their code of conduct and security contacts. No source code, tests or documentation of the tool were removed.

| Path | Files |
|---|---|
| `.github/workflows` | 3 |
| `SECURITY.md` | 1 |

## Verify it yourself

```bash
git clone https://github.com/GoogleCloudPlatform/cloud-run-mcp.git upstream && git -C upstream checkout 29e6d0603aa785e38a174bb64b18456370529bfe
diff -rq --exclude=.git upstream .
```
