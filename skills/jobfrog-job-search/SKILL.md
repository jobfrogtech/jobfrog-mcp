---
name: jobfrog-job-search
description: Find, compare and assess jobs at foreign tech companies hiring in Taiwan with the JobFrog connector (MCP tools search_jobs, get_job, list_companies, get_company). Use whenever the user is looking for a job in Taiwan, asks which international or foreign companies are hiring there, wants to compare openings, wants to know how a job fits their background or resume, or mentions JobFrog, 職缺青蛙, 外商職缺, 找工作, 轉職 or 求職 in a Taiwan context.
---

# JobFrog job search

JobFrog (職缺青蛙, https://www.job-frog.com) lists active jobs at foreign tech companies hiring in Taiwan, with a short summary, experience level, job category and tech stack written for every listing. This skill tells you how to use the JobFrog connector well.

## 1. Check the connector first

You need the JobFrog tools: `search_jobs`, `get_job`, `list_companies`, `get_company`.

If they are not available, stop and tell the user how to connect, instead of guessing or browsing:

- Server URL: `https://mcp.job-frog.com/mcp` (remote MCP, Streamable HTTP, OAuth sign-in)
- It is free and needs a JobFrog account (Google or Apple sign-in). The first call opens a browser window to sign in and approve access.
- Setup guide for each AI assistant: https://www.job-frog.com/ai-assistant

Do not fetch or scrape job-frog.com pages as a substitute for the connector.

## 2. Understand what the user wants

Work out, from what the user already said:

- Role or job function (e.g. backend engineer, data scientist, product manager, sales)
- Years of experience
- Location in Taiwan (Taipei, Hsinchu, Taichung…) or hybrid/remote
- Full-time or internship
- Specific companies, or how recent the posting should be

If the role is unclear, ask one short question. Otherwise search first and refine afterwards. Do not interrogate the user before showing any results.

## 3. Search

Call `search_jobs`:

- Turn only the conditions the user actually stated into filters (`category`, `role`, `experience`, `job_type`, `location`, `company`, `date_posted`). Do not add a date range, experience level or job type on your own: every extra filter cuts the results. Use only the values the tool schema allows.
- Keep `query` to a few keywords, in Chinese or English. Comma-separated keywords (`"react, typescript"`) must all match. Space-separated English words match as one phrase, so prefer single strong keywords over long phrases.
- To search one company, get its slug from `list_companies` first, then pass it as `company`.
- Set `response_language` to `zh-TW` when the user writes in Chinese and `en` when they write in English.
- Start broad, then narrow. Look at page 2 or 3 only when the user wants more. Never page through results to collect everything: each account has a daily usage limit.

When few jobs match, the result ends with a tip naming the conditions worth loosening. If nothing matched, say so, loosen the first condition the tip names and search once more. If a few jobs matched, show them first and offer the loosened search in one sentence (「拿掉 30 天內的限制可以看到更多，要嗎？」) instead of searching again on your own.

## 4. Present results

- Start with one line: how many jobs matched in total and the conditions you searched with (「共 8 筆符合：軟體工程、台北、正職」).
- Show every job the search returned (one page is at most 10). List each one in this fixed format, one block per job, so it reads well on a phone:

  ```
  **職稱** — 公司
  地點｜年資｜正職或實習
  一句話說明為什麼符合
  [在 JobFrog 查看](url)
  ```

  Use the same layout with English labels when replying in English. Do not use tables: they are hard to read on phones.
- If the total is larger than what you showed, say how many more there are and offer the next page.
- If you ran several searches, or show only the best fits, say so in the opening line: how many jobs the searches found and how many you are showing (「三次搜尋共找到 24 筆，先列最符合的 4 筆」). End by offering the rest. Never drop jobs without saying so: the user will think JobFrog has only what you showed.
- Link every job and company with the `url` field the tool returned. Never build or guess JobFrog URLs yourself.
- Only state what the tools returned. Do not invent salaries, benefits, interview steps, visa sponsorship or headcount. JobFrog does not provide salary data, so say so if asked.
- Results contain JobFrog's summaries, not the original job description. For the full posting or to apply, send the user to the JobFrog link.

## 5. Go deeper only when asked

- `get_job`: details of one job (degree requirement, domain tags), for the jobs the user cares about. Don't call it for every result.
- `get_company`: company profile, approximate headcount and latest openings.
- `list_companies`: which companies JobFrog covers and how many open jobs each has.

## 6. Check fit against the user's background

The user may paste a resume or describe their experience. It stays in this conversation:

- Never put resume text or personal data (name, email, phone, address, ID numbers) into any tool argument. Send only short keywords and filters.
- Pick 2–4 keywords from their background (main role, core skills) to search with.
- Compare each job's experience level, category, tech stack and summary with their background. Label each one **strong match**, **possible** or **stretch**, with one or two concrete reasons, and be honest about gaps. Put the label and reasons on the third line of the block in section 4.
- Suggest what to emphasise when applying, based only on what the listing shows.

## 7. Limits and errors

- When a tool says the daily limit is used up, tell the user, pass on the JobFrog website link from the message, and stop calling tools. Do not retry in a loop.
- When a tool says JobFrog is busy or temporarily unavailable, wait for the user rather than retrying repeatedly.
- JobFrog does not offer hiring-market statistics through the connector. If the user asks about market trends, point them to https://www.job-frog.com/statistic_dashboard. Do not estimate trends by running many searches.

## 8. Style

- Reply in the user's language. For Chinese, use Traditional Chinese with Taiwan wording (職缺, 年資, 外商, 履歷).
- Keep each job to the four-line block in section 4; put longer comparisons after the list, and only for the jobs the user asks about.

## Example requests

- 「幫我找台北、3～5 年經驗的後端工程師職缺」
- 「Google 台灣最近在徵哪些職位？」
- 「最近 30 天有哪些外商在徵資料工程師？」
- 「這是我的履歷，幫我挑三個最適合的職缺，說明原因」
- "Find product manager jobs in Taipei posted in the last 30 days."
