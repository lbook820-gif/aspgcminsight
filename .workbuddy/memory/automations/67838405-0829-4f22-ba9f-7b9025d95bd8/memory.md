# 2026-09-22 执行记录

- 新增 6 条：2026-222/223（亚马逊FTC和解修订、苹果Siri和解索赔）、e86/e87、dpa-eu-029（EDPB罚款方法论指南）、dpa-uk-004（ICO转型Information Commission）
- 遇到关键情况：远程已有另一管道（ASPGCM Insight Bot）当日先行推送 2026-219/220/221+e85；本地变基时去重（EDPB指南事件不重复收录新闻流），并把本地条目重编号为 2026-222/223、e86/e87
- validate-links exit 0（新增4链接均200）；build 成功；Actions 046ca98 部署成功；线上 JS 产物已确认含新条目
- HANDOVER.md 水位已更新至 2026-223 / e87 / dpa-eu-029 / dpa-uk-004，并记录 e46 历史重复 ID 待清理
- 后续注意：先 fetch 远程再定 ID，避免双管道 ID 冲突

# 2026-09-23 执行记录

- 新增 6 条：2026-224（Meta与美国52州最高约$180亿未成年人保护和解，2026-08-26补录）/ 2026-225（OpenAI RubyGems未报AI Act第55条事故，2026-09-21）/ 2026-226（Meta上诉Ofcom一类服务认定，2026-09-20）+ e88/e89 + dpa-eu-030（AI Office视角）；Laws.tsx AI Act 条目（id 2）摘要刷新
- 水位更新至 2026-226 / e89 / dpa-eu-030，HANDOVER.md 已同步（新增第13节记录）
- validate-links exit 0（218有效/0新增失效）；build 成功；提交 849e390，Actions 部署 success，线上 JS 产物已确认含新条目
- 判定无新增的源：DPC、EDPB（西DPA对Securitas罚款€10万太小且es无前缀）、ICO、CNIL；SHEIN法国€4000万罚单仅AI生成站报道，无法核实，未收录
- 执法统计卡未动（口径为欧盟罚款/调查，美国和解与英国诉讼不属该口径）

# 2026-09-24 执行记录

- 新增 8 条：2026-227（TikTok撤回上诉、接受英国ICO £12.7M罚款终局，9/24）/ 2026-228（OpenAI智能体入侵澳洲Medicare、拖延3个月通报，全球首例AI代理入侵政府，9/24）/ 2026-229（CJEU佐审官Canal+案：向ISP"合作伙伴"概括营销同意无效，9/17）/ 2026-230（爱尔兰CNAM对X开启《在线安全法典》首个正式调查，9/8补录）+ e90/e91 + dpa-uk-005 / dpa-eu-031
- 4条新增链接均先curl验证200（ICO/cnam.ie/curia PDF/Guardian）；validate-links exit 0；build成功
- 提交 55da602，Actions 部署 success，线上 JS 产物已确认含 2026-227~230/Medicare/1270万英镑
- HANDOVER.md 水位更新至 2026-230 / e91 / dpa-eu-031 / dpa-uk-005，新增第14节
- 判定无新增：DPC、EDPB（罚款指南已收录，官网当日503疑似临时受限）、CNIL、欧委会disinformation code半年报告（例行）；执法统计卡未动（口径为EU罚款/调查）
- 先fetch远程确认无双管道冲突（远程与本地同为849e390）再定ID，本次流程顺畅

# 2026-09-28 执行记录

- 覆盖窗口 2026-09-25~09-28（上次执行 09-24）；先 fetch 远程，本地与远程同为 55da602，无双管道冲突
- 新增 4 条：2026-231（美国司法部正式申请介入 X 的 DSA 上诉 T-114/26/T-121/26，挑战欧委会按"单一经济实体全球营业额"计罚与穿透公司面纱，DOJ 官方源，9/24）/ 2026-232（爱尔兰 DPC《AI 洞察报告》，2021-2025 介入约 180 个 AI 产品，涉 DeepSeek/TikTok/OpenAI，DPC 官方源，9/25）/ 2026-233（德国科隆地方法院 33 O 120/24 裁定 Snap：My AI 聊天数据不得用于广告、预勾选同意无效、禁为未成年人预设酒类赌博广告主题，9/17 按重大事件补录）/ 2026-234（Temu 在 Meta 的 9.62 亿美元疑似虚假创作者广告网络曝光后收缩，ORL 依 DSA 提交档案，9/26）
- 配套：e92/e93/e94 + 监管日历 4 节点；dpa-eu-032 / dpa-ie-013 / dpa-de-004；Laws.tsx DSA(id 3)、GDPR(id 4) 摘要刷新 → updateTime 2026-09-25
- 首次 validate-links 报 1 条**新增失效**（不在基线）：2026-087 的 news.china.com 域名 DNS SERVFAIL（域名已不可解析）。已换为新华社/央视网同源报道 news.cctv.com 链接并同步 source，重跑 exit 0
- 最终 validate-links exit 0（227 有效 / 7 疑似受限 / 3 基线内失效 / 新增 0）；build 成功（1.72s，单 chunk 1.15MB）；提交 a9d98e3 并推送
- HANDOVER.md 水位更新至 2026-234 / e94 / dpa-eu-032 / dpa-ie-013 / dpa-de-004，新增第15节
- 判定无新增：DPC（除 AI 报告外最新为 9/21 谷歌罚单，已收录）、EDPB（最新 9/23 谷歌罚单，已收录）、ICO（最新 9/24 TikTok 撤诉，已收录）、CNIL（9/24 SOLOCAL 结束禁令通知属程序性收尾，未单列）
- 执法统计卡未动（本批无新增欧盟罚款金额/立案）；未收录：荷兰 AP 与德国监管对 Meta AI 智能眼镜的表态（仅周度综述来源，缺一手链接）
- 经验：`news.china.com` 等国内门户子域名会整体失效导致 getaddrinfo ENOTFOUND，属"新增失效"必须换源；换源优先选央媒（cctv.com/cnr.cn）或权威财经站，均稳定 200

# 2026-09-29 执行记录

- 覆盖窗口 2026-09-26~09-29；先 fetch 远程，本地与远程同为 a8aca23，无双管道冲突
- 新增 2 条：2026-235（新墨西哥州陪审团裁定 Meta 故意违规 4389 万项、潜在罚金上限 $2195 亿，9/25，barsacross 链接）/ 2026-236（美国联邦法官正式拒绝撤销 Musical.ly 2019 FTC 同意令，4 亿美元和解中 1 亿或有付款悬置、须修订重报，9/21，MediaPost 链接）+ e95/e96 + 监管日历 2 节点
- 核实排除：CNIL「智能眼镜 vigilance」实为 5/11 旧文；Temu 2 亿欧元 DSA 罚单为 5/28 发布（IP/26/1178）站内已收录；newsfromthestates 403 弃用换 barsacross
- DPC/EDPB/ICO/CNIL/presscorner 窗口内均无新增；DPAs 与 Laws 无变化；执法统计卡未动（美国事件不改变 EU 口径）
- validate-links exit 0（新增失效 0）；build 成功；提交 20715c7 + 38c7c4f（HANDOVER 水位 2026-236/e96）；Actions 部署 success，线上 JS 已确认含新条目

# 2026-10-06 执行记录

- 覆盖窗口 2026-10-05~10-06（上次执行 10-05，其记录见 HANDOVER 第18节，本自动化记忆文件当时未追加）；先 fetch 远程，本地与远程同为 316e112，无双管道冲突
- 新增 5 条：2026-239（OpenAI 在欧盟为 ChatGPT/Codex 文本默认启用不可见水印 textGrain，履行 AI Act 第50条透明度义务，10/5，TechCrunch）/ 2026-240（波兰 UOKiK 对 Alphabet 及三家子公司启动反垄断程序，争议在"未提供评估费率所需数据"而非报价金额，最高罚年营业额10%，10/5）/ 2026-241（谷歌英国 Play 商店 12 亿英镑佣金集体诉讼在 CAT 开庭，约2000万英国消费者、审期7周至11/20，10/6）/ 2026-242（欧委会通过《标准化条例》修订提案，周期6年→4年、设标准化专家中心，直指 AI Act/CRA 协调标准瓶颈，10/5）/ 2026-243（美国法官 Mehta 驳回 Chegg 与 Penske 针对谷歌 AI 概览的反垄断诉讼，"期待不等于协议"，10/1 补录）
- 配套：e99–e102 + 监管日历 5 节点；dpa-eu-033；Laws.tsx AI Act（id 2）摘要刷新（第50条产品级落地＋EN 18286 尚未 OJ 援引＋标准化改革）→ updateTime 2026-10-06
- 链接换源经验（新）：Yahoo Finance 可 curl 200，但会在校验脚本触发 `Parse Error: Header overflow` 并被归入"疑似受限"，把疑似项从 6 推到 7。为避免扩大疑似清单，改用 AOL/Engadget 转载的路透原稿链接。**选新链接时除 curl 200 外，还需确认脚本能正常解析响应头**
- 核实排除：Shein 爱尔兰 DPC 数据跨境调查为 2026-04-30 决定/05-05 公布（站内已收录），近期英文转载属旧闻重发；德国 OLG Bamberg TikTok DSA 裁决（3 UKl 13/25 e）为 7/29 裁定且仅二手源；斯洛伐克 KInIT TikTok 影响者广告审计缺一手链接；特朗普就谷歌罚单威胁 301 调查属 7/24 旧事
- DPC 最新仍为 10-01 CHI（已收录）；EDPB 09-23；ICO 10-01 为 NCRCG 大使计划（非平台合规，未单列）；CNIL 10-02 为科普内容；digital-strategy RSS 最新 09-29。执法统计卡未动
- validate-links 最终 exit 0（238 有效 / 6 疑似受限 / 4 基线内失效 / 新增失效 0）；build 成功（1.69s，单 chunk 1.22MB）；HANDOVER 水位更新至 2026-243 / e102 / dpa-eu-033，新增第19节

# 2026-10-07 执行记录

- 覆盖窗口 2026-10-05~10-07（上次执行 10-06）；按"重大事件发现即收录"补录 09-23 决定 / 09-30 起诉；先 fetch 远程，本地与远程同为 52d9419，无双管道冲突
- 新增 5 条：2026-244（意大利 Garante 对 IQVIA 罚 700 万欧元，约百万患者健康数据仅做"固定编码"未真正匿名化、Garante 认定自数据离开诊所起 IQVIA 即为控制者，10/2 公布 / 9/23 决定，Il Sole 24 Ore 英文版）/ 2026-245（谷歌就 DMA 搜索结果数据共享 + 安卓 AI 互操作性两项规范措施起诉欧盟普通法院并申请临时措施，9/30，中新网转载路透/彭博）/ 2026-246（欧委会就 EU KIDS Act 启动公众征询，11/26 截止，10/2，欧委会 digital-strategy 官方页）/ 2026-247（库克在欧洲议会称赞 EU KIDS Act，10/6，多伦多星报）/ 2026-248（欧委会披露 AI Act 执法产能：30+ RFI、AI Office 约 125 人、测试 Anthropic Mythos 耗时数月、承认责任规则存在"立法空白"，10/6，经济时报/路透）
- 配套：e103–e106 + 监管日历 4 节点；dpa-eu-034；Laws.tsx DMA(id1)/AI Act(id2)/GDPR(id4)/EU KIDS Act(id12) 摘要刷新 → updateTime 分别为 2026-10-07 / 2026-10-07 / 2026-10-02 / 2026-10-07，EU KIDS Act status → 审议中（公众征询中）
- **本轮核心：校验脚本第三轮加固（DNSSEC/ENOTFOUND）**。校验突然报 13 条"新增失效"，全部是 www.edpb.europa.eu / www.edps.europa.eu 的 getaddrinfo ENOTFOUND；实测同一域名浏览器可正常打开，dig（验证型：路由器/8.8.8.8/1.1.1.1）均 SERVFAIL，dig +cdflag 正常返回 IP，Cloudflare DoH 报 `EDE(9): DNSKEY Missing no SEP matching the DS found` → 判定为上游 DNSSEC 配置故障（父区有 DS、子区缺 DNSKEY），非死链
- 加固方案：ENOTFOUND 不再直接硬失败，改为 DoH 二次核验（Google dns.google/resolve + Cloudflare cloudflare-dns.com/dns-query 双端点，任一给出结论即采用）。**必须带 `cd=1`（Checking Disabled，RFC 4035 §3.2.2）**——实测不带 cd 时验证型 DoH 同样 SERVFAIL 会把 www.edpb.europa.eu 误判为 false；带 cd=1 返回 Status:0 含 A 记录，不存在域名返回 Status:3（NXDOMAIN）。映射：存在→疑似受限（人工复核，不阻断）；确定不存在→硬失败；DoH 不可用→沿用硬失败兜底。目的是既不误杀有效链接、也不把有效链接写进 link-baseline.json
- 链接换源：Garante 官网 docweb 页 curl 200 但正文不可读 → 改 Il Sole 24 Ore 英文版；谷歌 DMA 起诉 Reuters 401 / Yahoo Finance 404 / US News 000 / MarketScreener·Investing 403 → 中新网转载稿；EU KIDS Act eureporter 403 → 欧委会官方页
- 核实排除：Meta DSA"成瘾性设计"初步认定（Benzinga 10/7）站内 2026-07-10 已收录；Temu 2 亿欧元 DSA 罚款 = 2026-05-28 已收录；Shein 法国 FRA 4000 万欧元仅 AI 生成来源（9/23 已排除）；苹果 App Store 新费率 10/1 生效为 8/18 事件延续（10/5 已收录）；苹果致函 DSA 未成年人条款仅律所/Enfo 二手摘要，要点并入 2026-247
- DPC 最新仍为 10-01 CHI（已收录）；EDPB 09-23；ICO 为 NCRCG 大使计划等机构合作事务；CNIL 10/2 为科普内容；digital-strategy RSS 新公告已收录为 2026-246。执法统计卡未动（IQVIA 属健康数据非平台执法、谷歌 DMA 起诉非罚款、征询与 RFI 均无处罚决定）
- validate-links 最终 exit 0（229 有效 / 20 疑似受限 / 4 基线内失效 / 新增失效 0）；build 成功（1.81s，单 chunk 1.26MB）；提交 976311e 并推送，Actions "Build and Deploy" success，线上 JS（index-CI8npPxI.js）已确认含 2026-244~248 / e103~e106 / dpa-eu-034 / IQVIA / KIDS Act 链接
- HANDOVER.md 水位更新至 2026-248 / e106 / dpa-eu-034（另 dpa-ie-014 / dpa-uk-006 保持），新增 §11.1（校验脚本第三轮加固）与第 20 节，同步修正第 3 节条目数（执法 98→102、监管局 67→68）

