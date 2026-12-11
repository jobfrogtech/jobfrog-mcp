# JobFrog MCP Server

Search jobs at foreign tech companies hiring in Taiwan, right inside your AI assistant. · [繁體中文](README.md)

> **🚧 Coming soon**: the server at `mcp.job-frog.com` is not open yet. This notice will be removed at launch.

[JobFrog](https://www.job-frog.com/?utm_source=github&utm_medium=mcp_readme) tracks job openings at foreign tech companies hiring in Taiwan every day. Connect this MCP server and ask Claude, ChatGPT, Meta Muse or another AI assistant to find jobs, compare them, or check how a job fits your background. Your resume stays in your own assistant and is never uploaded to JobFrog.

- Server URL: `https://mcp.job-frog.com/mcp` (remote MCP, OAuth sign-in)
- Free with a JobFrog account (Google or Apple sign-in); read-only

## Install

Paste this into your AI assistant (Claude Code, Codex, Cursor, Antigravity, VS Code, Meta Muse and others):

```text
Add JobFrog job search:
1. Add the MCP server "jobfrog": https://mcp.job-frog.com/mcp
2. Install the skill: https://github.com/jobfrogtech/jobfrog-mcp
If you can't add it yourself, tell me how to set it up manually.
```

The first time, sign in to JobFrog in the browser window that opens.

- **Claude (web / desktop)**: Customize → Connectors → Add custom connector, then paste the server URL.
- **ChatGPT**: Plugins → Add custom MCP server, paste the server URL and choose OAuth.
- **Manual setup**: `claude mcp add --transport http jobfrog https://mcp.job-frog.com/mcp`. For Codex, Cursor, VS Code and Antigravity, see the [setup guide](https://www.job-frog.com/ai-assistant?utm_source=github&utm_medium=mcp_readme) (in Chinese).

## Skill

[`SKILL.md`](skills/jobfrog-job-search/SKILL.md) teaches your assistant how to use JobFrog: how to turn a request into search filters, to state only what the tools return, and to keep your resume out of queries. To install it:

- Claude Code (type in a session): `/plugin install jobfrog-job-search --marketplace jobfrogtech/jobfrog-mcp`
- Codex, Cursor and other tools that support Agent Skills: `npx skills add jobfrogtech/jobfrog-mcp`
- Assistants that can't install skills (such as Meta Muse): read [`SKILL.md`](skills/jobfrog-job-search/SKILL.md) and follow it when searching jobs

## Tools

| Tool | What it does |
|---|---|
| `search_jobs` | Search active jobs by keyword or filters (category, experience, location, company, date posted and more) |
| `get_job` | Details of one job: summary, tech stack, degree requirement |
| `list_companies` | Companies covered by JobFrog and their number of active jobs |
| `get_company` | Company profile and its latest jobs |

## Privacy and limits

- Results contain JobFrog's summaries and structured fields, not the original job description. Follow the JobFrog link in each result for the full posting and to apply.
- Each account has a daily usage limit that resets at 00:00 Taiwan time (UTC+8).
- Don't put your full resume or personal details (name, phone, email) into queries.
- Deleting your JobFrog account revokes access for every connected assistant. See section 7 of the [Terms of Service](https://www.job-frog.com/terms) and the [Privacy Policy](https://www.job-frog.com/privacy).

## Feedback

- Connection problems, job data errors and feature requests: [open an issue](https://github.com/jobfrogtech/jobfrog-mcp/issues/new/choose). Issues are public, so don't include personal data. This repository doesn't accept pull requests.
- Account and privacy questions: jobfrog.tech@gmail.com. Security issues: see [SECURITY.md](SECURITY.md).

---

This repository contains documentation and the skill only. The JobFrog MCP server is a hosted service operated by JobFrog; its source code is not public, and use of the service is governed by the [Terms of Service](https://www.job-frog.com/terms). The JobFrog name and logo are reserved.
