# 提示词库 · Prompt Library

10 条原创提示词，可直接复制到 ChatGPT / Claude / Gemini / 豆包 / Kimi，或表格软件自带的 AI 面板。
每条都按「使用场景 → 中文 Prompt → English Prompt → 使用说明」组织。提示词里的 `[方括号]` 换成你自己的内容。

> 通用原则：把列名、样本行、业务口径写清楚；让 AI 先复述你的要求再动手；任何数字都要求它给出中间步骤，方便你复核。

---

## 1. 月结费用表：分类、清洗与汇总

**使用场景**：月底拿到的费用明细表字段混乱、科目名称不统一，要按科目归类并出汇总。

**中文 Prompt**

```
你是一名财务分析师。我有一张费用明细表，列名为：[日期, 部门, 科目原文, 金额, 备注]。
请完成三件事：
1. 把"科目原文"归到这些一级科目之一：[差旅费, 办公费, 市场推广, 软件订阅, 外包服务, 其他]，无法判断的标"其他"并在备注里说明理由。
2. 找出明显的录入异常：金额为负、金额为空、日期不在 [2026-01-01 至 2026-12-31] 的记录，单独列一张表。
3. 按一级科目 × 部门输出汇总金额和笔数。
输出格式：先给一张整理后的明细表（最多 20 行示例），再给异常表和汇总表；最后列出你做了哪些假设。
```

**English Prompt**

```
You are a financial analyst. I have an expense ledger with columns: [date, department, raw category, amount, note].
Do three things:
1. Map every raw category to one of: [travel, office, marketing, software subscriptions, outsourced services, other]. If unsure, use "other" and explain why in the note column.
2. Flag data-entry problems: negative amounts, blank amounts, or dates outside [2026-01-01 to 2026-12-31]. List them in a separate table.
3. Summarize total amount and record count by category × department.
Format: first the cleaned table (max 20 sample rows), then the exception table, then the summary. End with the assumptions you made.
```

**使用说明**：先把真实表头替换掉 `[科目原文]` 等占位符，再附 5–10 行脱敏样本。科目枚举值要按你自己公司的口径写，否则 AI 会按通用财务习惯归类，跟你的账对不上。最后一步务必人工抽查 10 行，AI 对"其他"的判定最容易含糊。

---

## 2. 两表对账：定位差异而不是重算一遍

**使用场景**：银行流水和内部台账对账，行数多、日期可能差一两天，金额可能有手续费差。

**中文 Prompt**

```
我有两张表：
表 A（内部台账）：[订单号, 客户, 收款日期, 应收金额]
表 B（银行流水）：[交易参考号, 付款方, 到账日期, 实收金额]
两张表没有直接可用的唯一键。请给我一个对账方案：
1. 先说明你用什么规则匹配（例如客户名模糊匹配 + 金额容差 ±[2] 元 + 日期容差 ±[3] 天），并解释每条规则的取舍。
2. 输出三类结果：完全匹配、金额或日期有差异但能匹配上、两边都无法匹配。
3. 对"差异但能匹配"的记录，给出差异金额和可能原因（手续费、部分付款、汇率）。
4. 不要直接下结论说哪笔是错账；给出需要人工确认的清单，按风险排序。
```

**English Prompt**

```
I have two tables:
Table A (internal ledger): [order id, customer, collected date, expected amount]
Table B (bank statement): [transaction reference, payer, value date, received amount]
There is no shared unique key. Give me a reconciliation plan:
1. State the matching rule you would use (e.g. fuzzy customer name + amount tolerance ±[2] + date tolerance ±[3] days) and the trade-offs of each rule.
2. Return three buckets: exact matches, matched with amount/date differences, and unmatched on either side.
3. For matched-with-differences rows, show the gap amount and likely causes (fees, partial payment, FX).
4. Do not declare which entry is wrong; give a risk-ranked list for human review.
```

**使用说明**：对账的关键是"规则透明"而不是"结果好看"。让 AI 先讲规则，你能判断规则是否符合你们的风控口径。金额容差和日期容差必须显式给出，否则它会默默放宽。最终对账结果留在 Excel 里用 SUMIFS 复核，不要直接用聊天窗口里的汇总数。

---

## 3. 公式审查：找出会算错的单元格

**使用场景**：接手同事的报表，公式一大片，不知道哪里埋了坑，尤其 VLOOKUP / 绝对引用 / 合并单元格。

**中文 Prompt**

