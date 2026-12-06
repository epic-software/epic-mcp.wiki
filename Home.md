# Epic MCP

Epic connects your coding agent to your project. Open a local checkout, review changes together, and turn accepted Flags into Findings you can act on. Keep project documents, design decisions, and implementation evidence close to the work.

**Epic 0.3.0** · [Download `v0.3.0-beta.1`](https://github.com/epic-software/epic-mcp/releases/tag/v0.3.0-beta.1)

## Quick start

1. **Install Epic.** Download the Windows x64, Linux x64, or Apple Silicon package and verify its checksum. [[Setup guide](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/ONBOARDING.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/ONBOARDING.md) · [[Apple Silicon setup](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/macos-package.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/macos-package.md)
2. **Connect your client.** Set up Codex, Claude Code, or JetBrains Junie. Start a new session and call `workspace_catalog`. A fresh installation can return an empty workspace list. [[Client setup](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md)
3. **Open your first workspace.** In an MCP Apps client, ask **“Open Epic.”** Create a workspace, add a local Git checkout, and open **Changes**. [[Open a workspace](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md#open-a-workspace)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md#open-a-workspace)

## What you can do

| Area | Start here when you want to… |
| --- | --- |
| **Workspace** | Register repositories and see what changed in a local checkout. |
| **Reviews** | Review a pull request, record a Flag, and accept it as a Finding. |
| **Index** | Organize project knowledge into searchable indexes, documents, and dossiers. |
| **Designer** | Describe how the system should work and connect scenarios and requirements to implementation evidence. |

## How it works

Your MCP client starts the local Epic host over stdio. Workspace is always available. The modules you enable determine which other tools the client can use. [[Module selection](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md#module-selection)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/client-setup.md#module-selection)

```mermaid
flowchart TB
    CLIENT([MCP client]) -->|stdio| HOST[Epic host]
    HOST --> WORKSPACE[Workspace and catalog]
    HOST --> INDEX[Index]
    HOST --> REVIEWS[Reviews]
    HOST --> DESIGNER[Designer]
```

## Find your next step

| I want to… | Go to |
| --- | --- |
| Review on GitHub or read Azure DevOps work items | [[Provider access](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/provider-access.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/provider-access.md) |
| Control which workspaces and actions a client can access | [[Deployment safeguards](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/security-configuration.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/docs/security-configuration.md) |
| Upgrade or recover an existing installation | [[Update and recovery](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/ONBOARDING.md#update-or-recover-an-installation)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/ONBOARDING.md#update-or-recover-an-installation) |
| Build, test, or contribute | [[Contributor guide](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/CONTRIBUTING.md)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/CONTRIBUTING.md) |
| Report a bug or a security issue | [[GitHub Issues](https://github.com/epic-software/epic-mcp/issues)](https://github.com/epic-software/epic-mcp/issues) · [[Private vulnerability reporting](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/SECURITY.md#report-a-vulnerability)](https://github.com/epic-software/epic-mcp/blob/v0.3.0-beta.1/SECURITY.md#report-a-vulnerability) |