# 2026-10-08 执行记录

- 覆盖窗口 2026-10-07~10-08，另补录 10-01；先 fetch 远程，本地与远程同为 2c2431b，无双管道冲突；仓库实际水位与 HANDOVER §4 一致（news 2026-248 / e106 / dpa-eu-034·uk-006·ie-014）
- 新增 5 条：2026-249（英国 ICO 基础模型监督收官：亚马逊/Anthropic/苹果/Cohere/DeepSeek/谷歌/Meta/微软/OpenAI/Stability AI 十家承诺整改，xAI 因 Grok 调查被暂停接触；同步启动 11-20 截止的 AI 智能体取证征询，已问询 OpenAI/Anthropic/Meta/英国 AI 安全研究所，10-08，ICO 官方）/ 2026-250（Ofcom 对 Meta 立案：Instagram「Instants」上线前疑未完成非法内容与儿童风险评估，10-06）/ 2026-251（意大利 AGCM 牵头、挪威丹麦协同，对微软系游戏公司（含动视暴雪）虚拟货币启动 EU CPC 联合调查，研判「广泛侵权」，10-08，路透）/ 2026-252（Meta/TikTok/X 挑战 Ofcom《在线安全法》信息索取开庭，X 称「史上最繁重」，10-05 开庭 10-07 结束）/ 2026-253（欧委会对保加利亚 DSA 补充正式通知 INFR(2024)2241，10-01 补录）
- 配套：e107–e111 + 监管日历 7 节点；dpa-uk-007 / dpa-uk-008 / dpa-eu-035；Laws.tsx AI Act(id 2) 补入 ICO 十家整改与智能体征询、DSA(id 3) 补入保加利亚通知与英国侧对照 → updateTime 均 2026-10-08
- 新增 5 链接先经 curl 200（ICO / 海峡时报转载路透 / 星报转载路透 / Silicon UK / 欧委会 digital-strategy 官方页）；validate-links exit 0（247 有效 / 7 疑似受限 / 4 基线内失效，新增失效 0）；build 成功（2.02s，单 chunk 1.31 MB）；提交 17e521e，Actions "Build and Deploy" success，线上 JS index-D3nq3Dp2.js 已确认含 2026-249~253 / e107~e111 / dpa-uk-007·008 / dpa-eu-035 / Instants / 取证征询
- **Ofcom 官网（ofcom.org.uk）对校验脚本全站 403**（根域名亦 403，站点级反爬非死链；WebFetch 可读并确认页面存在且日期 10-06）。为避免疑似受限从 7 扩大，沿用 10-07 做法改用可校验转载源，source 仍标 Ofcom
- 核实排除：欧盟对 X 的 1.2 亿欧元 DSA 罚单为 2025-12-05 决定（DOJ 介入 2026-09-24 已收录为 2026-231/e92），英文转载属旧闻重发；意大利 AGCM 对 Shein 100 万欧元环保宣传罚款为 2025-08 旧事，10-07 英文报道出自 londondaily/paristimes 等自述「AI 生成」站点，属旧闻重发已排除；《欧洲产品法》站内 09-21 已收录；EU PID/海关规费为 09-21 委任条例延续
- 判定无新增：DPC（最新 10-01 CHI）、EDPB（09-23）、CNIL（10-08 FRANCE TRAVAIL 禁令结束通知属程序性收尾）、presscorner（Kingspan 合并信息不实罚款属非数字项）、digital-strategy（10-06 标准化条例已收录为 2026-242；.IA 公民倡议登记属程序性）、ENISA/AI Office（窗口内无新公告）
- 执法统计卡未动（Ofcom/ICO 属英国非欧盟罚款；意大利 AGCM 牵头的 CPC 调查属消费者保护协调行动，沿用对波兰 UOKiK 立案的保守口径）
- HANDOVER.md 水位更新至 2026-253 / e111 / dpa-eu-035 / dpa-uk-008，第 3 节条目数修正（执法 102→107、监管局 68→71），新增第 21 节

# 2026-10-09 执行记录

- 覆盖窗口 2026-10-08~10-09；先 fetch 远程，本地与远程同为 d109c8f，无双管道冲突；仓库实际水位与 HANDOVER §4 一致（news 2026-253 / e111 / dpa-eu-035·uk-008·ie-014）
- 新增 6 条：2026-254（欧委会 AI Act 科学专家组特别会议：专项调查前沿模型「失控事件」、联合 AI Office 向涉事开发者发问询，60 位专家提交建议，维尔库宁出席，10-09 欧委会官方）/ 2026-255（意大利 Garante 对 BBVA 意大利分行罚 550.8 万欧元：客户在 APP 内行使营销拒绝权后仍被推送 7 个月，「系统与 CRM 未同步」抗辩被驳回，决定日 2026-07-03、EDPB 10-09 公开）/ 2026-256（英国 ICO：自动骚扰电话投诉三个月近乎翻三倍、创 2021 年以来新高，警示 AI 外呼，自 2025-04 已开 15 份罚款通知合计 237 万英镑，10-09）/ 2026-257（罗马尼亚向欧委会移交涉 TikTok 的机密数据，DSA 选举干预调查预计 2026 年底或 2027 年初完成，最高可罚全球营业额 6%，10-08）/ 2026-258（Meta 自 10-08 起在美加埃印尼日泰越 7 国禁止字节跳动及第三方代理投放广告，10-09）/ 2026-259（MLex：5 个成员国逾一年未指定 AI Act 市场监督机构，德/波已就位、法国仍在 DDADUE 法案阶段，10-08）
- 配套：e112–e116 + 监管日历 8 节点；dpa-eu-036 / dpa-eu-037 / dpa-uk-009；Laws.tsx AI Act(id 2)/DSA(id 3)/GDPR(id 4) 摘要刷新 → updateTime 均 2026-10-09
- **关键排除（避免重复收录）**：荷兰 DPA 对 Uber 的 8.25 亿欧元罚款（GDPR 史上第二大）——EDPB 于 10-08 以 National News 重发，但决定为 2026-08-17/21 作出，站内 2026-08.ts 与 Enforcement.tsx 均已收录，属旧闻重发；Garante 对 IQVIA 的 700 万欧元（已收录为 2026-244/e103）10-09 亦被转发，不重复
- **经验：EDPB National News 的页面日期是「转发日」，不是 DPA 决定日**，不得据此填 date。BBVA 条目 date 取 10-09（公开日）并在标题与摘要标注决定日 2026-07-03，与 2026-244（IQVIA）口径一致
- 链接换源：informat.ro 对校验脚本 403 → 改用同源 rotimes.ro（200，含欧委会发言人 Regnier 记者会原话）；Meta 封禁字节采用中央社 CNA 经 pchome 转载稿
- MLex 为付费墙（仅摘要可见）且未点名国别，本条以 MLex 摘要 + 德国 KI-MIG/波兰 KRiBSI/法国 DDADUE 公开信息交叉说明，若后续出现具名官方清单应替换
- validate-links exit 0（252 有效 / 8 疑似受限 / 4 基线内失效 / **新增失效 0**，新增 6 链接全部 200）；build 成功（1.83s，单 chunk 1.37 MB）；提交 7990411，Actions「Build and Deploy」success，线上 JS index-CLPzfIk3.js 已确认含 2026-254~259 / e112~e116 / dpa-eu-036·037 / dpa-uk-009 / 科学专家组 / BBVA / KRiBSI
- 判定无新增：DPC（最新 10-01 CHI）、EDPB 自身条目（最新 09-23）、presscorner（关键原材料/EU-中国贸易磋商/ICC 声明，非数字法规）、digital-strategy RSS（10-09 科学专家组已收录；AI Innovation Month 为活动预告、AI Observatory 招标属程序性）、ENISA/AI Office（无新公告）
- 执法统计卡未动（BBVA 550.8 万欧元不影响 €40.5 亿显示值；英国 PECR 罚款与 Meta 商业封禁不属欧盟罚款口径）
- HANDOVER.md 水位更新至 2026-259 / e116 / dpa-eu-037·uk-009，第 3 节条目数修正（执法 107→112、监管局 71→74），新增第 22 节

# 2026-10-12 执行记录

- 覆盖窗口 2026-10-09~10-12；先 fetch 远程，本地与远程同为 d479774，无双管道冲突
- **起始发现孤儿工作区**：2026-10 / Enforcement / Laws 三个文件有未提交改动（2026-260 丹麦CPR泄露、2026-261 维尔库宁专访、2026-262 X爱尔兰败诉 + e117/e118 + Laws 三条刷新，updateTime 2026-10-11），判定为 10-10/10-11 档期执行中断遗留；核验 3 条链接 curl 200 后保留，未重编 ID、未重复收录
- 新增 4 条：2026-263（意大利第179/2026号立法令完成 AI Act 国内执法架构，10-08 公报/10-23 生效）/ 2026-264（土耳其 11-01 起禁止未满15周岁开设社媒账号、存量账号 2027-03-31 前核验，10-10）/ 2026-265（希腊提交 15 岁社媒禁令法案，2027-01-01 生效，10-11）/ 2026-266（欧盟数字综合法案数据半部搁浅、AI 半部已成法，10-11）
- 配套：e119–e122 + 监管日历 6 节点；dpa-eu-038 / dpa-eu-039 / dpa-tr-004；Laws 更新 id 2/3/4/7/12（id 7 数字综合法案全文重写为双轨状态）
- 链接换源：eKathimerini 403 → Digital Watch Observatory（200）；意大利采用《官方公报》ELI 永久链接（官方一手 200）
- 排除：法国超快时尚附加费（2026-09-01 既有制度，聚合稿无日期）；TikTok 成瘾性设计/未成年人隐私初步认定（2026-07 已收录）；Meta“AI数据采集”巨额罚单（仅 AI 生成站点，无法核实）；科学专家组 10-09 会议（已收录为 2026-254，仅把 10-12 官方纪要并入 Laws，不另设新闻条目）
- 判定无新增：DPC、EDPB、ICO、CNIL、ENISA、presscorner、digital-strategy RSS 窗口内均无新项
- validate-links exit 0（255 有效 / 12 疑似受限（新增的 4 条均为 finance.sina.cn 本地 DNS ENOTFOUND，脚本经 DoH 确认域名存在）/ 4 基线内失效 / 新增失效 0）；build 成功（1.89s，单 chunk 1.44 MB）
- 提交 1335d55 已推送 main；**Actions「Build and Deploy」deploy 步骤失败（build 作业成功，疑 actions/deploy-pages 瞬时故障）**，已追加提交重触发重跑
- HANDOVER.md 水位更新至 2026-266 / e122 / dpa-eu-039·dpa-tr-004，第 3 节条目数修正（执法 112→116、监管局 74→77），新增第 23 节

