# ASPG 合规洞察 — 每日维护自动化记忆

## 运行记录

### 2026-11-30（覆盖窗口 11-28 ~ 11-30）
- 起点：本地与远程一致（2834684），工作区仅有 .workbuddy 记忆改动；无孤儿内容改动；幂等检查通过（无当日 daily update）
- 新增 5 条新闻（2026-417~421）、4 条执法（e190~e193）、法规库 id1/id2/id3 摘要刷新；水位 2026-421 / e193
- validate-links exit 0；build 成功（2.41s）；commit 8ad77ad + bde0523 已推送；线上 bundle index-BaaFJhaS.js 已含新内容
- 详见 HANDOVER.md 末节「2026-11-30」

## 长期经验（跨运行复用）
- 欧委会新闻稿正文：presscorner 详情页是 JS 渲染，WebFetch 拿不到；改用 `https://ec.europa.eu/commission/presscorner/api/documents?reference=IP/26/xxxx&language=en`（JSON 含 htmlContent 全文）
- presscorner RSS（`api/rss?language=en`）只含当日条目，跨日回溯需配合检索
- 内容农场（brusselspost 等）会把旧案改写成“本周新闻”，无官方源的“欧委会接受/罚款”标题须在 presscorner + digital-strategy 反查
- FTC 官网新闻列表页对 curl 返回空壳，改用中央社/联合早报等含案号与条款细节的转载稿
- 2eu.brussels 时通时断（曾全站 000，11-30 恢复 200）；eureporter 持续 403
- 链接校验基线（link-baseline.json）内失效 4 条不阻断；本地 DNS 会整域过滤 politico/indiatimes 等，脚本已用 AliDNS DoH 兜底

### 2026-12-01（覆盖窗口 11-30 ~ 12-01，跨月）
- 起点：本地与远程一致（919d163），幂等检查通过（无当日 daily update）
- 跨月结构：新建 src/data/news/2026-12.ts 并改 index.ts（import + 数组置顶）
- 新增 5 条新闻（2026-422~426）、执法 e194~e195、法规库新增 id17(CSAR)、id2/id3 摘要刷新、日历 +2 节点；水位 2026-426 / e195
- validate-links exit 0（402 有效 / 30 受限 / 基线内 4 / 新增 0；唯一新增受限为 El País Cloudflare 403，WebFetch 已验全文）；build 成功 2.10s；commit daf483e 已推送，线上 bundle index-6jh-bvvy.js 已含新内容
- 详见 HANDOVER.md 末节「2026-12-01」

## 长期经验补充
- El País 对 curl 403、WebFetch 可读全文：西语主流媒体可用「curl 判受限 + WebFetch 核验」组合
- CSAR 一手源：csa-scientist-open-letter.org/<Mon><Year>（如 /Dec2026），联署人数随时间增长，写稿须标时点
- 跨月必须新建月份文件并改 index.ts，否则新条目不上线
- `npx tsc -b` 与 `npm run build` 口径不同：e46 缺 heat 属历史遗留，不阻断 vite 构建

### 2026-12-03（覆盖窗口 12-01 ~ 12-03）
- 起点：本地与远程一致（82ac889），幂等检查通过（无当日 daily update）
- 新增 4 条新闻（2026-427~430）、执法 e196~e197、法规库 id2/id3 摘要刷新；水位 2026-430 / e197；顺手校正 HANDOVER 顶部水位表（原落后两次运行）
- validate-links exit 0（有效 415 / 受限 21 / 基线 4 / 新增 0）；build 成功 2.17s；commit eed66ef 已推送；线上新包 index-CDbmkEBM.js 已含 2026-427~430
- 构建期踩坑：4 条 overallImpact 误写 `'),` 致 esbuild 报错，已批量修正

