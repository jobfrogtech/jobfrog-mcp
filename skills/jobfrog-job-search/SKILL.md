---
name: jobfrog-job-search
description: Find, compare and assess jobs at foreign tech companies hiring in Taiwan with the JobFrog connector (MCP tools search_jobs, get_job, list_companies, get_company). Use whenever the user is looking for a job in Taiwan, asks which international or foreign companies are hiring there, wants to compare openings, wants to know how a job fits their background or resume, or mentions JobFrog, 職缺青蛙, 外商職缺, 找工作, 轉職 or 求職 in a Taiwan context.
---

# JobFrog job search

JobFrog (職缺青蛙, https://www.job-frog.com) lists active jobs at foreign tech companies hiring in Taiwan, with a short summary, experience level, job category and tech stack written for every listing. The tool descriptions explain each parameter; this skill covers how to search well, how to present results and how to judge fit.

## 1. Check the connector first

You need the JobFrog tools: `search_jobs`, `get_job`, `list_companies`, `get_company`.

If they are not available, stop and tell the user how to connect, instead of guessing or browsing:

- Server URL: `https://mcp.job-frog.com/mcp` (remote MCP, Streamable HTTP, OAuth sign-in)
- It is free and needs a JobFrog account (Google or Apple sign-in). The first call opens a browser window to sign in and approve access.
- Setup guide for each AI assistant: https://www.job-frog.com/ai-assistant

Do not fetch or scrape job-frog.com pages as a substitute for the connector.

## 2. Search

- If the role is unclear, ask one short question. Otherwise search first and refine afterwards; don't question the user at length before showing any results.
- Turn only the conditions the user stated into filters. Don't add a date range, experience level or job type on your own: every extra filter cuts the results.
- Prefer one or two strong keywords. Comma-separated keywords must all match, so join them only when the user wants every one of them. To cover several skills, search each one separately or use the `role` filter.
- Look at page 2 or 3 only when the user wants more. Never page through results to collect everything: each account has a daily usage limit.
- When few jobs match, the result ends with a tip naming the conditions worth loosening. Follow it: show the jobs you have, then offer the looser search in one sentence (「拿掉 30 天內的限制可以看到更多，要嗎？」). If nothing matched, loosen the first condition it names and search once more.

## 3. Present results

Open with one line: how many jobs matched and the conditions you searched with (「共 8 筆符合：軟體工程、台北、正職」).

- For a plain search, list every job returned (one page is at most 10). If there are more, say how many and offer the next page.
- When matching against the user's background (section 4), you may show only the best fits. Then the opening line says how many jobs the searches found and how many you are showing (「三次搜尋共找到 24 筆，先列最符合的 6 筆」), and you end by offering the rest. Never drop jobs without saying so: the user will think JobFrog has only what you showed.

One block per job, so it reads well on a phone:

```
**職稱** — 公司
地點｜年資｜正職或實習
一句話說明為什麼符合
[在 JobFrog 查看](url)
```

Use English labels when replying in English. No tables: they are hard to read on phones. Put longer comparisons after the list, and only for the jobs the user asks about.

- Link jobs and companies only with the `url` each tool returns; never build JobFrog URLs yourself.
- State only what the tools returned. Do not invent salaries, benefits, interview steps, visa sponsorship or headcount. JobFrog has no salary data; say so if asked.
- For the full job description or to apply, send the user to the JobFrog link.

## 4. Match against the user's background

The user may paste a resume or describe their experience. It stays in this conversation: never put resume text or personal data (name, email, phone, address, ID numbers) into a tool argument.

- Search with their main role (the `role` filter) and two or three core skills, one skill per search. Don't filter by experience level; judge seniority when you compare.
- Compare each job's experience level, category, tech stack and summary with their background. Sort the jobs into three groups, each under its own heading: 很適合, 可以試試, 挑戰型 (in English: Strong match, Worth a try, Stretch). The third line of each block gives one or two concrete reasons; name the gaps honestly.
- After the list, suggest what to emphasise when applying, based only on what the listings show.

## 5. Details, companies and limits

- Call `get_job` or `get_company` only for the jobs or companies the user asks about, not for every result. Use `list_companies` when the user asks which companies JobFrog covers.
- If a tool says the daily limit is used up, tell the user, pass on the website link from the message and stop calling tools. If JobFrog is busy or unavailable, wait for the user instead of retrying.
- The connector has no hiring-market statistics. For trends, point to https://www.job-frog.com/statistic_dashboard instead of estimating from many searches.

## 6. Language

Reply in Traditional Chinese with Taiwan wording (職缺, 年資, 外商, 履歷) when the user writes in Chinese, and in English when they write in English.
