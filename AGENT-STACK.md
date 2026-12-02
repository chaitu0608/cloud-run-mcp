# Cloud Run MCP in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [GoogleCloudPlatform/cloud-run-mcp](https://github.com/GoogleCloudPlatform/cloud-run-mcp) by Google Cloud · License: Apache-2.0 (see LICENSE).

**Layer:** Hands — How agents act: code, issues, deploys, cloud resources, email and docs.

## What it is

An MCP server with tools to deploy files or a local folder to Cloud Run, list services, read logs and manage projects. Installs as a Gemini CLI extension or any MCP client.

## Its job in a swarm

The ship hands. A builder agent finishes code, then deploys and checks logs without leaving the loop.

## Install

```bash
gemini extensions install https://github.com/GoogleCloudPlatform/cloud-run-mcp
```

## Quick start

```json
{
  "mcpServers": {
    "cloud-run": { "command": "npx", "args": ["-y", "@google-cloud/cloud-run-mcp"] }
  }
}
```

## Wiring it in, step by step

1. Install gcloud and run gcloud auth application-default login.
2. Add the MCP server (Gemini CLI extension or npx).
3. Ask the agent to deploy a folder; confirm project and region.
4. Use get_service_log to verify.

## Works well with

- **gcloud MCP** — Agents drive Google Cloud through the gcloud CLI in plain language. ([mirror](https://github.com/chaitu0608/gcloud-mcp))
- **GitHub MCP Server** — GitHub's official MCP server: code, issues, PRs and Actions for your agents. ([mirror](https://github.com/chaitu0608/github-mcp-server))
- **gVisor** — An application kernel: agent-written code runs isolated from your machine. ([mirror](https://github.com/chaitu0608/gvisor))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `gcloud --version` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/GoogleCloudPlatform/cloud-run-mcp