## 长期经验补充（2026-12-03）
- **squidapplication.com 是高危聚合站**：会剥掉 AFP 原稿日期重发 2025 年旧闻（Shein 关停、CNIL cookie 罚款、X 上诉 1.2 亿），须用文中内部时间线反查后再用
- digital-strategy `https://digital-strategy.ec.europa.eu/en/news` 列表页可直接 WebFetch（日期＋直链），是欧委会数字政策当日动作最快入口；presscorner 每日新闻 `MEX/26/NNNN` 的 API 可取全文但常无独立 IP 直链
- ISMG 系（fraudtoday / bankinfosecurity）对 curl 403、WebFetch 可读全文并显示日期，与 El País 同属「curl 判受限＋WebFetch 核验」组合
- MLex 摘要页 curl 返回 200（正文付费墙），可作「日期＋要点」引用源

### 2026-12-04（覆盖窗口 12-03 ~ 12-04）
- 起点：本地与远程一致（9fa1969），幂等检查通过（无当日 daily update）
- 新增 4 条新闻（2026-431~434：DSA 第85条评估征集 / ICO Reddit 罚款终局 / 彭博称欧委会拟对 OpenAI·Anthropic 启动正式程序 / 理事会沙盒建议含「欧洲优先」）、执法 e198~e199、监管局 dpa-uk-017、法规库 id2/id3 摘要刷新；水位 2026-434 / e199 / dpa-uk-017
- validate-links exit 0（有效 420 / 受限 20 / 基线 4 / 新增 0），新增 7 个链接全部有效；build 2.38s；commit 9bcf941 已推送，线上包 index-CFRb5q1l.js 已含全部新 ID
- 详见 HANDOVER.md 末节「2026-12-04」

## 长期经验补充（2026-12-04）
- consilium.europa.eu 新闻页对 curl 恒 403（Cloudflare），但 `data.consilium.europa.eu/doc/document/ST-XXXXX-YYYY-ADD-1/en/pdf` 返回 200，可作官方一手链接
- ico.org.uk 列表页与单篇文章对 curl 均 200，且页面首行即发布日期，可直接采信
- 彭博付费墙报道可经 AI Affairs / Quartz / Seeking Alpha 转述确认原始日期（避免中文转载「12-05 电」的时区偏移）
- squidapplication 旧稿识别：看「政策生效年份」与「已实施措施」是否与现状冲突（该站会把 2025-11 AFP 稿去日期重发）
- 本地与 GitHub Runner 构建产物 hash 可能不同（Node 版本差异），核验线上更新应以新 bundle 内含新增 ID 为准

### 2026-12-08（覆盖窗口 12-04 ~ 12-08）
- 起点：本地与远程一致（9f5c07a），幂等检查通过；水位与 HANDOVER 记录一致（新闻 2026-434 / e199 / DPA 各前缀 / 法规库 17），无需校正
- 新增 4 条新闻（2026-435~438：欧委会首次把 AWS/Azure 认定为 DMA 云守门人 / Meta Muse 智能体登陆欧盟 / 爱尔兰 DPC AI 智能体训练声明 / Character.AI 破产拍卖结果）、执法 e200~e201、DPA dpa-ie-019 与 dpa-eu-065、法规库 id1(DMA)/id4(GDPR) 摘要刷新；水位 2026-438 / e201 / dpa-eu-065 / dpa-ie-019
- validate-links exit 0（无新增失效）；build 2.26s；提交 8792064 已推送；线上新 bundle index-DS621wYv.js 含全部 8 个新增 ID
- 排除项：X 1.2 亿欧元罚单系 2025-12-05 旧闻被内容农场重发，不收录；CSAR 12-08 第七次三方会谈截至执行时无公开结果，不收录

## 长期经验补充（2026-12-08）
- curl 直接下载 GitHub Pages 单 chunk（2.5MB）常在网络层被截断（本次 4m33s 只下到 851KB 而报错 MISSING）——先用 `curl -sIL` 读 Content-Length 比对本地字节数；截断时用 `-r` 范围请求分 3 段下载再 cat 合并，即可完整核验
- 核验线上部署不能只看单个 ID：先确认 index.html 的 script 引用已换新 bundle（旧 hP5pfGwd→新 DS621wYv），bundle 字节数对得上 Content-Length 才有意义
- WebFetch 对 github.io 返回「local fallback disabled」是环境限制，非站点故障；改用 curl 取 index.html + 分段下载 bundle 验证即可

