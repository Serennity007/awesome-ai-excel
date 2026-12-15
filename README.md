[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI for Excel & Spreadsheets

**AI tools that help non-programmers work faster with Excel, CSV and reports — every link checked on 2026-12-12.**

![Stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-excel?style=flat-square)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
![Updated](https://img.shields.io/badge/updated-2026--12--12-lightgrey?style=flat-square)
![Entries](https://img.shields.io/badge/entries-51-blueviolet?style=flat-square)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-excel/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-excel/actions/workflows/link-check.yml)

This list is for finance, operations, analysts, students and small-team owners who live in spreadsheets but do not write code. It answers a boring question honestly: when you are stuck on a formula, a messy CSV or a monthly report, which AI tool actually helps, what does it cost, and does it open? Every entry was opened on 2026-12-12 — dead links and renamed products were removed or relabelled. It is not a link dump: each row tells you the form it takes (add-in, web app, library), the free tier, and whether it is open source.

## Contents

- [Why this list](#why-this-list)
- [Start here](#start-here)
- [1. AI inside the spreadsheet](#1-ai-inside-the-spreadsheet)
- [2. AI-first spreadsheets & data apps](#2-ai-first-spreadsheets--data-apps)
- [3. Ask questions of your data](#3-ask-questions-of-your-data)
- [4. Formulas, cleaning & data prep](#4-formulas-cleaning--data-prep)
- [5. Open-source spreadsheets & data apps](#5-open-source-spreadsheets--data-apps)
- [6. Python & notebook workflow](#6-python--notebook-workflow)
- [7. Chinese-first spreadsheet tools](#7-chinese-first-spreadsheet-tools)
- [How entries are checked](#how-entries-are-checked)
- [Traps worth knowing](#traps-worth-knowing)
- [Prompt library](#prompt-library)
- [More from Serennity007](#more-from-serennity007)
- [Contributing](#contributing)
- [License](#license)

## Why this list

- **Built around the task, not the hype.** Every category maps to something you do at work: edit a sheet, clean a file, ask a question, build a report. You can pick a tool in under a minute.
- **Decision columns, not just names.** Free tier is graded honestly (free / limited / paid / unknown), and every entry states its form — add-in, web app, desktop, library, self-hosted — so you know what installing it means.
- **Verified and bilingual.** Links were checked on 2026-12-12; products that quietly renamed or shut down are labelled or removed rather than left to rot. The Chinese edition is written for Chinese users, not machine-translated.

## Start here

| What you want | Start with |
| --- | --- |
| Stop writing formulas by hand in Excel | Excel-native assistants: [Microsoft 365 Copilot in Excel](#1-ai-inside-the-spreadsheet), [Gemini in Sheets](#1-ai-inside-the-spreadsheet) |
| Clean a messy CSV exported from another system | [OpenRefine](#4-formulas-cleaning--data-prep), then [GPTExcel](#4-formulas-cleaning--data-prep) for one-off formulas |
| Ask questions about a file in plain language | [ChatGPT Data Analysis](#3-ask-questions-of-your-data), [Julius AI](#3-ask-questions-of-your-data), [Bricks](#3-ask-questions-of-your-data) |
| Pull CRM or database data into a sheet, then analyze it | [Coefficient](#1-ai-inside-the-spreadsheet), [Superjoin](#1-ai-inside-the-spreadsheet) |
| Build a shared team table without a developer | [Feishu Base](#7-chinese-first-spreadsheet-tools), [NocoDB](#5-open-source-spreadsheets--data-apps) |
| Keep sensitive data off third-party clouds | [Grist](#5-open-source-spreadsheets--data-apps), [Metabase](#5-open-source-spreadsheets--data-apps) |
| Automate document-to-spreadsheet extraction | [Parseur](#4-formulas-cleaning--data-prep), [Docparser](#4-formulas-cleaning--data-prep), [Lido](#4-formulas-cleaning--data-prep) |
| Work entirely in Chinese UI and support | [WPS AI](#7-chinese-first-spreadsheet-tools), [Tencent Docs AI](#7-chinese-first-spreadsheet-tools), [ChatExcel](#7-chinese-first-spreadsheet-tools) |

## 1. AI inside the spreadsheet

Add-ins and built-in assistants that work on the cells you already have open.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Microsoft 365 Copilot in Excel](https://www.microsoft.com/en-us/microsoft-365/copilot/excel) | Drafts formulas, edits ranges and answers questions in a side panel without leaving Excel. | paid | Excel add-in |
| [Google Gemini in Sheets](https://support.google.com/docs/answer/14356410) | Creates tables, formats ranges and explains data from a Gemini panel inside Sheets. | limited | Sheets built-in |
| [Claude for Excel](https://claude.com/blog/collaborate-with-claude-across-excel-powerpoint-word-and-outlook) | Edits cells, explains models and carries context across Excel, Word and PowerPoint. | paid | Office add-in |
| [Numerous.ai](https://numerous.ai/) | Adds `=AI()`-style functions that classify, extract and summarize whole columns in Sheets and Excel. | paid | Sheets/Excel add-in |
| [Autosheet (formerly GPT for Work)](https://gptforwork.com/) | Runs batch AI functions that clean, translate and categorize thousands of rows at once. | limited | Sheets/Excel add-in |
| [SheetAI](https://www.sheetai.app/) | AI functions inside Sheets for text, image and content tasks, billed through your own OpenAI key. | limited | Sheets add-on |
| [Coefficient](https://coefficient.io/) | Pulls live data from CRMs and databases into Sheets/Excel, with AI formula and analysis help. | free | Sheets/Excel add-in |
| [Superjoin](https://www.superjoin.ai/) | Syncs business data into Google Sheets and answers questions about it in an AI assistant. | limited | Sheets add-on |

## 2. AI-first spreadsheets & data apps

Standalone grids where AI is part of the product, not an add-on.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Equals](https://equals.com/) | Workbook connected to live data sources, with AI analysis and auditable formulas. | paid | Web app |
| [Quadratic](https://www.quadratichq.com/) | Spreadsheet that mixes Python, SQL, charts and AI agents in one canvas. | free | Web app |
| [Airtable](https://www.airtable.com/platform/ai) | Database-grid hybrid where AI fields summarize, classify and extract from each record. | free | Web app |
| [Rows](https://rows.com/) | Team spreadsheet with an AI analyst that builds charts and summaries in plain language. | free | Web app |
| [Gigasheet](https://www.gigasheet.com/) | Spreadsheet-like grid for very large CSV and Excel files; the current product focuses on healthcare price data. | paid | Web app |
| [Claude Sheets](https://claude.com/resources/articles/sheets-whiteboards-data) | Spreadsheet workspace inside Claude that edits cells and shows every change for review. | paid | Web app |

## 3. Ask questions of your data

Upload a file or connect a source, then chat with it instead of building formulas.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [ChatGPT Data Analysis](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt) | Upload spreadsheets and ask questions; it runs Python and returns tables and charts. | limited | Web/desktop |
| [Julius AI](https://julius.ai/) | Chat with uploaded data, run statistics and export charts, reports and slides. | free | Web app |
| [Better Analyst (formerly Formula Bot)](https://www.formulabot.com/) | AI analysis across spreadsheets, files and ad-platform data; successor to the Formula Bot formula generator. | free | Web app |
| [Powerdrill Bloom](https://powerdrill.ai/) | Workspace where AI agents analyze uploaded data and remember context across sessions. | free | Web app |
| [Bricks](https://www.thebricks.com/) | Turns CSV or Excel files into dashboards and reports from a prompt. | free | Web app |
| [RowSpeak (formerly Excelmatic)](https://rowspeak.ai/) | Upload a workbook, ask in plain English, get cleaned data, dashboards and reports. | limited | Web app |
| [Orkas · OSS](https://github.com/Orkas-AI/Orkas) | Analyzes a selected Excel workbook in a desktop workspace and turns the findings into a written report. | limited | Desktop |

## 4. Formulas, cleaning & data prep

For the unglamorous work: formulas that finally return the right value, and files that stop breaking imports.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [GPTExcel](https://gptexcel.uk/) | Generates formulas, regex, pivot advice and scripts for Excel, Sheets and SQL. | free | Web app |
| [Ajelix](https://ajelix.com/) | Formula generator plus data cleaning and dashboard tools for small teams. | free | Web app / Excel add-in |
| [OpenRefine](https://openrefine.org/) · OSS | Desktop tool for cleaning messy tables: clustering, normalization and batch edits. | free | Desktop |
| [Parseur](https://parseur.com/) | Extracts line items from emails and PDFs into spreadsheets and CSV. | free | Web app |
| [Docparser](https://docparser.com/) | Turns PDFs and scans into structured rows using templates and parsing rules. | limited | Web app |
| [Airparser](https://airparser.com/) | AI document parser that sends invoices, receipts and forms to sheets. | limited | Web app |
| [Lido](https://www.lido.app/) | Extracts data from PDFs, invoices and receipts into Excel or CSV. | limited | Web app |

## 5. Open-source spreadsheets & data apps

Self-host these when data cannot leave your network, or when you want to inspect the code.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [Grist](https://github.com/gristlabs/grist-core) · OSS | Relational spreadsheet with formulas, access rules and an AI assistant; self-hostable. | free | Self-hosted / cloud |
| [NocoDB](https://github.com/nocodb/nocodb) · OSS | Turns SQL databases into spreadsheet-style bases; AI features included. | free | Self-hosted / cloud |
| [Teable](https://github.com/teableio/teable) · OSS | Postgres-backed Airtable alternative with AI fields and self-hosting. | free | Self-hosted / cloud |
| [RATH](https://github.com/Kanaries/RATH) · OSS | Automated data exploration: loads files and proposes charts and patterns. | free | Desktop / web |
| [Data Formulator](https://github.com/microsoft/data-formulator) · OSS | Microsoft tool where you describe a chart and it builds it from your data. | free | Web app |
| [LogiSheets](https://github.com/logisky/LogiSheets) · OSS | Excel-compatible open-source spreadsheet built for humans and AI agents. | free | Self-hosted / web |
| [Metabase](https://github.com/metabase/metabase) · OSS | Self-hosted BI with dashboards and an AI assistant for natural-language questions. | free | Self-hosted / cloud |

## 6. Python & notebook workflow

Ask a technical colleague to set these up, or run them yourself if you are learning Python.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [pandas-ai](https://github.com/Sinaptik-AI/pandas-ai) · OSS | Chat with pandas dataframes; the library writes and runs the analysis code. | free | Python library |
| [ydata-profiling](https://github.com/ydataai/ydata-profiling) · OSS | One-line profiling report with distributions, missing values and correlations. | free | Python library |
| [LIDA](https://github.com/microsoft/LIDA) · OSS | Microsoft library that generates charts and infographics from data with LLMs. | free | Python library |
| [PyGWalker](https://github.com/Kanaries/pygwalker) · OSS | Turns a dataframe into a drag-and-drop visual explorer inside Jupyter. | free | Jupyter / Python |
| [Mito](https://github.com/mito-ds/mito) · OSS | Spreadsheet UI in Jupyter that writes pandas code for every edit. | free | Jupyter add-on |
| [Chat2DB](https://github.com/Chat2DB/Chat2DB) · OSS | AI SQL client that queries databases in natural language and exports charts. | free | Desktop / self-hosted |
| [WrenAI](https://github.com/Canner/WrenAI) · OSS | Open-source text-to-SQL and chat layer for BI over your database. | free | Self-hosted / cloud |
| [Excel MCP Server](https://github.com/haris-musa/excel-mcp-server) · OSS | MCP server that lets AI assistants read, write and calculate Excel files. | free | MCP server |

## 7. Chinese-first spreadsheet tools

Chinese products with AI baked in — useful if your team, templates and support are in Chinese.

| Name | What it does | Free tier | Form |
| --- | --- | --- | --- |
| [WPS AI](https://ai.wps.com/) | WPS spreadsheet AI: writes formulas, analyzes data, builds charts and summaries. | limited | Desktop / web |
| [Feishu Base AI (飞书多维表格)](https://www.feishu.cn/product/base) | AI fields translate, classify and extract whole columns; also generates formulas and dashboards. | limited | Web / desktop |
| [Tencent Docs AI (腾讯文档)](https://docs.qq.com/ai) | Summarizes sheets, writes formulas, builds charts and explains data inside Tencent Docs. | limited | Web |
| [ChatExcel (酷表)](https://chatexcel.com/) | Edits spreadsheets through chat: filter, sort, calculate, chart, even generate slides. | limited | Web |
| [Jiandaoyun (简道云)](https://www.jiandaoyun.com/) | AI-driven no-code platform: build forms, reports and workflows by conversation. | limited | Web |
| [Jiushuyun / FineBI Cloud (九数云)](https://www.jiushuyun.com/) | Online BI for spreadsheet users: upload Excel, analyze and visualize without code. | free | Web |
| [vika (维格云)](https://vika.cn/) | AI-enabled multi-dimensional tables you can train as AI support, lead capture or analyst. | free | Web |
| [Shimo Docs AI (石墨文档)](https://shimo.im/facts) | Shimo spreadsheets include the "Xiao Mo" AI assistant for generating and rewriting content. | free | Web / desktop |
| [DingTalk AI Table (钉钉 AI 表格)](https://help.dingtalk.io/docs/getting-started/intro-ai-table) | DingTalk's Base-style tables with AI fields and automated workflows. | unknown | Web / desktop |

## How entries are checked

- Every URL was opened on **2026-12-12 (Asia/Shanghai)**. Web pages were checked with `curl`, following redirects with a desktop browser user agent; GitHub projects were checked through the GitHub API (`repos/{owner}/{repo}`).
- Results are recorded per link in [`link-check.tsv`](link-check.tsv): URL, HTTP status, check method, timestamp.
- Some products are behind bot protection. When a page blocks automated checks but loads normally in a browser (or through a different fetch path), it is marked `web_fetch-ok` in the TSV.
- **Reachable does not mean good or safe.** A 200 only proves the page loads. Read the tool's privacy policy, check whether your data is used for training, and test on a copy before trusting it with real numbers.
- Free-tier labels: `free` = a real free plan or tier; `limited` = free trial or capped allowance; `paid` = paid only; `unknown` = not stated on the official page we checked.
- No payment, affiliate link, sponsored placement or ranking was accepted. Products are ordered by workflow, not by who paid.

- **This page re-checks itself.** The [`link-check`](.github/workflows/link-check.yml) GitHub Action re-requests every link here every Monday and on README changes; a red run means a link died and is queued for repair.

## Traps worth knowing

1. **Client names, salaries and contract terms should not go into a free chat box.** Most consumer AI tools may use uploaded data to improve models unless you are on a paid or enterprise plan with a data-processing agreement — read the privacy page before pasting a customer list.
2. **AI formulas look right and are often subtly wrong.** Test the formula on ten rows where you already know the answer. Relative vs absolute references, locale-specific separators (`,` vs `;`) and `XLOOKUP` match modes cause most of the damage.
3. **Conversational analysis can invent totals.** Ask the tool to show row counts and the intermediate table, then re-check the number with a native Excel formula or pivot. If the rows do not reconcile, the answer is wrong.
4. **Direct cell edits leave weak audit trails.** Add-ins that rewrite cells may not record who changed what. Keep a copy, rely on version history, and keep a human sign-off for anything that feeds accounting or payroll.
5. **Free credits disappear fast on real files.** Limits are usually counted per message or per credit; a 50,000-row batch can burn a month of quota in minutes. Validate the workflow on 200 rows first, then scale.

## Prompt library

Ten copy-ready prompts for monthly close, reconciliation, messy exports and reporting: [`docs/prompts.md`](docs/prompts.md). Each prompt has a Chinese version, an English version and notes on when to use it.

## More from Serennity007

- [awesome-ai-slides](https://github.com/Serennity007/awesome-ai-slides) — AI presentation and slide tools.
- [awesome-ai-job-search](https://github.com/Serennity007/awesome-ai-job-search) — AI tools for job hunting.
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — AI browser agents and automation.
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — agent interview questions and answers.
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI video creation tools.
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — MCP servers worth installing.

## Contributing

Found a tool that belongs here, or a link that died? Read [CONTRIBUTING.md](CONTRIBUTING.md). One rule matters most: the link must open, and the claim must be checkable on the official page. No ads, no affiliate links, no paid placement.

## License

[MIT](LICENSE) © 2026 Serennity007