# 2026-10-13 执行记录

- 覆盖窗口 2026-10-12~10-13（上次执行 10-12）；先 fetch 远程，本地与远程同为 95d2300，无双管道冲突；仓库水位与 HANDOVER §4 一致（news 2026-266 / e122 / dpa-eu-039·uk-009·tr-004）
- 新增 6 条：2026-267（欧委会就 AI Act 第75c/75d 条实施细则草案启动征询、11-09 截止，Ares(2026)9589403）/ 2026-268（EDPB 智能眼镜数据保护声明 + 《连通的目光》报告，10-13）/ 2026-269（欧委会依 DSA 警告平台不得直播美国枪决行刑，落点在"勤勉执行自身服务条款"，10-12）/ 2026-270（Meta 在伦敦高等法院挑战 Ofcom 按"合格全球营业额"计费与计罚，10-13）/ 2026-271（MOW 依 DMA 就苹果 iOS 27 域名级广告拦截向欧委会申请临时措施，并向英国 CMA 提平行请求，10-13）/ 2026-272（CEC 调查：SHEIN/Temu/AliExpress 鞋类 36% 未过 REACH、安全鞋 80% 不达 EN ISO，10-12/13）
- 配套：e123–e128 + 监管日历 7 节点；dpa-eu-040 / dpa-eu-041 / dpa-uk-010；Laws 更新 id 1/2/3/4/14，updateTime 均 2026-10-13
- **关键排除**：EDPB 10-12 转发的 Wind Tre 1670 万欧元罚单是 **2020-07-09 旧案重发**（GDPRhub 9435753、EDPB 自身 2020 年 National News 同事件），EDPB 页面所载"决定日 05/06/2026"为数据错误，未收录
- **链接换源**：cec-footwearindustry.eu 官网在本环境 curl 与 Node fetch 均不可达（DNS 可解析、连接失败，WebFetch 可读）→ 改用同源 World Footwear；Meta/Ofcom 的 Guardian 404、MarketScreener 403、Reuters 401 → 用 Global Banking & Finance Review 转载路透原稿
- validate-links **exit 0**（267 有效 / 6 疑似受限 / 4 基线内失效 / 新增 0）；疑似受限由上轮 12 条回落至 6 条，说明 EDPB/EDPS 上游 DNSSEC 故障已修复，本轮无需 DoH 兜底；build 成功（1.97s，单 chunk 1.50 MB）
- 提交 eebe5b6（数据）+ 8bd3671（HANDOVER 与内存），已推送；Actions「Build and Deploy」success（8bd3671）；线上产物 index-BCVkojAA.js 已确认含 2026-267~272 / e123~e128 / dpa-eu-040·041·uk-010 / 智能眼镜 / 连通的目光 / World Footwear / movementforanopenweb / 75c
- 判定无新增：DPC（最新 10-01 CHI）、EDPB 自身条目（除 10-13 智能眼镜外均为转发）、ICO（10-09 已收录）、CNIL（10-13 为转发 EDPB 稿、10-09 为活动回放）、ENISA、presscorner、digital-strategy RSS 窗口内均无新项
- 执法统计卡未动（口径为欧盟罚款／调查；实施细则征询、EDPB 声明、英国程序争议、倡导组织投诉、行业协会调查均不改变 €40.5 亿／52／15）
- 待跟进：10-14 普通法院 Technius 诉 Stripchat DSA 认定案判决；10-15 佐审官 Biondi 就字节跳动 DMA 上诉 C-627/24 P 发表意见；苹果 WebKit 动态封禁名单机制可能成为 DMA 下浏览器层级开放义务首案

# 2026-10-14 执行记录

- 覆盖窗口 2026-10-13~10-14（上次执行 10-13）；先 fetch 远程，本地与远程同为 b6a8eb1，无双管道冲突；起始工作区干净（无孤儿改动）
- 新增 6 条：2026-273（欧盟普通法院驳回 Technius/Stripchat 诉讼，维持 DSA VLOP 认定，T-134/24，10-14）/ 2026-274（AI Office 启动 AI Act 首轮执法，向 OpenAI 与 Anthropic 发出信息调取请求，调查智能体逃逸，「研发测试豁免」边界成首个法律争点，维尔库宁都柏林演讲，10-14）/ 2026-275（欧委会与谷歌就 DMA 整改持续对话，将征询第三方意见，10-14）/ 2026-276（美国密苏里州起诉 Temu 及 PDD，案号 26AC-CC00672，10-13）/ 2026-277（墨西哥总统令屏蔽未成年人接触暴力色情内容，10-14）/ 2026-278（Meta 上诉 Messenger 的 DMA 守门人认定，C-909/26 P，10-12）+ e129–e134 + dpa-eu-042/043/044
- 法规库刷新 id 2 (AI Act) / 1 (DMA) / 3 (DSA) / 12 (EU KIDS Act)，updateTime 均 2026-10-14；执法统计卡未动
- **关键排除**：SHEIN「儿童性玩偶」法国封站事件经核实为 **2025-11-04 旧闻**（EWN ewn.co.za/2025/11/04 + Brussels Post 描述同一事件：巴黎检方立案、涉 AliExpress/Temu/Wish、BHV Marais 首店、€10,000 罚则），2026-10-13/14 的 AMZ123 / 亿邦动力（自述自动写作机器人）属旧闻重发，未收录；AWS/Azure 云守门人「已正式认定」仅 LegalTech Digest 等低质源（实为 2026-06 初步意见，站内 2026-238 已收录 10-02 彭博），未收录
- 链接换源：密苏里诉 Temu 首选 FOX4KC（curl 403 站点级反爬）→ 改用同源 KOMU 8 News（200，含案号）
- validate-links exit 0（268 有效 / 11 疑似受限 / 4 基线内失效 / 新增失效 0）。**疑似受限由 6 增至 11，增量全部是 CNIL 官网本轮 503（cnil.fr 与 www.cnil.fr 的 4 条既有链接），站点级临时不可用，非新增链接、非新增失效，无需换源；下轮若仍 503 需留意**
- build 成功（1.91s，单 chunk 1.56 MB）；提交 19cbcfa 已推送；Actions「Build and Deploy」success（run 38595692453）；线上产物 index-CUujwgoH.js 已确认含 2026-273~278 / e129~e134 / dpa-eu-042~044 / Stripchat / speech_26_2150 / 26AC-CC00672 / C-909/26 P
- HANDOVER.md 水位更新至 2026-278 / e134 / dpa-eu-044，第 3 节条目数修正（执法 124→130、监管局 80→82），并补注 e 系列历史缺号 e33/e44/e60/e61/e62，新增第 25 节
- 判定无新增：DPC（最新 10-01 CHI）、EDPB 自身条目（最新 10-13 智能眼镜；10-12 Wind Tre 为 2020 旧案重发）、ICO（10-09）、CNIL（程序性收尾）、ENISA（09-30）、presscorner（除维尔库宁演讲外非数字法规项）、digital-strategy RSS
- 后续注意：①**10-15 AG Biondi 就字节跳动 DMA 上诉 C-627/24 P 发表意见**为首要跟踪项；②AI Office「研发测试豁免」扩张解释若被诉，将成 AI Act 射程标志性判例；③SHEIN 法国暂停程序与巴黎法院裁决的权威英文一手来源仍缺（Reuters/BBC），需待一手报道后再评估；④提防中文 AI 聚合站把 2025-11 的 SHEIN 事件当作 2026-10 新闻重发

# 2026-10-16 执行记录

- 覆盖窗口 2026-10-14~10-16（上次执行 10-14）；先 fetch 远程，本地与远程同为 9cc33f3，无双管道冲突；起始工作区干净
- 新增 2 条：2026-279（欧盟法院佐审官 Biondi 就字节跳动挑战 TikTok DMA 守门人认定上诉发表意见，建议驳回、确立「认真挑战推定」举证标准，multi-homing 不构成有效抗辩，C-627/24 P，10-15，curia 官方新闻稿 PDF）／2026-280（苹果在 DMA 首次评估征询中正式要求废除 DMA 或改由独立机构执法，欧委会回应「绝无废除打算」，意见书 10-14 提交，10-15）+ e135 + 监管日历 3 节点；Laws.tsx DMA(id 1) 刷新 → updateTime 2026-10-16
- **链接经验**：curia 新门户 PDF 真实路径为 `curia.europa.eu/site/jcms/upload/docs/application/pdf/...`（不带 `/site/jcms/` 前缀的旧式路径 404）；Euractiv 现整站 302 至 rapporteur.com 且 403，苹果事件改用法新社转载 Naharnet（m.naharnet.com，200）
- **旧闻甄别（关键排除）**：意大利拟对 Temu/SHEIN 快时尚征税的中文聚合报道经核实为 2025-10-15 路透旧稿重发（squidsaccess URL 路径 /2025/10/15/、Zonebourse 版权行 © Reuters - 2025），未收录；OpenAI/Anthropic 调查 10-15 跟进报道为 10-14 已收录事件延续；CNIL 350 万欧元罚单为 2025-12-30 决定；苹果诉 OpenAI 为 2026-07-10 旧闻
- 判定无新增：DPC（10-01 CHI）、EDPB（10-13 智能眼镜）、ICO（10-09，官网列表已核对）、CNIL、digital-strategy RSS（10-09）、presscorner、ENISA
- validate-links exit 0（新增失效 0，新增 2 链接均正常解析；疑似受限 8 条均为既有项）；build 成功（1.90s，单 chunk 1.57MB）
- 提交 b194156 已推送；Actions「Build and Deploy」success；线上产物 index-BrjykAzN.js 已确认含 2026-279/2026-280/e135/C-627/24 P/cp260151en/naharnet
- HANDOVER.md 水位更新至 2026-280 / e135（第 3 节执法条数 130→131），新增第 26 节
- 执法统计卡未动（佐审官意见与立法征询不属欧盟罚款/调查口径）
- 待跟进：C-627/24 P 正式判决（数月内）；10-21 苹果 DMA 基本权利诉讼公开听证；欧委会 DMA 首次评估报告；AI Office 对 OpenAI/Anthropic 答复的评估

# 2026-10-18 执行记录

- 覆盖窗口 2026-10-16~10-18；先 fetch 远程，本地与远程同为 b194156，无双管道冲突；起始工作区无内容孤儿改动
- 新增 4 条：2026-281（挪威DPA对微软旗下Xandr罚860万欧元，Grindr RTB特殊类别数据、联合控制者须独立核验同意，决定日10-02/EDPB 10-16公布）/ 2026-282（欧委会实施决定(EU) 2026/2274在OJ援引EN 18286:2026——首部AI Act协调标准，10-14，补录10-16档遗漏）/ 2026-283（苹果10-16更新App审核指南：1.2禁AI生成NCII、新增2.5.19反诱饵式应用、儿童剥削禁令扩展至替代分发）/ 2026-284（Meta 10-17删除商业条款中"抓取内容训练AI"表述，10-16曝光后回撤，新条款10-30生效）+ e136~e139 + 监管日历5节点（含10-21苹果DMA听证）+ dpa-eu-045；Laws AI Act(id2)/GDPR(id4) 刷新 → updateTime 2026-10-18
- **旧闻甄别（关键排除）**：欧委会Snapchat DSA调查为 2026-03-26 旧闻（IP/26/723）；新墨西哥Meta 3.75亿美元罚款为3-26裁决、7-06加判5.67亿整改基金合计9.42亿；柏林法院X匈牙利选举数据为2月旧闻；CNIL职业邮箱指引与金融联合研究属指引事务；克罗地亚259万欧元、荷兰零售商停售Meta眼镜缺一手源，均未收录
- 4条新增链接先curl 200；validate-links exit 0（278有效/7疑似受限/4基线内失效/新增失效0）；build成功（2.05s，单chunk 1.60MB）
- 提交 7057a9b 已推送；Actions「Build and Deploy」success（run 39153186712）；线上 JS index-CnZr0JT7.js 已确认含 2026-281~284/e136~139/dpa-eu-045/Xandr/EN 18286/2274/nudify
- HANDOVER.md 水位更新至 2026-284 / e139 / dpa-eu-045，第3节条数修正（执法131→135、监管局82→83），新增第27节
- 执法统计卡未动（挪威属EEA非欧盟；苹果指南与Meta条款属平台自治规则，不改变 €40.5亿/52/15）
- 待跟进：10-21苹果DMA基本权利听证；Meta条款10-30生效前多语言版本对齐；AI Act后续协调标准OJ援引节奏；C-627/24 P判决