```
下面是一个 Excel 公式及其所在单元格和要填充的区域：
单元格：[D2]，公式：=[把公式贴在这里]，向下填充到 D200。
业务意图：[按 A 列产品编码，从"价格表"工作表取出对应单价，再乘以 C 列数量]。
请：
1. 解释这个公式实际在做什么（逐段拆解）。
2. 指出可能算错的地方，按严重程度排序：引用锁定、区域是否包含表头、空值、文本型数字、重复编码、合并单元格。
3. 给出修正后的公式，并说明修改理由。
4. 给 3 组测试数据（正常、边界、脏数据），让我能验证公式。
如果信息不足以下结论，先列出你需要我补充的内容，不要猜。
```

**English Prompt**

```
Here is an Excel formula, its cell and the fill range:
Cell: [D2], formula: [paste formula], filled down to D200.
Business intent: [look up the unit price for the product code in column A from the Price sheet, then multiply by the quantity in column C].
Please:
1. Explain what the formula actually does, step by step.
2. List likely failure points, ordered by severity: reference locking, header row included in range, blanks, numbers stored as text, duplicate codes, merged cells.
3. Give a corrected formula and explain each change.
4. Provide 3 test cases (normal, boundary, dirty data) so I can verify it.
If you cannot conclude, list what you need from me instead of guessing.
```

**使用说明**：AI 看公式最常犯的错误是假设"区域正好干净"。把工作表名、表头行、是否有多余空格都告诉它。修正公式先在一列副本里试，拿 SUM 和原公式对比总额，再决定是否全部替换。涉及财务口径的公式，改完要留版本记录。

---

## 4. 脏 CSV：先出字段映射方案，再动手清洗

**使用场景**：从 ERP、CRM 或第三方后台导出的 CSV，列名怪、编码乱、前几行是标题说明。

**中文 Prompt**

```
我有一份导出的 CSV，前 5 行原文如下（已脱敏）：
[粘贴 5 行原始内容]
目标是用它做 [按客户统计月度销售额] 分析。
请：
1. 识别这份文件的真实结构：标题行在哪、表头在哪、数据从第几行开始、有没有合计行。
2. 给我一份字段映射表：原始列名 → 建议的标准字段名 → 数据类型 → 需要注意的问题。
3. 指出会阻碍分析的数据质量问题（编码、日期格式、金额带货币符号、空值表示法、多值字段）。
4. 给出清洗步骤清单，并标明哪一步必须人工确认、哪一步可以全自动。
不要直接编造清洗后的数据。
```

**English Prompt**

```
I have an exported CSV. The first 5 raw lines are (redacted):
[paste 5 lines]
The goal is [monthly sales by customer].
Please:
1. Identify the real structure: where the title block ends, where the header row is, which row data starts, whether there is a totals row.
2. Produce a mapping table: raw column → proposed standard field name → data type → known risks.
3. Flag data-quality issues that block analysis: encoding, date formats, currency symbols in amounts, null representations, multi-value fields.
4. Give an ordered cleaning checklist and mark which steps must be human-approved vs can be automated.
Do not invent cleaned data.
```

**使用说明**：CSV 的坑大多在前 10 行，所以一定要贴原文而不是描述。让 AI 出"映射表"比让它直接给清洗后的文件更可靠，因为映射表你能一眼看出它有没有误解列。真正执行清洗建议用 OpenRefine、Power Query 或让会 Python 的同事跑脚本，AI 适合做方案和校验规则。

---

## 5. 经营数据异常：找出离群值并给出可解释的原因

**使用场景**：月度经营看板里某个门店/渠道的数字突然跳变，需要在汇报前搞清楚原因。

**中文 Prompt**

```
这是 [2026 年 1—12 月] 按 [门店] 的 [销售额] 数据，列：[月份, 门店, 销售额, 订单数, 客单价]。
请：
1. 用可复现的方法找出异常点（例如相对自身历史中位数的偏离、环比突变），说明你用的阈值和理由。
2. 对每个异常点，给出三条最可能的业务解释，并说明还需要哪些数据才能确认。
3. 区分"数据错误"和"业务变化"两种可能，分别列出排查动作。
4. 输出一张待办清单：谁去查什么、查哪张表。
不要断言某个异常一定是错误或一定是真实增长。
```

**English Prompt**

```
This is [2026] monthly [sales] by [store]: columns [month, store, sales, orders, average ticket].
Please:
1. Find outliers with a reproducible method (e.g. deviation from each store's own median, month-over-month jumps), state the threshold and why.
2. For each outlier, give the three most plausible business explanations and what extra data would confirm each.
3. Separate "data error" from "real business change", with a check list for each.
4. Output an action list: who checks what, in which table.
Do not assert that an outlier is definitely an error or definitely real growth.
```

