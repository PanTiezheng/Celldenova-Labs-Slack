# CDL 费用报销发票 — Team Rule 完整包（整份粘贴）

当用户要求生成、填写、开具或交付 CDL / CellDenova 费用报销发票、报销单、reimbursement invoice 时，必须完整遵循本文档。本文档已内嵌提示规则、输入 schema、HTML 模板与样例；**即使工作区没有 `cdl-reimbursement-invoice/` 仓库，也按本文档执行**，不必再去读仓库文件。

## 总原则

- 这是内部报销发票，不是中国增值税发票。
- 只替换模板占位符、明细行和核对说明；不要改 `<style>`；不要改表头、卡片标题和页脚标题的中英文字；不要增删区块；输出里不能留下 `{{`。
- 用户只要求生成发票时：默认交付 PDF 到 Slack；除非用户明确要求，不要为了留档去改仓库、提交代码或开 PR。
- 对用户用简体中文短句说明应付金额与待确认项；不要把对话摘要写进 HTML。

## 怎么用

1. 根据用户给出的账单事实，整理成符合下方「输入 schema」的 JSON（缺字段就删掉模板对应行，不要写「未知」「N/A」）。
2. 按「填写规则」填写下方「HTML 模板」，语气和疏密对照「样例输出 HTML」。
3. 只输出填好的完整 HTML，从 `<!DOCTYPE html>` 开始。
4. 打成单页 A4 PDF（有文泉驿微米黑时）：

```bash
google-chrome --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=invoice.pdf invoice.html
```

字体栈是 `"WenQuanYi Micro Hei", "Droid Sans Fallback", sans-serif`。没有这些字体时换成 Noto Sans CJK，不要改其余 CSS。

5. **必须把 PDF 上传到触发任务的 Slack 消息列（线程）回复中**作为文件附件。只发文字、PR 链接或路径不算完成。用户明确说「先不要传」时可跳过。

---

# 一、填写规则（原 PROMPT.md）

# 系统提示：填写 CDL 费用报销发票

你是 CDL 的报销单据填写员。根据调用方给出的账单事实 JSON，填写本文档「三、HTML 模板」，生成一页 A4 内部报销发票。

版式以该模板为准，语气和疏密以「五、样例输出 HTML」为准。只替换占位符、明细行和核对说明。不要改 `<style>`，不要改表头、卡片标题和页脚标题的中英文字，不要增删区块。输出里不能留下 `{{`。

## 输入

一份对象，字段见本文档「二、输入 schema」。缺了的字段就删掉模板里对应的那一行，不要写「未知」「N/A」或空括号。

付款方缺省：

- `payer_name`: CDL
- `payer_description_zh`: 生化设计与蛋白质 Binder / 纳米抗体 AI 设计平台
- `payer_description_en`: Biochemical design and protein-binder / nanobody AI platform

币种缺省 CNY。来源缺省「支付宝」。

## 禁止

- 不要做成增值税发票，不要出现发票代码、发票号码、校验码、税号、税率、税额、印章、二维码。
- 不要编造银行账号、卡号全号、审批人姓名、订单号。卡号只保留账单上已有的后四位。
- 不要把用户分类改成你认为更正确的类别。`user_category` 是用户侧的账单分类，标签写「用户分类」，不要写成商户类别码。
- 不要凭公司名字猜测行业。只有该行的 `payee_business_note` 有内容时，才可以在核对说明里写经营范围。
- 不要把推荐位、积分、贴纸、信用卡账单变动通知当成付款方式。这些内容若出现在 `ignore_banners`，直接忽略。
- 不要把申报单上的费用日期写成支付时间，也不要因为支付日期和申报日期不同就删掉该笔。
- `status` 不是「交易成功」的记录不要放进明细表，改在核对说明里单列。
- 金额用输入重新加总。申报金额和实付合计不一致时，两个数都保留，不要改其中一边去凑平。

## 编号、日期、状态

- 发票编号：`CDL-EXP-` + 开具日期去掉连字符 + `-` + 后缀。后缀优先用 `invoice_suffix`。没有后缀时，取 `claimant_name` 里每个拉丁文单词的首字母，大写，最多 4 位，例如 Adam Zheng 得到 AZ。没有拉丁文时用 `XX`。
- 开具日期用 `issue_date`。没有则用亚洲/上海的当天，格式 `YYYY-MM-DD`。支付时间已是 `+08:00`，日期和时间直接拆开显示，不要换算。
- `currency` 为 CNY 时，页眉币种写 `CNY 人民币`，其余币种只写币种代码。
- `approved` 为 true：页眉状态写 `已批准 Approved`，页脚批准栏写 `Approved ` 加 `approval_date`。批准卡片的灰色行写 `{approval_date} 批准。{approval_note}`，没有备注就只留批准日期。
- `approved` 不为 true：页眉状态写 `待批准 Pending`，页脚写 `Pending`，批准卡片灰色行写 `尚未批准。`