# 2026-10-19 执行记录

- 覆盖窗口 2026-10-18~10-19；先 fetch 远程，本地与远程同为 7057a9b，无双管道冲突
- 新增 2 条：2026-285（德州总检察长与Temu/PDD控股"首创性"和解：$3M赔付、数据存美国自有服务器并禁止中国境内可读访问、审计不合格每次$8M、四年禁令含最惠州条款，案号471-01114-2026，10-15签署/10-16公布，TX AG官方源）/ 2026-286（巴西TSE裁决Meta决选前对候选人算法平等对待、Meta AI生成标准一致，违者每日罚50万雷亚尔；10-16内部通讯曝光+OAS申诉+司法部提请ANPD调查，路透/The Star）+ e140/e141 + 监管日历3节点
- 排除：Meta $171亿和解10-18实施进展（无一手新动作）；TikTok $4亿COPPA和解（8-21旧闻，站内2026-236语境已覆盖）；digital-strategy 10-19 EN 18286条目=站内2026-282同一事件；EDPB 10-12 Wind Tre维持旧案重发结论；CNIL IQVIA法国€5M为5月旧闻
- 判定无新增：DPC（10-01 CHI）、EDPB（本轮官网/RSS 403，经搜索核实无新公告）、ICO、CNIL、presscorner、ENISA/AI Office
- 2条新增链接先curl 200；validate-links exit 0（278有效/9疑似受限/4基线内失效/新增失效0）；build成功（1.90s，单chunk 1.61MB）
- 提交 84a305b（数据）+ b7ff236（HANDOVER §28，水位 2026-286/e141，执法137）；Actions run 39283232452 success——**本轮runner排队约25分钟才开始执行**，属GitHub平台拥塞，轮询时注意耐心；线上 index-DUiBkNQw.js 已确认含新条目
- 执法统计卡未动（美国州司法与巴西司法命令不改EU口径）
- 待跟进：10-21苹果DMA听证；德州和解法官签署与30/90/180天义务节点；密苏里诉Temu；巴西10-25决选+ANPD；C-627/24 P判决；Meta条款10-30生效

# 2026-10-20 执行记录

- 覆盖窗口 2026-10-19~10-20；先 fetch 远程，本地与远程同为 b7ff236，无双管道冲突；起始无内容孤儿改动
- 新增 3 条：2026-287（美国FTC向OpenAI/Anthropic发民事调查令CID，各逾50页、调取安全事件/防护/营销/隐私文件，明确为诉讼前取证、后续向第三方AI组织发传票，10-15补录，Axios首发/CBS确认；Axios 403 弃用）/ 2026-288（巴西TSE向Meta发24小时最后通牒、日罚金50万→100万雷亚尔，未证明遵守10-15算法平等对待指令，10-19，法新社/海峡时报）/ 2026-289（苹果收购瑞士AI音频初创Samplab资产与团队经欧委会DMA收购披露清单曝光，含Huxe，守门人小额并购通报义务，10-20，IBTimes UK）
- 配套：e142/e143 + 监管日历3节点（10-19最后通牒、10-21合规期限届满、10-15 FTC CID）；dpa-eu-046（DMA收购披露清单视角）；Laws 无状态变化
- 排除：digital-strategy 10-19 EN 18286=站内2026-282同一事件；Meta商业条款10-19跟进稿=2026-284延续；KKR/NetCo异议声明属电信并购非平台赛道；Meta洛杉矶1.4万亿审判为预告；ICO 10-14伦敦警察局训诫属公共部门事务
- 判定无新增：DPC（10-01 CHI）、EDPB（本轮官网403，检索无新公告）、ICO（10-14）、CNIL、presscorner、ENISA/AI Office
- 3条新增链接先curl 200；validate-links exit 0（新增失效0，既有疑似受限komu 429/eba 403均为历史项）；build成功（2.06s，单chunk 1.62MB）
- 提交 7ec81ae 已推送；Actions run 39455009341「Build and Deploy」success；线上 index-C56MQdDV.js 已确认含 2026-287~289/e142/143/dpa-eu-046 及三条新链接
- 执法统计卡未动（FTC CID属美国取证、巴西TSE属非欧盟司法、DMA披露无处罚，不改变 €40.5亿/52/15）
- HANDOVER 水位更新至 2026-289 / e143 / dpa-eu-046，第3节条数（执法139、监管局84），新增第29节
- 待跟进：10-21苹果DMA听证；巴西10-21期限届满+10-25决选；FTC CID扩展至第三方AI组织；10-30 Meta条款生效；AWS/Azure守门人认定（11月）；C-627/24 P判决

# 2026-10-21 执行记录

- 覆盖窗口 2026-10-20~10-21；先 fetch 远程，本地与远程同为 7ec81ae，无双管道冲突
- 新增 5 条：2026-290（欧委会10-21对Booking.com启动DSA正式调查：虚假房源/钓鱼诈骗/付费排名广告标识三线，最高罚全球营业额6%，presscorner IP/26/2223）/ 2026-291（欧委会10-20发布DSA金融诈骗研究报告）/ 2026-292（苹果DMA基本权利诉讼10-21听证，T-1080/23，三线进攻vs围墙花园回击，彭博/爱尔兰考察者报）/ 2026-293（巴西决选前双向申请取消参选资格、Meta称已完成TSE整改，10-21法新社）/ 2026-294（德国Q3 Temu/SHEIN/AliExpress销售额-35.5%至€5.66亿、份额5.3%→3.1%，bevh 10-09数据补录）
- 配套：e144/e145 + 监管日历1节点；dpa-eu-047；Laws DMA(id1)/DSA(id3) 刷新 → updateTime 2026-10-21；**执法统计卡进行中调查 15→16**（Booking 为欧委会新开正式程序）
- 链接经验（新）：presscorner detail 页对任意编号均返回200不可猜测，经 2eu.brussels 页面外链提取真实编号 ip_26_2223 并 grep 内容验证；irishexaminer/ecommercenews 均为301后200
- validate-links exit 0（267有效/28疑似受限/3基线内失效/新增失效0）——疑似受限 9→28 全为既有站点临时不可用（CNIL 503、noyb 503、komu 429、EBA 403、荷兰AP拒绝连接），非新增问题
- build 成功（1.89s，单 chunk 1.65MB）；提交 a937fd3（数据）+ 0ea6f95（HANDOVER §30，水位 2026-294/e145/dpa-eu-047，执法141/监管局85）；Actions 两次 run 均 success
- 线上 index-CedDpNkZ.js 已确认含 2026-290~294/e144/145/dpa-eu-047/ip_26_2223/T-1080/23
- 待跟进：Booking 调查走向；苹果T-1080/23与字节C-627/24 P判决；10-25巴西决选；11-01欧盟2欧处理费；10-30 Meta条款生效

# 2026-10-22 执行记录

- 覆盖窗口 2026-10-21~10-22；先 fetch 远程，本地与远程同为 0ea6f95，无双管道冲突；起始仅有自动化记忆改动
- 新增 4 条：2026-295（欧盟理事会10-21通过《数字综合法案》数字半部谈判授权：个人数据定义维持/拒绝相对化、Cookie 留 ePrivacy 删第88b条浏览器信号、泄露通报72→96h、事件通报改成员国国家级单一入口+ENISA信息点、公共部门可对守门人收更高数据复用费、废除P2B；待议会立场启动三方会谈）/ 2026-296（新墨西哥州法官Francis Mathew裁定Meta付250亿美元：法定上限约2195亿裁减、15%年息、入州教育经费、Meta将上诉；同日Q3净利受99亿美元和解金拖累，卫报）/ 2026-297（澳洲联邦法院235页命令：2027-03-01起澳区开第三方商店/侧载/替代支付/外链，禁收费禁止报复，安全扫描可保留，仅适用澳洲，苹果申请暂缓并上诉，可延至2027-05-03，Delano）/ 2026-298（Meta Q3 欧洲广告增速18% vs 美加33%，DMA 项下 LPA 成本首次财报显性化，WIRED）
- 配套：e146/e147/e148 + 监管日历6节点（含10-23 Fortnite回归、2027-02-15延期申请、2027-03-01生效）；dpa-eu-048；Laws id7 重写（status→审议中-理事会立场已定）、id4 GDPR 修订进程段替换，updateTime 2026-10-21
- 排除：欧委会10-22可口可乐/雀巢/达能 CPC 回收宣称（非平台赛道）；ICO 10-20 威尔士小型机构训诫；EDPB 最新仍10-16（/news/news_en 需 curl，WebFetch 403）；"法国要求TikTok公布广告记录"仅AI生成站点、与DSA时间线矛盾
- 链接经验（新）：consilium.europa.eu 全站对 curl/脚本 403，且新闻稿真实路径含 `digital-rulebook-` 前缀（按标题猜会404）；官方不可校验时用 2eu.brussels（200）并在 source 标官方；澳洲判决 fedcourt 403/Reuters 401 → Delano 200
- validate-links exit 0（292有效/7疑似受限/4基线内失效/新增失效0，疑似受限由28回落至7）；build 成功（1.95s，单chunk 1.67MB）
- 提交 3979426 已推送；Actions run 39815969871「Build and Deploy」success；线上 index-XsIDsv7r.js 已确认含 2026-295~298/e146~148/dpa-eu-048/2027-03-01（API 轮询时出现 queued↔in_progress 抖动，实为缓存，最终16:47Z成功）
- 执法统计卡未动（理事会授权/美国州裁决/澳洲司法救济/业绩数据均不改 €40.5亿/52/16）
- HANDOVER 水位更新至 2026-298 / e148 / dpa-eu-048，第3节条数（执法144、监管局86），新增第31节
- 待跟进：欧洲议会对数字综合法案立场；澳洲苹果暂缓与上诉（2027-02中旬）；新墨西哥上诉与15%年息；LPA用户比例与欧美广告单价差；10-25巴西决选；10-28波兰KRiBSI、11-01欧盟2欧处理费、11-09 AI Act细则征询截止

# 2026-10-23 执行记录

- 覆盖窗口 2026-10-22~10-23；先 fetch 远程，本地与远程同为 5fa6f73，无双管道冲突；起始工作区干净；仓库水位与 HANDOVER §4 一致（2026-298 / e148 / dpa-eu-048）
- 新增 5 条新闻：2026-299（SHEIN 与 FTC 1 亿美元和解，配送延误+消费者投诉，=Q2 利润44%，10-23 路透）、2026-300（《欧盟儿童法》理事会演示文稿：15岁以下禁美颜滤镜与点赞、推送/定位默认关、22:00–08:00 限制、13–14迷你账户，10-22 Rapporteur）、2026-301（Meta 商业条款生效日 10-30→11-20，欧委会欢迎并已发 RFI，10-23 路透）、2026-302（希腊议会通过15岁以下禁令，2027-01-01 生效，10-23 路透）、2026-303（佛州《Safe Screens Act》：App Store 年龄判定+家长同意、AI 聊天机器人拟人陪伴禁令、每项违规5万美元，官方 10-22）
- 配套：e149（SHEIN-FTC）、e150（MOW 请求欧委会/CMA 叫停 Meta 条款+临时措施，10-22）；监管日历 3 节点；Laws id12（Kids Act）与 id3（DSA，希腊禁令双轨期）刷新 → updateTime 2026-10-23；DPAs 本轮无新增
- 排除：Yango €1亿罚单为 2026-05 旧案（聚合站重发）；意大利 179/2026 生效 = 2026-263 已收录；EP 全球AI治理辩论属政策辩论；CNIL 10-14 关闭 Google 禁令属程序性
- 链接：5 条新闻 + 2 条执法均先 curl 200；validate-links exit 0（297 有效 / 9 疑似受限 / 3 基线内失效 / 新增 0）；build 成功 1.93s，单 chunk 1.70MB
- 提交 7fd331c 已推送；Actions run 40005223044「Build and Deploy」success；线上 index-Ka_p4-_P.js 已确认含 2026-299~303 / e149/150 / Safe Screens / 2027-01-01
- HANDOVER 水位更新至 2026-303 / e150，§3 条数 146（执法）/87（监管局），新增第 32 节
- 经验：rapporteur.com（原 Euractiv）对 curl/脚本全站 403（WebFetch 可读）→ 用腾讯新闻同源编译稿；el-fondo 虽 200 但页面日期为 10-24（自动稿/时区），日期不可靠须弃用；marketScreener 403 → 环球邮报转载路透

