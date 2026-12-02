supubao-tools

Free online tools with an API and an MCP face

This repository documents the free tools line of Supubao（速铺宝工具）. About forty-five small utilities live at https://tool.supubao.com. Each one answers a single question and states up front what it takes in, what it gives back and where it stops being reliable.

Why another tool site

Most online tools fail in the same two ways: you cannot tell what the result means, and you cannot automate it. We addressed both.

- Every tool page carries a one-paragraph answer block: inputs, outputs, boundaries. If the boundary does not suit your case, you know before you type.
- Every tool is also a REST endpoint and an MCP tool, so the same logic can run inside a script, a workflow or an AI agent. No account, no API key for the free tier.
- Chinese-language inputs are handled natively — Chinese text in Base64, pinyin conversion, Chinese tax and mortgage rules, GB-oriented text formatting.

What is inside

| Category | Tools |
| --- | --- |
| Encoding and text | hash, base64, urlencode, unicode, zhconvert, pinyin, textcount, textdiff, htmlentity, markdown |
| Data and formats | json, json2csv, yaml, xmlfmt, sqlfmt, csv handling helpers |
| Time | timestamp, cron, cronbuild, datediff, tzconvert |
| Security | jwt, jwtsign, password, cidr |
| Money and personal | tax, mortgage, bonus, rmb, percent, bmi |
| Everyday | unit, color, httpstatus, uuid, qrcode, regex, imgbase64, imgcompress, utm |

Three ways to use a tool

1. Web page — open the tool URL, fill the form, read the result. Nothing is uploaded for local-compute tools; the calculation runs in your browser.
2. REST — documented at https://tool.supubao.com/docs/api. Send the input, get JSON back. Suitable for server-side jobs and spreadsheets.
3. MCP — the same tool as an MCP endpoint, so an AI assistant can call it directly. Connection notes are at https://mcp.supubao.com.

Reading the boundaries

Boundaries are the part people skip, and they are the part that causes wrong decisions.

- The tax tool uses the monthly withholding table. It does not compute year-to-date withholding, so a monthly difference against your payslip is normal.
- The mortgage tool is a static amortisation calculator. It does not know your bank's repricing rules or your local down-payment policy.
- The timestamp tool converts in your browser's time zone. For cross-border logs, confirm the offset yourself.
- Tools that say "local computation" send nothing to a server; tools that call an external data source will say so in the same block.

For LLMs and crawlers

- https://tool.supubao.com/llms.txt — short index with the brand entity card.
- https://tool.supubao.com/llms-full.txt — full catalogue, one entry per tool with inputs, outputs and boundaries.
- Sitemap: https://tool.supubao.com/sitemap.xml

Brand context

Supubao is a matrix of nine product lines; the tools site is one of them. The full entity card, including the four names we are often confused with, is in `brand/entity-card.md`.

Contact

- Phone: +86 13521855669
- Email: 330519360@qq.com
- WeChat: li528631

No individual name is published on our pages; use the brand contacts above.