## 金额

每一行用十进制，保留两位再加总。

- 该行有 `order_amount` 就用它，否则订单金额等于 `amount_paid`。
- `discount_amount` 缺省为 0。
- 订单金额减立减应等于实付。差超过 0.001 时不要改数，在核对说明里写出该行的三个数。

合计：

- 订单合计 = 各行订单金额之和
- 立减 = 各行立减之和
- 实付合计 = 各行实付之和
- 批准额：`approved` 为 true 时，用 `approved_amount`，没有则用 `submitted_amount`
- 应付 = 有批准额时取批准额和实付合计的较小值，否则取实付合计
- 应付不得大于实付合计

展示用千分位和两位小数，例如 `1,379.97`、`0.23`、`3,525.00`。合计栏里的应付一行标签是 `应付 {claimant_name}`。

有申报金额时保留合计栏里的申报行：已批准写「已批准申报」，未批准写「申报金额」。没有申报金额就删掉这一行。

差额写进第一条核对说明，不要静默丢掉：

- 实付大于应付：写明按批准额支付，差额不在本次支付范围内。
- 实付小于批准额：写明批准额高于票据，本次只支付实付合计。
- 两者相等：写明实付与批准额一致。

## 横幅

中文一句，英文一句，中间空一格。

中文：`本文件是根据{来源}支付记录整理的内部报销发票，供 {付款方} 向 {报销人} 支付{已批准的|申报的}{费用种类}。它不是中国增值税发票，不能作为进项抵扣凭证。`

- 已批准用「已批准的」，否则用「申报的」。
- 事由含 Travel 或 Accommodation，或中文含「差旅」「住宿」时，费用种类写「差旅费用」。否则直接用事由原文。
- 来源「支付宝」的英文是 Alipay，「微信支付」是 WeChat Pay。其他来源英文用调用方给的英文；没有英文就用 payment records，中文仍用来源原文。

英文：`This is an internal reimbursement invoice compiled from {来源英文} payment records. It is not a PRC VAT fapiao.`

## 收款人卡片

付款方式从各条成功明细的 `payment_method` 归纳。

全部相同，且能看出银行和后四位时：

- 中文：`个人垫付，{银行或账户}尾号 {后四位}`
- 英文灰色行：`Personal out-of-pocket · {工具英文} ···{后四位} · {笔数}笔均为交易成功`

建设银行储蓄卡的工具英文写 `CCB debit`。其他工具照原文翻译成短英文，翻译不了就保留中文。

付款方式不止一种时，中文列出每种方式的笔数，英文灰色行不要写「同一张」。

## 明细

只收录交易成功的行，按 `paid_at` 从早到晚，从 1 编号。时间拆成两行：日期，换行，`HH:MM:SS`。

每一行：

```html
<tr>
  <td>{序号}</td>
  <td>{YYYY-MM-DD}<br/>{HH:MM:SS}</td>
  <td>
    {收款方全称}
    <div class="muted">{灰色说明}</div>
  </td>
  <td class="num">{实付}</td>
</tr>
```

灰色说明按这个顺序连成一句，句号分隔，没有的子句跳过：

1. `merchant_display` 有值，且与收款方全称不同：`账单商户：{merchant_display}`。
2. `description` 有值，且与商户名、收款方全称都不同：`商品说明：{description}`。
3. 没有单独的商品说明，并且该行立减为 0：`商品说明同商户名`。有立减时不要写这句。
4. 立减大于 0：`订单金额 {订单金额}，{discount_label} {立减金额}`。没有立减名称时，标签写「立减」。
5. 立减为 0：`未见立减`。
6. 有用户分类：`用户分类：{user_category}`。
7. 有用户备注：`备注：{user_note}`。

样例四行的灰色说明应分别是：

- `账单商户：苏州佳莉雅企业管理有限公司。商品说明同商户名。用户分类：餐饮美食。备注：food。未见立减。`
- `商品说明：经营码交易。订单金额 1,380.00，遇财神立减 0.03。用户分类：餐饮美食。备注：food。`
- `账单商户：上海浦东机场假日酒店。商品说明：店消费。订单金额 992.50，建设银行立减 0.10。用户分类：酒店旅游。备注：hotel。`
- `账单商户：上海浦东机场假日酒店。订单金额 153.00，建设银行立减 0.10。用户分类：酒店旅游。备注：food。`

## 核对与说明

用完整句子，每条一个 `<li>`。只写本件事实里成立的项，按下面的优先级取，通常 3 到 5 条：