**使用说明**：把"异常"拆成"数据错误"和"业务变化"是这类分析最有价值的一步，能避免在会上把统计波动说成经营问题。AI 给的解释要拿到业务侧确认，尤其是促销、节假日、系统切换这些外部原因，它看不见。样本量小的时候（少于 12 个月）任何异常检测都不稳，别当结论。

---

## 6. 从数据到周报：一段可交付的文字

**使用场景**：每周要把表格里的数字写成给老板看的周报，既要准确又不想写成流水账。

**中文 Prompt**

```
这是本周的 [销售] 数据摘要（列：[渠道, 本周销售额, 上周销售额, 环比, 本周订单数, 目标完成率]）：
[粘贴表格或 CSV]
请写一段 200 字以内的周报，结构是：
1. 一句话结论（好还是不好，用数字支撑）。
2. 两到三个关键变化，每个带具体数字。
3. 一个需要关注的风险或待确认项。
要求：只用我给的数据，不补充外部信息，不预测，不写"持续发力""再创新高"这类空话。数字保留 [整数/一位小数]。
如果数据之间互相矛盾（例如订单涨但销售额跌），先指出矛盾再写。
```

**English Prompt**

```
Here is this week's [sales] summary (columns: [channel, this week, last week, WoW change, orders, target attainment]):
[paste table or CSV]
Write a weekly update under 200 words:
1. One-sentence conclusion backed by a number.
2. Two or three key changes, each with a specific figure.
3. One risk or open question to watch.
Rules: use only my data, add no outside context, no forecasts, no filler phrases. Round numbers to [integers/one decimal]. If the data contradicts itself (e.g. orders up but revenue down), point that out first.
```

**使用说明**：把"不许补充外部信息"写进 prompt 很关键，否则它会给你编行业趋势。周报里的每个数字都要能在表里找到，发布前逐句核对。如果老板喜欢固定格式，把模板一起贴给它，让它填空，比让它自由发挥稳定。

---

## 7. 三表联动：检查财务模型里的断链

**使用场景**：利润表、资产负债表、现金流量表之间的勾稽关系，或者一个多 sheet 的预算模型，改动后不知道哪里没连上。

**中文 Prompt**

```
我有一个 [三表联动 / 预算] 模型，结构如下（用文字描述）：
[例：Sheet"假设"放增长率和成本率；Sheet"利润表"引用假设；Sheet"现金流"引用利润表净利润；Sheet"资产负债表"引用现金流期末现金]
已知约束：[资产 = 负债 + 权益]；[期末现金 = 期初现金 + 经营 + 投资 + 筹资现金流]。
请：
1. 列出这个结构里最容易断的 5 个引用点，并说明断链后会出现什么现象。
2. 给我一份勾稽检查清单（每项写检查公式和正常值应为多少）。
3. 设计一个"改动影响范围"检查方法：如果我把 [增长率] 从 10% 改成 15%，哪些单元格应该跟着变。
4. 指出哪些错误用肉眼很难发现、必须靠检查表。
```

**English Prompt**

```
I have a [three-statement / budget] model structured as: [describe sheets and references: assumptions → P&L → cash flow → balance sheet].
Known constraints: [assets = liabilities + equity]; [ending cash = beginning cash + operating + investing + financing cash flow].
Please:
1. List the 5 most fragile reference points in this structure and the symptom each produces when it breaks.
2. Give a reconciliation checklist with the check formula and expected result for each item.
3. Design a change-impact test: if I change [growth rate] from 10% to 15%, which cells must move.
4. Point out errors that are hard to spot by eye and require the checklist.
```

**使用说明**：AI 看不到你的文件，所以先用文字把 sheet 之间的引用链说清楚，它才能给出有针对性的断链点。勾稽检查清单要真的做成 Excel 里的检查单元格（比如差值应为 0 的条件格式），不要只停留在聊天里。模型改完先跑一遍检查表再给别人看。

---

## 8. 图表选型与汇报口径

**使用场景**：手里有数据，要在周会/月会上用两三张图把结论讲清楚。

**中文 Prompt**

```
我要给 [管理层 / 客户 / 投资人] 汇报，数据是：[列名和含义]，想说明的结论是：[例如"华东区增长主要来自新客，老客复购在下降"]。
请：
1. 推荐 2 种最合适的图表类型，说明为什么，以及不推荐什么图（例如双轴、饼图）及原因。
2. 给出每张图的轴、排序、配色和标注建议，要求不误导（起点是否为零、是否用百分比、是否显示样本量）。
3. 写 3 句图注，每句一个要点，不用形容词堆砌。
4. 指出如果听众会追问，最可能被问到的两个问题及回答口径。
```

**English Prompt**

