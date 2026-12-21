# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Recent GitHub updates

Last checked December 21, 2026. Each item links to its official source.

- **GitHub Apps can trust Actions workflows (public preview).** Workflows can exchange their OIDC token for a short-lived app token, which reduces the need to store and rotate GitHub App private keys in Actions secrets. Source: [GitHub Changelog, Dec 18, 2026](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- **Code scanning webhook for SARIF uploads (public preview on GitHub.com).** The `code_scanning_analysis` webhook sends a `completed` event when processing ends, so integrations don't need to poll the API. Source: [GitHub Changelog, Dec 21, 2026](https://github.blog/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/)
- **Copilot model deprecations (Dec 18, 2026).** Kimi K3 and MAI-Code-1.1-Flash are deprecated. If your workflows or integrations use them, switch to Kimi K3.1 Pro or MAI Code 2 Flash. Source: [GitHub Changelog, Dec 18, 2026](https://github.blog/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/)
- **Gemini Helium is generally available in Copilot.** Google's model targets multistep agentic coding and uses usage-based billing. Admins control access through Copilot policy settings. Source: [GitHub Changelog, Dec 18, 2026](https://github.blog/changelog/2026-12-18-gemini-helium-in-github-copilot/)
- **Code Quality findings in the GitHub MCP server.** The `list_code_quality_findings` tool lets agents list, sort, and triage open or dismissed findings. Enable the `code_quality` toolset to use it. Source: [GitHub Changelog, Dec 17, 2026](https://github.blog/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/)
- **Try an agentic workflow example.** The Awesome Copilot "Daily Issues Report" workflow runs on weekdays and creates a GitHub issue summarizing open and recent issues. Source: [Awesome Copilot workflows](https://github.com/github/awesome-copilot/blob/main/workflows/daily-issues-report.md)
- **Read: adding custom CodeQL queries.** Explains the advanced setup options and how to add custom queries to Code Scanning. Source: [GitHub Blog, Dec 18, 2026](https://github.blog/security/adding-custom-codeql-queries-to-code-scanning/)