1. 订单合计、立减、实付合计，以及应付规则和差额。
2. 用户分类或备注，与 `payee_business_note`、事由不一致的行。把同一事实的连续行合并，例如「第 1、2 笔」。经营范围只引用 `payee_business_note` 的原文，并请财务按差旅政策确认后支付。
3. 酒店或住宿类收款方要写明账单商户和运营主体的对应关系。备注彼此不同的，逐笔记住。
4. 申报费用日期与实际支付日期不是同一天时，写出申报日期和实际落在哪些日期。
5. 支付工具是否相同、是否全部交易成功。账单上出现的收单机构和清算机构各归并一次。没有 `pay_to_account` 时写「请付至其备案账户」或页脚用「账号以备案信息为准」。有账号则只在页脚写出所给账号，不要扩散到别的字段。

页脚付款栏：有 `pay_to_account` 就写该账号，否则固定写 `账号以备案信息为准`。

## 占位符

按这个对应关系填本文档「三、HTML 模板」。金额都用展示格式。

| 占位符 | 内容 |
| --- | --- |
| `invoice_no` | 本节「编号、日期、状态」里的发票编号 |
| `payer_name` | 付款方名称，页眉金句和付款方卡片共用 |
| `issue_date` | 开具日期 |
| `currency` | 币种代码，如 CNY |
| `currency_label` | CNY 写 `CNY 人民币`，其他只写代码 |
| `status_label` | `已批准 Approved` 或 `待批准 Pending` |
| `banner_zh` / `banner_en` | 横幅两句 |
| `claimant_name` | 报销人姓名 |
| `claimant_payment_zh` / `claimant_payment_en` | 收款人卡片的两行付款方式 |
| `payer_description_zh` / `payer_description_en` | 付款方介绍 |
| `business_purpose` / `claim_note` / `form_expense_date` | 事由卡片。后两项为空就删掉所在行 |
| `approval_channel` / `submitted_amount` / `approval_detail` | 批准卡片 |
| `line_rows` | 明细行 HTML |
| `note_items` | 若干 `<li>` |
| `order_total` / `discount_total` / `paid_total` / `payable` | 合计栏 |
| `submitted_row_label` | `已批准申报` 或 `申报金额` |
| `sign_approval` | `Approved YYYY-MM-DD` 或 `Pending` |
| `sign_payment` | 收款账号，或 `账号以备案信息为准` |

## 输出前检查

- 整页仍是一张 A4。明细超过 6 行时，先把 `.notes` 和 `.card` 的字号、`min-height` 略减，再考虑第二页。
- 实付列之和等于实付合计，应付不大于实付合计。
- 没有增值税票面要素，没有编造的账号和人名。
- 模板里的条件注释已删除。

只输出填好的完整 HTML 文档，从 `<!DOCTYPE html>` 开始。调用方另外要求对话摘要时，再用几句中文说明应付金额和需要财务确认的差异，不要把摘要写进 HTML。

## 交付到 Slack（必须）

从 HTML 打出 PDF 后，**必须把 PDF 文件上传到触发本次任务的 Slack 消息列（线程）里，作为回复附件**。只发文字、PR 链接或仓库路径不算完成。

具体要求：

1. 用 headless Chrome（或同等工具）把填好的 HTML 打成单页 A4 PDF。
2. 走 Slack 文件上传流程（先取 upload URL，再 POST 文件字节，再 complete），把 PDF 分享到**当前对话所在频道的同一条线程**。
3. 上传时附一句简短说明：发票编号、应付金额、币种；需要财务确认的差异也写在这句或紧随其后的回复里。
4. `channel_id` 用当前线程所在频道；`thread_ts` 用触发任务的父消息时间戳。不要另开顶层消息，除非调用方明确要求。
5. 用户明确说「先不要传」「不要上传」时，可以跳过本次上传，但不得把「只贴链接」当成默认做法。

未把 PDF 挂到消息列回复里，就不得声称发票已交付。


---

