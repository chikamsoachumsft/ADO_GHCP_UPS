# UPS Global Requirements — Copilot Cloud Agent + ADO MCP Demo

This repository demonstrates GitHub Copilot's cloud agent with Azure DevOps MCP integration for UPS package tracking & logistics requirements management.

## Agents

| Agent | Role |
|-------|------|
| `plm-assistant` | Helps Product Managers draft Product Requirement Documents (PRDs) |
| `requirements-analyst` | Analyzes requirements, finds gaps, generates ADO work items |
| `systems-engineer` | Decomposes PRDs into System Requirements and fans out to teams |
| `tpm` | Breaks down Features into User Stories with implementation & verification tracks |

## ADO Project

- **Organization:** canayorachu
- **Project:** [UPSGlobalReqs](https://dev.azure.com/canayorachu/UPSGlobalReqs)

## Setup

This repo uses OIDC federated credentials to authenticate to Azure DevOps via the `copilot` environment. The MCP server configuration is managed in repo settings under **Copilot → Cloud agent → MCP configuration**.