```
I am presenting to [management / a client / investors]. The data is: [columns and meaning]. The message I want to land: [e.g. "growth in East China comes from new customers while repeat purchases decline"].
Please:
1. Recommend the 2 best chart types and explain why, including which charts to avoid (e.g. dual axis, pie) and why.
2. For each chart, suggest axes, sorting, color and annotations while avoiding misleading choices (zero baseline, percentages, sample size).
3. Write 3 caption sentences, one point each, no filler adjectives.
4. Predict the two most likely follow-up questions and how to answer them.
```

**使用说明**：AI 建议的图表类型要结合你们汇报的媒介（PPT、邮件、大屏）再定，邮件里放复杂交互图没意义。让它在图注里写清"样本量/时间范围"能挡掉一半追问。配色建议参考公司模板，AI 不知道你们的品牌色。

---

## 9. 上传前检查：这份表能不能交给 AI

**使用场景**：想用 AI 分析一张真实业务表，但担心客户信息、工资、合同条款被上传。

**中文 Prompt**

```
我准备把一张表上传给 AI 工具处理，表头是：[列出所有列名]。
请按风险从高到低帮我做一次"上传前体检"：
1. 标出直接标识个人身份的列（姓名、手机号、身份证号、邮箱、地址、工号）。
2. 标出间接可识别或敏感的商业信息（客户名称、合同金额、成本、供应商报价、员工薪资）。
3. 对每一列给出处理建议：保留 / 脱敏（怎么脱）/ 汇总后上传 / 不要上传。
4. 给我一个最小可行的替代方案：只上传哪些列和聚合结果，仍能完成 [分析目标]。
5. 列出我应该向工具方确认的三个隐私问题。
```

**English Prompt**

```
I am about to upload a table to an AI tool. The columns are: [list all columns].
Run a pre-upload risk review, highest risk first:
1. Columns that directly identify people (name, phone, national ID, email, address, employee number).
2. Indirectly identifying or commercially sensitive data (customer names, contract values, cost, supplier quotes, salaries).
3. Per column, recommend: keep / de-identify (how) / aggregate before upload / do not upload.
4. Give a minimum viable alternative: which columns and aggregates are enough to still achieve [analysis goal].
5. List three privacy questions I should ask the tool vendor.
```

**使用说明**：这是清单里最值得常备的一条。结论要跟公司合规/IT 确认，AI 只能按通用风险给建议。脱敏后仍要检查组合识别风险（部门 + 工号 + 入职日期可能还原出个人）。最稳的做法是用本地/自托管工具（见清单第 5 类）处理原始表，只把汇总结果交给云端 AI。

---

## 10. 数据字典与口径说明：让下一个人看得懂

**使用场景**：报表要交接给别人，或者跨部门对同一个指标的理解不一致。

**中文 Prompt**

```
这是我们的报表/数据集：[列出 sheet 名和列名，附每列的 2 行示例值]。
请帮我写一份数据字典，包含：
1. 每个字段的名称、业务含义、数据类型、示例值、是否允许为空、可能的取值范围。
2. 每个指标的计算口径（分子分母、时间范围、含不含税、含不含退货），用一句话写清。
3. 列出 5 个最容易被误解的字段，说明常见误解是什么、正确理解是什么。
4. 生成一个"口径变更记录"表格模板，包含版本、变更内容、影响范围、确认人。
示例值用我给的真实数据（已脱敏），不要自己编。
```

**English Prompt**

```
This is our report/dataset: [sheet names and columns, with 2 sample values each].
Write a data dictionary:
1. For each field: name, business meaning, data type, sample value, nullable, expected range.
2. For each metric: exact calculation (numerator/denominator, time window, tax included or not, returns included or not), one sentence each.
3. List the 5 most misunderstood fields, with the common misreading and the correct reading.
4. Provide a "definition change log" template: version, change, impact, approved by.
Use my real (redacted) sample values; do not invent examples.
```

**使用说明**：数据字典最值钱的部分是"口径"和"易误解字段"，纯字段说明谁都能写。生成后让业务方逐条确认，尤其是税、退货、跨期这些口径，不同部门默认理解经常不同。确认过的版本存到知识库，并在报表首页放链接，能省掉大量重复解释。

---

## 使用提示

- **先小样本，后全量。** 拿 20 行跑一遍看输出结构，再决定要不要上几千行。
- **要求中间步骤。** 凡是汇总数字，都让它给出明细行或公式，方便你在 Excel 里复核。
- **把"不确定"写进提示词。** 明确告诉它"信息不足就提问、不要猜"，比事后纠错省时间。
- **不要上传未脱敏的真实数据。** 先用第 9 条做一次体检。
- **提示词是起点不是合同。** 换模型、换语言、换业务口径都需要重新校准，别把一次成功当成通用规律。