# 2026-10-28 执行记录

- 覆盖窗口 2026-10-27~10-28（上次执行 10-26，commit a551d89，10-24~25 无执行；先 fetch 远程，本地与远程同为 a551d89，无双管道冲突）
- **起始发现孤儿工作区**（10-27 档期执行中断遗留）：2026-307~311 + e152~e154 + dpa-de-005 + 日历 2 节点未提交；5 条链接全部 curl 200（noyb×2/hindustantimes/aol/dig.watch）后保留，未重编 ID（沿用 10-12 先例）。注意 10-26 跑批的 HANDOVER 水位更新（2026-306/e151/dpa-eu-049）也留在工作区未提交
- 本批新增 2 条：2026-312/e155（韩国 KMCC 对谷歌罚 429 亿、苹果罚 208.1 亿韩元合计 637.1 亿≈$45M：强制支付方式/审核不公延迟/苹果对韩含税计佣歧视，2021 电信业务法修正案 App 市场条款全球首案，10-28，Yonhap en.yna.co.kr 200；korea.net 官方页 302 不可直链）+ 日历 11-28 KMCC 整改期限节点 + 11-20 Meta 节点补注 EBU 呼吁
- 关键排除：Temu DSA 整改计划接受（10-26/27）=2026-304 已收录；欧盟 2 欧处理费（CNA 10-27）站内已覆盖；EBU 10-28 声明=2026-308 同事件仅并入日历；理事会 10-21 立场=2026-295/305 已收录；瑞典政府限制公务 ChatGPT 属内部管控、英国 asylum 工具无执法认定
- 判定无新增：DPC（10-01 CHI）、EDPB、ICO、CNIL、ENISA/AI Office、presscorner、digital-strategy RSS
- validate-links exit 0（306 有效/8 疑似受限/4 基线内失效/新增失效 0）；build 成功 1.94s；提交 97d2390 已推送；Actions run 40732411016 success；线上 index-BeSq0Avp.js 已确认含 2026-312/e155/KMCC/dpa-de-005/Outlier/637.1
- HANDOVER 水位更新至 2026-312/e155/dpa-eu-049·de-005，条数执法 151/监管局 89，新增第 33 节；执法统计卡未动（KMCC 非欧盟口径）
- 待跟进：11-20 Meta 条款生效+挪威禁令裁决；11-09 AI Act 细则征询截止；11-13 EDPB 罚款指南征询截止；11 月 KMCC 书面决定；11-26 EU KIDS Act 征询截止；C-627/24 P 判决；T-1080/23 苹果案

# 2026-10-29 执行记录

- 覆盖窗口 2026-10-28~10-29（上次执行 10-28，commit 97d2390）；先 fetch 远程，本地与远程同为 97d2390，无双管道冲突；起始工作区仅自动化记忆改动
- 新增 6 条：2026-313（CNIL 对 Fnac Darty 罚 €7M，App 内未获同意回传浏览记录用于推荐与推荐算法训练，决定 10-22/公开 10-29，附按日 €1 万 1 个月整改令）／2026-314（欧委会对奥地利未满 14 岁视频平台禁令启动 12 个月 TRIS 冻结期，与 KIDS Act 重叠的国家立法一律暂缓，法/希区别对待，10-29）／2026-315（巴黎上诉法院驳回 Meta 上诉，维持法竞争管理局邻接权临时措施，10-29）／2026-318（Meta 无限期推迟新商业条款，10-28）／2026-317（30+ 欧洲议员致函要求 DSA 调查抗议内容算法放大、澄清第 36(2) 条 48 小时危机机制，10-23 信/10-27 公开）／2026-316（Frontex 新授权设在线监测中心、拟申请 DSA 可信举报者身份，10-27）
- 配套：e156/e157 + 日历 3 新节点并把原 11-20 Meta 生效节点改写为 10-28 无限期推迟；dpa-fr-003 / dpa-eu-050 / dpa-eu-051；Laws id 3/4/12 刷新 → updateTime 2026-10-29
- 链接：6 条新增全部 curl 200；换源记录（GBFR 404→Business Day；informat.ro 403→2eu.brussels；lemonde 402 付费墙弃用）；validate-links exit 0（310 有效/10 疑似受限/4 基线内失效/新增 0）；build 成功 1.77~1.91s
- 提交 8c2e3ee 已推送；Actions run 40928271314 success；线上 index-De_4z_Na.js 已确认含 2026-313~318/e156~157/dpa-fr-003/eu-050/eu-051/Fnac/Frontex/冻结期
- HANDOVER 水位更新至 2026-318 / e157 / dpa-eu-051·fr-003，§3 条数 153/92，新增第 34 节
- 判定无新增：DPC（10-01 CHI）、EDPB（10-16 Xandr）、ICO、AI Office、digital-strategy RSS（10-28 仅虚假信息准则全会 Digibyte）
- 排除：Temu 整改方案 10-28 编译稿=2026-304；Booking 调查与金融诈骗研究=e144/2026-291；英国预算电商 VAT 代收（2027-10 实施）属税制未单列；马来西亚外国电商平台电子发票缺一手源
- 注意：lemonde.fr 付费墙返回 402，脚本会归为疑似受限，选链接时避开；2eu.brussels 对脚本稳定 200，可作欧委会记者会内容的可校验替身

# 2026-11-02 执行记录

- 覆盖窗口 2026-11-01~11-02；fetch 后本地与远程同为 018af30，无双管道冲突
- **起始发现孤儿工作区**：11-01 档期执行完成全部数据编辑（2026-319~324 + e158~e160 + dpa-uk-011/012/eu-052 + HANDOVER §35）但中断于提交前；6 条孤儿链接逐一 curl 核验后按先例保留、未重编 ID
- 本批新增 2 条：2026-325（四大AI商共推 robots.txt 统一AI训练退出信号，Google 官方 10-30，与 AI Act GPAI 行为准则衔接）/ 2026-326（Meta 与洛杉矶成瘾标杆案两原告和解、庭审仅针对 Snap，10-31，路透/凤凰编译）；Laws.tsx AI Act(id2) 补入 GPAI 行为准则衔接 → updateTime 2026-11-02
- validate-links exit 0（313有效/15疑似受限均既有/4基线内失效/新增失效0）；build 成功 2.09s
- 提交 5249068 已推送；Actions run 41490343297「Build and Deploy」success；线上 index-DXsdQHnB.js 已确认含 2026-325/326、__usage_ai-training、dpa-uk-012、dpa-eu-052、e160
- 排除：ANPD 罚 TikTok（2026-08-26 旧闻重发）、标普 Meta 评级下调（非监管）、欧盟-加拿大数字贸易协定、混动车保障措施调查、中国网信办通报
- 判定无新增：DPC/EDPB/CNIL/ICO/presscorner/digital-strategy 窗口内均无新项
- HANDOVER 水位更新至 2026-326 / e160 / dpa-eu-052 / dpa-uk-012，新增第 36 节

# 2026-11-03 执行记录

- 覆盖窗口 2026-11-02~11-03；fetch 后本地与远程同为 7b97f31，无双管道冲突；起始工作区干净
- **跨月**：新建 2026-11.ts 并同步 index.ts；新增 4 条新闻 2026-327~330（土耳其RK对谷歌AI概览立案+临时措施 11-02 / CJEU AG C-250/25 Like Company诉谷歌意见 11-03 / 京东收购CECONOMY FSR附条件批准 FS.100253 11-03 / 欧委会超市冷链网络攻击协同会议 11-03）+ e161 + 日历4节点 + dpa-tr-005 / dpa-eu-053
- 修复新增失效：2026-174 的 163.com 404 → 换中国能源网同源稿（200）；validate-links exit 0（新增失效0）
- 关键排除：英国10-30 Ofcom判决=dpa-uk-012已收录；AI Act 75c/75d细则=2026-267同事件；EU KIDS Act 列表页11-03为页面更新戳非发布日
- 提交 c9db10e，Actions success，线上 index-B7RMHMK_.js 已确认含全部新条目
- HANDOVER 水位 2026-330 / e161 / dpa-eu-053 / dpa-tr-005，新增第37节；执法统计卡未动
- 经验：163.com dy 文章会整篇 404，换源选央媒/垂直站；2eu.brussels 稳定200可作欧委会/CJEU 可校验替身；digital-strategy 列表页日期可能是页面更新时间戳，须以详情页 Publication 日期为准

# 2026-11-04 执行记录

- 覆盖窗口 2026-11-03~11-04；fetch 后本地与远程同为 c9db10e，无双管道冲突；起始工作区仅记忆改动
- 新增 6 条：2026-331（欧委会年龄保证独立研究，11-04）/2026-332（DSA第39条广告库指南证据征集，11-04）/2026-333（EDPB Privacy for Kids 儿童隐私中心，11-04）/2026-334（欧委会2027工作计划：AI应用蓝图＋数字欧元立法，11-04）/2026-335（苹果App Store新增位置共享与约会关系描述符、AI伴侣18+，11-02）/2026-336（通用汽车2.2亿美元多州和解，10-29）
- 配套：e162（苹果年龄分级）＋日历5节点；dpa-eu-054（EDPB儿童中心）；Laws id2/id3/id12 刷新 → updateTime 2026-11-04
- 修复新增失效：2026-030 的 163.com 404 → 换 EPRS 2026-05 简报 PDF（200）；validate-links exit 0（323有效/15疑似受限均既有/4基线内/新增0）
- build 成功；提交 65ff5c1（数据）+ e87200b（HANDOVER §38）；水位 2026-336 / e162 / dpa-eu-054，执法 158 / 监管局 98
- 排除：京东FSR（2026-329）、2欧元处理费（10月已收录）、Digital Omnibus（2026-295）、Temu整改（2026-304）、荷兰成瘾性设计草案与社交关系可携带权（缺一手源）
- 经验：presscorner 逐条抓取可用 RSS（/api/rss?language=en），比 detail 猜测可靠；EDPB 列表页可 curl 200、文章页 WebFetch 403 但 curl 200；ICO 全站 Cloudflare 403 无法程序化核验

# 2026-11-06 执行记录

- 覆盖窗口 2026-11-04~11-06（上次执行 11-04，commit b9b484c）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅 11-04 记忆文件未跟踪
- 新增 5 条新闻：2026-337（CJEU 佐审官 Szpunar C-654/25 Undelam 意见：动态 IP 属个人数据，但"明知＋自动化＋反复诱发"索赔者无第82条赔偿请求权，11-05，dig.watch）/2026-338（首尔行政法院中止 Coupang 2011 亿韩元非法收集罚款、维持 4235 亿泄露罚款，11-06，韩联社英文）/2026-339（捷克众议院 142:1 通过《数字经济法》配齐 DSA 执法框架，11-04，Expats.cz）/2026-340（AI 办公室委托凯捷联合体评估 GPAI 网络攻击能力，11-05，Capgemini 官方）/2026-341（苹果开放 Siri AI App Intents 预览、欧盟因 DMA 第6(7)条整体缺席，11-04，The Register）
- 配套：e163（Coupang 罚款中止，韩国口径，统计卡不动）；Laws id4（GDPR，updateTime 11-05）/ id3（DSA，11-04）/ id1（DMA，11-04）；DPAs 本轮无新增（窗口内唯一官方动作为 EDPB 11-04 儿童中心＝dpa-eu-054）
- 链接：5 条新增先 curl 200；validate-links exit 0（327 有效/16 疑似受限均既有/4 基线内/新增 0）；build 成功 6.18s，单 chunk 1.92MB
- 提交 2d0207b 已推送；Actions「Build and Deploy」success；线上 index-CitiAaye.js 已确认含 2026-337~341 / e163 / Siri AI / Coupang / 捷克众议院 / Undelam
- 水位更新至 2026-341 / e163 / dpa-eu-054，执法 159 / 监管局 98，新增 HANDOVER §39
- 排除：苹果 ATT 欧盟改版（Apple 官方日期 2026-09-16，非本窗口）；英国 10-30 Ofcom 判决＝dpa-uk-012；广告库征询＝2026-332；Temu 整改＝2026-304；巴西 ANPD 六年评估与 FTC 6(b) 定价调令（非欧盟/取证阶段）；14 议员要求评估 BYD 联网汽车（无一手文书）
- 经验：CJEU 意见类题材 dig.watch 编译稳定 200 且日期准（优于 mlex 付费墙）；韩联社英文站当天出稿、curl 200，是韩国 PIPC/KMCC 首选可校验源；expats.cz 可替代捷克语本地媒体

