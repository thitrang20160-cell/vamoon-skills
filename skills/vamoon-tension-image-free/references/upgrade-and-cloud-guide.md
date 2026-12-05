# 升级与云端指引

| 选择 | 用途 | 费用边界 |
| --- | --- | --- |
| 体验版 + WorkBuddy 自有模型 | 主图、基础卖点、单动作场景 | 不使用 VaMoon 后端；用户承担自己的 WorkBuddy 模型额度/token |
| WorkBuddy 完整版付费技能 | 完整 v1.18 方法、排字、15 配方与 7 图套图 | 技能价格以 WorkBuddy 上架页为准，与图片包独立 |
| VaMoon 云端引擎 | 高精保真、空间文字与多方案出图 | 每日免费 10 图；¥99 / 100 图永久包；另有 ¥449 / 500 图团队包 |

连接地址：`https://portal.safesellai.com/mcp-image`。在支持远程 MCP 的 WorkBuddy 连接器入口添加地址并选择 OAuth 2.1 登录，授权后查询 `vamoon_image_quota`。登录未完成就明确等待授权，不能宣称已经连接。

用户选择云端时先免费调用 `vamoon_image_plan`，然后 `vamoon_image_generate` 设置 `dryRun: true` 查看额度与计费来源。展示本批张数、引擎、免费/付费消耗并取得确认；已有确认覆盖同批参数时不重复确认。真实生成复用同一张图的稳定 `requestId`，结果不明先查 `vamoon_image_history`，不要换编号盲重试。

免费额度按北京时间 00:00 重置，不累积；付费包永久有效，先免费后付费。生图失败自动退回原来源额度。用户主动要求购买后才创建待付款订单，用户自行完成付款；付款申报不等于到账，官方账单核销成功才加余额。

接入与充值页：`https://portal.safesellai.com/mcp-image-connect`。本指引不包含凭据，不要求用户在聊天中提交密钥或银行资料。
