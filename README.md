# JobFrog MCP Server

在 AI 助理裡搜尋台灣外商科技職缺。 · [English](README.en.md)

> **🚧 服務準備中**：服務網址 `mcp.job-frog.com` 尚未開放，開放後會移除這段說明。

[JobFrog 職缺青蛙](https://www.job-frog.com/?utm_source=github&utm_medium=mcp_readme) 每天整理在台灣徵才的外商科技公司職缺。連上這個 MCP server，就能在 Claude、ChatGPT、Meta Muse 等 AI 助理裡用一句話找職缺、比較職缺，或對照你的經歷判斷適不適合。履歷留在你自己的 AI 助理裡，不會上傳給 JobFrog。

- 服務網址：`https://mcp.job-frog.com/mcp`（遠端 MCP，OAuth 登入）
- 免費，需要 JobFrog 帳號（Google 或 Apple 登入）；全部唯讀

## 安裝

把這段貼給你的 AI 助理（Claude Code、Codex、Cursor、Antigravity、VS Code、Meta Muse 等）：

```text
幫我把 JobFrog（台灣外商職缺搜尋）加進你自己：
1. 新增遠端 MCP server：名稱 jobfrog，網址 https://mcp.job-frog.com/mcp，Streamable HTTP，用 OAuth 登入（第一次使用時會開瀏覽器，讓我登入 JobFrog）。
2. 安裝 JobFrog skill：支援 Agent Skills 的話，執行 npx -y skills add jobfrogtech/jobfrog-mcp --yes --global；不支援的話，讀這份說明，之後幫我找職缺時照著做：https://raw.githubusercontent.com/jobfrogtech/jobfrog-mcp/main/skills/jobfrog-job-search/SKILL.md
3. 如果你沒辦法自己新增 MCP server，請一步一步告訴我在你的設定畫面怎麼加。
完成後，幫我找台北 3～5 年經驗的後端工程師外商職缺。
```

第一次使用時，依畫面指示在瀏覽器登入 JobFrog。

- **Claude 網頁版／桌面版**：Customize → Connectors → Add custom connector，貼上服務網址。
- **ChatGPT**：Plugins → Add custom MCP server，貼上服務網址，驗證方式選 OAuth。
- **手動設定**：`claude mcp add --transport http jobfrog https://mcp.job-frog.com/mcp`。Codex、Cursor、VS Code、Antigravity 的設定見[安裝說明](https://www.job-frog.com/ai-assistant?utm_source=github&utm_medium=mcp_readme)。

## Skill

[`SKILL.md`](skills/jobfrog-job-search/SKILL.md) 教 AI 怎麼用 JobFrog 找職缺：怎麼下搜尋條件、只講查到的資料、不把履歷送進查詢。上面的提示詞會一起安裝；手動安裝：

- Claude Code（在對話中輸入）：`/plugin install jobfrog-job-search --marketplace jobfrogtech/jobfrog-mcp`
- Codex、Cursor 等支援 Agent Skills 的工具：`npx skills add jobfrogtech/jobfrog-mcp`

## 工具

| 工具 | 用途 |
|---|---|
| `search_jobs` | 用關鍵字或條件（職類、年資、地點、公司、刊登時間等）搜尋上架中的職缺 |
| `get_job` | 單一職缺詳情：摘要、技術棧、學歷要求 |
| `list_companies` | JobFrog 收錄的公司與各自的職缺數 |
| `get_company` | 公司簡介與最新職缺 |

## 隱私與限制

- 回傳的是 JobFrog 撰寫的摘要與整理過的欄位，不含職缺原文；完整內容與應徵請點結果中的 JobFrog 連結。
- 每個帳號每天有查詢上限，台灣時間 00:00 重置。
- 請不要把完整履歷或姓名、電話、email 放進查詢。
- 刪除 JobFrog 帳號後，所有 AI 助理的授權會一併失效。詳見[服務條款](https://www.job-frog.com/terms)與[隱私權政策](https://www.job-frog.com/privacy)第七節。

## 回報問題

- 連線問題、職缺資料錯誤、功能建議：[開 issue](https://github.com/jobfrogtech/jobfrog-mcp/issues/new/choose)。Issue 是公開的，請不要貼個人資料。這個 repo 不收 pull request。
- 帳號與隱私問題：jobfrog.tech@gmail.com。安全性問題：見 [SECURITY.md](SECURITY.md)。

---

這個 repo 只放說明文件與 skill。JobFrog MCP server 是 JobFrog 營運的線上服務，程式碼不公開，使用須遵守[服務條款](https://www.job-frog.com/terms)。「JobFrog」「職缺青蛙」名稱與標誌保留所有權利。
