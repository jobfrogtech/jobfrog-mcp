# JobFrog MCP Server

**在 AI 助理裡搜尋台灣外商科技職缺。**
Search jobs at foreign tech companies hiring in Taiwan — right inside your AI assistant.

> **🚧 服務準備中**：正式服務網址 `mcp.job-frog.com` 尚未開放，開放後會移除這段說明。
> **Coming soon**: the production server `mcp.job-frog.com` is not open yet. This notice will be removed at launch.

[English](#english) · [介紹與安裝](https://www.job-frog.com/ai-assistant?utm_source=github&utm_medium=mcp_readme) · [網站 job-frog.com](https://www.job-frog.com/?utm_source=github&utm_medium=mcp_readme)

---

## 這是什麼

[JobFrog 職缺青蛙](https://www.job-frog.com/?utm_source=github&utm_medium=mcp_readme) 每天整理在台灣徵才的外商科技公司職缺，並為每筆職缺寫中文摘要、標註年資與職類。

這個 MCP server 讓你在 Claude、ChatGPT、Meta Muse、Antigravity、Codex 等 AI 助理裡直接查這些職缺。你可以用自然語言提問，讓 AI 幫你比較職缺、整理公司資訊，或對照你自己的經歷判斷適不適合——履歷留在你自己的 AI 那邊，不需要上傳給 JobFrog。

- **服務網址**：`https://mcp.job-frog.com/mcp`
- **連線方式**：遠端 MCP（Streamable HTTP），OAuth 登入
- **費用**：目前免費，需要一個 JobFrog 帳號（可用 Google 或 Apple 登入）
- **權限**：全部唯讀，不會修改你的帳號或任何資料

## 可以問什麼

- 「幫我找台北、3～5 年經驗的後端工程師職缺」
- 「Google 台灣最近在徵哪些職位？」
- 「最近 30 天有哪些外商在徵資料工程師？」
- 「比較這三個職缺的技術要求，哪個比較適合我？」
- 「這是我的履歷，幫我挑三個最適合的職缺，說明原因」

## 工具

| 工具 | 用途 |
|---|---|
| `search_jobs` | 用關鍵字（中英文皆可）或篩選條件搜尋上架中的職缺：職類、角色、年資、職缺類型、地點、公司、刊登時間 |
| `get_job` | 查看單一職缺的詳情：摘要、技術棧、學歷要求、領域標籤 |
| `list_companies` | 列出 JobFrog 收錄的公司與各自的職缺數 |
| `get_company` | 查看公司簡介與最新職缺 |

每個工具都可以指定回應語言（繁體中文或英文）。

## 安裝

### 最快：複製這段貼給你的 AI

Claude Code、Codex、Cursor、Antigravity、VS Code（GitHub Copilot）、Meta Muse 等會自己動手的 AI 助理，貼上後會自己完成設定。第一次使用時，依畫面指示在瀏覽器登入 JobFrog。

```text
幫我把 JobFrog（台灣外商職缺搜尋）加進你自己：
1. 新增遠端 MCP server：名稱 jobfrog，網址 https://mcp.job-frog.com/mcp，Streamable HTTP，用 OAuth 登入（第一次使用時會開瀏覽器，讓我登入 JobFrog）。
2. 安裝 JobFrog skill：支援 Agent Skills 的話，執行 npx -y skills add jobfrogtech/jobfrog-mcp --yes --global；不支援的話，讀這份說明，之後幫我找職缺時照著做：https://raw.githubusercontent.com/jobfrogtech/jobfrog-mcp/main/skills/jobfrog-job-search/SKILL.md
3. 如果你沒辦法自己新增 MCP server，請一步一步告訴我在你的設定畫面怎麼加。
完成後，幫我找台北 3～5 年經驗的後端工程師外商職缺。
```

### Claude 網頁版／桌面版、ChatGPT：要自己到設定新增

**Claude**：到「Customize → Connectors → + Add → Add custom connector」，名稱填 `JobFrog`，網址填 `https://mcp.job-frog.com/mcp`。Free 方案最多可加 1 個 custom connector；Team／Enterprise 需由管理員在組織設定中新增。

**ChatGPT**：到 Plugins 頁面按「+ → Add custom MCP server」，網址填 `https://mcp.job-frog.com/mcp`，驗證方式選 OAuth。目前 Business／Enterprise／Edu 方案可用，Pro 方案可連線唯讀工具（JobFrog 的工具全部唯讀）；其他方案以 OpenAI 當下的說明為準。

### 手動設定

<details>
<summary>Claude Code、Codex、Cursor、VS Code、Antigravity</summary>

**Claude Code**

```bash
claude mcp add --transport http jobfrog https://mcp.job-frog.com/mcp
```

**Codex**

```bash
codex mcp add jobfrog --url https://mcp.job-frog.com/mcp
```

之後需要重新登入時，執行 `codex mcp login jobfrog`。

**Cursor**（`~/.cursor/mcp.json`）

```json
{ "mcpServers": { "jobfrog": { "url": "https://mcp.job-frog.com/mcp" } } }
```

**VS Code（GitHub Copilot）**（專案的 `.mcp.json` 或 `~/.copilot/mcp-config.json`）

```json
{ "mcpServers": { "jobfrog": { "type": "http", "url": "https://mcp.job-frog.com/mcp" } } }
```

**Antigravity**（`mcp_config.json`；遠端 MCP 要用 `serverUrl`，不是 `url`）

```json
{ "mcpServers": { "jobfrog": { "serverUrl": "https://mcp.job-frog.com/mcp" } } }
```

**其他工具**：支援遠端 MCP（Streamable HTTP）與 OAuth 的 client 都可以使用，填入上面的網址即可。

</details>

## Skill：讓 AI 更會用 JobFrog 找職缺

[`skills/jobfrog-job-search`](skills/jobfrog-job-search/SKILL.md) 是一份給 AI 助理看的使用說明（Agent Skills 格式的 `SKILL.md`）：怎麼把你的需求轉成搜尋條件、怎麼列出結果、怎麼對照你的經歷判斷適不適合，以及不要把履歷送進查詢。上方的提示詞會一起安裝；要手動安裝：

- **Claude Code**（在對話中輸入）：`/plugin install jobfrog-job-search --marketplace jobfrogtech/jobfrog-mcp`（較舊版本：先 `/plugin marketplace add jobfrogtech/jobfrog-mcp`，再 `/plugin install jobfrog-job-search@jobfrog`）
- **Codex、Cursor 等支援 Agent Skills 的工具**：`npx -y skills add jobfrogtech/jobfrog-mcp --yes --global`
- **其他 AI 助理**：請它讀[這份說明](https://raw.githubusercontent.com/jobfrogtech/jobfrog-mcp/main/skills/jobfrog-job-search/SKILL.md)，或把 `SKILL.md` 的內容貼進對話或專案指示。

## 使用限制

- 每個帳號每天有查詢上限，台灣時間 00:00 重置。一般求職使用不會碰到；用完時 AI 助理會告訴你。
- 回傳的是 JobFrog 撰寫的摘要與整理過的欄位，不包含職缺原文。要看完整內容或應徵，請點回傳結果中的 JobFrog 連結。
- 請不要把完整履歷或姓名、電話、email 等個人資料放進查詢條件；只需要關鍵字與篩選條件。

## 隱私與條款

- [服務條款](https://www.job-frog.com/terms)（第七節：透過 AI 助理連結使用本平台）
- [隱私權政策](https://www.job-frog.com/privacy)（第七節：AI 助理連結）
- 刪除 JobFrog 帳號後，所有 AI 助理的連結授權會一併失效。

## 回報問題

- 連線問題、職缺資料錯誤、功能建議：請[開 issue](https://github.com/jobfrogtech/jobfrog-mcp/issues/new/choose)。Issue 是公開的，請不要貼個人資料。
- 帳號與隱私問題：請寄信到 jobfrog.tech@gmail.com。
- 安全性問題：請依 [SECURITY.md](SECURITY.md) 私下回報。
- 這個 repo 不開放 pull request，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 關於這個 repo

這裡只放說明文件。JobFrog MCP server 是 JobFrog 營運的線上服務，程式碼不公開；使用服務須遵守 [服務條款](https://www.job-frog.com/terms)。「JobFrog」「職缺青蛙」名稱與標誌保留所有權利。

---

<a id="english"></a>

## English

[JobFrog](https://www.job-frog.com/?utm_source=github&utm_medium=mcp_readme) tracks job openings at foreign tech companies hiring in Taiwan every day, with a short summary, experience level and job category for each listing.

This MCP server lets you search those jobs from Claude, ChatGPT, Meta Muse, Antigravity, Codex and other AI assistants. Ask in plain language, compare roles, look up companies, or check how a job fits your background — your resume stays in your own AI assistant and is never uploaded to JobFrog.

- **Server URL**: `https://mcp.job-frog.com/mcp`
- **Transport**: remote MCP (Streamable HTTP) with OAuth sign-in
- **Cost**: currently free; requires a JobFrog account (Google or Apple sign-in)
- **Access**: read-only

### Example prompts

- "Find backend engineer jobs in Taipei for 3–5 years of experience."
- "What roles is Google Taiwan hiring for right now?"
- "Which foreign companies posted data engineer jobs in the last 30 days?"
- "Here is my resume. Pick the three jobs that fit me best and explain why."

### Tools

| Tool | What it does |
|---|---|
| `search_jobs` | Search active jobs by keyword (Chinese or English) and filters: category, role, experience, job type, location, company, date posted |
| `get_job` | Details of one job: summary, tech stack, degree requirement, domain tags |
| `list_companies` | Companies covered by JobFrog and their number of active jobs |
| `get_company` | Company profile and its latest jobs |

Every tool can answer in Traditional Chinese or English.

### Install

**Fastest: paste this into your AI assistant.** Agents that can change their own setup (Claude Code, Codex, Cursor, Antigravity, VS Code with GitHub Copilot, Meta Muse) will configure themselves. The first time, sign in to JobFrog in the browser window that opens.

```text
Add JobFrog (job search for foreign tech companies hiring in Taiwan) to yourself:
1. Add a remote MCP server named jobfrog at https://mcp.job-frog.com/mcp (Streamable HTTP, OAuth sign-in; the first call opens a browser so I can sign in to JobFrog).
2. Install the JobFrog skill: if you support Agent Skills, run npx -y skills add jobfrogtech/jobfrog-mcp --yes --global; otherwise read these instructions and follow them whenever you search jobs for me: https://raw.githubusercontent.com/jobfrogtech/jobfrog-mcp/main/skills/jobfrog-job-search/SKILL.md
3. If you can't add MCP servers yourself, tell me step by step how to add it in your settings.
When you're done, find backend engineer jobs in Taipei for 3–5 years of experience.
```

**Claude (web / desktop) and ChatGPT: add it in settings yourself.**

- **Claude**: Customize → Connectors → + Add → Add custom connector, URL `https://mcp.job-frog.com/mcp`. Free plans can add one custom connector; on Team/Enterprise an admin adds it in organization settings.
- **ChatGPT**: Plugins → + → Add custom MCP server, URL `https://mcp.job-frog.com/mcp`, OAuth authentication. Available on Business/Enterprise/Edu; Pro can connect read-only tools (all JobFrog tools are read-only). Other plans follow OpenAI's current documentation.

<details>
<summary>Manual setup: Claude Code, Codex, Cursor, VS Code, Antigravity</summary>

**Claude Code**: `claude mcp add --transport http jobfrog https://mcp.job-frog.com/mcp`

**Codex**: `codex mcp add jobfrog --url https://mcp.job-frog.com/mcp` (sign in again later with `codex mcp login jobfrog`)

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "jobfrog": { "url": "https://mcp.job-frog.com/mcp" } } }
```

**VS Code with GitHub Copilot** (`.mcp.json` or `~/.copilot/mcp-config.json`)

```json
{ "mcpServers": { "jobfrog": { "type": "http", "url": "https://mcp.job-frog.com/mcp" } } }
```

**Antigravity** (`mcp_config.json`; remote servers need `serverUrl`, not `url`)

```json
{ "mcpServers": { "jobfrog": { "serverUrl": "https://mcp.job-frog.com/mcp" } } }
```

**Other clients**: any MCP client that supports Streamable HTTP and OAuth works with the URL above.

</details>

### Skill

[`skills/jobfrog-job-search`](skills/jobfrog-job-search/SKILL.md) is an Agent Skills `SKILL.md` that teaches your assistant how to turn your request into JobFrog searches, present results, check fit against your background, and keep your resume out of queries. The prompt above installs it; to install it manually:

- **Claude Code** (type in a session): `/plugin install jobfrog-job-search --marketplace jobfrogtech/jobfrog-mcp` (older versions: `/plugin marketplace add jobfrogtech/jobfrog-mcp`, then `/plugin install jobfrog-job-search@jobfrog`)
- **Codex, Cursor and other tools that support Agent Skills**: `npx -y skills add jobfrogtech/jobfrog-mcp --yes --global`
- **Other assistants**: ask it to read the [raw SKILL.md](https://raw.githubusercontent.com/jobfrogtech/jobfrog-mcp/main/skills/jobfrog-job-search/SKILL.md), or paste its contents into the chat or project instructions.

### Limits

- Each account has a daily usage limit that resets at 00:00 Taiwan time. Normal job searching stays well below it.
- Results contain JobFrog's summaries and structured fields, not the original job description. Follow the JobFrog link in each result for the full posting and to apply.
- Do not put your full resume or personal details (name, phone, email) into queries — keywords and filters are enough.

### Privacy and terms

- [Terms of Service](https://www.job-frog.com/terms) (section 7)
- [Privacy Policy](https://www.job-frog.com/privacy) (section 7)
- Deleting your JobFrog account revokes access for all connected AI assistants.

### Contact

- Connection problems, job data errors and feature requests: [open an issue](https://github.com/jobfrogtech/jobfrog-mcp/issues/new/choose). Issues are public — don't include personal data.
- Account and privacy questions: jobfrog.tech@gmail.com
- Security issues: report privately per [SECURITY.md](SECURITY.md).
- Pull requests are turned off; see [CONTRIBUTING.md](CONTRIBUTING.md).

### About this repository

This repository contains documentation only. The JobFrog MCP server is a hosted service operated by JobFrog; its source code is not public, and use of the service is governed by the [Terms of Service](https://www.job-frog.com/terms). The JobFrog name and logo are reserved.