### 2026-12-10（覆盖窗口 12-08 ~ 12-10）
- 起点：本地与远程一致（8792064），幂等检查通过；HANDOVER 顶部水位表原落后（记为 2026-434/e199），已校正为实际 2026-438/e201 并更新到本轮结果
- 新增 6 条新闻（2026-439~444：英国 16 岁社媒门槛 / CSAR 第七次三方会谈破裂 / 数字欧元政治协议 / 欧洲产品法提案 / 澳洲 TikTok 首张罚单+儿童隐私准则 / CNIL DGFIP 整改令）、执法 e202、监管局 dpa-fr-008、法规库 id14/15/17 状态刷新；水位 2026-444 / e202 / dpa-fr-008
- validate-links exit 0（有效 419 / 受限 31 / 基线 4 / 新增 0）；build 2.24s；commit c230e8a + 1bd53ef 已推送；线上新包 index-D70M9J4Y.js（字节数与 Content-Length 一致）含全部新 ID

## 长期经验补充（2026-12-10）
- `www.esafety.gov.au` 本机 curl 返回 000（网络层），WebFetch 可读全文、日期在页面首行「10/12/26」；条目链接改挂 ABC News（200）更稳
- `cnil.fr` 文章 slug 不能由标题推断（3 条试错全 404），但短 slug `/fr/mise-en-demeure-dgfip` 有效；采信前必须 WebFetch 核对标题与「发布时间」
- gov.uk 新闻稿＋部长下议院声明对 curl 均 200、首段含日期，优于中文转载（易出现「12-07 声明/12-08 提交」时区混淆）
- 理事会—议会共同成果：consilium 新闻稿 curl 恒 403，改挂 europarl press-room（200）作条目链接
- 检索旧闻识别新增两条特征：「政策生效年份」与「已实施措施」与现状冲突（WhatsApp €50M=2019、TikTok €530M=2025 均被聚合站重发）

### 2026-12-17（覆盖窗口 12-10 ~ 12-17，含 12-14 未提交补录）
- 起点：本地与远程一致（8573c78），但工作区有 12-14 写入未提交的改动（2026-445~448、e203、dpa-uk-018、法规库 id18、2026-07 一处链接替换）；逐条核验后并入本轮提交
- 新增 11 条新闻（2026-445~455）、执法 e204~e206、监管局 dpa-eu-066/dpa-fr-009/dpa-uk-019、法规库新增 id19（质量就业法案）+ id3(DSA) 摘要刷新；水位 2026-455 / e206 / dpa-eu-066 / 法规库 19
- validate-links exit 0（有效 441 / 受限 21 / 基线 4 / 新增 0）；build 2.41s（index-BPd402Zx.js）；commit 23d406c 已推送
- 重点：TikTok 19.1 亿欧元 DSA 罚单（12-17，IP/26/2854）、法国竞争管理局 Meta 2.75 亿欧元（12-15）、英国 CMA 强制 Meta 恢复 WhatsApp 第三方 AI 智能体（12-14）、AliExpress 整改计划（12-16）、DSA 可信举报者指南（12-16）、EDPB 第 10 条意见与法国处理者认证（12-16）、Quality Jobs Act 提案（12-15）

## 长期经验补充（2026-12-17）
- **开工先看 `git status`**：上一轮（12-14）写入了 4 条新闻等改动但未提交/未推送（疑执行中断），必须先核验再决定沿用或修正，否则 `git pull --rebase` 会因脏工作区失败
- presscorner API 文档结构：`publishDate` 在顶层，标题/正文在 `docuLanguageResource.title/htmlContent`；`api/search?language=en&text=...` 可用于反查中文检索到的提案编号（如 Quality Jobs Act → IP/26/2807）
- `cpsc.gov` 对 curl 恒 403（Akamai），WebFetch 可取全文（召回号/日期/SKU/units/incidents 齐全），属「curl 判受限＋WebFetch 核验」组合
- `autoritedelaconcurrence.fr/en/...` 与 `gov.uk/government/news/...` 对 curl 均 200，首行即日期，适合直接作条目链接
- 线上部署核验：`curl -s https://lbook820-gif.github.io/aspgcminsight/ | grep -o 'assets/index-[^"]*\.js'` 看 index.html 引用的新 bundle；新包需覆盖字节数并含新 ID

