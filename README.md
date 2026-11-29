# 检修周转池的单件、借用窗口和采购回传

业务样本由合成记录组成，`records.json` 按收件来源分组，每条原始记录有 `id`。各组会保留晚到、部分确认或有争议的原始来件。

所有`slot`、`days` 使用演练日历半开时段。配对要求由需求项明确给出，`match` 为两件通过制造商适配的组合码。证书仅用于列出的版本、用途和适用时段。供应方 `seen` 为受理号，`cancel_ack` 才可证明撤销，`received` 由收站报到货。保修范围以 `warranty` 的截止日（含当日）、实际装拆用途、件号及原销售方为准。

- `parts` 包含 `id`, `model`, `version`, `match`, `owner`, `status`。
- `certs` 包含 `id`, `version`, `approved`, `days`, `uses`, `revision`。
- `demands` 包含 `id`, `station`, `slot`, `needed`, `pairs`。
- `movements` 包含 `id`, `demand`, `part`, `transfer`, `at`, `holder`。
- `purchase` 包含 `id`, `vendor`, `demand`, `order`, `status`, `at`, `part`。
- `warranty` 包含 `id`, `part`, `warranty_until`, `seller`, `valid_uses`。

使用 Node.js 22.23.4。`npm run records` 查看资料类别和数量，`npm run records -- parts` 查看一组原始内容，`npm test` 检查记录编号及引用。

`npm run reports` 在本机 8081 端口提供回报资料。`GET /reports/P-A` 读取一条 `purchase` 原始报文。`PORT` 可改监听端口。接口逐条提供原始事实，编号不存在时返回 404。

`recorded` 是修订证书进入站点的时点，`supersedes` 指受影响的老证。输送回报 `arrival_rejected` 和 `return_picked_up` 均不代表归库，`inspection_hold` 仍待复检。`vendor_terms` 保存供应方的原订单金额、可申请撤销期限和实付款，不替代供应商的撤销确认。