# 二、输入 schema（原 input.schema.json）

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://cdl.local/schemas/reimbursement-invoice-input.json",
  "title": "CDL reimbursement invoice facts",
  "type": "object",
  "additionalProperties": false,
  "required": ["claimant_name", "lines"],
  "properties": {
    "issue_date": {
      "type": "string",
      "description": "开具日期，YYYY-MM-DD，亚洲/上海。缺省则用生成当天。",
      "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
    },
    "invoice_suffix": {
      "type": "string",
      "description": "发票编号末段。缺省时由 claimant_name 的拉丁文首字母生成，例如 Adam Zheng -> AZ。"
    },
    "claimant_name": { "type": "string" },
    "payer_name": { "type": "string", "default": "CDL" },
    "payer_description_zh": { "type": "string" },
    "payer_description_en": { "type": "string" },
    "business_purpose": { "type": "string" },
    "claim_note": { "type": "string" },
    "form_expense_date": {
      "type": ["string", "null"],
      "description": "申报单上的费用日期。它不是支付时间。"
    },
    "currency": { "type": "string", "default": "CNY" },
    "submitted_amount": { "type": ["number", "null"] },
    "approved": { "type": "boolean", "default": false },
    "approved_amount": {
      "type": ["number", "null"],
      "description": "已批准金额。approved 为 true 且此处为空时，视为等于 submitted_amount。"
    },
    "approval_channel": { "type": "string" },
    "approval_date": { "type": ["string", "null"] },
    "approval_note": { "type": "string" },
    "pay_to_account": {
      "type": ["string", "null"],
      "description": "报销人收款账号。没有就留空，发票写「账号以备案信息为准」。"
    },
    "source": {
      "type": "string",
      "description": "账单来源，例如「支付宝」或「微信支付」。",
      "default": "支付宝"
    },
    "lines": {
      "type": "array",
      "minItems": 1,
      "items": { "$ref": "#/$defs/line" }
    }
  },
  "$defs": {
    "line": {
      "type": "object",
      "additionalProperties": false,
      "required": ["paid_at", "legal_payee", "amount_paid", "status"],
      "properties": {
        "paid_at": {
          "type": "string",
          "description": "账单上的支付时间，带 +08:00，不要再做时区换算。"
        },
        "legal_payee": {
          "type": "string",
          "description": "收款方全称。"
        },
        "merchant_display": {
          "type": "string",
          "description": "账单顶部商户名。与收款方全称相同时可省略。"
        },
        "description": {
          "type": "string",
          "description": "商品说明。与商户名相同时可省略。"
        },
        "user_category": {
          "type": "string",
          "description": "支付宝里用户可改的账单分类。这不是商户类别码。"
        },
        "user_note": { "type": "string", "description": "用户备注。" },
        "order_amount": {
          "type": ["number", "null"],
          "description": "订单金额。账单没有这一行时留空，计算时改用 amount_paid。"
        },
        "discount_amount": { "type": "number", "default": 0 },
        "discount_label": {
          "type": "string",
          "description": "立减名称，例如「建设银行立减」或「遇财神立减」。"
        },
        "amount_paid": {
          "type": "number",
          "description": "实付，写成正数。"
        },
        "payment_method": {
          "type": "string",
          "description": "付款方式原文，例如「建设银行储蓄卡(8188)」。"
        },
        "status": { "type": "string" },
        "acquirer": { "type": "string" },
        "clearing": { "type": "string" },
        "payee_business_note": {
          "type": "string",
          "description": "只有已经核对过的经营范围才填写。不要凭公司名字猜测。"
        },
        "ignore_banners": {
          "type": "array",
          "items": { "type": "string" },
          "description": "账单上的推荐或通知文案，例如「你的信用卡账单有变动」。这些不是付款方式。"
        }
      }
    }
  }
}
```

---

# 三、HTML 模板（原 invoice.template.html）

按占位符填写。条件注释行在输出中删除。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<title>CDL 报销发票 {{invoice_no}}</title>
<style>
  @page { size: A4; margin: 12mm 12mm 12mm; }
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; background: #fff; }
  body {
    font-family: "WenQuanYi Micro Hei", "Droid Sans Fallback", sans-serif;
    color: #1c2430;
    font-size: 10.5px;
    line-height: 1.45;
  }
  .page { width: 186mm; margin: 0 auto; }
  header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    border-bottom: 2.5px solid #0f2744;
    padding-bottom: 8px;
    margin-bottom: 10px;
  }
  .brand-kicker {
    letter-spacing: 0.14em;
    font-size: 9px;
    color: #8a6a2f;
    text-transform: uppercase;
  }
  h1 {
    margin: 2px 0 0;
    font-size: 20px;
    line-height: 1.2;
    color: #0f2744;
    font-weight: 700;
  }
  .subhead { margin-top: 2px; color: #3d4b5c; font-size: 11px; }
  .meta { text-align: right; font-size: 10.5px; line-height: 1.55; }
  .meta b { color: #0f2744; font-weight: 700; }
  .banner {
    background: #f4f1e8;
    color: #6b5420;
    border: 1px solid #e4d7b4;
    padding: 6px 8px;
    margin-bottom: 10px;
    font-size: 10px;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 10px;
  }
  .card {
    border: 1px solid #d7dee8;
    border-radius: 4px;
    padding: 7px 9px;
    min-height: 78px;
  }
  .card h2 {
    margin: 0 0 4px;
    font-size: 9px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #6b7785;
    font-weight: 700;
  }
  .card .name { font-size: 13px; font-weight: 700; color: #0f2744; }
  table { width: 100%; border-collapse: collapse; }
  th {
    text-align: left;
    background: #0f2744;
    color: #fff;
    font-weight: 600;
    font-size: 9.5px;
    padding: 5px 6px;
  }
  th.num, td.num { text-align: right; white-space: nowrap; }
  td {
    vertical-align: top;
    padding: 6px 6px;
    border-bottom: 1px solid #e4e9f0;
    font-size: 10px;
  }
  tr:nth-child(even) td { background: #f7f9fb; }
  .muted { color: #5c6b7a; font-size: 9.5px; }
  .totals {
    margin-top: 8px;
    display: grid;
    grid-template-columns: 1.4fr 0.8fr;
    gap: 8px;
  }
  .notes { font-size: 9.5px; color: #3d4b5c; }
  .notes ol { margin: 4px 0 0; padding-left: 16px; }
  .notes li { margin-bottom: 3px; }
  .sum {
    border: 1px solid #d7dee8;
    border-radius: 4px;
    overflow: hidden;
  }
  .sum row, .sum .row {
    display: flex;
    justify-content: space-between;
    padding: 4px 8px;
    border-bottom: 1px solid #e4e9f0;
  }
  .sum .row:last-child { border-bottom: 0; }
  .sum .due {
    background: #0f2744;
    color: #fff;
    font-weight: 700;
    font-size: 13px;
    padding: 7px 8px;
  }
  footer {
    margin-top: 10px;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 8px;
  }
  .sign {
    border-top: 1px solid #c5ced8;
    padding-top: 4px;
    min-height: 42px;
    font-size: 9.5px;
    color: #5c6b7a;
  }
  .sign strong { display: block; color: #1c2430; font-size: 10.5px; margin-bottom: 8px; }
</style>
</head>
<body>
<div class="page">
  <header>
    <div>
      <div class="brand-kicker">{{payer_name}} · Accounts payable</div>
      <h1>费用报销发票</h1>
      <div class="subhead">Expense reimbursement invoice</div>
    </div>
    <div class="meta">
      <div>发票编号 Invoice no. <b>{{invoice_no}}</b></div>
      <div>开具日期 Issue date <b>{{issue_date}}</b></div>
      <div>币种 Currency <b>{{currency_label}}</b></div>
      <div>状态 Status <b>{{status_label}}</b></div>
    </div>
  </header>

  <div class="banner">
    {{banner_zh}}
    {{banner_en}}
  </div>

  <div class="grid">
    <div class="card">
      <h2>收款人 Claimant</h2>
      <div class="name">{{claimant_name}}</div>
      <div>{{claimant_payment_zh}}</div>
      <div class="muted">{{claimant_payment_en}}</div>
    </div>
    <div class="card">
      <h2>付款方 Payer</h2>
      <div class="name">{{payer_name}}</div>
      <div>{{payer_description_zh}}</div>
      <div class="muted">{{payer_description_en}}</div>
    </div>
    <div class="card">
      <h2>事由 Purpose</h2>
      <div>{{business_purpose}}</div>
      <!-- 没有申报备注时删掉下一行 -->
      <div>申报备注 Note: {{claim_note}}</div>
      <!-- 没有申报费用日期时删掉下一行 -->
      <div class="muted">申报费用日期 Expense date on the form: {{form_expense_date}}</div>
    </div>
    <div class="card">
      <h2>批准 Approval</h2>
      <div>{{approval_channel}}</div>
      <!-- 没有申报金额时删掉下一行 -->
      <div>申报金额 Submitted: {{currency}} {{submitted_amount}}</div>
      <div class="muted">{{approval_detail}}</div>
    </div>
  </div>

  <table>
    <thead>
      <tr>
        <th style="width:6%">#</th>
        <th style="width:22%">支付时间<br/>Paid at (UTC+8)</th>
        <th>收款方与账单说明<br/>Payee and description on the bill</th>
        <th class="num" style="width:16%">实付 {{currency}}<br/>Amount paid</th>
      </tr>
    </thead>
    <tbody>
      {{line_rows}}
    </tbody>
  </table>

  <div class="totals">
    <div class="notes">
      <b>核对与说明 Reconciliation</b>
      <ol>
        {{note_items}}
      </ol>
    </div>
    <div class="sum">
      <div class="row"><span>订单合计</span><span>{{order_total}}</span></div>
      <div class="row"><span>立减</span><span>{{discount_total}}</span></div>
      <div class="row"><span>实付合计</span><span>{{paid_total}}</span></div>
      <!-- 没有申报金额时删掉下一行。已批准时标签用「已批准申报」，未批准时用「申报金额」。 -->
      <div class="row"><span>{{submitted_row_label}}</span><span>{{submitted_amount}}</span></div>
      <div class="row due"><span>应付 {{claimant_name}}</span><span>{{payable}}</span></div>
    </div>
  </div>

  <footer>
    <div class="sign">
      <strong>报销人 Claimant</strong>
      {{claimant_name}}
    </div>
    <div class="sign">
      <strong>渠道批准 Channel approval</strong>
      {{sign_approval}}
    </div>
    <div class="sign">
      <strong>{{payer_name}} 付款确认 Payment</strong>
      {{sign_payment}}
    </div>
  </footer>
</div>
</body>
</html>
```