### 2026-12-17 17:00（补跑触发）
- `git pull --rebase origin main` 成功（已是最新）；幂等检查命中 `23d406c feat: daily update 2026-12-17`
- 判定今日更新已完成，跳过采集、写入、验证与发布；未产生变更

### 2026-12-18
- 起点：10b5712 已是最新（先 stash 自动化记忆改动再 pull --rebase 后 pop）；幂等检查通过（无 daily update 2026-12-18）；水位 2026-455 / e206 / 法规库 19 一致
- 新增 8 条新闻（2026-456~463：FTC–Google $10 亿 COPPA 和解补录、DPC 驳回联合国独立性关切、104 议员 AI 玩具联名信、英国高院驳回 Meta 诉 Ofcom、EU–澳–英三方儿童安全会谈、波兰 UODO 罚 DPD/Glovo、巴西参院通过 PL 4675、欧洲议会通过 PSD3/PSR）、执法 e207~e209、监管局 dpa-ie-020 / dpa-uk-020、法规库 id12/id2 刷新；水位 2026-463 / e209 / dpa-ie-020 / dpa-uk-020
- validate-links exit 0（有效 437 / 受限 33 / 基线内 4 / 新增 0）；build 2.52s（index-Cm5D3Jdi.js）；已提交推送，详见 HANDOVER 末节「2026-12-18」

### 长期经验补充（2026-12-18）
- `ftc.gov` 对 Node/curl 恒 404（Akamai 令牌拦截），WebFetch 可读全文；不能作条目链接（validate-links 判失效），改用 200 的权威转载（环球网等）并在 source 注明官方稿
- `europarl.europa.eu/news/en/press-room/...` 与 `thestar.com.my`（路透转载）、`huanqiu.com` 对 curl 均 200；巴西参院法案用 techpolicylaw.org 更新页（引 Agência Senado）作稳定链接
- 开工同样先看 `git status`：本轮开始时工作区仅自动化记忆未提交，先 stash 再 pull 后 pop 可避免 rebase 失败

### 2026-12-20（覆盖窗口 12-18 ~ 12-20，含 12-10~12-16 补录）
- 起点：本地与远程一致（532fcc5），幂等检查通过（无 daily update 2026-12-20）；水位 2026-463 / e209 / 法规库 19 一致
- 新增 8 条新闻（2026-464~471：ICO 训诫 HMRC / ICO 泄露统计 / 四州总检察长诉九家 AI 企业 / 法国韧性法案 NIS2 / 爱尔兰国家网络安全法案 / noyb 诉卢森堡-奥地利 DPA / Zalando DSA 抓取诉讼 / EDPB 年终致辞）、执法 e210~e211、监管局 dpa-uk-021/dpa-eu-067/dpa-fr-010/dpa-ie-021、法规库 id2/3/4/8 摘要刷新；水位 2026-471 / e211 / dpa-eu-067 / dpa-ie-021 / dpa-fr-010 / dpa-uk-021
- validate-links exit 0（新增 8 链接全部有效）；build 2.36s（index-zDJua4go.js）；commit bfd128e 已推送；线上新包 index-D2BS5C_O.js 字节数一致且含全部新 ID
- 详见 HANDOVER.md 末节「2026-12-20」

## 长期经验补充（2026-12-20）
- `ico.org.uk` 对 curl 恒 403（列表页与单篇均如此），改用引用训诫全文的 TSN Media（200）并在 source 注明官方训诫
- `gov.uk/api/search.json?filter_organisations=...&order=-public_timestamp&count=N` 可绕过 JS 列表页快速取机构最新文档与日期
- 周末（周六/日）欧委会 RSS、digital-strategy、EDPB 国家新闻基本无数字监管更新：应回溯周五下午遗漏项，并可补录本周内遗漏的要闻（IO非当日亦可，date 用原始发布日）
- `oireachtas.ie/en/bills/bill/2026/<N>/` 与 `brusselssignal.eu`、`cbsnews.com`、`freiheitsrechte.org`、`noyb.eu` 对 curl 均 200