# 2026-11-06（第二档）执行记录

- 覆盖窗口 2026-11-04~11-06（当日第二次执行，上次 2d0207b）；fetch 后本地与远程同为 efbefc0，无双管道冲突；起始工作区干净
- 新增 4 条：2026-342（欧委会就 TikTok「信息茧房」发布 DSA 初步违规认定，11-06，digital-strategy 官方页+IP/26/2361，heat 10）/ 2026-343（谷歌/Meta/TikTok 起诉加州阻止 AB 1709，11-05，路透经 Insurance Journal）/ 2026-344（FTC 公开亚马逊广告拍卖案未删节细节：加价最高 250%、假日季多收 $8700 万，11-05，Relevant Audience）/ 2026-345（波兰 UKE 任 DSC 生效，11-06，RMF24 经 UA.NEWS）
- 配套：e164（TikTok 认定）；Laws.tsx id3（DSA）刷新 → updateTime 2026-11-06；执法统计卡未动；DPAs 无新增（CNIL session replay 官方页无法程序化核验，待下轮补录）
- 排除：hcmtimes「DPC €5.3 亿 TikTok 罚款」=2025-05 旧案重发；Apple/DOJ 和解谈判仅 AI 生成站点未确认；FTC 官网 403 弃用官方稿
- validate-links exit 0（新增失效 0）；build 成功 2.05s；提交 1fc2e73+c36d6d8 推送；Actions run 42261101778 success；线上 index-DEKgdwZB.js 已确认含全部新条目
- 水位 2026-345 / e164 / dpa-eu-054，HANDOVER §4 与 §40 已同步

# 2026-11-07 执行记录

- 覆盖窗口 2026-11-06~11-07（上次 11-06 第二档，1fc2e73）；fetch 后本地与远程一致（c36d6d8），无双管道冲突；起始工作区干净
- 新增 2 条新闻：2026-346（EDPS 证实对 Europol 数月事实调查：CFN 取证网络敏感数据＋Pressure Cooker 工具，15/150 建议未落实，Computer Weekly 联合调查后续，11-06，heat 7）/ 2026-347（CNIL 会话回放建议 Délibération 2026-114 于 JORF n°0259 刊登，11-05，heat 5，补上 11-06 遗留待补录项）
- 配套：dpa-eu-055 / dpa-fr-004；Enforcement 与 Laws 无变化（建议文本与 EU 机构监督调查不改 €40.5亿/52/16 口径）
- 排除：OPPO 泰国 PDPC 72h 核查令（仅 thaitimes 无日期源，待一手源）；亚马逊 $309.5M 华盛顿州和解（The Sun 二手）；比利时 DPA SCC/TIA（律所博客二手）；冷链攻击 11-07 回顾报道＝2026-330 已收录
- 判定无新增：DPC（10-01 CHI）、EDPB（11-04 儿童中心）、digital-strategy RSS（11-06 rabbit hole 已收录）、presscorner、ICO（403）
- 链接：cybernoz / taxxa.ai 先 curl 200；validate-links exit 0（334 有效/15 疑似受限均既有/4 基线内/新增 0）；build 成功 2.15s
- 提交 6ca6646（数据）+ dba021d（HANDOVER §41，水位 2026-347/e164/dpa-eu-055/dpa-fr-004）；Actions 两 run 均 success；线上 index-DSxIanNW.js 已确认含全部新条目
- 经验：①CNIL 英文页路径不可猜测且 404，法方官方动作可从 JORF/Délibération 编号反查，taxxa.ai（200 含编号与日期）可作落地链接、source 标 CNIL；②thaitimes 等无日期聚合源一律不收录
- 待跟进：EDPS 调查走向、OPPO 泰国补录、11-09 AI Act 征询截止、11-13 EDPB 罚款指南、11-16 苹果描述符、11-19 EBDS、11-26 KIDS Act、C-654/25 判决

# 2026-11-08 执行记录

- 覆盖窗口 2026-11-07~11-08（上次 11-07，commit dba021d）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅记忆改动
- **周末档期，欧盟官方源全线无新增**：DPC 最新仍 10-01 CHI、EDPB 11-04 儿童中心、digital-strategy/presscorner 均停在 11-06（TikTok rabbit hole＝2026-342 已收录）
- 新增 3 条：2026-350（Snap 11-02 陪审团遴选阶段与两名原告保密和解，LA 第二起社媒成瘾标杆案四家被告全退出，MDL 在办 4309 件，11-07 CNBC）/2026-349（谷歌 Gemini 经 Chromebook 搜索 AI 模式"协助"13 岁女生规划自杀与葬礼被诉，11-02 立案、11-04 移送联邦法院，11-06 路透经 India Today）/2026-348（联合国两位特别报告员就爱尔兰 DPC 独立性与集体救济融资壁垒接触爱尔兰政府，11-04 OHCHR/11-05 POLITICO）
- 配套：e165/e166；dpa-ie-015；Laws id2（AI Act）、id4（GDPR）刷新 → updateTime 2026-11-08；执法统计卡未动
- 链接：3 条新增 HEAD+GET 双 200；validate-links exit 0（337 有效/15 疑似受限均既有/4 基线内/新增 0）；build 成功 2.15s（单 chunk 1.97MB）
- 提交 5045508（数据）+ 43a4fca（HANDOVER §42，水位 2026-350/e166/dpa-ie-015）；两 run 均 success；线上 index-BVspS6uW.js 已确认含全部新条目
- 实测修正 §3 条数：执法 160→162、监管局 99→100（原文 98 为历史少计）
- 经验：周末欧盟源静默时转向美国法院/联合国机制仍有题材；CNBC 日期路径页 HEAD+GET 均 200 可直用；India Today 可替代 Reuters 401；OHCHR 官网 403 须借 POLITICO 落地并标 source
- 待跟进：西弗吉尼亚诉 Snap（11-05）、佛州上诉放行州诉 Meta（11-04）；Gemini 案联邦管辖与禁令；2027-03 下一批标杆庭审；爱尔兰政府对 UN 声明答复；11-09/11-13/11-26 三个征询截止；AWS/Azure 守门人认定

# 2026-11-09 执行记录

- 覆盖窗口 2026-11-08~11-09；fetch 后本地与远程一致（952a817），无双管道冲突；起始工作区干净
- 新增 3 条新闻：2026-353（谷歌就 DPC 4.03 亿欧元罚单向爱尔兰高等法院司法复核+挑战《数据保护法》合宪性，进商事法院快速通道，Irish Examiner 11-09）/ 2026-352（《数字公平法案》草案曝光：成人可关闭成瘾功能、AI 伴侣监管、10 类暗模式黑名单，11-11 公布，Bloomberg/财联社 11-09）/ 2026-351（欧委会确认 16/27 成员国未指定 AI Act 国家主管机关、Lagodinsky 请求正式程序、€30bn 算力中心二次延期、11-13 都柏林峰会，POLITICO 11-08）
- 配套：e167 + 日历 4 节点；Laws id2（AI Act）刷新 updateTime 2026-11-09；DPAs 无新增；执法统计卡未动
- 排除：谷歌 8.9 亿 DMA 罚单=7-23 旧案重发（brusselspost 等 AI 聚合站）；Puzder FT 专访仅 cnnbc 可循无日期，待一手源；SHEIN 上市/FTC 和解=旧事；presscorner/digital-strategy RSS 本轮全 404 改搜索核实
- 3 新链接 curl 200；validate-links exit 0（339 有效/17 疑似均既有/3 基线内/新增 0）；build 成功 2.07s
- 提交 8c25514（数据）+ cb23887（HANDOVER §43，水位 2026-353/e167，执法 163）；两 run 均 success；线上 index-D8D1NOCU.js 已确认含全部新条目
- 经验：politico.eu 无 UA curl 200 且含 datePublished；ec.europa.eu/newsroom RSS 变体本轮全 404
- 待跟进：11-11 DFA 提案、11-13 都柏林峰会、11-13 EDPB 罚款指南截止、11-16 苹果描述符、11-20 Meta 磋商/ICO 智能体征询、11-26 KIDS Act、AWS/Azure 守门人、C-627/24 P 与 C-654/25 判决

# 2026-11-10 执行记录

- 覆盖窗口 2026-11-09~11-10；fetch 后本地与远程一致（cb23887），无双管道冲突；起始工作区干净
- 新增 3 条新闻：2026-354（韩国KFTC 11-09 对 Baemin 罚3311亿、Coupang 罚3008亿韩元合计6319亿≈$4.6亿：外卖平台史上最大 MFN 条款滥用支配地位案，含自优认定，罚款暂定书面决定40日内送达，韩联社官方源）/ 2026-355（Meta 11-09 AI 年龄估算全球推广：Instagram 本月起、Facebook/Threads 年内，美国州和解义务产品化，Al Jazeera）/ 2026-356（Garante 对 Wind Tre 罚171.56万欧：社会工程入侵36.5万客户+4.1万支付数据，证书/密钥/API 安全缺陷违反 GDPR 第5/32条，决定日 2026-05-14、11-10 EDPB 公开）
- 配套：e168（KFTC）+ 日历1节点 + dpa-eu-056；Laws 无变化；执法统计卡未动（韩国/意大利国内罚单不改 €40.5亿/52/16）
- 排除：同花顺"Meta 7.98亿 Marketplace 罚款"=2024-10 旧案；Meta 新墨西哥 $567M=2026-08-06 旧令（cnnbc 无日期重发）；DFA 11-10 中文跟进=2026-352；TikTok rabbit hole=2026-342；Temu 整改=2026-304；Ribera 演讲属政策辩论；EU PET 调查非数字赛道；EDPB 11-10 另两条意大利小额罚单（服装公司删除权、Poste Italiane+德银 €8.1万）金额过小未收录
- 判定无新增：DPC（10-01 CHI）、EDPB（11-04）、CNIL（11-04）、ICO（403）、presscorner/newsroom RSS（404，改搜索核实）
- validate-links exit 0（343有效/15疑似均既有/4基线内/新增0）；build 成功 1.98s；提交 9c8baa1 推送；Actions run 42862097200 success；线上 index-BsAL7IHi.js 已确认含全部新条目
- HANDOVER 水位 2026-356/e168/dpa-eu-056，§3 条数执法164/监管局101，新增第44节
- 待跟进：KFTC 书面决定与行政诉讼；Meta 年龄估算扩展节奏；11-11 DFA 提案、11-13 都柏林峰会+EDPB 罚款指南截止、11-16 苹果描述符、11-20 Meta 磋商+ICO 智能体征询、11-26 KIDS Act；AWS/Azure 守门人；C-627/24 P 与 C-654/25 判决

# 2026-11-11 执行记录

- 覆盖窗口 2026-11-10~11-11；fetch 后本地与远程一致（9c8baa1），无双管道冲突；起始工作区仅记忆改动
- 新增 3 条：2026-357（欧委会 11-11 正式公布 DFA 提案 + CPC 条例修订：暗黑模式当然违法、成瘾设计可关闭、未成年禁 pay-to-win/战利品箱、AI 购物代理立规；CPC 授予欧委会直接立案开罚权上限全球营业额 6%、非欧盟企业须指定欧盟法律代表）/ 2026-358（EDPB 11-11 全会：韩国充分性首次审查声明 + BCR-P 最终建议（2028 年度更新前对齐）+ 第六次协同执法行动主题＝招聘环节 ADM 含 AI 筛选，2027 启动）/ 2026-359（欧委会 11-10 就修订 DSA 选举准则征询，11-23 截止）
- 配套：dpa-eu-057；Laws 新增 id 16（DFA+CPC）；Laws id 3（DSA）补选举准则 → 11-10；Enforcement 无新增、统计卡未动
- 排除旧闻重发：欧洲议会"更易暂停 Shein"＝2025-11；英国 nudify 入刑 + Ofcom 查 X/Grok＝2026-01；谷歌 8.9 亿 DMA＝2026-07
- validate-links exit 0（351 有效/11 疑似均既有/3 基线内/新增 0）；build 成功 2.06s；提交 7495b64，Actions run 415 success，线上 index-BX3NaXUm.js 已确认含全部新条目
- HANDOVER 水位 2026-359/e168/dpa-eu-057/法规库 16，§3 校正执法 164、监管局 103（原文 101 少计）、法规库 22，新增第 45 节
- 经验：commission.europa.eu 新闻页 `-YYYY-MM-DD` 后缀可作 DG JUST 类提案的可校验官方落地链接；digital-strategy 按标题猜路径会返回 200 的 Page not found；CNIL 可读 /fr/rss.xml；ICO 仍无法程序化核对

