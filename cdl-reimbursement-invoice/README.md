# CDL 费用报销发票提示包

这套文件把 2026-11-28 开给 Adam Zheng 的报销发票（`CDL-EXP-20261128-AZ`）固定成模板。之后把新的账单事实交给模型，按同一版式填写。

## 文件

| 文件 | 用途 |
| --- | --- |
| `PROMPT.md` | 交给模型的系统提示。规定填写规则、金额和禁止事项。 |
| `invoice.template.html` | 版式。CSS、栏目顺序、中英标签都在这里，模型只替换占位符。 |
| `input.schema.json` | 账单事实的 JSON 结构。 |
| `examples/adam-zheng-20261128.json` | 样例输入。 |
| `examples/adam-zheng-20261128.html` | 样例输出，也就是已开出的那一页。 |

## 怎么用

1. 把 `PROMPT.md` 全文作为系统提示。
2. 同时给出 `invoice.template.html`，以及一份符合 `input.schema.json` 的 JSON。
3. 需要对照语气和疏密时，附上 `examples/adam-zheng-20261128.html`。
4. 要求模型只返回填好的完整 HTML，不要改 `<style>`。
5. 用支持中文的字体打印成 A4。本机有文泉驿微米黑时：

```bash
google-chrome --headless --disable-gpu --no-sandbox --no-pdf-header-footer \
  --print-to-pdf=invoice.pdf invoice.html
```

字体栈是 `"WenQuanYi Micro Hei", "Droid Sans Fallback", sans-serif`。没有这些字体时，换成 Noto Sans CJK，不要改其余 CSS。

6. **必须把 PDF 上传到触发任务的 Slack 消息列（线程）回复中**，作为文件附件。只发文字说明、PR 链接或仓库路径不算交付完成。用户明确说「先不要传」时可以跳过，但默认必须上传。细节见 `PROMPT.md` 的「交付到 Slack」一节。若上传报频道找不到，先读 `SLACK_UPLOAD.md`：多半是 Slack MCP 登错了工作区，而不是频道没加 Cursor 机器人。

## 模型必须守住的结果

- 这是内部报销发票，不是增值税发票。
- 明细按支付时间从早到晚排列，收款方全称用正文，账单上的商户名、说明、用户分类和备注放在灰色小字里。
- 应付金额不超过实付合计。已经批准、且实付不少于批准额时，应付等于批准额，差额写进核对说明。
- 缺银行账号就写「账号以备案信息为准」，不编造账号、税号、印章或发票代码。
- 生成并打出 PDF 后，默认把 PDF 挂到 Slack 消息列回复里；未上传不得声称已交付。