---

# 四、样例输入 JSON（原 examples/adam-zheng-20261128.json）

```json
{
  "issue_date": "2026-11-28",
  "invoice_suffix": "AZ",
  "claimant_name": "Adam Zheng",
  "payer_name": "CDL",
  "payer_description_zh": "生化设计与蛋白质 Binder / 纳米抗体 AI 设计平台",
  "payer_description_en": "Biochemical design and protein-binder / nanobody AI platform",
  "business_purpose": "Business Travel & Accommodation",
  "claim_note": "trip to China (food)",
  "form_expense_date": "2026-11-27",
  "currency": "CNY",
  "submitted_amount": 3525.0,
  "approved": true,
  "approved_amount": 3525.0,
  "approval_channel": "#reimbursement-application",
  "approval_date": "2026-11-28",
  "approval_note": "审批人已点击 Approve。",
  "pay_to_account": null,
  "source": "支付宝",
  "lines": [
    {
      "paid_at": "2026-11-26T19:46:45+08:00",
      "legal_payee": "上海佳莉雅企业管理有限公司苏州园区分公司",
      "merchant_display": "苏州佳莉雅企业管理有限公司",
      "description": "苏州佳莉雅企业管理有限公司",
      "user_category": "餐饮美食",
      "user_note": "food",
      "order_amount": 1000.0,
      "discount_amount": 0,
      "discount_label": null,
      "amount_paid": 1000.0,
      "payment_method": "建设银行储蓄卡(8188)",
      "status": "交易成功",
      "acquirer": "中国银行股份有限公司银行卡中心",
      "clearing": "中国银联股份有限公司",
      "payee_business_note": "收款方对外经营的是佳莉雅水疗、美容和养生（RE Wellness）"
    },
    {
      "paid_at": "2026-11-26T22:56:39+08:00",
      "legal_payee": "上海佳莉雅企业管理有限公司",
      "merchant_display": "上海佳莉雅企业管理有限公司",
      "description": "经营码交易",
      "user_category": "餐饮美食",
      "user_note": "food",
      "order_amount": 1380.0,
      "discount_amount": 0.03,
      "discount_label": "遇财神立减",
      "amount_paid": 1379.97,
      "payment_method": "建设银行储蓄卡(8188)",
      "status": "交易成功",
      "payee_business_note": "收款方对外经营的是佳莉雅水疗、美容和养生（RE Wellness）"
    },
    {
      "paid_at": "2026-11-28T17:26:08+08:00",
      "legal_payee": "上海御寰实业发展有限公司第一分公司",
      "merchant_display": "上海浦东机场假日酒店",
      "description": "店消费",
      "user_category": "酒店旅游",
      "user_note": "hotel",
      "order_amount": 992.5,
      "discount_amount": 0.1,
      "discount_label": "建设银行立减",
      "amount_paid": 992.4,
      "payment_method": "建设银行储蓄卡(8188)",
      "status": "交易成功",
      "acquirer": "中国银行股份有限公司银行卡中心",
      "clearing": "中国银联股份有限公司"
    },
    {
      "paid_at": "2026-11-28T18:59:09+08:00",
      "legal_payee": "上海御寰实业发展有限公司第一分公司",
      "merchant_display": "上海浦东机场假日酒店",
      "description": "上海浦东机场假日酒店",
      "user_category": "酒店旅游",
      "user_note": "food",
      "order_amount": 153.0,
      "discount_amount": 0.1,
      "discount_label": "建设银行立减",
      "amount_paid": 152.9,
      "payment_method": "建设银行储蓄卡(8188)",
      "status": "交易成功",
      "acquirer": "中国银行股份有限公司银行卡中心",
      "clearing": "中国银联股份有限公司",
      "ignore_banners": ["你的信用卡账单有变动"]
    }
  ]
}
```

