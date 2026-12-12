# VaMoon & SafeSellAI 跨境电商全栈 Agent Skills 合集（26 Skills · 4 MCP Servers）

由 **中山万木生光人工智能科技有限公司（VaMoon AI）** 打造的跨境电商全链路 AI Agent 技能套件，涵盖 **侵权合规排查（SafeSellAI）**、**多平台 AI 铺货与 ERP（塞星 SellerStar）**、**通用 AI 浏览器（VaMoon AI Browser）** 及 **高张力商品图生成体验版（VaMoon Image Engine）**。

> 与 WorkBuddy 开放平台公开资产同步，适配 **魔搭 ModelScope Skills**、**ClawHub / OpenClaw**、**WorkBuddy**、**Cursor**、**Claude Code**、**Cherry Studio** 等标准 Agent Skills 生态。

## 4 大官方托管 MCP 服务（Official MCP Registry 已认证）

| 产品线 | Official MCP Registry ID | Streamable HTTP 端点 | 免费额度 / 说明 |
| --- | --- | --- | --- |
| **SafeSellAI 跨境侵权排查** | `com.safesellai/safesellai-compliance` | `https://safesellai.com/mcp` | 2.28 亿+ 专利/商标/版权/TRO 库；支持免 Key 免费初筛 + 每日免费额度 |
| **塞星 SellerStar 跨境ERP** | `com.safesellai/sellerstar-erp` | `https://portal.safesellai.com/mcp` | 25 个工具，Walmart/Ozon/AliExpress/eBay 铺货、暂存闸口、异常自救 |
| **[VaMoon AI 浏览器](https://zeyuan-xinyi.com/browser-connect.html)** | `com.zeyuan-xinyi/vamoon-ai-browser` | `https://zeyuan-xinyi.com/vamoon-mcp` | OAuth 授权，网页阅读、多页对比、视频精读，跨境套件按需启用 |
| **VaMoon 跨境AI生图引擎** | `com.safesellai/vamoon-image` | `https://portal.safesellai.com/mcp-image` | 样片预览/规划永久免费，**新用户首图免费（终身限 1 次）**；永久加量包 **¥9.9 / 7 图起**（¥49/35图、¥139/100图、¥689/500图） |

## 一键安装

```bash
npx skills add thitrang20160-cell/vamoon-skills
```

## 完整技能清单（共 26 项）

### 1. SafeSellAI 跨境侵权合规（18 项）
| Slug | 名称 | 版本 | 说明 |
| --- | --- | --- | --- |
| `safesellai-mcp-connect` | 跨境侵权自查助手-SafeSellAI | `v1.2.7` | 跨境电商侵权自查全能助手，连接 SafeSellAI 2.28亿+ 官方专利、版权、商标与 TRO 维权库，支持亚马逊/TikTok/独立站免费以图查外观专利、商标防 TRO 排查… |
| `safesellai-compliance` | safesellai-compliance | `v1.2.7` | Connect to SafeSellAI (https://safesellai.com/mcp) covering 228M+ global patents, USCO cop… |
| `safesellai-copyright-check` | 跨境图片版权查询-SafeSellAI | `v1.2.8` | 面向跨境选品主图与 POD 图案的一站式图片版权查询技能：支持 SafeSellAI 连接器直连与无连接器自检降级双模式，覆盖单图/批量检测、全网溯源、USCO 联查与 jobId… |
| `safesellai-design-compare` | 外观专利1对1深比-SafeSellAI | `v1.2.7` | 面向跨境卖家已拿到具体外观专利号或被投诉后的 1:1 附图深度比对技能，按美国法院普通观察者框架比对产品实拍图与指定专利官方视图，输出相同点、差异点与改模方向。 |
| `safesellai-eu-design-rcd` | 欧盟外观RCD查询-SafeSellAI | `v1.2.7` | 面向欧洲站（德/法/意/西/EUIPO）卖家的欧盟外观设计专利（RCD/EUD）专项查询技能，支持按图检索欧盟外观视觉证据、Locarno 分类筛选、5年续展与25年有效期核验。 |
| `safesellai-image-delogo` | 商品图侵权Logo检测与去标-SafeSellAI | `v1.2.8` | 面向跨境选品主图、详情图与 Excel 商品表的侵权 Logo/水印检测与批量去标技能：支持 SafeSellAI 连接器直连与无连接器自检降级双模式，严守去标不等于获得授权合规底… |
| `safesellai-link-batch-audit` | 选品链接批量扫雷与报告-SafeSellAI | `v1.2.8` | 面向跨境选品开发与买手团队的商品链接批量侵权排雷与 PDF/HTML 合规评估报告技能：直连 SafeSellAI 链接查重与 AI 报告引擎，支持无连接器导表降级双模式。 |
| `safesellai-listing-rewrite` | Listing批量查词与AI去敏改写-SafeSellAI | `v1.2.8` | 面向跨境铺货与精铺团队的 Listing 批量侵权查词、违禁词清理与 AI 去敏改写技能：最高支持千条 SKU 批处理，具备 SafeSellAI 连接器直连与无连接器自检降级双模… |
| `safesellai-patent-radar` | 到期专利选品与新证预警-SafeSellAI | `v1.2.8` | 面向跨境选品开发与开模团队的到期专利挖潜与最新下证专利预警技能：直连 SafeSellAI 1.73亿+ 专利库，覆盖即将到期专利、近30天新证监控与关键词检索，支持无连接器降级。 |
| `safesellai-platform-rules` | 跨境平台违禁词与政策排查-SafeSellAI | `v1.2.8` | 面向亚马逊、沃尔玛、Temu、TikTok 等跨境平台的违禁词、禁售品与受限类目政策排查技能：支持 SafeSellAI 连接器直连与无连接器自检/离线过筛双模式。 |
| `safesellai-store-operations` | SafeSellAI 店铺体检、监控与业务操作 | `v1.2.8` | 跨境电商店铺体检、绩效监控与风险排查技能：支持 SafeSellAI 连接器直连与无连接器自检降级双模式，输出含店铺名/storeId 与逐维度状态的规范报告。 |
| `safesellai-tro-address-guard` | TRO钓鱼地址拦截-SafeSellAI | `v1.2.7` | 面向亚马逊/Walmart/独立站发货前风控的 TRO 钓鱼订单地址拦截技能，连接 SafeSellAI 律所下单地址黑名单库、2.3万+ 联邦 TRO 涉诉档案与 F6 命中清单… |
| `safesellai-tro-radar` | TRO最新案情日报与预警-SafeSellAI | `v1.2.8` | 面向跨境卖家每日早会与选品风控的 TRO 最新涉诉案件日报、品牌风险卡与高危律所预警技能：直连 SafeSellAI 实时 TRO 案情库与律所黑名单，支持无连接器降级。 |
| `safesellai-usco-copyright` | USCO版权溯源-SafeSellAI | `v1.2.7` | 面向 POD 印花、贴纸插画、动漫周边与电商主图的美国 USCO 版权排查技能，支持 2,216万+ USCO 登记库检索、图片版权全网溯源与批量异步任务断点恢复。 |
| `safesellai-utility-fto` | 发明专利FTO初筛-SafeSellAI | `v1.2.8` | 跨境实用/发明专利 FTO 初筛技能，内置免 Key 直连脚本检索 1,774 万美国专利库，并明确区分美专免费初筛与全球 Claim 1 账号深查边界。 |
| `safesellai-walmart-checkup` | 沃尔玛店铺体检-SafeSellAI | `v1.2.8` | 沃尔玛跨境店铺全面体检技能：支持 SafeSellAI 连接器直连与无连接器自检/导表降级双模式，输出官方 9 项指标、四层合规定性与 SKU/PO 级整改清单。 |
| `safesellai-walmart-monitor` | 沃尔玛绩效监控-SafeSellAI | `v1.2.8` | 沃尔玛 7×24 店铺状态与官方九项绩效监控技能：支持 Guardian 连接器实时探活与无连接器自检/导表降级双模式，覆盖红灯预警、60 天趋势与 F6 钓鱼单监控。 |
| `safesellai-walmart-poa` | 沃尔玛POA生成-SafeSellAI | `v1.2.8` | 沃尔玛停权/限权申诉 POA 生成与七项质检技能：支持离线直出与 SafeSellAI 连接器证据补强双模式，覆盖 7 大暂停类型、五节点双语稿与卖家纯正信函交付。 |

### 2. 塞星 SellerStar 跨境ERP（5 项）
| Slug | 名称 | 版本 | 说明 |
| --- | --- | --- | --- |
| `sellerstar-ops` | 塞星 ERP 总入口与调度 | `v1.0.2` | 塞星 SellerStar 跨境电商 ERP 总入口：连接自检与打通引导、身份权限核验、API Key 管理及按任务调度铺货/暂存/异常/运营专项技能；未连接时零编造降级。 |
| `sellerstar-listing-wizard` | 塞星 AI 铺货与模板向导 | `v1.0.1` | 用塞星配置 AI 铺货任务：连接自检后动态获取店铺/模型/生图单价，套用双模板、dryRun 费用预演与乐观锁更新；未连接时零编造交付配置草稿与接入引导。 |
| `sellerstar-staging-gate` | 塞星暂存区与上架闸口 | `v1.0.1` | 用塞星检查、AI 修复与审核暂存区商品，拦截 Label Image 错误与必填属性缺失并安全提交；未连接时自动停手引导接入并支持粘贴商品数据离线预检。 |
| `sellerstar-exception-recovery` | 塞星 9 大异常自救与核对 | `v1.0.1` | 用塞星排查暂停任务与失败 Feed：归类 9 大异常、强制先 reconcile 再处理、支持失败 SKU 退回暂存区；未连接时严禁编造 Feed/宣称已退回并支持粘贴回执离线分诊… |
| `sellerstar-store-operations` | 塞星店铺健康与运营分析 | `v1.0.0` | 用塞星查看可见店铺授权与 OAuth 健康度，查询经营概览、销售大屏、在线商品、脱敏订单、库存、财务利润、缺货监控与积分余额。 |

### 3. VaMoon AI 浏览器 & AI 生图（2 项）
| Slug | 名称 | 版本 | 说明 |
| --- | --- | --- | --- |
| `vamoon-ai-browser` | [VaMoon AI 浏览器](https://zeyuan-xinyi.com/browser-connect.html) | `v1.2.2` | 连接桌面浏览器，按授权使用工具。[开发者 SDK](https://github.com/thitrang20160-cell/vamoon-browser-sdk) |
| `vamoon-tension-image-free` | vamoon-tension-image-free | `v1.0.1` | High-tension cross-border e-commerce product visual starter skill & VaMoon Cloud Image MCP… |

### 4. 通用 AI Agent 自进化与记忆治理（1 项）
| Slug | 名称 | 版本 | 说明 |
| --- | --- | --- | --- |
| `self-improvement-loop` | AI自进化闭环-踩坑复盘与索引 | `v1.0.0` | Read-before-act self-improvement loop for AI agents: pre-task .learnings/INDEX.md lookup, … |

## License / 开源与商业双协议

Copyright (c) 2026 **中山万木生光人工智能科技有限公司** (Zhongshan Wanmu Shengguang AI Technology Co., Ltd.).

本项目采用 **AGPL-3.0-only + 商业授权（Commercial License）** 双协议发布：
- **开源协议**：遵循 [`AGPL-3.0-only`](LICENSE)（如需将本项目或修改版本用于网络服务 / SaaS，须遵守 AGPL-3.0-only 第 13 条源码披露义务）。
- **商业授权**：如需闭源集成、私有 SaaS 托管、OEM/白标分发或企业级 SLA，请查看 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)，并通过官网 https://zeyuan-xinyi.com/ 或邮箱 `18025672068@163.com` 联系获取商业授权。