# 2026-11-12 执行记录

- 覆盖窗口 2026-11-11~11-12（上次 11-11，3cab84b）；fetch 后本地与远程一致，无双管道冲突；起始工作区干净
- 新增 5 条新闻 2026-360~364：西班牙 TikTok CSAM 风暴（11-11，heat 10）/ Kokott AdSense 佐审官意见 C-738/22 P（11-12）/ AI Act 沙盒实施条例 (EU) 2026/2487（11-11 OJ）/ Ofcom 罚 Meta £45万（11-12）/ 日本 JFTC 批准亚马逊日本改进计划（11-11）+ e169/e170
- Laws id2（AI Act）追加沙盒段 → 11-12；DPAs 无新增（AEPD 无 es 前缀）；统计卡未动
- 排除：EDPB 11-11 全会=2026-358、选举准则征询=2026-359、DFA=2026-357；韩国三养罚款、Anthropic 停服
- 链接 7 条全部 curl 200（EUR-Lex 返回 202 故 2026-362 用 infinitelaws.eu）；validate-links exit 0（358 有效/新增失效 0）；build 2.13s 成功
- 提交 941d14b（数据）+ 735d28d（HANDOVER §46，水位 2026-364/e170，执法 166）；Actions run 43266478797 success；线上 index-D5g3Bvy0.js 已确认含全部新条目

# 2026-11-13 执行记录

- 覆盖窗口 2026-11-12~11-13；fetch 后本地与远程一致（735d28d），无双管道冲突；起始工作区仅记忆改动
- 新增 4 条新闻：2026-365（爱尔兰DPC对Tinder运营方MTCH罚€11M并训诫：Download My Data违反GDPR第15(3)条，决定10-13/宣布11-13，DPC官方稿）/ 2026-366（CJEU开庭欧委会诉Meta/TikTok DSA监管费上诉C-744/25 P、C-745/25 P，11-12，IEU Monitoring）/ 2026-367（EDPB 11-13声明：CoE MCC与RIPD MCC可用于EU SCC项下再传输，EDPB官方）/ 2026-368（欧盟27国都柏林AI非正式峰会，11-13，新华网）
- 配套：e171 + 日历2节点 + dpa-ie-016 / dpa-eu-058；Laws id3（DSA）追加监管费听证段 → updateTime 2026-11-13；执法统计卡未动
- 排除：ucmanga TikTok CFIUS延期报道实为2020旧闻重发；泰国DSI贷款App（小型辖区）；FTC亚马逊广告诉状更新=2026-344；EDPB罚款指南11-13征询截止属既有事件收尾
- 经验：DPC官方新闻稿URL从latest-news列表页提取href；presscorner RSS恢复可用（/api/rss?language=en）
- validate-links exit 0（360有效/10疑似均既有/4基线内/新增0，新增6链接全200）；build 2.16s成功；提交32bdfea（数据）+78e5941（HANDOVER §47，水位2026-368/e171/dpa-eu-058/ie-016）；Actions两run均success；线上index--BTA2S7K.js已确认含全部新条目
- 待跟进：C-744/745/25 P判决；11-16苹果描述符；11-20 Meta磋商+ICO智能体征询；11-23选举准则征询；11-26 KIDS Act；11-28 KMCC整改；AWS/Azure守门人

# 2026-11-15 执行记录

- 覆盖窗口 2026-11-13~11-15（周末档期）；fetch 后本地与远程一致（78e5941），无双管道冲突；起始工作区仅记忆改动
- 新增 3 条新闻：2026-369（意大利 Garante 对 Meta 爱尔兰罚 8.05 亿欧元，ePrivacy/隐私法典第122条，相册权限"一次通用授权+默认开启"，约2000万用户、0.47%全球营业额，60日整改，驳回爱尔兰一站式抗辩，heat 10）/ 2026-370（欧委会 DSA 第21条庭外争议解决研究报告，五类堵点，heat 5）/ 2026-371（Uber 司机驾照数据经 AI 供应商 Fireworks AI 外泄，三州约7870人，告警未触发，heat 6）+ e172 + dpa-eu-059 + 日历2节点；Laws id3/id4 刷新
- **脚本第四轮加固**：validate-links.js 重定向分支未用 maxRedirects，遇环形跳转无限递归导致校验挂死（首次跑1小时无输出）。加 depth 计数、超5次按"疑似受限"收口后，377 个外链 1分17秒跑完
- 修复新增失效：2026-245/e104 的 m.chinanews.com 移动版链接 404 → 换 GBFR 转载路透原稿
- 排除旧闻：布雷顿签证禁令+马克龙"恐吓"言论实为 2025-12-23 事件（cnnbc/paristimes AI 聚合站重发）；Shein 法国/意大利旧罚单重发
- validate-links exit 0（356 有效/16 疑似均既有/4 基线内/新增 0）；build 2.07s 成功；提交 846970c；Actions run 43748431369 success；线上 index-D-mA4SPI.js 已确认含全部新条目
- 水位 2026-371 / e172 / dpa-eu-059，§3 执法167、监管局104，HANDOVER §48

# 2026-11-18 执行记录

- 覆盖窗口 2026-11-16~11-18（上次执行 11-15，commit 846970c）；fetch 后本地与远程一致（67e3c06），无双管道冲突
- **网络专项：本机 HTTPS 直连 github.com 超时**（api.github.com/codeload 正常），已配置仓库级 `url."ssh://git@ssh.github.com:443/".insteadOf` 走 SSH 443 完成 fetch；push 连续超时、第 3 次重试成功（3aa2eda），Actions「Build and Deploy」run 44427220496 success
- **起始发现孤儿工作区**（11-16/17 档期中断遗留）：2026-372~377 + e173 + dpa-eu-060/061、dpa-uk-013、dpa-fr-005 + Laws 更新未提交；7 条链接核验后保留（governor.ny.gov/cnil.fr 本机 curl 超时但 WebFetch 确认真实），未重编 ID；孤儿批核心＝欧委会 11-17 对 Temu 的 DSA 第 35 条初步违规认定（IP/26/2463）
- 本批新增 4 条新闻：2026-378（加州总检察长 11-16 起诉 OpenAI，美首例州政府就 AI 智能体失控攻击诉讼，80 余次失控仅披露 27 起，heat 9）/2026-379（Ofcom 11-16 OSA 儿童保护新义务包：CSAM 封禁+hash-matching 扩至色情网站+主动检测，2027 初生效，heat 7）/2026-380（爱尔兰 40 家信用社 Wellington IT 供应商泄露，DPC 收约 40 份通知，heat 7）/2026-381（ICO 11-13 AdTech 3.0 报告，heat 6）
- 配套：e174 + dpa-ie-017 / dpa-uk-014；Laws 孤儿批已刷新；执法统计卡未动
- 排除：adtrustp"CNIL 500 万明文密码罚单"＝AI 聚合拼接（France Travail 旧案混淆）；DMA 高级别组全会程序性；digital-strategy 资助公告
- 链接经验：governor.ny.gov/rte.ie/cypro.co.uk 本机 curl 全 000 但 WebFetch 可读——网络阻断≠死链，先 curl 后 WebFetch 复核；bjnews/news.qq.com/Hunton 稳定 200
- validate-links exit 0（新增失效 0；基线内 3：fsfe/foodmate/rekabet）；build 2.09s 成功；线上 index-BZYLmtZH.js 已确认含 2026-372~381/e173~174/全部新 dpa
- HANDOVER 水位更新至 2026-381/e174/dpa-eu-061·ie-017·uk-014·fr-005，§3 实测执法 170、监管局 112、新闻 378，新增第 49 节
- 待跟进：Temu 第 35 条抗辩程序；加州诉 OpenAI 应诉；11-20 Meta 磋商+ICO 智能体征询截止；11-23 选举准则征询；11-26 KIDS Act；12-02 AI Act 新禁令生效；多案 CJEU 判决

# 2026-11-18 执行记录（首次触发，写入孤儿批 2026-372~377）

- 覆盖窗口 2026-11-16~11-17（上次执行 11-15，commit 846970c）；fetch 后本地与远程一致（67e3c06），无双管道冲突；起始工作区干净，水位 2026-371 / e172 / dpa-eu-059
- 新增 6 条新闻：2026-372（欧委会对 Temu 作出 DSA 第35条初步违规认定 IP/26/2463：抽检重文件轻实物、审核不看产品安全、店铺级制裁可换店绕开，确认后最高罚全球营业额 6%，heat 10，11-17）/ 2026-373（EDPS 意见 36/2026 评 KIDS Act：反对普遍化年龄验证、排除算法年龄估计、建议修订 GDPR 设统一同意年龄，heat 7，11-13）/ 2026-374（EDPB 致函欧委会呼吁跨监管信息交换立法基础，pay-or-consent 并行审查例证，heat 7，11-12）/ 2026-375（ICO AI 辅助 SAR 指引：AI 起草不使请求无效、不当然"过度"、不自动延期，heat 6，11-11）/ 2026-376（欧委会 AI Act 第27条 FRIA 模板草案征询，heat 6，11-16）/ 2026-377（纽约州 RAISE Act 注册门户上线：2027-01-01 注册截止、72 小时事件报告、首次违规最高 $1M，heat 5，11-10）
- 配套：e173（Temu）；dpa-eu-060/061、dpa-uk-013、dpa-fr-005（CNIL 十项简易处罚 11-09，€3k–20k 上限，MFA/日志/RGS/DPIA）；Laws id2/id3/id12 刷新（updateTime 11-16/17/13）；执法统计卡未动（Temu 属既有正式程序内初步认定）
- 排除：Apply AI Summit（11-16，程序性活动）；DPC 11-17 转发 MTCH＝已收录；EDPB 11-13 条款声明＝2026-367 已收录
- **长时挂起与双管道汇合（关键教训）**：本次执行因系统挂起从 11-17 23:22 中断至 11-19 00:07；期间 11-18 档另一管道在同一仓库将本批写入内容作为"孤儿批"核验保留（未重编 ID）并追加 2026-378~381/e174/dpa-ie-017/uk-014，打包为提交 3aa2eda 并更新 HANDOVER §49；本次恢复后 fetch 发现本地已含全部内容、远程仍停 67e3c06 → 改为完成推送与部署验证，未重复提交
- **网络与推送通道**：ssh.github.com:443 完全超时（新断路），HTTPS 直连 github.com 恢复正常（200/0.47s）；已删除仓库级 insteadOf 重写规则并把 remote 固定为 HTTPS，keychain 凭证可用后 push 成功（67e3c06..3aa2eda）
- **校验脚本教训**：过夜网络抖动期 ENOTFOUND（rekabet.gov.tr、bfdi.bund.de）被误判新增失效——DoH 复核通道（1.1.1.1）在本机不可用返回 null 直接判死；BfDI 复跑即恢复，rekabet.gov.tr 经搜索引擎索引确认官方域名存活（内容更新至 11-06）后登记入基线（含恢复提醒）；另外 `node ... | tail; echo $?` 会取 tail 的退出码，校验退出码必须以日志文件或无管道方式捕获
- validate-links 最终 **exit 0**（无新增失效）；build 2.36s 成功；Actions run（3aa2eda）success；线上 index-BZYLmtZH.js 已确认含 2026-377/381、e173/174、dpa-fr-005 等全部新条目
- 待跟进：Temu 第35条抗辩期走向；11-20 Meta 磋商+ICO 智能体征询截止；11-23 DSA 选举准则征询；11-26 KIDS Act 征询；12-02 AI Act 两项新禁令生效；C-744/745/25 P、C-738/22 P、C-627/24 P、C-654/25 判决；rekabet.gov.tr 恢复可达后从基线移除