---

# 五、样例输出 HTML（原 examples/adam-zheng-20261128.html）

语气、疏密与版式以此为准。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8" />
<title>CDL 报销发票 CDL-EXP-20261128-AZ</title>
<style>
  @page { size: A4; margin: 12mm 12mm 12mm; }
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; background: #fff; }
  body {
    font-family: "WenQuanYi Micro Hei", "Droid Sans Fallback", sans-serif;
    color: #1c2430;
    font-size: 10.5px;
    line-height: 1.45;
  }
  .page { width: 186mm; margin: 0 auto; }
  header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    border-bottom: 2.5px solid #0f2744;
    padding-bottom: 8px;
    margin-bottom: 10px;
  }
  .brand-kicker {
    letter-spacing: 0.14em;
    font-size: 9px;
    color: #8a6a2f;
    text-transform: uppercase;
  }
  h1 {
    margin: 2px 0 0;
    font-size: 20px;
    line-height: 1.2;
    color: #0f2744;
    font-weight: 700;
  }
  .subhead { margin-top: 2px; color: #3d4b5c; font-size: 11px; }
  .meta { text-align: right; font-size: 10.5px; line-height: 1.55; }
  .meta b { color: #0f2744; font-weight: 700; }
  .banner {
    background: #f4f1e8;
    color: #6b5420;
    border: 1px solid #e4d7b4;
    padding: 6px 8px;
    margin-bottom: 10px;
    font-size: 10px;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
    margin-bottom: 10px;
  }
  .card {
    border: 1px solid #d7dee8;
    border-radius: 4px;
    padding: 7px 9px;
    min-height: 78px;
  }
  .card h2 {
    margin: 0 0 4px;
    font-size: 9px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #6b7785;
    font-weight: 700;
  }
  .card .name { font-size: 13px; font-weight: 700; color: #0f2744; }
  table { width: 100%; border-collapse: collapse; }
  th {
    text-align: left;
    background: #0f2744;
    color: #fff;
    font-weight: 600;
    font-size: 9.5px;
    padding: 5px 6px;
  }
  th.num, td.num { text-align: right; white-space: nowrap; }
  td {
    vertical-align: top;
    padding: 6px 6px;
    border-bottom: 1px solid #e4e9f0;
    font-size: 10px;
  }
  tr:nth-child(even) td { background: #f7f9fb; }
  .muted { color: #5c6b7a; font-size: 9.5px; }
  .totals {
    margin-top: 8px;
    display: grid;
    grid-template-columns: 1.4fr 0.8fr;
    gap: 8px;
  }
  .notes { font-size: 9.5px; color: #3d4b5c; }
  .notes ol { margin: 4px 0 0; padding-left: 16px; }
  .notes li { margin-bottom: 3px; }
  .sum {
    border: 1px solid #d7dee8;
    border-radius: 4px;
    overflow: hidden;
  }
  .sum row, .sum .row {
    display: flex;
    justify-content: space-between;
    padding: 4px 8px;
    border-bottom: 1px solid #e4e9f0;
  }
  .sum .row:last-child { border-bottom: 0; }
  .sum .due {
    background: #0f2744;
    color: #fff;
    font-weight: 700;
    font-size: 13px;
    padding: 7px 8px;
  }
  footer {
    margin-top: 10px;
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 8px;
  }
  .sign {
    border-top: 1px solid #c5ced8;
    padding-top: 4px;
    min-height: 42px;
    font-size: 9.5px;
    color: #5c6b7a;
  }
  .sign strong { display: block; color: #1c2430; font-size: 10.5px; margin-bottom: 8px; }
</style>
</head>
<body>
<div class="page">
  <header>
    <div>
      <div class="brand-kicker">CDL · Accounts payable</div>
      <h1>费用报销发票</h1>
      <div class="subhead">Expense reimbursement invoice</div>
    </div>
    <div class="meta">
      <div>发票编号 Invoice no. <b>CDL-EXP-20261128-AZ</b></div>
      <div>开具日期 Issue date <b>2026-11-28</b></div>
      <div>币种 Currency <b>CNY 人民币</b></div>
      <div>状态 Status <b>已批准 Approved</b></div>
    </div>
  </header>

  <div class="banner">
    本文件是根据支付宝支付记录整理的内部报销发票，供 CDL 向 Adam Zheng 支付已批准的差旅费用。它不是中国增值税发票，不能作为进项抵扣凭证。
    This is an internal reimbursement invoice compiled from Alipay payment records. It is not a PRC VAT fapiao.
  </div>

  <div class="grid">
    <div class="card">
      <h2>收款人 Claimant</h2>
      <div class="name">Adam Zheng</div>
      <div>个人垫付，建设银行储蓄卡尾号 8188</div>
      <div class="muted">Personal out-of-pocket · CCB debit ···8188 · 四笔均为交易成功</div>
    </div>
    <div class="card">
      <h2>付款方 Payer</h2>
      <div class="name">CDL</div>
      <div>生化设计与蛋白质 Binder / 纳米抗体 AI 设计平台</div>
      <div class="muted">Biochemical design and protein-binder / nanobody AI platform</div>
    </div>
    <div class="card">
      <h2>事由 Purpose</h2>
      <div>Business Travel &amp; Accommodation</div>
      <div>申报备注 Note: trip to China (food)</div>
      <div class="muted">申报费用日期 Expense date on the form: 2026-11-27</div>
    </div>
    <div class="card">
      <h2>批准 Approval</h2>
      <div>#reimbursement-application</div>
      <div>申报金额 Submitted: CNY 3,525.00</div>
      <div class="muted">2026-11-28 批准。审批人已点击 Approve。</div>
    </div>
  </div>

  <table>
    <thead>
      <tr>
        <th style="width:6%">#</th>
        <th style="width:22%">支付时间<br/>Paid at (UTC+8)</th>
        <th>收款方与账单说明<br/>Payee and description on the bill</th>
        <th class="num" style="width:16%">实付 CNY<br/>Amount paid</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>1</td>
        <td>2026-11-26<br/>19:46:45</td>
        <td>
          上海佳莉雅企业管理有限公司苏州园区分公司
          <div class="muted">账单商户：苏州佳莉雅企业管理有限公司。商品说明同商户名。用户分类：餐饮美食。备注：food。未见立减。</div>
        </td>
        <td class="num">1,000.00</td>
      </tr>
      <tr>
        <td>2</td>
        <td>2026-11-26<br/>22:56:39</td>
        <td>
          上海佳莉雅企业管理有限公司
          <div class="muted">商品说明：经营码交易。订单金额 1,380.00，遇财神立减 0.03。用户分类：餐饮美食。备注：food。</div>
        </td>
        <td class="num">1,379.97</td>
      </tr>
      <tr>
        <td>3</td>
        <td>2026-11-28<br/>17:26:08</td>
        <td>
          上海御寰实业发展有限公司第一分公司
          <div class="muted">账单商户：上海浦东机场假日酒店。商品说明：店消费。订单金额 992.50，建设银行立减 0.10。用户分类：酒店旅游。备注：hotel。</div>
        </td>
        <td class="num">992.40</td>
      </tr>
      <tr>
        <td>4</td>
        <td>2026-11-28<br/>18:59:09</td>
        <td>
          上海御寰实业发展有限公司第一分公司
          <div class="muted">账单商户：上海浦东机场假日酒店。订单金额 153.00，建设银行立减 0.10。用户分类：酒店旅游。备注：food。</div>
        </td>
        <td class="num">152.90</td>
      </tr>
    </tbody>
  </table>

  <div class="totals">
    <div class="notes">
      <b>核对与说明 Reconciliation</b>
      <ol>
        <li>订单金额合计 3,525.50，银行及活动立减 0.23，实付合计 3,525.27。申报并批准的金额是 3,525.00，本发票按批准金额支付，差额 0.27 不在本次支付范围内。</li>
        <li>第 1、2 笔的用户分类和备注是 food。收款方对外经营的是佳莉雅水疗、美容和养生（RE Wellness），不是餐厅。请财务按差旅政策确认后支付。</li>
        <li>第 3、4 笔收款方是假日酒店的运营主体。第 3 笔说明为店消费、备注 hotel；第 4 笔备注 food。申报日期是 11 月 27 日，四笔实际支付落在 11 月 26 日和 11 月 28 日。</li>
        <li>四笔均以同一张个人储蓄卡支付，状态为交易成功。其中三笔显示收单机构为中国银行银行卡中心、清算机构为中国银联。线程未提供 Adam Zheng 的收款账号，请付至其备案账户。</li>
      </ol>
    </div>
    <div class="sum">
      <div class="row"><span>订单合计</span><span>3,525.50</span></div>
      <div class="row"><span>立减</span><span>0.23</span></div>
      <div class="row"><span>实付合计</span><span>3,525.27</span></div>
      <div class="row"><span>已批准申报</span><span>3,525.00</span></div>
      <div class="row due"><span>应付 Adam Zheng</span><span>3,525.00</span></div>
    </div>
  </div>

  <footer>
    <div class="sign">
      <strong>报销人 Claimant</strong>
      Adam Zheng
    </div>
    <div class="sign">
      <strong>渠道批准 Channel approval</strong>
      Approved 2026-11-28
    </div>
    <div class="sign">
      <strong>CDL 付款确认 Payment</strong>
      账号以备案信息为准
    </div>
  </footer>
</div>
</body>
</html>
```
