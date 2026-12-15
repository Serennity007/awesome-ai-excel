[English](README.md) · [简体中文](README.zh-CN.md)

<div align="center"><img src=".github/banner.svg" width="100%" alt="banner"></div>

# Awesome AI × Excel 表格

**给每天和 Excel、CSV、报表打交道的普通人：真正能用的 AI 表格工具清单，链接已逐条核验（2026-12-12）。**

![Stars](https://img.shields.io/github/stars/Serennity007/awesome-ai-excel?style=flat-square)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
![Updated](https://img.shields.io/badge/updated-2026--12--12-lightgrey?style=flat-square)
![Entries](https://img.shields.io/badge/entries-51-blueviolet?style=flat-square)
[![link check](https://img.shields.io/github/actions/workflow/status/Serennity007/awesome-ai-excel/link-check.yml?style=flat-square&label=link-check)](https://github.com/Serennity007/awesome-ai-excel/actions/workflows/link-check.yml)

这份清单写给财务、运营、分析师、学生和小团队老板——每天在表格里干活，但不想学编程的人。它只回答一个很实际的问题：公式卡住、CSV 一团乱、月底报表做不完的时候，哪个 AI 工具真能帮上忙，要不要钱，现在还能不能打开。2026-12-12 逐条打开核对，失效的删掉，改了名的标注清楚。它不是链接堆：每一条都写了形态（插件 / 网页 / 客户端 / 代码库）、免费档位，开源项目标明 OSS。

## 目录

- [为什么是这份清单](#为什么是这份清单)
- [按场景选](#按场景选)
- [1. 表格里的 AI 助手](#1-表格里的-ai-助手)
- [2. AI 原生表格与数据应用](#2-ai-原生表格与数据应用)
- [3. 直接问你的数据](#3-直接问你的数据)
- [4. 公式、清洗与数据准备](#4-公式清洗与数据准备)
- [5. 开源表格与数据应用](#5-开源表格与数据应用)
- [6. Python 与 Notebook 工作流](#6-python-与-notebook-工作流)
- [7. 中文优先的表格工具](#7-中文优先的表格工具)
- [核验方式](#核验方式)
- [避坑](#避坑)
- [提示词库](#提示词库)
- [Serennity007 的其他清单](#serennity007-的其他清单)
- [参与贡献](#参与贡献)
- [许可协议](#许可协议)

## 为什么是这份清单

- **按活儿分类，不按热度。** 每一类对应你上班真会做的一件事：改表、洗数据、问数、出报告。一分钟就能挑到能用的工具。
- **给判断依据，不只给名字。** 免费档位如实分级（free / limited / paid / unknown），形态写清楚是插件、网页、客户端还是自托管——装不装、上不上云，一眼能决定。
- **核验过，双语，不糊弄。** 链接在 2026-12-12 实际打开；悄悄改名或已经关停的产品，要么更正名称，要么删掉，不留着烂在清单里。中文版按中文表达习惯写，不是机翻。

## 按场景选

| 你想做什么 | 先试这个 |
| --- | --- |
| 不想再手写公式 | Excel / 表格自带的 AI：[Microsoft 365 Copilot in Excel](#1-表格里的-ai-助手)、[Google Gemini in Sheets](#1-表格里的-ai-助手) |
| 清洗从别的系统导出的脏 CSV | [OpenRefine](#4-公式清洗与数据准备)，一次性的公式问题用 [GPTExcel](#4-公式清洗与数据准备) |
| 用大白话问一份表格 | [ChatGPT 数据分析](#3-直接问你的数据)、[Julius AI](#3-直接问你的数据)、[Bricks](#3-直接问你的数据) |
| 把 CRM / 数据库数据拉进表里再分析 | [Coefficient](#1-表格里的-ai-助手)、[Superjoin](#1-表格里的-ai-助手) |
| 团队要一个能协作的表，但没开发 | [飞书多维表格](#7-中文优先的表格工具)、[NocoDB](#5-开源表格与数据应用) |
| 敏感数据不能上传第三方云 | [Grist](#5-开源表格与数据应用)、[Metabase](#5-开源表格与数据应用) |
| 把发票、PDF 自动变成表格 | [Parseur](#4-公式清洗与数据准备)、[Docparser](#4-公式清洗与数据准备)、[Lido](#4-公式清洗与数据准备) |
| 就要中文界面和中文客服 | [WPS AI](#7-中文优先的表格工具)、[腾讯文档 AI](#7-中文优先的表格工具)、[ChatExcel](#7-中文优先的表格工具) |

## 1. 表格里的 AI 助手

装在 Excel / Google Sheets 里、直接对着当前单元格干活的插件和内置助手。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [Microsoft 365 Copilot in Excel](https://www.microsoft.com/en-us/microsoft-365/copilot/excel) | 在 Excel 侧边栏里生成公式、改区域、回答关于数据的问题。 | paid | Excel 插件 |
| [Google Gemini in Sheets](https://support.google.com/docs/answer/14356410) | 在 Sheets 里建表、批量格式化、解释数据。 | limited | Sheets 内置 |
| [Claude for Excel](https://claude.com/blog/collaborate-with-claude-across-excel-powerpoint-word-and-outlook) | 改单元格、解释模型，并在 Excel、Word、PowerPoint 之间延续上下文。 | paid | Office 插件 |
| [Numerous.ai](https://numerous.ai/) | 用 `=AI()` 类函数对整列做分类、提取、摘要。 | paid | Sheets/Excel 插件 |
| [Autosheet（原 GPT for Work）](https://gptforwork.com/) | 批量 AI 函数，一次清洗、翻译、归类上千行。 | limited | Sheets/Excel 插件 |
| [SheetAI](https://www.sheetai.app/) | Sheets 里的 AI 函数，做文本、图片等任务，按自己的 OpenAI Key 计费。 | limited | Sheets 插件 |
| [Coefficient](https://coefficient.io/) | 把 CRM、数据库数据实时同步进 Sheets/Excel，并给 AI 公式和分析建议。 | free | Sheets/Excel 插件 |
| [Superjoin](https://www.superjoin.ai/) | 把业务数据同步到 Google Sheets，再用 AI 助手直接问。 | limited | Sheets 插件 |

## 2. AI 原生表格与数据应用

AI 是产品本身的一部分，不是后装插件。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [Equals](https://equals.com/) | 连实时数据源的工作簿，带 AI 分析和可审计的公式。 | paid | 网页 |
| [Quadratic](https://www.quadratichq.com/) | 同一个画布里写 Python、SQL、图表并调用 AI agent。 | free | 网页 |
| [Airtable](https://www.airtable.com/platform/ai) | 数据库 + 表格，AI 字段给每条记录做摘要、分类、提取。 | free | 网页 |
| [Rows](https://rows.com/) | 团队表格，AI 分析师用大白话帮你出图、写总结。 | free | 网页 |
| [Gigasheet](https://www.gigasheet.com/) | 打开超大 CSV/Excel 的类表格网格；当前产品聚焦医疗价格数据。 | paid | 网页 |
| [Claude Sheets](https://claude.com/resources/articles/sheets-whiteboards-data) | Claude 里的表格工作区，改单元格会列出每一处改动供你复核。 | paid | 网页 |

## 3. 直接问你的数据

把文件传上去或连数据源，用聊天代替写公式。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [ChatGPT 数据分析](https://help.openai.com/en/articles/8437071-data-analysis-with-chatgpt) | 上传表格后提问，它跑 Python 并把结果整理成表和图。 | limited | 网页/客户端 |
| [Julius AI](https://julius.ai/) | 和上传的数据聊天、做统计，导出图表、报告和幻灯片。 | free | 网页 |
| [Better Analyst（原 Formula Bot）](https://www.formulabot.com/) | 对表格、文件、广告平台数据做 AI 分析；Formula Bot 公式生成器的后继产品。 | free | 网页 |
| [Powerdrill Bloom](https://powerdrill.ai/) | AI agent 分析上传的数据，并能跨会话记住上下文。 | free | 网页 |
| [Bricks](https://www.thebricks.com/) | 一句提示把 CSV/Excel 变成仪表盘和报告。 | free | 网页 |
| [RowSpeak（原 Excelmatic）](https://rowspeak.ai/) | 上传工作簿，用大白话提问，拿到清洗后的数据、仪表盘和报告。 | limited | 网页 |
| [Orkas · OSS](https://github.com/Orkas-AI/Orkas) | 在桌面工作区分析选定的 Excel 工作簿，将发现整理成书面报告。 | limited | 桌面客户端 |

## 4. 公式、清洗与数据准备

处理最不体面但最耗时的活：公式终于算对，文件不再导坏。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [GPTExcel](https://gptexcel.uk/) | 生成公式、正则、透视表建议和脚本，支持 Excel、Sheets、SQL。 | free | 网页 |
| [Ajelix](https://ajelix.com/) | 公式生成器，外加数据清洗和小团队仪表盘。 | free | 网页 / Excel 插件 |
| [OpenRefine](https://openrefine.org/) · OSS | 桌面端清洗脏表：聚类、规范化、批量修改。 | free | 桌面端 |
| [Parseur](https://parseur.com/) | 把邮件和 PDF 里的明细提取成表格和 CSV。 | free | 网页 |
| [Docparser](https://docparser.com/) | 用模板和解析规则，把 PDF、扫描件变成结构化行。 | limited | 网页 |
| [Airparser](https://airparser.com/) | AI 文档解析，把发票、收据、表单送到表格里。 | limited | 网页 |
| [Lido](https://www.lido.app/) | 从 PDF、发票、收据提取数据到 Excel 或 CSV。 | limited | 网页 |

## 5. 开源表格与数据应用

数据不能出内网，或者你想自己看代码时，用这些自托管。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [Grist](https://github.com/gristlabs/grist-core) · OSS | 关系型表格，有公式、权限规则和 AI 助手，可自托管。 | free | 自托管 / 云 |
| [NocoDB](https://github.com/nocodb/nocodb) · OSS | 把 SQL 数据库变成表格式 base，自带 AI 能力。 | free | 自托管 / 云 |
| [Teable](https://github.com/teableio/teable) · OSS | 基于 Postgres 的 Airtable 替代品，有 AI 字段，可自托管。 | free | 自托管 / 云 |
| [RATH](https://github.com/Kanaries/RATH) · OSS | 自动化数据探索：导入文件后自动推荐图表和规律。 | free | 桌面端 / 网页 |
| [Data Formulator](https://github.com/microsoft/data-formulator) · OSS | 微软开源工具，描述想要什么图，它从数据里画出来。 | free | 网页 |
| [LogiSheets](https://github.com/logisky/LogiSheets) · OSS | 兼容 Excel 的开源表格，为人与 AI agent 协作设计。 | free | 自托管 / 网页 |
| [Metabase](https://github.com/metabase/metabase) · OSS | 自托管 BI，有仪表盘和能用自然语言问数的 AI 助手。 | free | 自托管 / 云 |

## 6. Python 与 Notebook 工作流

可以让懂技术的同事帮你搭，或者自己正在学 Python 就直接上。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [pandas-ai](https://github.com/Sinaptik-AI/pandas-ai) · OSS | 和 pandas DataFrame 对话，库自己写并执行分析代码。 | free | Python 库 |
| [ydata-profiling](https://github.com/ydataai/ydata-profiling) · OSS | 一行代码生成数据画像：分布、缺失值、相关性。 | free | Python 库 |
| [LIDA](https://github.com/microsoft/LIDA) · OSS | 微软开源库，用 LLM 从数据生成图表和信息图。 | free | Python 库 |
| [PyGWalker](https://github.com/Kanaries/pygwalker) · OSS | 在 Jupyter 里把 DataFrame 变成可拖拽的可视化探索界面。 | free | Jupyter / Python |
| [Mito](https://github.com/mito-ds/mito) · OSS | Jupyter 里的表格式界面，每次编辑自动生成 pandas 代码。 | free | Jupyter 插件 |
| [Chat2DB](https://github.com/Chat2DB/Chat2DB) · OSS | AI SQL 客户端，用自然语言查库并导出图表。 | free | 桌面端 / 自托管 |
| [WrenAI](https://github.com/Canner/WrenAI) · OSS | 开源 text-to-SQL 与 BI 对话层，接在你自己的数据库上。 | free | 自托管 / 云 |
| [Excel MCP Server](https://github.com/haris-musa/excel-mcp-server) · OSS | MCP 服务，让 AI 助手读写并计算 Excel 文件。 | free | MCP 服务 |

## 7. 中文优先的表格工具

中文界面、中文模板、中文客服；团队和老板都在微信/飞书里时更顺手。

| 名称 | 能做什么 | 免费档位 | 形态 |
| --- | --- | --- | --- |
| [WPS AI](https://ai.wps.com/) | 金山办公的表格 AI：写公式、做分析、生成图表和摘要。 | limited | 桌面端 / 网页 |
| [飞书多维表格 AI](https://www.feishu.cn/product/base) | AI 字段按自然语言批量翻译、分类、提取整列，还能生成公式和仪表盘。 | limited | 网页 / 桌面端 |
| [腾讯文档 AI](https://docs.qq.com/ai) | 在腾讯文档表格里做总结、写公式、生成图表、解释数据。 | limited | 网页 |
| [ChatExcel（酷表）](https://chatexcel.com/) | 用对话改表格：筛选、排序、计算、出图，还能生成 PPT。 | limited | 网页 |
| [简道云](https://www.jiandaoyun.com/) | AI 驱动的零代码平台，用对话搭表单、报表和业务流程。 | limited | 网页 |
| [九数云 / FineBI Cloud](https://www.jiushuyun.com/) | 面向表格用户的在线 BI：上传 Excel 就能分析和可视化。 | free | 网页 |
| [vika 维格云](https://vika.cn/) | 可训练 AI 的多维表格，能当 AI 客服、线索收集器和数据分析师。 | free | 网页 |
| [石墨文档 AI](https://shimo.im/facts) | 石墨表格内置「小墨」AI 助手，可生成、改写和分析表格内容。 | free | 网页 / 桌面端 |
| [钉钉 AI 表格](https://help.dingtalk.io/docs/getting-started/intro-ai-table) | 钉钉的多维表格 Base，支持 AI 字段与自动化流程。 | unknown | 网页 / 桌面端 |

## 核验方式

- 所有链接在 **2026-12-12（Asia/Shanghai）** 实际打开。网页用 `curl` 带桌面浏览器 UA 跟随跳转检查；GitHub 项目用 GitHub API（`repos/{owner}/{repo}`）确认仓库存在。
- 每个链接的结果记录在 [`link-check.tsv`](link-check.tsv)：URL、HTTP 状态码、核验方式、时间。
- 少数产品有机器人防护：自动检查被拦、但浏览器能正常访问的，在 TSV 里标 `web_fetch-ok`。
- **能打开不等于好用、更不等于安全。** 200 只说明页面能加载。用之前读隐私政策，确认数据会不会被拿去训练，先在副本上试，别直接上真实数字。
- 免费档位含义：`free` 有真正的免费套餐；`limited` 免费试用或额度受限；`paid` 只能付费；`unknown` 官方页面没写明。
- 不收钱、不带返利链接、没有付费收录。条目按工作流排序，不按谁给钱。

- **本页会自检。** [`link-check`](.github/workflows/link-check.yml) GitHub Action 每周一和 README 变更时重新请求所有链接；变红说明有链接失效、等待修复。

## 避坑

1. **客户名单、工资表、合同条款别往免费聊天框里贴。** 多数消费级 AI 默认可能拿上传数据改进模型，除非你买的是带数据处理协议的企业版——贴之前先看隐私页。
2. **AI 给的公式看着对，错得很隐蔽。** 拿十行已知答案的数据回测；相对/绝对引用、中英文逗号分号、`XLOOKUP` 的匹配模式，是最容易翻车的地方。
3. **对话式分析会编总数。** 要求它给出原始行数和中间结果表，再用 Excel 自带公式或透视表复核。对不上就是错的。
4. **直接改单元格的插件，审计留痕很弱。** 它可能不记录谁改了什么。保留副本、依赖版本历史，进财务或发工资的表必须人工复核签字。
5. **免费额度在真实文件上蒸发得很快。** 额度通常按消息或 credit 计，5 万行批量处理几分钟就能烧掉一个月。先拿 200 行跑通流程，再上全量。

## 提示词库

10 条可直接复制的提示词，覆盖月结、对账、脏数据导出和报表：见 [`docs/prompts.md`](docs/prompts.md)。每条都有中文 Prompt、English Prompt 和使用说明。

## Serennity007 的其他清单

- [awesome-ai-slides](https://github.com/Serennity007/awesome-ai-slides) — AI 幻灯片工具。
- [awesome-ai-job-search](https://github.com/Serennity007/awesome-ai-job-search) — 求职用 AI 工具。
- [awesome-ai-browser-automation](https://github.com/Serennity007/awesome-ai-browser-automation) — AI 浏览器自动化。
- [awesome-agent-interview](https://github.com/Serennity007/awesome-agent-interview) — Agent 面试题与答案。
- [awesome-video-creation](https://github.com/Serennity007/awesome-video-creation) — AI 视频创作工具。
- [awesome-mcp-servers](https://github.com/Serennity007/awesome-mcp-servers) — 值得安装的 MCP 服务。

## 参与贡献

发现漏掉的好工具，或者链接已经挂了？读一遍 [CONTRIBUTING.md](CONTRIBUTING.md)。最重要的一条：链接必须能打开，功效必须在官方页面上能核实。不接广告，不带 affiliate，不做付费收录。

## 许可协议

[MIT](LICENSE) © 2026 Serennity007