### 2026-12-22（覆盖窗口 12-18 ~ 12-22，含 Alphabet DMA 上诉补录）
- 起点：本地与远程一致（440c39a），工作区干净；幂等检查通过；水位与 HANDOVER 一致（2026-471 / e211 / 法规库 19）
- 新增 5 条新闻（2026-472~476：荷兰 AP 脱衣应用首份举报 / 欧委会接手英伟达收购 Hugging Face 审查 / FTC+犹他+宾州诉 Roblox 及 CEO / 欧委会回应 Muse 智能体 / Alphabet 挑战 8.9 亿欧元 DMA 罚单补录）、执法 e212~e213、监管局 dpa-fr-011（CNIL 公布 GDPR 处理者认证标准）、法规库 id1/id2/id4 刷新；水位 2026-476 / e213 / dpa-fr-011 / 法规库 19
- validate-links exit 0（有效 452 / 受限 32 / 基线 4 / 新增失效 0）；build 成功 2.40s（index-0OmkJkdY.js）；commit 666ca5c 已推送
- 排除：AGCM 罚 Apple 9,863.5 万欧元系 2025-12-22 旧案（同月同日易误收）；Digital Networks Act 属电信基础设施非赛道

## 长期经验补充（2026-12-22）
- 检索时务必核对官方落款年份：AGCM 案例 A561（2025-12-22，Apple ATT 罚 9,863.5 万欧元）被搜索以“12 月 22 日”重推，与 2026 年同日混淆
- `audiovisual.ec.europa.eu/en/video/I-XXXXXX` 对 curl 200，含欧委会午间发布会逐字问答，是“软执法/未正式立案表态”的一手引用源
- `autoriteitpersoonsgegevens.nl` 文章页 curl 首查 403、复测 200（Cloudflare 波动）；`op.europa.eu` 出版局页面常被 Azure WAF 403，官方 OJ 链接可保留为“疑似受限”并用 WebFetch/检索核验
- 欧委会 presscorner MEX/26/NNNN 详情页 curl 200，但全文在 PDF 附件；无 pdftotext 时用检索结果＋详情页元数据交叉核验

### 2026-12-25（覆盖窗口 12-22 ~ 12-25，圣诞假期）
- 起点：本地与远程一致（666ca5c），工作区仅自动化记忆改动（stash→pull --rebase→pop）；幂等检查通过；水位 2026-476 / e213 / dpa-de-005 / 法规库 19 一致
- 新增 4 条新闻（2026-477~480：荷兰法院禁售 Meta 智能眼镜并禁 AI 训练／德国 DSC 认定 Twitch 违反 DSA／德国部长 Weimer 要求 TikTok 欧洲 51% 欧洲持股被拒／意大利 AGCM 查 Google·Microsoft 订阅单方变更）、执法 e214~e216、监管局 dpa-de-006、法规库 id3/id4 刷新、日历 +1 节点（2027-01-18）；水位 2026-480 / e216 / dpa-de-006
- validate-links exit 0（有效 442 / 受限 46 / 基线 4 / 新增 0）；build 2.31s（index-D22q_gMW.js）；commit f705921 已推送；线上新包 index-B0XqsU7G.js（2775043 字节，与 Content-Length 一致）含全部新 ID
- 详见 HANDOVER.md 末节「2026-12-25」

## 长期经验补充（2026-12-25）
- 圣诞假期欧委会 RSS/digital-strategy 几乎无数字监管更新，实质新增集中在成员国法院/监管机构（AGCM、BNetzA、荷兰法院）；需以本地语言检索并回溯前一周漏项补录
- agcm.it 新闻稿 slug 为案号式 `/media/comunicati-stampa/YYYY/MM/PS13224-PS13238`，可从首页 href 提取；Bundesnetzagentur 英文稿 `/SharedDocs/Pressemitteilungen/EN/2026/YYYYMMDD_*.html` 对 curl 200
- 荷兰判决仅得 ECLI 号（trendandticker 等二手源），rechtspraak.nl 新 slug 未命中；改挂新华社英文版（200）
- 部署核验：`curl -s 站点 | grep -o 'assets/index-[^"]*\.js'` 检测到 bundle 变更后，`curl -sIL` 取 content-length 与实际下载字节数比对，再 grep 新 ID 即可