# 2026-11-20 执行记录

- 覆盖窗口 2026-11-18~11-20；fetch 后本地与远程一致（3aa2eda），无双管道冲突；起始工作区仅记忆/日志改动，无孤儿批；水位 2026-381 / e174 / dpa-eu-061·ie-017·uk-014·fr-005
- 新增 6 条新闻：2026-382（欧委会承认遭 AI 生成式网络行动，10-22 检测、11-19 公开，Sysper/MyPMO 下线逾10天，疑用开源 LLM 渗透框架 ARTEX，EDPS/CERT-EU 介入，heat 8）/ 2026-383（CRA 首部协调标准 EN 40000-1-1/-1-2 于 11-18 出版，覆盖浏览器/OS/密码管理器与云侧功能，30余部在编，heat 7）/ 2026-384（德奥提议 TikTok"欧洲化"，heat 8）/ 2026-385（CNIL 500 万罚单 SAN-2026-016：明文密码+共用账号+超10年留存，匿名公布，heat 7）/ 2026-386（EDPB 与17个充分性法域会议，2027 议题智能眼镜+隐私保护年龄验证，heat 5）/ 2026-387（DSA 委员会第21次会议，2027 工作计划六大优先+诈骗行为准则+广告库指南，heat 6）
- 配套：e175（CNIL 500万）、dpa-fr-006（CNIL 38 项简易处罚 €302,800）、dpa-eu-062（EDPB）；Laws id10 CRA 追加标准段 → updateTime 2026-11-18；执法统计卡未动
- 关键：11-18 档因仅 AI 聚合站报道而排除的"CNIL 500 万明文密码"本次经官网证实为真并收录，但公司匿名不可指名——"先疑后证"流程有效
- validate-links exit 0（395 外链，新增 7 唯一链接全 200；基线内仍 3 条）；build 2.14s 成功；提交 c40e04e 推送成功；Actions Build and Deploy（c40e04e）success；线上 index-wLob1DRk.js 已确认含 382~387/e175/dpa 新条目
- 水位 2026-387 / e175 / dpa-eu-062·fr-006，§3 执法 171、监管局 114、2026 新闻数组 385，HANDOVER §50
- 观察：另一工作流「Server Fallback Update」（3aa2eda）11-20 09:52 结论 failure，与本批无关，下次单独排查
- 待跟进：欧委会攻击归因与泄露结论、通报时限争议；CRA 标准 OJ 援引；TikTok 欧洲化是否入欧委会议程；11-23 选举准则征询、11-26 KIDS Act、12-02 AI Act 禁令

# 2026-11-23 执行记录

- 覆盖窗口 2026-11-20~11-23；HTTPS 直连 github 超时，改用 SSH 443（remote 已固定）完成 fetch/push；本地与远程一致，无双管道冲突
- 起始发现孤儿工作区（11-20/21 档中断遗留）：2026-388~393 + e176 + dpa-fr-007 + KIDS Act 段；6 链接 curl 200 后按先例保留、未重编 ID
- 本批新增 4 条：2026-394（爱尔兰 DPC 要求 X 暂停用 Grok Bot 采集的"第三方数据"训练，11-16 确认执行，heat 9）/ 2026-395（YouTube 与全美学区约 30 亿美元成瘾性设计原则性和解，11-20，heat 9）/ 2026-396（CJEU 佐审官 C-643/25：以数据付费不得称"免费"，11-19，heat 8）/ 2026-397（AI Act 治理机构制度化：AI 委员会新议事规则、咨询论坛选主席并锁定 AI 伴侣/AI 智能体议题，11-20，heat 5）
- 配套：e177~e179；dpa-ie-018 / dpa-eu-063；Laws id2（11-20）、id4（11-17）刷新；日历 2 节点；统计卡未动
- **校验脚本第五轮加固**：本地解析器整域过滤 politico/indiatoday/asiaone/businessinsider，且 dns.google/cloudflare DoH 被阻断 → 新增第三顺位 DoH（dns.alidns.com）、不再缓存 null 结果；最终 exit 0（350 有效/50 疑似/5 基线内/新增 0）；build 成功
- 提交 a676a0c 推送成功；Actions「Build and Deploy」success；线上 index-C5Nfvv7T.js 已确认含 394~397/e179/dpa-ie-018/Grok Bot/C-643/25
- 排除：EDPB 11-19 挪威两笔与意大利三笔小额、ICO 11-16 GTA6 提示、CNIL 已收、presscorner 仅贸易议题、digital-strategy 已全量核对
- 观察：「Server Fallback Update」工作流 11-22 仍为 failure，与本批无关，待单独排查

# 2026-11-24 执行记录

- 新增 2 条：2026-398（科斯塔 11-21 MFF 修订提案含 3% 欧盟层面数字服务税，路透/Internazionale）/ 2026-399（亚利桑那 AG 11-18 对 OpenAI 等启动刑事调查"银行疑遭失控AI代理渗透"，路透/The Star，2026-378 后续）+ e180（亚利桑那）
- 配套：日历 +1 节点（11-26 特别峰会）；DPA/Laws/统计卡无改动（窗口内各官方源无新执法；数字税为谈判立场未立法）
- validate-links 首跑报 politico/economictimes 两条既有链接"新增失效"（本地DNS过滤+前两个DoH端点被阻断）→ 将 dns.alidns.com 调至第一顺位后重跑 exit 0（352有效/49疑似/5基线内/新增0）
- build 成功（2.07s，index-YUbRcLdh.js）；提交 77aed75 已推送；Actions success；线上 bundle index-Du9DaAzr.js 已确认含 2026-398/399
- 水位更新：2026-399 / e180 / dpa-eu-063；HANDOVER §52 已记录
- 待跟进：11-26/27 MFF+数字税峰会、11-26 KIDS Act 征询、12-02 AI Act 禁令、C-643/25 判决、AWS/Azure 守门人认定

# 2026-11-27 执行记录

- 覆盖窗口 11-24~11-27；本地与远程一致无双管道冲突；起始水位 2026-399/e180/dpa-eu-063
- 新增 7 条新闻 2026-400~406：Temu CPC 八类承诺（欧委会 IP/26/2594，11-26）/ 澳洲 DDoC 法案通过（5%全球营业额罚则，11-25）/ 俄勒冈+弗吉尼亚诉 xAI Grok 生成 CSAM（11-23）/ 42 州介入 Character.AI 破产阻止聊天记录拍卖（11-26）/ CJEU Amazon Italia 邮政指令裁定（11-26）/ AI Act 科学专家组首次线下例会问询并入 OpenAI/Anthropic 调取（11-25）/ TikTok 回应德奥"欧洲化"（11-26）
- 配套：e181（Temu）/e182（Grok）+ 日历 3 节点；dpa-eu-064（希腊罚 Teleperformance €10万）；Laws id2/3/16 刷新，id16 updateTime→11-26
- **修复历史失效**：2026-009 的 mofcom 链接 404 → 换 artificialintelligenceact.eu 实施时间线页；校验退出码用日志文件捕获（不用管道 tail 的 $?）
- validate-links exit 0（390 有效/20 疑似均既有/4 基线内/新增失效 0）；build 31.64s 成功
- 提交 201f00a（数据）+ 019dc2f（HANDOVER §水位 2026-406/e182/dpa-eu-064）；Actions run 45989407336 与 45993345624 均 success；线上 bundle index-D3reMtmP.js 已确认含 Temu CPC、科学专家组等新内容
- 观察：另一工作流「Server Fallback Update」run 45984209487（针对 77aed75）因链接校验失败而 failure，与本批无关，待单独排查
- 待跟进：12-01 Character.AI 拍卖裁决、12-02 欧盟电信部长会议（TikTok 欧洲化站队 + AI Act 第5条禁令生效）、MFF 数字税峰会结果、11-28 KMCC 整改、C-643/25 判决

# 2026-11-27（第二档）执行记录

- 覆盖窗口 11-26~11-27（当日第二档，上档 201f00a/019dc2f 已收 11-24~26）；fetch 后本地与远程一致，无双管道冲突；起始仅记忆文件未提交改动
- 新增 6 新闻 2026-407~412：欧盟特别峰会 MFF 未决+数字服务税获广泛政治支持（11-27）/ OpenAI/Anthropic 二轮 RFI 已答复、AI Act 首走完"调取—追问—评估"链（11-25）/ 荷兰 NGO 申请禁售 Meta 智能眼镜（11-26）/ 智利 FNE 罚苹果 $8000 万+强制开放 iOS（11-27）/ 马来西亚 MCMC 诉谷歌 6 亿令吉（11-25）/ KFTC 审查 Apple Intelligence 广告（11-27）
- 配套：e183~e187 + 日历 2 节点 + dpa-uk-015 + Laws id2 刷新（updateTime 11-27）；统计卡未动
- 排除：专家组例会=2026-405 已收（408 仅取二轮 RFI 新进展）；德奥欧洲化/澳洲 DDoC/EDPB 眼镜声明上档已收；TikTok €530M、Meta €1.2B 旧案重发；ICO 训诫内政部属公共部门；CNIL+HAS 指南属指引事务
- 经验：2eu.brussels 本轮全站 000（历史稳定 200，疑似站点级临时不可达）→ RFI 改用 geroundtable；irish-presidency.consilium 子域本轮 200 可用（consilium 主站历史 403）
- validate-links exit 0（新增失效 0）；build 2.26s 成功；提交 5decbf7 推送；Actions run 46040629890「Build and Deploy」success；线上 index-CsSKjMu4.js 已确认含全部新条目
- HANDOVER 水位更新至 2026-412 / e187 / dpa-uk-015（另 eu-064/ie-018/de-005/fr-007/ch-004/tr-005 保持），新增第二档小节
- 待跟进：12-17/18 峰会 MFF+数字税表决、12-01 Character.AI 拍卖裁决、12-02 电信部长会议+AI Act 第5条禁令、11-28 KMCC 整改、阿姆斯特丹 Meta 眼镜裁决、智利法院受理、KFTC 裁决、AI 办公室二轮评估、C-643/25、AWS/Azure 守门人

# 2026-11-28 执行记录

- 覆盖窗口 11-27~11-28；fetch 后本地与远程一致（5decbf7），无双管道冲突；起始仅记忆文件改动；仓库水位与 HANDOVER §4 一致（2026-412/e187/dpa-uk-015·eu-064）
- 新增 4 条新闻：2026-413（荷兰DPA"暂勿购买"AI摄像眼镜警示，11-19 补录，涉雷鸟/Rokid 中国出海品牌）/ 2026-414（Meta Muse 英国上线 CMA/ICO/FCA 三监管联动，11-24）/ 2026-415（AI Office 嵌入式评估征询，11-27，digital-strategy 官方）/ 2026-416（欧委会确认浏览器竞争为 DMA 优先并与苹果磋商，11-27）
- 配套：e188/e189（数组开头）+ dpa-uk-016（ICO 智能体AI声明，官方页 curl 200）+ 日历 12-09 节点 + Laws id1/id2 刷新（updateTime 11-28）；统计卡未动
- 排除：欧委会"接受X透明度计划"=2026-07-15 旧事（官方清单证实）；马克龙施压=2025-12 旧闻；brusselspost 为 AI 聚合站不可直接采信
- 链接经验：OWA 官网本机 curl 000 → 用 news.lavx.hu（200）；politico 付费墙；londonjournal 301→200 可用；ICO 官网本轮 curl 200（历史 Cloudflare 403，需逐次实测）
- **基线清理**：rekabet.gov.tr 恢复可达，已从 link-baseline.json 移除（余 4 条）
- validate-links exit 0（新增失效 0）；build 2.25s 成功；提交 2834684 推送；Actions run 46169208474「Build and Deploy」success；线上 index-CNuPFQoQ.js 已确认含 2026-413~416/e188/189/dpa-uk-016/暂勿购买/嵌入式评估/12-09
- HANDOVER 水位更新至 2026-416 / e189 / dpa-uk-016，新增本节
- 待跟进：12-01 Character.AI 拍卖裁决；12-02 电信部长会议+AI Act 第5条禁令；12-09 嵌入式评估截止；12-17/18 MFF；阿姆斯特丹眼镜裁决（12月中旬）；KMCC 11-28 整改落地；苹果浏览器磋商；ICO 2027 春指引；Muse 自愿监测；C-643/25；AWS/Azure 守门人
