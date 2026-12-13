# TraceGuard Rovo: Jira & Atlassian MCP Safety Compliance Copilot

Built on **Atlassian Forge** for **Codegeist 2026: Build with Context**.

TraceGuard Rovo eliminates "Specification Drift" across **Jira** and **Confluence** by uniting four Atlassian Forge modules inside a zero-egress serverless app:
1. **Jira Compliance Issue Panel (`jira:issuePanel` - UI Kit 2):** Computes a real-time Traceability Coverage Index (`T_CI`) and flags unverified acceptance criteria.
2. **TraceGuard Rovo AI Agent (`rovo:agent` & Forge `action`):** Performs multi-hop semantic audits between Jira issues and linked Confluence specifications, generating ISO 26262 / IEC 62304 / SOC2 Requirement Traceability Matrices.
3. **Atlassian MCP Server (`rovo:mcp`):** Exposes traceability verification tools to external IDE coding agents and CI/CD release gates via the Model Context Protocol.
4. **Teamwork Graph & REST v3/v2 Traversal:** Traverses links between Jira Epics, Stories, QA test sub-tasks, and Confluence specification pages.

## Repository Structure
* `manifest.yml` - Unified Atlassian Forge manifest declaring `jira:issuePanel`, `rovo:agent`, `action`, `rovo:mcp`, and least-privilege OAuth scopes.
* `package.json` - Node.js dependencies for `@forge/api`, `@forge/resolver`, `@forge/ui`, and `@forge/kvs`.
* `src/index.js` - Forge UI Kit 2 resolvers, Rovo Agent action handlers, MCP tool endpoints, and 1-click verification sub-task synthesis.

## Quick Deployment & Testing Instructions
1. Install the Atlassian Forge CLI and authenticate:

    npm install -g @forge/cli
    forge login
    npm install

2. Deploy and install onto your Jira & Confluence Cloud test site:

    forge deploy
    forge install --upgrade

3. Open any Jira work item to launch the **TraceGuard Rovo Compliance Copilot** panel, or summon **TraceGuard Compliance Auditor** in **Rovo Chat**.

## License
MIT License - Created by Saleh El-Montaser Bellah Saleh (Faculty of Engineering, Université Française d'Égypte - UFE).
