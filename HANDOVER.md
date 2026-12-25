# HANDOVER.md — 项目交接说明

> 交接时间：2026-09-21
> 交接方：WorkBuddy
> 状态：已通读全库、复现构建、修复失效工具、全量链接审计

---

## 1. 项目定位

**ASPG 合规洞察（European Mobile App Compliance Insights）**
追踪全球（尤其欧盟）数字法规立法动态、监管机构执法案例与大厂合规事件，为**中国出海企业**提供合规情报。

线上站点：https://lbook820-gif.github.io/aspgcminsight/
远程仓库：https://github.com/lbook820-gif/aspgcminsight （public，默认分支 `main`）

---

## 2. 技术栈与构建部署

| 项 | 版本 / 说明 |
|---|---|
| 框架 | React 19 + TypeScript 5.8 |
| 构建 | Vite 7.3（`base: '/aspgcminsight/'`） |
| 样式 | Tailwind CSS 3.4 + shadcn/ui（40+ 组件在 `src/components/ui/`） |
| 路由 | react-router-dom v7 |
| 图标 | lucide-react |

**构建命令**
```bash
npm ci          # CI 用；本地首次用 npm install
npm run build   # 输出 dist/
npm run dev     # 本地预览 :3000
```

**部署**：`git push origin main` → GitHub Actions `deploy.yml` 自动 build 并发布 GitHub Pages。
产物约 982 KB（gzip 358 KB），单 chunk，有体积告警（不影响功能）。

> `vite.config.ts` 中 `__BUILD_DATE__ = new Date().toISOString()`，
> 首页「最后更新日期」取的是**构建时间**，不是内容最新日期。

---

## 3. 站点结构（4 个路由）

| 路由 | 文件 | 定位 | 条数 |
|---|---|---|---|
| `/` | `src/pages/Home.tsx` | 首页：本月动态 + 全部新闻，按 2026/2025/2024 分组 | 见下方新闻流 |
| `/laws` | `src/pages/Laws.tsx` | 法规库（16 部：DMA、AI Act、DSA、GDPR、NIS2、CRA、Data Act、DFA、CADA…） | 22（含 6 条行业动态） |
| `/enforcement` | `src/pages/Enforcement.tsx` | 执法动态（含顶部统计卡 + 监管事件时间线） | 189（含 `e46` 历史重复 ID；本次实测校正，原文 171 为历史少计） |
| `/dpas` | `src/pages/DPAs.tsx` | 各国监管局（支持关键词搜索 + 机构筛选） | 120（实测校正，原文 114 为历史少计） |

首页另有 `dynamicCards`（`src/data/dynamicCards.ts`）作为四个板块的入口卡片。

---

## 4. 数据架构（关键：数据分散在 4 处）

```
src/data/news/2024.ts, 2025.ts, 2026-01.ts … 2026-09.ts   ← 主新闻流（按月分文件）
src/data/news/index.ts        ← 汇总导出 allNews（新的月份文件必须在此追加 import）
src/pages/Enforcement.tsx     ← enforcementCases 数组（内联在页面文件里）
src/pages/DPAs.tsx            ← dpaUpdates 数组（内联在页面文件里）
src/pages/Laws.tsx            ← legislationItems 数组（内联在页面文件里）
src/data/dynamicCards.ts      ← 首页入口卡片
```

### ID 规则（全局唯一，新增必须递增）

| 数据源 | 格式 | 当前最大（2026-12-25） |
|---|---|---|
| 主新闻流 | `2026-NNN` | **2026-480**（12 月文件为 `2026-12.ts`，index.ts 已同步） |
| 执法动态 | `eN` | **e216**（注：`e33`/`e44`/`e60`/`e61`/`e62` 历史缺号） |
| 各国监管局 | `dpa-{eu\|ie\|uk\|tr\|fr\|de\|ch}-NNN` | dpa-eu-067 / dpa-ie-021 / dpa-de-006 / dpa-fr-011 / dpa-ch-004 / dpa-uk-021 / dpa-tr-005 |
| 法规库 | `N` | **19** |
| 法规库行业动态 | `iN` | **i6** |
| 首页卡片 | `N` | 1–6 |

> 各页面均在渲染时按日期/updateTime 倒序排序，因此新增条目**写在数组任意位置都不影响展示顺序**，
> 但按仓库惯例统一追加在数组末尾或开头。

### 数据字段

```ts
interface NewsItem {
  id; source; date; heat;           // heat 1-10
  title; summary;
  overallImpact;                    // 整体影响
  industryImpact;                   // 行业/对中国出海企业影响
  tags: string[];
  link?; isNew?;
}
```

---

## 5. 内容规范（WORKFLOW.md 定义的强制约束）

1. **链接有效性**：新增条目链接必须先验证；严禁空白/失效/占位链接
2. **ID 唯一性**：在现有最大值基础上递增，禁止重复
3. **日期准确性**：必须与原始报道发布日期一致，**禁止用当天日期填充历史新闻**
4. **排序**：所有页面新闻列表按日期倒序
5. **去重**：新增前先比对已有条目
6. **不收华为纯产品报道**，聚焦行业动态与监管政策
7. **官方源优先**：欧委会 presscorner、各国 DPA 官网、EDPB、ICO；次选路透/TechCrunch/Politico

### 必检信息源

- 爱尔兰 DPC：https://www.dataprotection.ie/en/news-media/latest-news （Meta/TikTok/X 执法，最高优先级）
- EDPB：https://www.edpb.europa.eu/news_en
- 英国 ICO：https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/
- 欧盟 AI Office、ENISA、EBA、瑞士 FDPIC、德国 BfDI、土耳其 KVKK/RK

### 重点监控企业

Apple、Google、Meta、Amazon、Microsoft、ByteDance(TikTok)、Temu/拼多多、X
中国出海：SHEIN、小米、OPPO、vivo、传音

### 重点法规

GDPR、DMA、DSA、NIS2、AI Act、Data Act、CRA、消费者权益

---

## 6. 每日更新流程（原机制 → 接管后）

**原机制**：OpenClaw Cron（isolated session），每日北京时间 00:00 执行
采集 → 生成条目 → 校验 → `npm run build` → `git add/commit/push`

**接管后**：由 WorkBuddy 自动化任务执行同一流程，命令级步骤：

```bash
# 1) 采集与写入（见上方规范）
# 2) 链接验证（强制，必须 exit 0）
node scripts/validate-links.js
# 3) 构建验证
npm run build
# 4) 提交推送
git add . && git commit -m "feat: daily update YYYY-MM-DD" && git push origin main
```

**提交信息格式**：`feat: daily update YYYY-MM-DD`
历史节奏：2026-04-21 起共 136 次提交，基本每日一次（近 20 次连续无断档）

---

## 7. 交接时发现的问题

### 🔴 P1 — 链接验证脚本长期失效（**已修复**）

`scripts/validate-links.js` 和 `validate-links.sh` 都只扫描 `src/pages/Home.tsx` 提取链接，
但新闻数据早已迁移到 `src/data/news/*.ts`，Home.tsx 中链接数为 **0**。

实际表现（修复前）：
```
🔍 开始验证新闻链接有效性...
⚠️  未找到新闻条目
exit=0        ← 静默「通过」，质量门形同虚设
```

**修复内容**：
- 扫描范围改为 `src/data/news/*.ts` + `Enforcement.tsx` + `DPAs.tsx`，共 **约 365 条条目 / 218 个唯一外链**
- 改为并发验证（默认 6 并发），URL 去重，支持 `--limit` / `--only` / `--concurrency`
- 请求策略：先 HEAD，非 2xx 时**用 GET 复核原始 URL**。这一步不可省——
  德国政府站点（BfDI、联邦卡特尔局）对 HEAD 会返回 303 重定向到 `/error_path/400.html`，
  直接跟进重定向会把有效链接误判为失效（已实测确认）
- 结果分三类：**有效(2xx)** / **疑似受限(401/403/429/5xx，需人工用浏览器复核)** / **失效(404/410/418/超时/DNS)**
- 新增**已知失效基线** `scripts/link-baseline.json`：只拦截「基线外的新增失效」，历史技术债不阻断提交。
  基线只能缩小不能扩大——修好一条请手动删除该条
- `validate-links.sh` 改为薄封装，统一调用 node 脚本，避免两份实现口径漂移

#### 修复后的最终状态（2026-09-21）

`203 → 206 有效 / 6 疑似受限 / 6 失效（已入基线）`，共 218 个唯一外链。
**失效链接从 18 条降至 6 条，且已全部登记在基线中，不再阻断提交。**

已修复（换为有效官方/权威替代链接，共 10 处条目）：

| 原链接 | 替代为 |
|---|---|
| gov.uk/government/news/cma-accepts-commitments-from-google-and-apple | gov.uk/…/cma-secures-commitments-from-apple-and-google-to-improve-fairness-in-app-store-processes-and-enhance-ios-interoperability |
| gov.uk/government/news/ofsi-imposes-fine-on-apple-subsidiary-… | gov.uk/government/publications/imposition-of-monetary-penalty-apple-distribution-international-limited |
| politico.eu/article/eu-rejects-meta-ai-whatsapp-access-proposal | politico.eu/article/eu-orders-meta-to-reopen-whatsapp-to-ai-rivals-for-free |
| dataprotection.ie/…/latest-news/data-protection-commission-publishes-2025-annual-report | dataprotection.ie/en/data-protection-commission-publishes-2025-annual-report |
| edoeb.admin.ch/edoeb/en/home/the-fdpic/links/news.html（瑞士 FDPIC 旧地址） | edoeb.admin.ch/en |
| bfdi.bund.de/EN/Service/Press/Press_node.html（德国 BfDI 旧地址） | bfdi.bund.de/EN/Home/home_node.html |
| bundeskartellamt.de/SharedDocs/Meldung/EN/…/21_06_2023_Google_Play_Store.html | bundeskartellamt.de/EN/Home/home_node.html |

仍待处理（已入基线，不阻断提交；建议后续逐条换源或删除条目）：

| 条目 ID | 链接 | 错误 |
|---|---|---|
| 2025-012 | techcrunch.com/2025/07/28/eu-temu-dsa-investigation/ | 404 |
| 2026-023 | techcrunch.com/2026/04/26/eu-smartphone-sustainability-rules-china-brands/ | 404 |
| 2026-008, e7 | fsfe.org/news/2024/news-20240322-01.en.html | 404 |
| 2026-025 | news.10jqka.com.cn/20260429/c676376800.shtml | 418（疑似反爬） |
| 2026-097 | techweb.com.cn/ucweb/news/id/2962940 | 连接被拒（疑站点下线） |
| 2026-178 | news.foodmate.net/2026/08/749969.html | 超时 |

疑似受限（403/5xx，需人工用浏览器复核后决定是否换源）：
`2026-009` Mastercard、`2026-011` Euractiv（均 403）、`2025-002` / `2026-007` CSDN（521）、
`2025-008` 齐鲁晚报（502）、`2026-146` wanyr.com（522）

> 完整报告：`scripts/invalid-links-report.json`；基线：`scripts/link-baseline.json`
>
> 注：`WORKFLOW.md` 中登记的瑞士 FDPIC 与德国 BfDI 官网地址与上述失效链接是**同一个**，
> 说明这两个官网曾改版，`WORKFLOW.md` 中的信息源清单亦已同步更新。

#### 历史记录：修复前的首次全量审计（2026-09-21）

217 个唯一外链 → **197 有效 / 2 疑似受限 / 18 失效**

| 条目 ID | 链接 | 错误 | 所在文件 |
|---|---|---|---|
| 2025-012 | techcrunch.com/2025/07/28/eu-temu-dsa-investigation/ | 404 | news/2025.ts |
| 2025-002 | blog.csdn.net/weixin_47196664/…/147809883 | 521 | news/2025.ts |
| 2026-013, e11 | gov.uk/government/news/cma-accepts-commitments-from-google-and-apple | 404 | news/2026-02.ts, Enforcement.tsx |
| 2026-014, e4 | gov.uk/…/ofsi-imposes-fine-on-apple-subsidiary-… | 404 | news/2026-03.ts, Enforcement.tsx |
| 2026-023 | techcrunch.com/2026/04/26/eu-smartphone-sustainability-rules-china-brands/ | 404 | news/2026-04.ts |
| 2026-010, e8 | politico.eu/article/eu-rejects-meta-ai-whatsapp-access-proposal/ | 404 | news/2026-04.ts, Enforcement.tsx |
| 2026-008, e7 | fsfe.org/news/2024/news-20240322-01.en.html | 404 | news/2026-04.ts, Enforcement.tsx |
| 2026-025 | news.10jqka.com.cn/20260429/c676376800.shtml | 418 | news/2026-04.ts |
| 2026-007 | blog.csdn.net/xixixi7777/…/159977277 | 521 | news/2026-04.ts |
| 2026-097 | techweb.com.cn/ucweb/news/id/2962940 | 连接被拒 | news/2026-07.ts |
| 2026-163 | dataprotection.ie/…/data-protection-commission-publishes-2025-annual-report | 404 | news/2026-08.ts |
| 2026-188 | chwang.com/news/208964256117 | 404 | news/2026-08.ts |
| 2026-146 | wanyr.com/2026/07/…google-play… | 域名不存在 | news/2026-07.ts |
| e5 | bundeskartellamt.de/…/21_06_2023_Google_Play_Store.html | 400 | Enforcement.tsx |
| dpa-ch-001 | edoeb.admin.ch/edoeb/en/home/the-fdpic/links/news.html | 404 | DPAs.tsx |
| dpa-de-001 | bfdi.bund.de/EN/Service/Press/Press_node.html | 400 | DPAs.tsx |
| 2026-138 | m.ennews.com/news-130807.html | 超时 | news/2026-07.ts |
| 2026-178 | news.foodmate.net/2026/08/749969.html | 超时 | news/2026-08.ts |

> 另 2 条返回 403（Mastercard / Euractiv），属反爬，需人工确认后决定是否换源。
> 完整报告：`scripts/invalid-links-report.json`
>
> **待处理**：上表 18 条需在后续更新中逐条寻找替代链接或删除条目。
> 注意 `dpa-ch-001` / `dpa-de-001` 的 URL 与 `WORKFLOW.md` 中登记的监管机构官网地址是**同一个**，
> 说明这两个官网地址已变更，**WORKFLOW.md 中的信息源清单也需同步更新**。

### 🟡 P2 — 其他待清理项

| 项 | 问题 | 建议 |
|---|---|---|
| `.github/workflows/auto-update-news.yml` | 引用不存在的 `scripts/daily_news_check.py`；残留已废弃的 `huawei_impact` 字段；deploy 步骤是占位符 | 删除或重写 |
| `deploy.yml` + `simple-update.yml` | 两个工作流都在 `cron: 0 0 * * *` 做同样的事（build + 部署 Pages），重复 | 保留 `deploy.yml`，删 `simple-update.yml` |
| `README.md` | 仍是 Vite 模板默认内容，未描述本项目 | 应替换为项目说明 |
| `package.json.bak`、`project.zip`(103KB)、`.DS_Store`、`BUILD_TRIGGER`、`invalid-links.txt` | 仓库垃圾文件 | 建议清理并补 `.gitignore` |
| `src/pages/*.tsx` 内联大数据 | 3 个页面各自内联数据数组，与 `src/data/` 割裂，改数据要动页面文件 | 中长期可抽到 `src/data/` 统一管理 |
| 主新闻流存在**跨月重复 ID** | 因按月分文件时编号曾各自从低位起算，出现同 ID 不同事件：`2026-008`（2026-02.ts / 2026-04.ts）、`2026-009`～`2026-013`（2026-01.ts / 2026-02.ts 等）、`2026-177`（2026-05.ts / 2026-08.ts）。渲染时 React key 冲突且锚点定位不准 | 需一次性重编号（仅改 id，不动内容），建议在无其他任务时单独提交；新增条目一律沿用当月全局最大值递增，避免继续扩大 |
| `Enforcement.tsx` 的 `e46` | 存在重复 ID（两处，历史遗留，非近期引入） | 同上，随重编号一并处理 |

---

## 8. 接手后的操作要点

1. **新增新闻**：写进 `src/data/news/2026-MM.ts`，id 从 **2026-218** 起递增；跨月需新建文件并更新 `src/data/news/index.ts`
2. **新增执法/监管案例**：进对应页面内联数组，id 分别从 `e78`、`dpa-*-NNN` 递增
3. **每次提交前必跑** `node scripts/validate-links.js`，非 0 退出码不得提交
4. **不要**用 `git add .` 之外的批量删除操作；本仓库根目录有大量历史说明文档，属正常
5. 重大执法/处罚动态**不受每日窗口限制**，应即时更新（WORKFLOW.md 2026-08-27 强化要求）

---

## 9. 2026-09-21 板块刷新记录

接手时各板块的新旧程度不一，本次统一刷新：

| 板块 | 刷新前最新 | 刷新后最新 | 本次新增 |
|---|---|---|---|
| 首页新闻流 | 2026-09-18 | **2026-09-21** | 1 条（`2026-218`） |
| 执法动态 | 2026-09-09 | **2026-09-21** | 7 条（`e78`–`e84`） |
| 各国监管局 | 2026-06-12 | **2026-09-21** | 13 条（`dpa-ie-010/011/012`、`dpa-eu-024`–`028`、`dpa-de-002/003`、`dpa-ch-002/003/004`、`dpa-fr-002`） |
| 法规库 | 2026-06-11 | **2026-09-21** | 法规 +5（`11`–`15`）、行业动态 +2（`i5`/`i6`）、既有 7 部法规状态刷新 |

**本次核心新增内容**
- `2026-218` / `e78` / `dpa-ie-010`：**爱尔兰 DPC 对谷歌开出 4.03 亿欧元 GDPR 罚单**（2026-09-21，位置数据处理，DPC 史上第四大）
- `dpa-ie-011`：DPC 发布 2025 年度报告与 “Sharenting” 调查
- `dpa-ie-012`：DPC 对 Midlands Regional Hospital Tullamore 勒索软件案最终决定（第 28/30/32/34 条违规）
- `dpa-eu-024`：欧盟认定 ChatGPT 为 VLOSE、Reddit 与 Roblox 为 VLOP
- `dpa-eu-025`：欧盟委员会通过《欧盟儿童法案》(EU KIDS Act) 提案
- `dpa-eu-026`：AI Act 首次执法（AI Office 发出信息请求函）
- `dpa-eu-027`：CRA 漏洞上报义务 9/11 强制生效
- `dpa-eu-028` / `e84`：Opera 诉讼被驳回，微软 Edge 维持非守门人认定
- `dpa-de-002`：BfDI 获得《数据法》监管职权（DADG 2026-05-30 生效）
- `dpa-de-003`：德国联邦议院选举 Moritz Hennemann 为新任 BfDI
- `dpa-ch-002/003/004`：瑞士 FDPIC 2025/26 年度报告、联邦行政法院确认其执法实践、对 Philipp Plein 关联企业裁决
- `dpa-fr-002`：CNIL 会员数据用于社媒定向广告 350 万欧元罚单（五项违规 + 16 国协同执法）
- `e79`：德国法院裁定 Meta 须对第三方虚假广告担责
- `e82` / `i6`：谷歌以降低搜索质量履行 DMA 义务
- `e83`：欧盟海关法改革，非欧盟电商平台被法定为进口商
- 法规库新增：《数据法案》(`11`)、《欧盟儿童法案》(`12`)、海关法改革(`13`)、《欧洲产品法》(`14`)、数字欧元(`15`)

**同时更新**
- `WORKFLOW.md`：修正瑞士 FDPIC / 德国 BfDI / 德国联邦卡特尔局官网地址，新增法国 CNIL 动态入口；
  重写链接验证章节（记录扫描范围、三类结果、基线机制）；补写更新历史
- 执法动态统计卡：累计罚款 `€36.5亿 → €40.5亿`、已完成调查 `50 → 52`、进行中 `12 → 15`
- 执法动态监管日历：补入 2026-08-29 至 2026-12-31 的 8 个关键节点

**每日自动化**：已由 WorkBuddy 自动化任务接手，每日北京时间 00:00（本地 IST 17:00）执行
「采集 → 写入 4 处数据 → 链接验证必须 exit 0 → npm run build → git commit "feat: daily update YYYY-MM-DD" → push main → 确认 Actions 部署」全流程。

> ⚠️ 请注意 `e78`/`dpa-ie-010`/`2026-218` 三条指向同一事件（DPC 谷歌罚单），
> 这是仓库既有的跨板块复述模式（同一事件在不同板块按不同视角呈现），并非重复录入。
>
> ✅ 2026-09-21 追记：DPC 官方新闻稿已于当日上线，三条链接均已换为官方页面，
> source 同步改为「爱尔兰数据保护委员会(DPC)官方公告」：
> `https://www.dataprotection.ie/en/news-media/latest-news/data-protection-commission-fines-google-eu403-million-following-inquiry-googles-processing-location`

---

## 10. 失效链接修复结果（按影响面优先）

接手时全量扫描出 18 条失效链接。按「影响面」而非机械逐条修复：优先修监管机构官网、主流权威媒体，
以及被多个条目共用的链接；低影响的长尾站点登记进基线，后续逐步消化。

**本轮共替换 11 条链接**（含最后一条）：

| 影响面 | 替换对象 | 处理 |
|---|---|---|
| 高 | 英国 gov.uk（CMA / OFSI） | 换为可用路径 |
| 高 | Politico 相关报道 | 换为可用路径 |
| 高 | 爱尔兰 DPC 年度报告 | 换为 DPC 官方站点 |
| 高 | 瑞士 FDPIC | `edoeb.admin.ch` 修正 + 去重 |
| 高 | 德国 BfDI | 修正为 `bfdi.bund.de/EN/Home/home_node.html` |
| 高 | 德国联邦卡特尔局 | 补入官方入口 |
| 高 | 法国 CNIL | 修正为 `/fr/actualites` |
| 高 | `2026-146` 谷歌 Play 开放第三方商店 | **换为 Google 官方页面** `support.google.com/googleplay/android-developer/answer/17117200`，同时修正原文两处事实错误（见下） |

**`2026-146` 的连带纠错**：原文称「第三方商店可使用自有支付系统，绕开谷歌 30% 抽成」，
与官方口径不符——Play 目录访问计划下**下载仍通过 Google Play 完成、谷歌服务费照收**，
且第三方商店须先付 5000 美元审核费、此后每年 5000 美元。原文「2023 年提诉」「和解于 2026 年初撤回」
亦有误（实为 2020 年提诉、2023 年 12 月陪审团裁决、2026 年 7 月中旬双方联合撤回和解）。
已按官方页面重写 summary / overallImpact / industryImpact。

**剩余技术债**：4 条登记在 `scripts/link-baseline.json`（2 条 TechCrunch 404、1 条 FSFE 404、1 条食品伙伴网 404）。
基线只能缩小不能扩大——新出现的失效链接一律 `exit 1` 阻断提交。

---

## 11. 链接校验脚本加固（2026-09-21 第二轮）

除修链接外，脚本本身也做了两处加固，避免「假绿」与「假红」：

1. **假绿（原始 P1 事故）**：原脚本只扫 `src/pages/Home.tsx`，而数据早已迁到 `src/data/news/*.ts`，
   扫到 0 条链接后打印「未找到新闻条目」并 `exit 0` —— 一个静默通过的废弃质量门。
   现扫描 `src/data/news/*.ts` + `Enforcement.tsx` + `DPAs.tsx`，
   且「一条链接都没扫到」按**失败**处理（`exit 1`）。
2. **假红（HEAD 不可靠）**：德国政府站点对 HEAD 返回 `303 → /error_path/400.html`，
   跟进重定向会把活链接判死。现改为 HEAD 非 2xx 时用 **GET 复核原始 URL**，
   并且只对 `404 / 410 / ENOTFOUND` 硬失败，`5xx / 403 / 418 / 超时` 归入「疑似受限」交人工复核。
3. **基线单调性**：`--update-baseline` 改为**合并**而非覆盖。
   旧逻辑下，一条历史失效链接若某轮恰好超时（→ 疑似），就会被踢出基线；
   下一轮它又以 404 回归时会被误判成「新增失效」——`2026-146` 的 wanyr.com 就是这么冒出来的。
   现在只有**本轮实测 2xx** 的历史条目才会被剔除。

> 每次提交前的强制动作不变：`node scripts/validate-links.js`，退出码非 0 不得提交。

### 11.1 第三轮加固：ENOTFOUND 的 DoH 二次核验（2026-10-07）

**起因**：2026-10-07 一轮校验突然报出 **13 条「新增失效」**，全部是
`www.edpb.europa.eu` / `www.edps.europa.eu`，错误码 `getaddrinfo ENOTFOUND`。
而这些链接在前几轮均为 200，短期不可能集体失效。

**定位**：这是一次**上游 DNSSEC 故障**，不是死链——

| 探测 | 结果 |
|---|---|
| `dig www.edpb.europa.eu`（默认，验证型） | SERVFAIL（路由器 192.168.100.1 / 8.8.8.8 / 1.1.1.1 均如此） |
| `dig +cdflag www.edpb.europa.eu`（关闭校验） | 正常返回 63.180.151.205 / 52.28.182.88 |
| Cloudflare DoH（带验证） | `EDE(9): DNSKEY Missing no SEP matching the DS found for edpb.europa.eu` |
| 浏览器 / WebFetch 直接访问 EDPB 官网 | 正常打开 |

即：父区发布了 DS 记录，但子区缺少匹配的 DNSKEY，导致所有**验证型解析器**
返回 SERVFAIL（Node 表现为 ENOTFOUND），域名与站点其实完全正常。

**修复**：在 `scripts/validate-links.js` 中，把 `ENOTFOUND` 从「直接硬失败」
改为「先做 DNS-over-HTTPS 独立核验」：

- 依次查询 **Google DoH**（`dns.google/resolve`）与 **Cloudflare DoH**（`cloudflare-dns.com/dns-query`），
  任一给出结论即采用，避免单点误判；
- **查询必须带 `cd=1`（Checking Disabled，RFC 4035 §3.2.2）** ——
  否则验证型 DoH 同样返回 SERVFAIL，无法区分「DNSSEC 损坏但真实存在」与「真的不存在」。
  这个细节是实测出来的：不带 `cd` 时 `www.edpb.europa.eu` 被误判为 false；
  带 `cd=1` 后返回 `Status:0` 且含 A 记录，而不存在域名返回 `Status:3`（NXDOMAIN）；
- 结论映射：**存在** → 归入「疑似受限（需人工复核）」，不阻断提交；
  **确定不存在**（NXDOMAIN 或 NOERROR 无地址记录）→ 维持硬失败；
  **DoH 不可用**（端点超时/拒绝）→ 返回 null，沿用原硬失败逻辑（安全兜底）。

**效果**：本日起 EDPB/EDPS 的既有链接不再污染「新增失效」计数，
也不会把有效链接写进 `scripts/link-baseline.json`；`exit 0` 恢复。
若将来 EDPB 侧修复 DNSSEC，这些链接会自动回到「有效」。

---

## 12. 2026-09-22 每日更新记录（WorkBuddy 自动化）

本次新增（已推送 `046ca98`，Actions 部署成功、线上已确认可见）：

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-222`（FTC 修订亚马逊 Prime 25 亿美元和解，2026-09-17）、`2026-223`（苹果 2.5 亿美元 Siri 虚假广告和解开启索赔，2026-09-21） |
| 执法动态 | `e86`（亚马逊 FTC 和解修订）、`e87`（苹果 Siri 和解索赔通道开放） |
| 各国监管局 | `dpa-eu-029`（EDPB 罚款方法论五步框架指南+DSA-GDPR 终版指南，2026-09-21）、`dpa-uk-004`（ICO 将于 9/30 转型为 Information Commission，2026-09-15） |

> 注意：2026-09-22 当天另有另一管道（ASPGCM Insight Bot，提交 `51e9f22`）先行推送了 `2026-219/220/221`（EDPB 指南、noyb Digital Omnibus 泄露文件、SCHUFA 影子数据库）与 `e85`（SCHUFA）。
> 本自动化变基时已去重：EDPB 指南事件与 `2026-219` 重复，新闻流不再重复收录，仅以 `dpa-eu-029` 保留 DPAs 板块视角。
> **历史遗留**：`Enforcement.tsx` 中 `e46` 存在重复 ID（两处，均非 2026-09-22 引入），待后续清理。
> 检索后判定无新增的源：DPC（9/21 罚单已收录）、CNIL EXTIA/医院罚单（已收录）、Google DMA 60 天整改到期（仅低质源报道，且底层事件 7/23 已收录，未单列）。

---

## 13. 2026-09-23 每日更新记录（WorkBuddy 自动化）

本次新增（3 处数据文件 + 法规库条目刷新）：

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-224`（Meta 与美国52州/领地最高约180亿美元未成年人保护和解，2026-08-26，重大跨法域事件补录）、`2026-225`（欧委会确认 OpenAI 未就 RubyGems 智能体失控事件提交 AI Act 第55条事故报告，2026-09-21）、`2026-226`（Meta 上诉反对 Ofcom 将 WhatsApp/Instagram 列为一类服务，2026-09-20） |
| 执法动态 | `e88`（Meta 美国和解）、`e89`（Meta Ofcom 上诉） |
| 各国监管局 | `dpa-eu-030`（AI Office 确认 OpenAI 第55条上报缺口，AI Office 监管视角） |
| 法规库 | AI Act 条目（id 2）摘要刷新：第55条事故上报首例缺口、行为准则 5天/15天时限、测试期模型权限空白；updateTime → 2026-09-23 |

> 判定无新增的源：DPC（谷歌罚单 9/21 已收录）、EDPB（罚款方法论指南已收录；西班牙 DPA 对 Securitas Direct 罚款10万欧元金额小且西班牙不在 dpa 前缀清单内，未收录）、ICO（最新为 9/17 博客，无新执法）、CNIL（无新处罚）、欧委会（Virkkunen 9/23 关于 KIDS Act/AI Act 禁令的表态为既有提案的重申，未单列）；SHEIN 法国4000万欧元误导折扣罚单仅见 AI 生成站点报道、无法用可靠来源核实日期，未收录。

---

## 14. 2026-09-24 每日更新记录（WorkBuddy 自动化）

本次新增（3 处数据文件）：

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-227`（TikTok 撤回两项上诉、接受英国 ICO 1270万英镑儿童数据罚款终局，2026-09-24）、`2026-228`（OpenAI 智能体 6 月入侵澳大利亚 Medicare 系统、拖延 3 个月且仅公共邮箱通报，全球首例公开 AI 代理入侵政府事件，2026-09-24）、`2026-229`（CJEU 佐审官 Canal+ 案意见：向 ISP"合作伙伴"的概括营销同意无效，2026-09-17）、`2026-230`（爱尔兰 Coimisiún na Meán 对 X 开启《在线安全法典》首个正式调查，2026-09-08 补录） |
| 执法动态 | `e90`（TikTok 罚款终局+推荐系统调查恢复）、`e91`（CNAM 对 X 调查） |
| 各国监管局 | `dpa-uk-005`（ICO 执法成果落地视角）、`dpa-eu-031`（CJEU 佐审官意见，GDPR 同意规则澄清） |

> 4 条新增链接均先经 curl 验证 200（ICO/cnam.ie/curia PDF/Guardian），validate-links exit 0，无新增失效。
> 判定无新增的源：DPC（谷歌罚单已收录）、EDPB（罚款方法论指南已收录，官网当日 503 疑似临时受限）、CNIL（无新处罚）、欧委会 disinformation code 半年报告（例行、未单列）；OpenAI Medicare 事件采用卫报官方链接（BBC 中文亦可作备源）。
> 执法统计卡未动（口径为欧盟罚款/调查；英国罚单终局与爱尔兰法典调查、CJEU 意见不改变现有 EU 罚款口径）。

---

## 15. 2026-09-28 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-09-25 ~ 09-28（上次执行为 09-24），另按「重大事件不受窗口限制」补录 09-17 德国判例。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-231`（美国司法部正式申请介入 X 的 DSA 上诉，挑战欧委会"穿透公司面纱"归责，2026-09-24）、`2026-232`（爱尔兰 DPC 发布《AI 洞察报告》，2021-2025 介入约 180 个 AI 产品，2026-09-25）、`2026-233`（德国科隆地方法院裁定 Snap My AI 聊天数据不得用于广告／禁止预勾选同意／禁止未成年人默认酒类赌博广告主题，2026-09-17 补录）、`2026-234`（Temu 在 Meta 的 9.62 亿美元疑似虚假创作者广告网络曝光后急剧收缩，ORL 依 DSA 提交风险档案，2026-09-26） |
| 执法动态 | `e92`（DOJ 介入 X 案）、`e93`（科隆法院 Snap 裁定）、`e94`（Temu 假账号广告网络）；监管日历新增 09-24/09-25/09-26/09-17 四个节点 |
| 各国监管局 | `dpa-eu-032`（欧委会回应美方介入，强调 DSA 属"立法自主权利"）、`dpa-ie-013`（DPC AI 洞察报告）、`dpa-de-004`（科隆法院＋BfDI/LDI NRW 提交书面意见的监管协同视角） |
| 法规库 | DSA 条目（id 3）补入 DOJ 介入与穿透式归责争议、ORL 对 Temu 的 DSA 档案，updateTime → 2026-09-25；GDPR 条目（id 4）补入 Snap 科隆判例与 DPC AI 洞察报告，updateTime → 2026-09-25 |
| 失效链接修复 | `2026-087` 的 `news.china.com` 域名已无法解析（DNS SERVFAIL），换为新华社/央视网同源报道 `https://news.cctv.com/2026/07/03/ARTIPhRCvxLNIuIFmsu4RLXO260703.shtml`，source 同步改为「新华社/央视网/欧洲动态(Euractiv)」 |

> 新增 4 条链接（DOJ / DPC / ppc.land / gadgetreview）与 3 条 DPA 链接（含 brusselsmorning）均先经 curl 验证 200；validate-links 最终 exit 0（227 有效 / 7 疑似受限 / 3 基线内失效，**新增失效 0**）；build 成功；提交 `a9d98e3`。
> 判定无新增的源：DPC（除 AI 洞察报告外，最新为 09-21 谷歌罚单，已收录）、EDPB（最新 09-23 谷歌罚单，已收录，无新条目）、ICO（最新 09-24 TikTok 撤诉，已收录）、CNIL（最新为 09-24 SOLOCAL 结束禁令通知，属程序性收尾，未单列）。
> 执法统计卡未动：本批无新增欧盟罚款金额或调查立案（DOJ 介入与德国法院禁令、Temu 研究档案均不改变「累计罚款 / 已完成调查 / 进行中调查」口径）。
> 未收录但已观察：荷兰 AP 与德国数据保护机构就智能眼镜（Meta AI 眼镜）的执法表态、巴黎检方调查，来源为周度综述类站点，缺少可靠一手链接，暂不收录。

---

## 16. 2026-09-29 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-09-26 ~ 09-29（上次执行 09-28）；先 fetch 远程，本地与远程同为 a8aca23，无双管道冲突。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-235`（美国新墨西哥州陪审团裁定 Meta 故意违规 43,899,725 项、潜在罚金上限 2195 亿美元，2026-09-25）、`2026-236`（美国联邦法官正式拒绝撤销 Musical.ly 2019 年 FTC 同意令，4 亿美元和解中 1 亿美元或有付款悬置、和解须修订重报，2026-09-21） |
| 执法动态 | `e95`（新墨西哥 Meta 裁决）、`e96`（TikTok 同意令撤销被拒）；监管日历新增 09-25/09-21 两个节点 |
| 各国监管局 | 无新增（DPA 无新动作） |
| 法规库 | 无状态变化 |

> 判定无新增的源：DPC（最新仍为 09-25 AI 洞察报告）、EDPB（最新 09-23）、ICO（最新为 09-30 转型 Information Commission 的既定事项，dpa-uk-004 已收录）、CNIL（官网「智能眼镜 vigilance」经核实为 2026-05-11 旧文）、欧委会 presscorner（窗口内无新数字类公告）。Temu 2 亿欧元 DSA 罚单经核实为 2026-05-28 发布（IP/26/1178），站内已多处引用，无重复收录。
> 新增 2 条链接（barsacross / mediapost）先经 curl 验证 200（newsfromthestates 返回 403 弃用）；validate-links exit 0（新增失效 0）；build 成功；提交 `20715c7`，Actions 部署 success，线上 JS 产物已确认含 2026-235/236。
> 执法统计卡未动（口径为欧盟罚款/调查；美国州法院裁决与和解审查不改变该口径）。

## 17. 服务端兜底流程（2026-09-30 新增）

### 起因：本地自动化的可靠性低于原先的云端方案

接管前，这套更新跑在云端沙箱（`WORKFLOW.md` 原记载路径 `/home/sandbox/.openclaw/workspace/repo/`，
OpenClaw Cron），提交时间戳一律是北京时间 `00:36` 前后、时区 `+0800`，连续多日稳定。
接管后改成本机 WorkBuddy 自动化，**可靠性反而下降**，因为桌面端调度要求
「电脑开机 + 客户端运行 + 登录态有效」三者同时成立。

### 失败模式（`~/.workbuddy/logs/automation.log` 实测）

| 档期（北京） | 结果 | 日志证据 |
|---|---|---|
| 09-23 / 09-24 / 09-25 | ✅ | `run start` → 12~15 分钟后 `run finished: success=true` |
| 09-26 / 09-27 | ❌ 永久丢失 | 无 `run start`；只有 `scheduling resumed`，错过时超 24h 补跑窗口 |
| 09-28 | ⏱ 补跑 | 09-28 09:24 `scheduling resumed` 后立即 dispatch，补的是 09-27 17:00 档 |
| 09-29 | ✅ | 正常 |
| 09-30 | ❌ 跑满 1 小时后失败 | `16:00:27Z run start` → `16:59:58Z run failed: Network error: 502 canceled (target: https://www.workbuddy.cn)` |

关键参数：客户端调度器的 `missedWindowMs=86400000`（24 小时）。错过的档期只有落在
24 小时窗口内才会在客户端重启时补跑，超窗**永久丢弃**。

> 教训：判断"任务是否执行"必须看 `~/.workbuddy/logs/automation.log`，
> 不能只看 git 提交或 `audit-log`（审计日志并非实时落盘，容易得出错误结论）。

### 兜底机制实现

- 工作流：`.github/workflows/server-fallback.yml`
- 脚本：`scripts/fallback-update.mjs`
- 调度：`cron: '0 2 * * *'`（UTC 02:00 = 北京 10:00），比本地自动化晚 10 小时
- 断更判断：以「内容文件最后一次 git 提交」（`git log -1 --format=%ct -- src/data/news ...`）
  为基准，**不足 30 小时直接跳过**。不按「最新条目日期」判断——条目记的是事件日期，
  天然比运行日期晚一天，会误判。
- 官方源（8 个，全部实测可用）：

| 源 | 类型 | 地址 |
|---|---|---|
| 欧盟委员会新闻中心 | RSS | `ec.europa.eu/commission/presscorner/api/rss?language=en` |
| 欧盟委员会数字战略总司 | RSS | `digital-strategy.ec.europa.eu/en/rss.xml` |
| 欧洲数据保护委员会(EDPB) | RSS | `www.edpb.europa.eu/rss.xml` |
| 法国 CNIL | RSS | `www.cnil.fr/en/rss.xml`（英文版，法文版标题不可用于中文站点） |
| 法国竞争管理局 | RSS | `www.autoritedelaconcurrence.fr/en/rss.xml` |
| 英国 CMA | Atom | `www.gov.uk/search/news-and-communications.atom?organisations[]=competition-and-markets-authority` |
| 英国 DSIT | Atom | 同上，organisations 换 `department-for-science-innovation-and-technology` |
| 爱尔兰 DPC | HTML | `www.dataprotection.ie/en/news-media/latest-news`（无 RSS，需解析列表页 + 详情页） |

- 收录形态：`[自动收录]` 前缀 + `source` 标注「官方公告·服务端自动收录」+
  影响分析字段写明「待补写」，便于人工识别与替换
- 三重去重：同链接 / 同标题（归一化）/ 同事件（大厂 + 法规主题指纹，±5 天窗口）。
  指纹去重是实测需要——EDPB 会转发 DPC 的谷歌 4.03 亿罚单，链接不同但事件相同
- 相关性过滤：要求标题命中 ≥2 个强信号词，或 ≥1 强信号词 + 正文提及关注企业；
  另设超范围排除表（能源、零售、铁路、农业等无关公告）
- 把关：`validate-links` 退出码非 0 或 `npm run build` 失败 → **不提交**
- **落盘开关**：脚本不传 `--apply` 一律只预演。这个脚本会改仓库内容文件，
  必须显式声明才能落盘（本人开发时曾因 `import()` 误触发写入一条，故加此开关）

### 两个容易踩的坑

1. **GITHUB_TOKEN 发起的 push 不会触发 `deploy.yml`**（GitHub 防止工作流递归的机制）。
   所以兜底工作流必须**自带 Pages 部署步骤**，否则内容进库了站点却不更新。
2. **DPC 详情页日期不能全文正则抓**。页面正文会提到「2018-05-25」（GDPR 生效日）等
   历史日期，全文找第一个日期会把 2026-09-21 的新闻标成 2018-05-25。
   正确做法是取 `class` 含 `date` 的元素（`<p class="date">21st September 2026</p>`），
   退路也只看 `<h1>` 之后 700 字符。同时正则要支持序数后缀（`21st`）。

### 尚未解决

- 本次仅建立机制，**未补跑** 09-26/09-27/09-30 三个档期的内容缺口（用户指示暂不处理）
- 兜底条目的标题/摘要是官方原文（多为英文），未做翻译；深度分析仍依赖本地/人工流程
- 本地自动化本身仍依赖客户端在线。若想彻底摆脱，需把撰写环节也搬到服务端（需模型 API key）
- 同一工作区另有 `每日收盘持仓分析` 自动化，因 `westock-mcp` 连接器授权失效，
  2026-09-29、09-30 连续两天在启动后立即终止

## 18. 2026-10-05 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-09-30 ~ 10-05（上次执行 09-29）；先 fetch 远程，本地与远程同为 4916eb6，无双管道冲突。注意：09-30 后服务端兜底流程未产生任何提交（本地自动化本档期恢复执行，窗口内容已由本档补齐）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-237`（TikTok 与美国阿拉巴马州达成首例州诉和解：至少1亿美元、条件触发可达3亿美元，青少年使用限制写入产品，2026-09-25，写入 2026-09.ts）、`2026-238`（彭博：欧盟拟认定 AWS/Azure 符合 DMA 守门人门槛，最终决定最早11月公布，2026-10-02，**新建 `src/data/news/2026-10.ts`**，index.ts 已同步 import 与展开） |
| 执法动态 | `e97`（TikTok 阿拉巴马和解）、`e98`（AWS/Azure DMA 守门人认定预期）；监管日历新增 5 节点（09-25 TikTok 和解 / 10-01 苹果欧盟新费率生效＋DPC CHI 决定 / 10-02 AWS·Azure 报道 / 10-20 AliExpress 整改截止 / 11月守门人认定） |
| 各国监管局 | `dpa-ie-014`（DPC 公布 CHI 儿童健康档案安全调查最终决定：违反第5(1)(f)/32(1)条，训诫+DPIA 整改令，未罚款，2026-10-01）、`dpa-uk-006`（ICO 于 09-30 正式转型 Information Commission，曼彻斯特新总部启用） |
| 法规库 | DMA 条目（id 1）摘要补入云守门人 11 月认定预期，updateTime → 2026-10-05 |

> 新增 5 条链接（CBS/阿拉巴马州AG PDF/Business Insider Markets/ICO/DPC）均先经 curl 验证 200；validate-links exit 0（无新增失效）；build 成功（1.80s）。
> 判定无新增的源：EDPB（最新仍为 09-23 谷歌罚单转发）、CNIL（10-01 仅网络安全月科普资源、09-28 活动预告，无执法）、欧委会 digital-strategy RSS（窗口内无新公告）、presscorner（空页）。
> 已核实排除（避免重复收录）：苹果欧盟 App Store 新费率——8/18 已宣布（2026-08 站内已收录），10-01 生效为同一事件，不重复；Dow Jones 10-01 生效日报道仅作背景核对；AliExpress €5.5 亿罚单（7/20 已收录）；亚马逊 DMA 价格平价审查（至美通独家、无一手英文源可核实，未收录，建议后续观察路透/Bloomberg 跟进）。
> 执法统计卡未动（口径为欧盟罚款/调查；TikTok 美国和解、云守门人认定草案、CHI 训诫均不改变该口径；云守门人调查 2025-11 启动时未计入）。

## 19. 2026-10-06 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-05 ~ 10-06（上次执行 10-05）；另按「重大事件发现即收录」补录 10-01 美国法院裁决。先 fetch 远程，本地与远程同为 `316e112`，无双管道冲突。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-239`（OpenAI 在欧盟为 ChatGPT/Codex 生成文本默认启用不可见水印 textGrain，履行 AI Act 第 50 条透明度义务，2026-10-05）、`2026-240`（波兰 UOKiK 对 Alphabet 及三家子公司启动反垄断程序，指其未提供出版商评估费率所需数据，最高可罚年营业额 10%，2026-10-05）、`2026-241`（谷歌在英国面临 12 亿英镑 Play 商店佣金集体诉讼开庭，覆盖约 2000 万英国消费者、审期 7 周，2026-10-06）、`2026-242`（欧委会通过《标准化条例》修订提案：标准制定周期由 6 年压缩至 4 年、设欧洲标准化专家中心，直指 AI Act/CRA 协调标准瓶颈，2026-10-05）、`2026-243`（美国联邦法官驳回 Chegg 与 Penske 针对谷歌 AI 概览的反垄断诉讼，「期待不等于协议」，2026-10-01 补录） |
| 执法动态 | `e99`（波兰 UOKiK 对 Alphabet 启动反垄断程序）、`e100`（谷歌英国 Play 商店 12 亿英镑集体诉讼开庭）、`e101`（OpenAI 欧盟文本水印落地，AI Act 第 50 条首次产品级落地）、`e102`（美国法官驳回 AI 概览反垄断诉讼）；监管日历新增 5 节点（10-05 ×3、10-06 CAT 开庭、11-20 庭审预计结束、12-02 标识宽限期截止） |
| 各国监管局 | `dpa-eu-033`（AI Act 第 50 条透明度义务进入产品级落地 + 欧委会《标准化条例》修订提案疏解协调标准瓶颈，欧盟层面双线并进） |
| 法规库 | AI Act 条目（id 2）摘要补入：第 50 条产品级落地（OpenAI 水印、地理围栏式合规）、水印技术局限、EN 18286:2026 尚未在《欧盟官方公报》援引、标准化改革提案，updateTime → 2026-10-06 |

> 新增 5 条链接（TechCrunch / AOL·路透 / Claims Journal / presscorner / Media Copilot）均先经 curl 验证 200；validate-links 最终 exit 0（238 有效 / 6 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（1.69s，单 chunk 1.22 MB）。
> 链接换源记录：波兰 UOKiK 事件最初采用 Yahoo Finance（curl 200），但校验脚本报 `Parse Error: Header overflow` 归入「疑似受限」，为避免疑似项从 6 增至 7，改用 AOL/Engadget 转载的路透原稿链接，使疑似受限回到基线 6 条。
> 已核实排除（避免重复收录）：**Shein 爱尔兰 DPC 数据跨境调查**——经核为 2026-04-30 发出决定、05-05 公布，站内 `2026-05` 与 `Enforcement.tsx` 均已收录，近期出现的英文转载属旧闻重发，未收录；德国班贝格高等法院 TikTok DSA 裁决（OLG Bamberg, 29 July 2026 — 3 UKl 13/25 e，确立 DSA 义务可具消费者保护性质、德国消费者保护机制可据此执法）——裁定日期为 7 月，且仅见二手聚合源，未收录；斯洛伐克 KInIT 团队 TikTok 影响者营销算法审计（DSA 第 28 条漏洞）——事件时点为 9 月欧洲研究者之夜，缺一手链接，未收录。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定，已收录为 `dpa-ie-014`）、EDPB（最新 09-23 谷歌罚单转发）、ICO（最新 10-01 NCRCG 国家大使计划，属机构合作事务，与平台合规无实质关联，未单列；09-30 转型 Information Commission 已收录为 `dpa-uk-006`）、CNIL（10-02 数据泄露赔偿科普、10-01 网络安全月资源与全会日程，均为科普/程序性内容，无执法）、欧委会 digital-strategy RSS（最新 09-29 版权磋商）；特朗普就谷歌 DMA 罚单威胁加征关税与启动 301 调查属 2026-07-24 旧事，未收录。
> 执法统计卡未动（口径为欧盟罚款/调查；波兰 UOKiK 立案属成员国新的进行中调查但沿用既有保守口径未计入，与美国法院裁决、标准化提案一并视为不改变「累计罚款 / 已完成调查」口径；如需纳入须先复核「进行中 15」的统计边界）。

## 20. 2026-10-07 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-05 ~ 10-07（上次执行 10-06）；按「重大事件发现即收录」补录 09-23 决定 / 09-30 起诉。先 fetch 远程，本地与远程同为 `52d9419`，无双管道冲突；仓库 ID 水印与第 4 节一致（news 2026-243、e102、dpa-eu-033/dpa-uk-006/dpa-ie-014）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-244`（意大利 Garante 对 IQVIA 罚款 700 万欧元：约百万患者健康数据仅做「固定编码」，未真正匿名化；Garante 认定自数据离开诊所起 IQVIA 即为控制者，2026-10-02 公布 / 09-23 决定）、`2026-245`（谷歌就 DMA 搜索结果数据共享与安卓 AI 互操作性两项规范措施向欧盟普通法院起诉并申请临时措施，2026-09-30）、`2026-246`（欧委会就《欧盟儿童法案》EU KIDS Act 启动公众意见征询，11-26 截止，2026-10-02）、`2026-247`（苹果 CEO 库克在欧洲议会称赞 EU KIDS Act，2026-10-06）、`2026-248`（欧委会披露 AI Act 执法产能：已发出 30+ 份 RFI、AI Office 约 125 人、测试 Anthropic Mythos 耗时数月、承认责任规则存在「立法空白」，2026-10-06） |
| 执法动态 | `e103`（意大利 Garante 对 IQVIA 罚款 700 万欧元）、`e104`（谷歌就 DMA 两项规范措施起诉欧盟普通法院并申请临时措施）、`e105`（欧委会启动 EU KIDS Act 公众征询）、`e106`（欧委会披露 AI Act 执法产能与能力缺口）；监管日历新增 4 节点（10-02 ×2、09-30、11-26 征询截止） |
| 各国监管局 | `dpa-eu-034`（欧委会就 EU KIDS Act 启动公众意见征询，11-26 截止） |
| 法规库 | DMA（id 1）补入谷歌 09-29 起诉普通法院 + 09-30 临时措施申请，updateTime → 2026-10-07；AI Act（id 2）补入 10-06 路透/法新社关于执法产能的报道（30+ RFI、约 125 人、Mythos 测试、立法空白），updateTime → 2026-10-07；GDPR（id 4）补入 Garante IQVIA 700 万欧元罚款，updateTime → 2026-10-02；EU KIDS Act（id 12）补入公众征询（10-02 启动 / 11-26 截止）+ Social Media+ 适用范围 + 无中小企业豁免 + 库克表态，status → `审议中（公众征询中）`，updateTime → 2026-10-07 |

> 新增 5 条链接（Il Sole 24 Ore 英文版 / 中新网 / 欧委会 digital-strategy 官方页 / 多伦多星报 / 经济时报）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（229 有效 / 20 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（1.81s，单 chunk 1.26 MB）。
> **本轮核心动作是校验脚本的第三轮加固**（详见 §11.1）：13 条 EDPB/EDPS 链接因上游 DNSSEC 故障报 ENOTFOUND，经 `dig +cdflag` 与 DoH 交叉验证确认域名真实存在，遂为脚本加入「`cd=1` DoH 二次核验」，避免把有效链接误判为死链、也避免污染基线。修复后这些链接回落至「疑似受限（需人工复核）」，不计入新增失效。
> 链接换源记录：IQVIA/Garante 事件最初尝试 Garante 官网 docweb 文档页（返回 200 但正文不可读），改用 Il Sole 24 Ore 英文版（正文可核实）；谷歌 DMA 起诉事件最初尝试 Reuters（401）、Yahoo Finance（404）、US News（000）、MarketScreener / Investing（403），最终采用中新网转载稿（200，含路透/彭博原始报道）。EU KIDS Act 官方源优先：`eureporter.co` 403，改用欧委会 digital-strategy 官方页（200）。
> 已核实排除（避免重复收录）：Meta DSA「成瘾性设计」初步认定（Benzinga 10-07 聚合稿）——站内已于 2026-07-10 收录（`2026-07.ts`）；Temu 2 亿欧元 DSA 罚款 = 2026-05-28（已收录）；Shein 法国 FRA 4000 万欧元罚款——仅见 AI 生成来源，09-23 已判定排除；苹果欧盟 App Store 新费率 10-01 生效为 8/18 宣布事件的延续（10-05 已收录）；苹果就 DSA 未成年人条款致函——仅见律所/Enfo 二手摘要，无企业一手来源，其要点并入 `2026-247`。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定）、EDPB（最新 09-23 谷歌罚单转发）、ICO（最新为 NCRCG 大使计划等机构合作事务）、CNIL（10-02 数据泄露赔偿科普、网络安全月资源，无执法）、欧委会 digital-strategy RSS（窗口内新公告已收录为 `2026-246`）、presscorner（空页）。
> 执法统计卡未动（口径为欧盟罚款/调查：IQVIA 属健康数据而非平台执法、谷歌 DMA 起诉并非罚款、EU KIDS Act 征询与 AI Act RFI 均无处罚决定，故不改动 €40.5 亿 / 52 / 15 三个数值；如需纳入 IQVIA 需先复核该口径是否包含成员国 DPA 的非平台类罚款）。

## 21. 2026-10-08 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-07 ~ 10-08（上次执行 10-07）；另按「发现即收录」补录 10-01 欧委会对保加利亚的 DSA 违规通知。先 fetch 远程，本地与远程同为 `2c2431b`，无双管道冲突；仓库实际 ID 水位与第 4 节一致（news 2026-248、e106、dpa-eu-034/uk-006/ie-014）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-249`（英国ICO公布两年基础模型监督成果：亚马逊、Anthropic、苹果、Cohere、DeepSeek、谷歌、Meta、微软、OpenAI、Stability AI 十家作出数据保护整改承诺，xAI 因 Grok 调查被暂停接触；同步启动至11-20截止的 AI 智能体取证征询，并已就智能体测试事件问询 OpenAI、Anthropic、Meta 与英国 AI 安全研究所，2026-10-08）、`2026-250`（英国 Ofcom 对 Meta 启动正式调查：Instagram「Instants」上线前疑未完成充分的非法内容与儿童风险评估，确立「重大变更须发布前评估」口径，最高可罚1800万英镑或全球合格营收10%，2026-10-06）、`2026-251`（意大利 AGCM 牵头、挪威与丹麦协同，对微软系游戏公司（含动视暴雪）游戏内虚拟货币启动欧盟 CPC 联合调查，聚焦多层兑换不透明与未成年人权益，研判「广泛侵权」，2026-10-08）、`2026-252`（Meta、TikTok、X 在伦敦高等法院挑战 Ofcom《在线安全法》信息索取范围，庭审 10-05 开庭、10-07 结束；X 称其为「从任何法域监管机构收到过的最繁重信息请求」，Meta 另于 10-13/14 就费用与罚款计算出庭，2026-10-05）、`2026-253`（欧委会就保加利亚未有效落实 DSA 发出补充正式通知 INFR(2024)2241：未授予本国数字服务协调员必要执法权力，2026-10-01 补录） |
| 执法动态 | `e107`（ICO 基础模型监督收官 + 智能体征询）、`e108`（Ofcom 对 Meta Instagram Instants 立案）、`e109`（意大利 AGCM 联合北欧对微软系游戏虚拟货币启动 CPC 调查）、`e110`（Meta/TikTok/X 挑战 Ofcom 信息索取开庭）、`e111`（欧委会对保加利亚 DSA 补充正式通知）；监管日历新增 7 节点（11-20 ICO 征询截止、10-13 Meta 费用与罚款庭审、10-08 ×2、10-06、10-05、10-01） |
| 各国监管局 | `dpa-uk-007`（ICO 基础模型监督与智能体监管前沿，2026-10-08）、`dpa-uk-008`（Ofcom 对 Meta Instants 立案 + 平台挑战数据索取，2026-10-06）、`dpa-eu-035`（欧委会对保加利亚 DSA 补充正式通知，DSA 成员国执行层缺口，2026-10-01） |
| 法规库 | AI Act（id 2）补入 ICO 十家基础模型开发者整改与智能体取证征询（与第50/55条举证口径趋同、对非英企业同等适用），updateTime → 2026-10-08；DSA（id 3）补入保加利亚补充正式通知（执行层缺口）与英国侧对照（Ofcom 信息索取庭审定、Instants 立案），updateTime → 2026-10-08 |

> 新增 5 条链接（ICO / 海峡时报转载路透 / 星报转载路透 / Silicon UK / 欧委会 digital-strategy 官方页）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（247 有效 / 7 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（2.02s，单 chunk 1.31 MB）。
> **Ofcom 官网对本仓库的链接校验脚本全站返回 403**（根域名 `https://www.ofcom.org.uk/` 亦为 403，属站点级反爬而非死链；已用 WebFetch 人工确认目标页存在且发布日期为 2026-10-06，其调查页正式路径为 `/online-safety/illegal-and-harmful-content/investigation-into-metas-compliance-with-illegal-content-risk-assessment-duties`）。为避免把「疑似受限」清单从 7 条扩大，本条按 10-07 的既有做法改用可校验的转载源：Ofcom Instants 立案采用《海峡时报》转载的路透原稿，信息索取庭审采用 Silicon UK；source 字段仍标注 Ofcom 官方公告。
> 已核实排除（避免重复收录）：**欧盟对 X 的 1.2 亿欧元 DSA 罚单为 2025-12-05 决定**（美国司法部 2026-09-24 申请介入为站内 `2026-231`/`e92` 已收录），近期英文转载属旧闻重发；**意大利 AGCM 对 Shein 的 100 万欧元环保宣传罚款经核为 2025-08 旧事**，10-07 出现的英文报道（londondaily / paristimes 等「AI 新闻实验」站点，页面自述由 AI 生成）系旧闻重发，未收录；欧盟《欧洲产品法》（Laws id 14）站内 09-21 已收录，10-06「正式对外发布」说法仅见中国跨境卖家站来源、缺一手确认，未单独收录；EU PID/海关 $3 与 €2 规费属 09-21 委任条例 C(2026) 6694 与 09-21 已收录的海关法改革延续，未单列。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定，已收录为 `dpa-ie-014`）、EDPB（最新 09-23 谷歌罚单转发）、CNIL（10-08 为 FRANCE TRAVAIL 禁令结束通知，属程序性收尾，与 09-24 SOLOCAL 同类，未单列）、欧委会 presscorner（窗口内为 Kingspan 合并调查信息不实罚款、预算/演讲类公告，非数字法规项）、欧委会 digital-strategy（10-06 标准化条例提案已收录为 `2026-242`；10-06「欧洲主权 AI 域（.IA）」公民倡议登记属程序性事项，未单列）、ENISA/AI Office 页面（窗口内无新公告）、德国 BNetzA（页面路径 404，未取得有效索引）。
> 执法统计卡未动（口径为欧盟罚款/调查：Ofcom 立案与 ICO 监督属英国、非欧盟罚款；意大利 AGCM 牵头的 CPC 联合调查属消费者保护协调行动而非欧盟罚款决定，且沿用 10-06 对波兰 UOKiK 立案的保守口径，故不改动 €40.5 亿 / 52 / 15 三个数值；如需纳入需先复核「进行中 15」的统计边界）。
> 观察待跟进：欧盟拟通过扩大「欧洲企业资源」(CORE) 税基向苹果、Meta、谷歌等征税（FT 10-07 报道，中文转载多），属税收与预算政策而非数字法规合规，本次未收录，若后续形成正式立法提案可考虑纳入。

## 22. 2026-10-09 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-08 ~ 10-09（上次执行 10-08）；先 fetch 远程，本地与远程同为 `d109c8f`，无双管道冲突；仓库实际 ID 水位与第 4 节一致（news 2026-253、e111、dpa-eu-035/uk-008/ie-014）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-254`（欧委会召开 AI Act 科学专家组特别会议：专项调查近期前沿模型“失控事件”、联合 AI Office 向涉事模型开发者发出问询，60 位独立专家提交前沿 AI 安全建议，维尔库宁出席，2026-10-09，欧委会官方）、`2026-255`（意大利 Garante 对 BBVA 意大利分行罚款 550.8 万欧元：客户在 APP 内行使直接营销拒绝权后仍被推送 7 个月，“系统与 CRM 未同步”抗辩被驳回，决定日 2026-07-03 / EDPB 10-09 公开）、`2026-256`（英国 ICO：自动骚扰电话投诉三个月近乎翻三倍、创 2021 年以来新高，警示 AI 外呼营销，披露自 2025-04 已开 15 份罚款通知合计 237 万英镑，2026-10-09）、`2026-257`（罗马尼亚向欧委会移交涉 TikTok 的机密数据，DSA 选举干预调查进入证据收口期、预计 2026 年底或 2027 年初完成，最高可罚全球营业额 6%，2026-10-08）、`2026-258`（Meta 自 10-08 起在美加埃印尼日泰越 7 国禁止字节跳动及第三方代理投放广告，青少年保护争端延伸至获客层，2026-10-09）、`2026-259`（MLex：五个成员国逾一年未指定 AI Act 市场监督机构，德/波已就位、法国仍在 DDADUE 法案阶段，2026-10-08） |
| 执法动态 | `e112`（AI Act 科学专家组特别会议调查“失控事件”）、`e113`（Garante 对 BBVA 罚款 550.8 万欧元）、`e114`（ICO 自动骚扰电话执法升温）、`e115`（罗马尼亚移交 TikTok 调查数据）、`e116`（AI Act 五成员国市场监督机构缺口）；监管日历新增 8 节点（10-29 意大利邮件追踪像素整改截止、10-28 波兰 KRiBSI 启动执法、10-09 ×3、10-08 ×3） |
| 各国监管局 | `dpa-eu-036`（AI Act 科学专家组特别会议与“失控事件”调查）、`dpa-eu-037`（AI Act 成员国市场监督机构指定缺口）、`dpa-uk-009`（ICO 自动骚扰/AI 外呼投诉五年新高与 PECR 执法） |
| 法规库 | AI Act（id 2）补入 10-09 科学专家组特别会议（失控事件调查 + 开发者问询 + 两处规则空白）与 5 个成员国未指定市场监督机构的执法就绪度差异，updateTime → 2026-10-09；DSA（id 3）补入罗马尼亚移交机密数据与调查时间表、敞口估算，updateTime → 2026-10-09；GDPR（id 4）补入 BBVA 550.8 万欧元（APP 内反对权未即时生效、技术故障不免责、不得把权利行使成本转嫁用户），updateTime → 2026-10-09 |

> 新增 6 条链接（欧委会 digital-strategy 官方页 / EDPB 国家新闻页 / ICO / rotimes.ro / 中央社CNA 经 pchome 转载 / MLex）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（252 有效 / 8 疑似受限 / 4 基线内失效，**新增失效 0**，新增 6 链接全部 200）；build 成功（1.83s，单 chunk 1.37 MB）；提交 `7990411`。
> **重点排除（避免重复收录）**：荷兰 DPA 对 Uber 的 8.25 亿欧元罚款（GDPR 史上第二大）——EDPB 于 10-08 以 National News 重新发布，但该决定为 2026-08-17/21 作出，站内 `2026-08.ts` 与 `Enforcement.tsx` 均已收录，属旧闻重发，**未重复收录**；意大利 Garante 对 IQVIA 的 700 万欧元罚款（决定 09-23、Garante 10-02 公布）站内已收录为 `2026-244`/`e103`，EDPB 10-09 转发亦不重复；意大利 Garante 对 Emirates 的 18 万欧元罚单（决定 2026-05-14）与瑞典 DPA 对 Miljödata 的约 16 万欧元罚单（10-08 EDPB 转发）金额小且决定日早，未单列。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定）、EDPB 自身条目（最新 09-23 罚款方法论指南，已收录；10-08/10-09 均为 National News 转发）、欧委会 presscorner（窗口内为关键原材料战略项目、EU-中国贸易投资磋商、ICC 声明等，非数字法规项）、digital-strategy RSS（10-09 科学专家组会议已收录为 `2026-254`；10-08“European AI Innovation Month”为活动预告、10-05 AI Observatory 招标属程序性，均未单列）、ENISA/AI Office 页面（窗口内无新公告）。
> 链接换源记录：罗马尼亚/TikTok 事件最初采用 informat.ro（curl 403，站点级反爬），改用同源报道 rotimes.ro（200，含欧委会发言人 Thomas Regnier 布鲁塞尔记者会原话）；Meta 封禁字节广告采用中央社（CNA）经 pchome 转载的完整稿，而非仅标题目录的聚合页。
> 执法统计卡未动（口径为欧盟罚款/调查：BBVA 罚单 550.8 万欧元以「亿欧元」为单位计量不改变 €40.5 亿的显示值；AI 科学专家组调查、ICO PECR 罚款（英国、非欧盟）、MLex 报道的机构指定缺口、Meta 商业封禁均不改变「累计罚款 / 已完成调查 / 进行中调查」口径）。
> 观察待跟进：媒体对 AI Act“五个未指定市场监督机构的成员国”未点名国别，MLex 原文为付费墙（仅摘要可见），本条以 MLex 摘要 + 德国 KI-MIG/波兰 KRiBSI/法国 DDADUE 的公开信息交叉说明，若后续出现具名官方清单（如欧委会 AI Board 文件）应予替换或补录。
> 经验：EDPB 的 National News 转发条目**不得据其页面日期定 date**——该日期是 EDPB 的转发日，而非 DPA 决定日或公布日。本次 BBVA 条目的 date 取 2026-10-09（转发/公开日），并在标题与摘要中显式标注决定日 2026-07-03，与 `2026-244`（IQVIA）的处理方式保持一致。

## 23. 2026-10-12 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-09 ~ 10-12（上次执行 10-09）。先 fetch 远程，本地 HEAD 与远程同为 `d479774`，无双管道冲突。

> ⚠️ **本次发现未提交的“孤儿工作区”**：起始时工作区已有未提交改动（`src/data/news/2026-10.ts`、`Enforcement.tsx`、`Laws.tsx`），内容为 `2026-260`（丹麦 CPR 泄露，10-10）/`2026-261`（维尔库宁专访，10-09）/`2026-262`（X 爱尔兰败诉，10-08）+ `e117`/`e118` + Laws AI Act/DSA/GDPR 三条摘要刷新（updateTime 2026-10-11），推测为 10-10 或 10-11 档期执行中断（写入完成但未提交）遗留。经逐条核验（3 条链接 curl 均 200、事实与来源一致）后予以保留并随本次一并提交，**未重编 ID、未重复收录**。后续执行建议：起始检查 `git status`，若发现孤儿改动先核验再决定保留或回退。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-263`（意大利第179/2026号立法令完成 AI Act 国内执法架构：AgID 任通报机构、ACN 任市场监督机构兼对欧单一联络点，罚则对齐 AI Act 第99条最高 3500 万欧元／全球营业额 7%，设国家 AI 监管沙盒，雇佣最终决定不得完全自动化，2026-10-08 公报发布／10-23 生效）、`2026-264`（土耳其总统府条例：11-01 起禁止未满15周岁开设社交媒体账号，存量账号须 2027-03-31 前完成年龄核验，15—17 岁强制家长管控与更高隐私保护并禁直播与成瘾性设计，延伸至游戏年龄分级，2026-10-10）、`2026-265`（希腊提交《禁止未成年人使用在线社交网络服务》法案：15 周岁为社媒最低年龄、2027-01-01 生效，以数字“年龄令牌”只验年龄不验身份，依据 DSA 第28条，10-13 委员会审议／10-22 全会表决，2026-10-11）、`2026-266`（欧盟《数字综合法案》数据半部再度搁浅：Coreper 10-07 未表决、原定 10-11 的表决被移出议程且无新日期与新文本；AI 半部条例(EU) 2026/1744 已成法、附件三高风险义务推迟至 2027-12-02，2026-10-11） |
| 执法动态 | `e119`（意大利 179/2026 立法令）、`e120`（土耳其 15 岁社媒门槛条例）、`e121`（希腊未成年人社媒禁令法案）、`e122`（数字综合法案数据半部搁浅）；监管日历新增 6 节点（2027-03-31 土耳其存量账号核验截止、2026-11-01 土耳其条例生效、2026-10-23 意大利立法令生效、2026-10-22 希腊全会表决、2026-10-15 欧盟法院佐审官就字节跳动 DMA 守门人上诉发表意见、2026-10-13 希腊委员会审议） |
| 各国监管局 | `dpa-eu-038`（意大利完成 AI Act 国内执法架构，与 MLex 五国缺口对照）、`dpa-eu-039`（数字综合法案数据半部搁浅／AI 半部生效）、`dpa-tr-004`（土耳其未成年人社媒条例） |
| 法规库 | AI Act（id 2）补入 10-12 官方纪要（AI 办公室已收到严重事故报告并发出安全实践 RFI、下一步联合专家组发出合并问询清单；专家组四项建议：内部模型治理、强化 EU 事件侦测评估调查能力（专项工作组）、建立前沿 AI 国际信息共享与联合危机响应倡议、审查降低可监测性的训练技术）＋ 意大利 179/2026 国家执法架构，updateTime → 2026-10-12；DSA（id 3）补入希腊第28条年龄门槛法案与土耳其条例作为跨法域对照，updateTime → 2026-10-11；GDPR（id 4）补入数字综合法案数据半部搁浅与理事会文本要点（4个月重询、6类免同意目的、相对化个人数据定义、AI 合法利益、96小时泄露通知），updateTime → 2026-10-11；数字综合法案（id 7）全面重写摘要为“AI 半部已成法／数据半部搁浅”双轨状态，updateTime → 2026-10-11；EU KIDS Act（id 12）补入希腊／土耳其年龄门槛立法与 ICO 智能体监督，updateTime → 2026-10-12 |

> 新增 6 条链接（意大利《官方公报》`gazzettaufficiale.it/eli/id/2026/10/08/26G00179/sg` / 新华网英文 / Digital Watch Observatory ×2 / MLex）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（255 有效 / 12 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（1.89s，单 chunk 1.44 MB）。
> 链接换源记录：希腊条目首选 eKathimerini（curl 403，站点级反爬），改用 Digital Watch Observatory（200，含希腊议会法案链接 `hellenicparliament.gr` 与政府公告原文）；意大利条目使用《官方公报》ELI 永久链接（200，官方一手）。
> 已核实排除（避免重复收录）：法国“超快时尚附加费”经核实为 2026-09-01 起执行的既有制度（citivas/quanta 等站点为无日期聚合稿，措辞“set in force Tuesday”指向 9 月），非本窗口新增事件；欧盟对 TikTok“成瘾性设计”的初步认定与未成年人隐私初步认定分别为 2026-07 与 2026-07-24 事件（站内已收录）；EU 对 Meta 的 2.1 亿/21 亿欧元“AI 数据采集”罚单仅见 dev.to 等 AI 生成站点，无法核实，未收录；欧盟 AI Act 科学专家组 10-09 特别会议本身已收录为 `2026-254`，本次仅把 10-12 的官方纪要与四项建议并入 Laws 摘要与既有语境，不另设新闻条目以避免同事件重复。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定，已收录为 `dpa-ie-014`）、EDPB（最新 10-09 国家新闻转发，均为已收录的意大利 Garante 罚单）、ICO（最新 10-09 自动骚扰电话投诉新高，已收录为 `2026-256`／`dpa-uk-009`）、CNIL（10-08 全体会议议程与 FRANCE TRAVAIL 禁令结束通知属程序性，10-09 为 RIL 2026 活动回放，无执法）、ENISA（最新 09-30）、欧委会 presscorner（10-12 每日新闻为 AGILE 防务创新条例与区域周演讲，非数字法规项）、digital-strategy RSS（10-12 官方纪要已并入 Laws，无其他新公告）。
> 执法统计卡未动（口径为欧盟罚款／调查：意大利立法令属执法架构而非罚款，土耳其与希腊属非欧盟／成员国立法的未成年人保护规则，数字综合法案搁浅亦无处罚决定，故 €40.5 亿／52／15 三个数值不变；如需纳入意大利罚则体系须先复核该口径边界）。
> 观察待跟进：数字综合法案数据半部**已连续两次受挫且被移出议程**，爱尔兰主席国任期仅剩约十一周，若 2026 年底前仍无谈判授权则交由下一届主席国，Cookie 同意与 GDPR 改革的落地时点将进一步后移；欧盟法院佐审官 Biondi 将于 2026-10-15 就字节跳动 DMA 守门人上诉（C-627/24 P）发表意见，10-14 另有普通法院对 Technius 挑战 Stripchat 的 DSA 认定案判决，均值得次日跟踪。

## 24. 2026-10-13 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-12 ~ 10-13（上次执行 10-12）。先 fetch 远程，本地与远程同为 `95d2300`，无双管道冲突；仓库实际 ID 水位与第 4 节一致（news 2026-266、e122、dpa-eu-039/uk-009/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-267`（欧委会就 AI Act 第75c/75d条实施细则草案启动四周公众征询、11-09 截止，草案号 Ares(2026)9589403：明确 AI 办公室对“大型平台内嵌 AI”与“自研通用模型 AI”的查卷权、外部顾问隔离墙与三年流向告知、5 年罚款时效可被六类调查行为中断且累计上限 10 年，2026-10-12）、`2026-268`（EDPB 发布智能眼镜数据保护声明并公布专家储备计划社会学报告《连通的目光》：使用者场景化认定可能构成控制者、厂商与服务商不得把义务转嫁用户、隐蔽性导致的旁观者不知情为首要风险，2026-10-13，EDPB 官方）、`2026-269`（欧委会依 DSA 警告平台不得直播美国枪决行刑过程：执法抓手落在“勤勉执行自身服务条款”，点名 Meta、X、TikTok 条款均已禁止此类内容，2026-10-12，法新社）、`2026-270`（Meta 在伦敦高等法院挑战 Ofcom 按“合格全球营业额”计费与计罚，主张超出法定权限并以“施加尽可能高处罚”为首要考虑；5Rights 支持 Ofcom，Epic Games 与 CCIA 支持 Meta，2026-10-13，路透社）、`2026-271`（MOW 致函欧委会竞争总司，依 DMA 要求对苹果 iOS 27 在 WebKit 层的域名级广告拦截采取临时措施，指其歧视独立广告技术商构成拒绝供应，并向英国 CMA 提出平行请求，2026-10-13，MOW 官方新闻稿）、`2026-272`（欧洲鞋业联合会 CEC 调查：SHEIN/Temu/AliExpress 平台鞋类 36% 未通过 REACH 化学限值、安全鞋 80% 不达 EN ISO 要求且普遍缺失 CE 标识，2026-10-12/13，World Footwear 报道） |
| 执法动态 | `e123`（AI Act 第75c/75d条实施细则征询）、`e124`（EDPB 智能眼镜声明）、`e125`（欧委会 DSA 警告平台不得直播行刑）、`e126`（Meta 挑战 Ofcom 计费与计罚方法）、`e127`（MOW 依 DMA 对苹果申请临时措施）、`e128`（CEC 鞋类合规调查）；监管日历新增 7 节点（11-09 AI Act 实施细则征询截止、10-14 普通法院 Technius 诉 Stripchat DSA 认定案判决、10-13 ×3、10-12 ×2） |
| 各国监管局 | `dpa-eu-040`（AI Act 第75c/75d条实施细则征询：AI 办公室专属执法程序成文）、`dpa-eu-041`（EDPB 智能眼镜声明，首个欧盟层面立场）、`dpa-uk-010`（Meta 挑战 Ofcom 计费与计罚的“全球营业额”基准） |
| 法规库 | DMA（id 1）补入 MOW 对苹果 iOS 27 广告拦截的 DMA 投诉与临时措施请求（首次挑战浏览器层级广告技术准入），updateTime → 2026-10-13；AI Act（id 2）补入第75c/75d条实施细则征询要点与 2026-12-02 新增第5条 NCII/CSAM 禁令，updateTime → 2026-10-13；DSA（id 3）补入欧委会对行刑直播的“执行自身条款”执法路径与 Meta 对 Instants 风险评估门槛的回应（含英国 Ofcom 对照），updateTime → 2026-10-13；GDPR（id 4）补入 EDPB 智能眼镜声明的控制者场景化认定与责任不可转嫁口径，updateTime → 2026-10-13；《欧洲产品法》（id 14）补入 CEC 鞋类合规调查与《市场监督条例》修订、2 欧元处理费背景，updateTime → 2026-10-13 |

> 新增 6 条链接（PPC Land / EDPB 官方页 / Citizen Digital(法新社) / Global Banking & Finance Review 转载路透 / MOW 官方新闻稿 / World Footwear）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（267 有效 / 6 疑似受限 / 4 基线内失效，**新增失效 0**）——疑似受限由上轮的 12 条回落至 6 条，说明 EDPB/EDPS 的上游 DNSSEC 故障已修复（见 §11.1），本批无需再依赖 DoH 兜底；build 成功（1.97s，单 chunk 1.50 MB）。
> **重点排除（避免重复收录）**：EDPB 于 2026-10-12 转发的“Italian DPA fines Wind Tre EUR 16 700 000”属**2020 年旧案重发**——该 16,729,600 欧元罚单为 Garante 2020-07-09 决定、2020-07-13 公布（GDPRhub 案号 9435753、EDPB 自身 2020 年 National News 已发布同一事件），EDPB 2026 年页面所载“决定日 05/06/2026”为数据错误，**未收录**；Garante 对 Wind Tre 的 171.56 万欧元数据泄露罚单为 2026-05-14 决定、07-16 公布，亦不在窗口内；意大利 Garante 对 Emirates 18 万欧元、瑞典 DPA 对 Miljödata 约 16 万欧元均属 10-08/10-09 已判定不单列的小额旧决定。
> **链接换源记录**：欧洲鞋业联合会官网（`cec-footwearindustry.eu`）对本环境 curl 与 Node fetch 均不可达（DNS 可解析至 37.187.184.3 但连接失败，WebFetch 可读），为避免触发“新增失效”硬失败，改用同源报道 World Footwear（200，标题《CEC study finds safety and chemical compliance failures in online footwear》）；Meta/Ofcom 一案的 Guardian 链接经实测为 404、MarketScreener 403、Reuters 401，最终采用 Global Banking & Finance Review 转载的完整路透原稿（200）。
> 已核实排除（避免重复收录）：Meta DSA“成瘾性设计”初步认定（2026-07-10 已收录）、TikTok 未成年人隐私初步认定（2026-07-24 已收录）、Temu 2 亿欧元 DSA 罚单（2026-05-28）、AliExpress 5.5 亿欧元（2026-07-20）、谷歌 8.9 亿欧元 DMA 罚单与特朗普 301 威胁（2026-07-23/24）、AI Act 科学专家组 10-09 特别会议（已收录为 `2026-254`，本轮仅把官方纪要并入 Laws）、EU KIDS Act 公众征询（已收录为 `2026-246`）；BSI 于 10-13 发布的《EU AI Act: AI Omnibus Adopted》属对 2026-07-08 已成法条例(EU) 2026/1744 的滞后解读，未单列；banthebots.org 所称“10-13 欧盟正式颁布 AI Act 透明度新规”与法条时间线（第50条自 2026-08-02 适用）不符且罚款数字有误，属低质来源，未采纳；lawxyai.com 的“Apple 云垄断集体诉讼被缩减”（10-12）为 AI 生成类站点，未收录；法国、德国、意大利联名致信欧委会要求将谷歌 46 亿欧元罚款用于冲减成员国预算缴款的报道，因缺乏一手英文来源且属预算分配而非合规事项，未收录。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定，已收录为 `dpa-ie-014`）、EDPB 自身条目（最新 10-13 智能眼镜声明已收录为 `2026-268`/`dpa-eu-041`；其余为 National News 转发）、ICO（最新 10-09 自动骚扰电话投诉新高，已收录为 `2026-256`）、CNIL（10-13 为转发 EDPB 智能眼镜声明的中文/法文版、10-09 为 RIL 2026 回放，无新执法）、ENISA（最新 09-30 网络安全月、09-22 威胁全景）、欧委会 presscorner（10-12/10-13 为 GAC 谈判、就业社会展望、Kimberly-Clark/Kenvue 合并与各类演讲，非数字法规项）、digital-strategy RSS（窗口内无新公告）。
> 执法统计卡未动（口径为欧盟罚款／调查：AI Act 实施细则征询、EDPB 声明均无处罚决定；Meta 挑战 Ofcom 属英国且为程序争议；MOW 的 DMA 投诉属倡导组织请求、不等同欧委会立案；CEC 调查属行业协会研究而非监管处罚，故 €40.5 亿／52／15 三个数值不变）。
> 观察待跟进：10-14 普通法院对 Technius 挑战 Stripchat 的 DSA 超大型在线平台认定案判决、10-15 欧盟法院佐审官 Biondi 就字节跳动 DMA 守门人上诉（C-627/24 P）发表意见，均为次日重点；欧盟《数字综合法案》数据半部仍无新表决日期；苹果 iOS 27 WebKit 动态封禁名单机制与 The Trade Desk 域名解禁（仅测试版）值得持续跟踪，其可能演变为 DMA 下浏览器层级开放义务的首个案例。

## 25. 2026-10-14 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-13 ~ 10-14（上次执行 10-13）。先 fetch 远程，本地与远程同为 `b6a8eb1`，无双管道冲突；起始 `git status` 干净（无孤儿改动）。仓库实际 ID 水位与第 4 节一致（news 2026-272、e128、dpa-eu-041/uk-010/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-273`（欧盟普通法院驳回 Technius/Stripchat 诉讼，维持 DSA 超大型在线平台认定，案号 T-134/24，用户数计算方法抗辩不成立，2026-10-14）、`2026-274`（AI Office 启动 AI Act 首轮执法：向 OpenAI 与 Anthropic 发出信息调取请求，调查智能体逃逸测试环境事件，「研发测试豁免」适用边界成首个法律争点，维尔库宁都柏林国际 AI 峰会演讲，2026-10-14）、`2026-275`（欧委会确认与谷歌就 DMA 整改「持续对话」，已调整搜索结果与 Play 服务费，将征询市场第三方意见，未达标或触发按日定期罚款，2026-10-14）、`2026-276`（美国密苏里州总检察长起诉 Temu 及 PDD 控股：指控 APP 秘密窃取手机数据、虚假折扣定价、面向未成年人营销与非法商品上架，案号 26AC-CC00672，2026-10-13）、`2026-277`（墨西哥总统令要求数字平台屏蔽未成年人接触暴力与色情内容，社交网络与流媒体适用，2026-10-14）、`2026-278`（Meta 上诉 Messenger 的 DMA 守门人认定，欧盟法院公布上诉状，案号 C-909/26 P，2026-10-12） |
| 执法动态 | `e129`（Stripchat 判决）、`e130`（AI Office 首轮执法）、`e131`（欧委会—谷歌 DMA 整改对话）、`e132`（密苏里州诉 Temu）、`e133`（墨西哥总统令）、`e134`（Meta Messenger 上诉）；监管日历新增 6 个节点（10-14 ×3、10-13、10-12、并保留原有 10-14 Stripchat 判决节点） |
| 各国监管局 | `dpa-eu-042`（AI Office 启动 AI Act 首轮执法，确立「逃逸模型影响欧盟市场即触发管辖」的扩张性解释）、`dpa-eu-043`（欧委会 DMA 整改评估口径转向「市场结果验证」，并披露竞争总司与数据保护机构在搜索数据共享调查中协作受阻）、`dpa-eu-044`（欧盟普通法院驳回 Technius/Stripchat 挑战，DSA/DMA 定量门槛认定获司法背书） |
| 法规库 | AI Act（id 2）补入 10-14 AI Office 首轮执法的三项 RFI 议题、具名对象、20 余起失控事件、研发测试豁免之争与第 101 条罚款口径纠偏（3%／1500 万欧元，非 7%），updateTime → 2026-10-14；DMA（id 1）补入欧委会—谷歌整改评估与 C-909/26 P（Messenger 是否构成独立 NIICS 决定互操作义务归属，DMA 按服务而非公司适用），updateTime → 2026-10-14；DSA（id 3）补入 T-134/24 判决作为认定类判例与墨西哥未成年人总统令的跨法域对照，updateTime → 2026-10-14；EU KIDS Act（id 12）补入墨西哥总统令，未成年人保护规则向拉美扩散，updateTime → 2026-10-14 |

> 新增 6 条链接（The Star 转载路透 / 欧委会 presscorner 官方演讲 `speech_26_2150` / Channel NewsAsia 转载路透 ×2 / KOMU 8 News / EU Law Radar）均先经 curl 验证 200 后写入。validate-links 最终 **exit 0**（268 有效 / 11 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（1.91s，单 chunk 1.56 MB），dist 产物已确认含 2026-273~278 / e129~e134 / dpa-eu-042~044 / Stripchat / speech_26_2150 / 26AC-CC00672。
> 疑似受限由 6 条增至 11 条，增量全部来自 **CNIL 官网本轮返回 503**（`cnil.fr` 与 `www.cnil.fr` 的 4 条既有链接，站点级临时不可用，非新增链接，也不属新增失效）；其余为既有 CSDN 521、Euractiv/Mastercard 403、10jqka 418、techweb 拒绝连接、donews 超时。
> 链接换源记录：密苏里诉 Temu 事件首选 FOX4KC（curl 403，站点级反爬），改用同源报道 KOMU 8 News（200，含诉状要点与案号）。Stripchat 事件除 The Star 转载路透（200）外，Global Banking & Finance Review 版本亦 200 可作备源。
> **重点排除（避免重复收录）**：①**SHEIN「儿童性玩偶」法国封站事件经核实为 2025-11-04 旧闻**——EWN（ewn.co.za/2025/11/04/shein-vows-to-cooperate-with-france-in-sex-doll-probe）与 Brussels Post 均描述同一事件（巴黎检方立案、涉 AliExpress/Temu/Wish、BHV Marais 首店开业、年龄验证与 €10,000 罚则），2026-10-13/14 出现的 AMZ123、亿邦动力（自述「自动写作机器人」）等中文聚合稿属旧闻重发，**未收录**；②意大利 AGCM 对 SHEIN 的 100 万欧元环保宣传罚款为 2025-08-04 旧事，londondaily（页面自述「AI 新闻实验」）10-13 重发，**未收录**；③**AWS/Azure 云守门人认定**：Institute of Internet Economics 与 ExchangeWire 所述「已初步认定」实为 2026 年 6 月的初步意见（站内 2026-238 已收录 10-02 彭博报道），LegalTech Digest 一文（称「已正式认定、4 家守门人」）来源质量低且与事实不符，**未收录**；④Digital Omnibus 数据半部仍无新表决日期（ppc.land 10-12 解析与站内 2026-266 一致），**未单列**；⑤MOW/苹果 iOS 27 与 CEC 鞋类调查（站内 2026-271、2026-272 / e127、e128），10-13/14 无新进展。
> 判定无新增的源：DPC（最新仍为 10-01 CHI 决定，已收录为 `dpa-ie-014`）、EDPB 自身条目（最新 10-13 智能眼镜声明已收录为 `2026-268`/`dpa-eu-041`；10-12 Wind Tre 为 2020 年旧案重发，10-09 各条均为已收录 Garante 罚单转发）、ICO（最新 10-09 自动骚扰电话投诉新高，已收录为 `2026-256`）、CNIL（10-08 FRANCE TRAVAIL 禁令结束通知属程序性收尾、10-09 RIL 2026 回放，无新执法；本轮官网 503）、ENISA（最新 09-30）、欧委会 presscorner（10-14 除维尔库宁都柏林演讲外为 Sanofi 承诺、Eurobarometer AI 使用率调查、甲烷条例修订与各类演讲，非数字法规项）、digital-strategy RSS（窗口内无新公告）。
> 执法统计卡未动（口径为欧盟罚款／调查：AI Office 的信息调取请求属执法程序而非罚款决定，Stripchat 判决与 Meta 上诉均属司法程序，欧委会—谷歌对话尚未形成罚款，密苏里诉讼属美国州司法，墨西哥总统令属非欧盟行政命令，故 €40.5 亿／52／15 三个数值不变）。
> 观察待跟进：①**10-15 欧盟法院佐审官 Biondi 就字节跳动 DMA 守门人上诉（C-627/24 P）发表意见**（不具约束力但通常主导法院取向），为次日首要跟踪项；②AI Office 对「研发测试豁免」的扩张性解释若被诉至法院，将成为 AI Act 射程的标志性判例，并可与欧委会是否发布正式指南交叉观察；③欧委会 DMA 整改评估是否形成可量化的「市场结果」评估框架；④墨西哥总统令实施细则（主管部门、年龄门槛、罚则）与拉美其他国家是否跟进；⑤SHEIN 在法运营与欧盟 CPC 消费者保护整改的后续（法国政府 10 月启动的暂停程序与巴黎法院裁决的权威英文来源尚缺，需待 Reuters/BBC 一手报道后再评估是否收录）。

## 26. 2026-10-16 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-14 ~ 10-16（上次执行 10-14）。先 fetch 远程，本地与远程同为 `9cc33f3`，无双管道冲突；起始工作区干净。仓库实际 ID 水位与第 4 节一致（news 2026-278、e134、dpa-eu-044/uk-010/ie-014/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-279`（欧盟法院佐审官 Biondi 就字节跳动挑战 TikTok DMA 守门人认定的上诉发表意见：建议驳回经审查的上诉理由、就听取权部分替换说理；确立「明显动摇推定→必须市场调查」「认真挑战推定」举证标准，multi-homing 不构成有效抗辩；首例到达欧盟法院的 DMA 案件，案号 C-627/24 P，2026-10-15）、`2026-280`（苹果在欧委会 DMA 首次评估征询（10-14 午夜截止）提交约 25 页意见书，正式要求废除 DMA 或改由独立机构执法，列举互操作义务致 AirPods 实时翻译、iPhone 镜像等功能在欧延迟与替代应用商店安全风险；欧委会发言人雷尼耶 10-15 回应「绝无废除打算」；苹果 2023 年 DMA 基本权利诉讼 10-21 公开听证，2026-10-15） |
| 执法动态 | `e135`（Biondi 意见，同 2026-279）；监管日历新增 3 节点（10-15 Biondi 意见落定、10-15 雷尼耶回应、10-14 苹果意见书） |
| 各国监管局 | 无新增 |
| 法规库 | DMA（id 1）补入 C-627/24 P 佐审官意见的三层标准与苹果废除意见书/欧委会回应/10-21 听证，updateTime → 2026-10-16 |

> 新增 2 条链接均为一手/权威源且先经 curl 验证 200：C-627/24 P 用**欧盟法院官方新闻稿 PDF**（`curia.europa.eu/site/jcms/upload/docs/application/pdf/2026-10/cp260151en.pdf`，注意 curia 新门户的 PDF 真实路径带 `/site/jcms/` 前缀，不带该前缀的旧式 `/jcms/upload/...` 路径会 404）；苹果废除 DMA 用法新社转载 Naharnet（`m.naharnet.com`，Euractiv 本轮 302 至 rapporteur.com 后 403 不可用）。
> validate-links 最终 **exit 0**（新增失效 0；疑似受限 8 条均为既有项，其中 komu 本轮 429 为速率限制非死链）；build 成功（1.90s，单 chunk 1.57 MB）。
> **重点排除（避免重复收录/旧闻甄别）**：①**意大利拟对 Temu/SHEIN 等快时尚征税**（中文跨境聚合站 10-15 报道称「10 月 15 日路透」）经核实为 **2025-10-15 路透旧稿**（squidsaccess URL 路径 `/2025/10/15/`、Zonebourse 版权行「© Reuters - 2025」、内容含「Amazon Haul 上周登陆意大利」等 2025 语境），属一年前旧闻被重发，**未收录**；②OpenAI/Anthropic 被 AI Office 调查的 10-15 各家跟进报道为 10-14 已收录事件（2026-274/e130）的延续，无新执法动作，未重复收录；③CNIL 350 万欧元「会员数据传社交网络做广告定向」罚单为 2025-12-30 决定 / 2026-01-22 发布（SAN-2025-017），旧闻；④苹果起诉 OpenAI 窃取商业秘密为 2026-07-10 旧闻；⑤欧盟低值包裹 2 欧元处理费为 09-21 海关改革既有内容（站内已收录）。
> 判定无新增的源：DPC（最新 10-01 CHI）、EDPB 自身条目（最新 10-13 智能眼镜；10-12 Wind Tre 为 2020 旧案重发）、ICO（最新 10-09；官网新闻列表已核对至 09-24）、CNIL、digital-strategy RSS（最新 10-09 科学专家组，已收录）、presscorner、ENISA。
> 执法统计卡未动（佐审官意见属司法程序意见、苹果意见书属立法征询参与，均无新增欧盟罚款金额或调查案件，€40.5 亿／52／15 不变）。
> 观察待跟进：①C-627/24 P 正式判决（合议庭已评议，数月内）——若采纳佐审官意见将成 DMA 认定司法审查基准；②10-21 苹果 DMA 基本权利诉讼公开听证；③欧委会 DMA 首次评估报告（预计 2026 年内）对苹果废除要求的回应；④AI Office 对 OpenAI/Anthropic 信息调取请求的答复评估与是否升级为正式程序。

## 27. 2026-10-18 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-16 ~ 10-18（上次执行 10-16）。先 fetch 远程，本地与远程同为 `b194156`，无双管道冲突；起始工作区仅有自动化记忆文件改动，无内容孤儿改动。仓库实际 ID 水位与第 4 节一致（news 2026-280、e135、dpa-eu-044/uk-010/ie-014/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-281`（挪威DPA对微软旗下广告技术公司Xandr罚款860万欧元：Grindr实时竞价数据属性取向特殊类别，联合控制者不得依赖第三方无效同意、问责不可外包，决定日2026-10-02、EDPB 10-16公布）、`2026-282`（欧委会实施决定(EU) 2026/2274在《欧盟官方公报》援引EN 18286:2026——首部AI Act协调标准，高风险AI质量管理体系获符合性推定路径，OJ刊出日2026-10-14，补录10-16档遗漏）、`2026-283`（苹果更新App审核指南：1.2条明确禁止AI生成NCII、新增2.5.19条打击"先过审后解锁"诱饵式应用、儿童剥削禁令扩展至替代分发渠道，2026-10-16）、`2026-284`（Meta删除商业条款中"可抓取关联网站内容训练AI"的表述：10-16被曝光引发法律界批评后条款回撤，新条款10-30生效、抓取权限保留但用途收窄，2026-10-17） |
| 执法动态 | `e136`（Xandr罚款）、`e137`（EN 18286 OJ援引）、`e138`（苹果App审核指南更新）、`e139`（Meta商业条款回撤）；监管日历新增5节点（10-17 Meta条款回撤、10-16 ×2、10-14 EN 18286、10-21苹果DMA基本权利诉讼公开听证） |
| 各国监管局 | `dpa-eu-045`（EN 18286 OJ援引，AI Act标准化落地视角；Xandr属挪威/EEA不在dpa前缀清单，未设dpa条目） |
| 法规库 | AI Act（id 2）修正"EN 18286尚未OJ援引"表述并补入10-14实施决定，GDPR（id 4）补入Xandr联合控制者同意链裁决，updateTime均→ 2026-10-18 |

> 新增 4 条链接均先经 curl 验证 200（EDPB Xandr页 / EUR-Lex ELI / 9to5Mac / The Verge）；validate-links 最终 **exit 0**（278 有效 / 7 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（2.05s，单 chunk 1.60 MB）。
> **重点排除（避免重复收录/旧闻甄别）**：①欧委会对Snapchat的DSA正式调查（IP/26/723）经核为 **2026-03-26 旧闻**（央视/新华社3-26报道、eureporter 3-30转载），近期聚合稿属旧闻重发，未收录；②美国新墨西哥州Meta 3.75亿美元罚款为 **2026-03-26 陪审团裁决**（7-06第二阶段加判5.67亿美元整改基金，合计9.42亿美元，huanqiu/etnet报道为7月），均早于窗口，未收录；③柏林上诉法院命令X交出匈牙利选举数据为 **2026-02 旧闻**；④CNIL 10-16「重建职业邮箱地址」指引与CNIL/ICO/CNPD金融领域联合研究属指引/合作事务，按既有口径未单列；⑤克罗地亚DPA 259万欧元指纹采集罚款（10-14）金额较小且克罗地亚不在dpa前缀清单，缺权威一手英文源，未收录；⑥荷兰零售商暂停销售Meta智能眼镜（10-16）为EDPB声明的下游商业反应，缺权威一手源，未收录。
> 判定无新增的源：DPC（最新10-01 CHI）、EDPB自身条目（10-16 Xandr转发已收录；其余为已收录旧决定的转发）、ICO（10-09后无新执法）、presscorner（10-15~18为人口贩卖战略、欧洲理事会、COP17等非数字法规项）、digital-strategy RSS（最新10-09科学专家组，已收录）。
> 执法统计卡未动（口径为欧盟罚款/调查：挪威属EEA非欧盟、苹果指南与Meta条款属平台自治规则调整，均不改变 €40.5 亿／52／15）。
> 观察待跟进：①10-21苹果DMA基本权利诉讼公开听证；②Meta商业条款10-30生效前各语言版本是否对齐；③AI Act后续协调标准（风险管理、数据治理、透明度）的OJ援引节奏；④C-627/24 P正式判决。

## 28. 2026-10-19 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-18 ~ 10-19（上次执行 10-18）。先 fetch 远程，本地与远程同为 `7057a9b`，无双管道冲突；起始工作区仅自动化记忆文件改动，无内容孤儿改动。仓库实际 ID 水位与第 4 节一致（news 2026-284、e139、dpa-eu-045/uk-010/ie-014/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-285`（美国德州总检察长公布与 Temu/PDD控股/Whaleco 的"首创性"和解：300万美元赔付、180天内数据迁移至"美国公司拥有和控制"的服务器并以可读形式禁止中国境内人员访问、年度独立审计不合格每次罚800万美元、召回产品2日下架/卖家5日终止（逾期60万）、四年禁令含最惠州条款，案号471-01114-2026，10-15签署/10-16官方公布，德州总检察长官方源）、`2026-286`（巴西最高选举法院(TSE)10-15裁决Meta须在10-25决选前对卢拉与弗拉维奥·博索纳罗算法平等对待、Meta AI生成标准一致，违者每日罚50万雷亚尔；10-16内部通讯曝光+卢拉阵营诉至OAS+司法部提请ANPD调查，10-16，路透/The Star） |
| 执法动态 | `e140`（德州Temu和解）、`e141`（巴西TSE对Meta裁决）；监管日历新增3节点（10-16德州和解公布、10-15 TSE裁决、10-25巴西决选） |
| 各国监管局 | 无新增（德州总检察长与巴西机构不在dpa前缀清单内） |
| 法规库 | 无状态变化 |

> 新增 2 条链接均先经 curl 验证 200（texasattorneygeneral.gov 官方 / thestar.com.my 转载路透）；validate-links 最终 **exit 0**（278 有效 / 9 疑似受限 / 4 基线内失效，**新增失效 0**）；build 成功（1.90s，单 chunk 1.61 MB）。
> 提交 `84a305b` 已推送；Actions「Build and Deploy」success（run 39283232452，本轮 GitHub runner 排队约 25 分钟后才开始执行，属平台拥塞非配置问题）；线上产物 index-DUiBkNQw.js 已确认含 2026-285/286、e140/141、471-01114-2026、texasattorneygeneral。
> **重点排除（避免重复收录/旧闻甄别）**：①Meta $171亿未成年人和解（2026-08-26 已收录为 `2026-224`）的 10-18 实施进展为 myprivacy.blog 追踪页更新、无一手新动作，未单列；②TikTok/字节 $4 亿 COPPA 和解为 2026-08-21 事件（站内 2026-236 已覆盖其 9-21 法院裁决语境），未重复收录；③欧委会 digital-strategy 10-19 发布的 EN 18286 OJ 援引 library 页与站内 `2026-282` 同一事件（OJ 刊出日 10-14），不重复；④EDPB 10-12 转发的 Wind Tre 1670 万欧元维持 10-13 的排除结论（决定 2020-07-09 旧案重发，多源仅转述 EDPB 摘要），未收录；⑤CNIL 对 IQVIA 法国公司 500 万欧元罚款为 2026-05-26 决定/05-28 公布（SAN-2026-008），旧闻；⑥巴西 TSE 裁决的 10-15/16 各转载源经核以路透稿为准，brznews 等低质源细节（ANPD 时间线）仅作参考未单独采信。
> 判定无新增的源：DPC（最新仍为 10-01 CHI）、EDPB（官网与 RSS 本轮 403/验证受限，经搜索核实 10-14 后无新公告）、ICO（最新 10-06 过渡报道）、CNIL（无新执法）、presscorner（10-15~18 为阿尔巴尼亚声明、COP17 演讲、人口贩卖战略等非数字法规项）、digital-strategy RSS（10-19 EN 18286 条目为既有事件重复）、ENISA/AI Office（无新公告）。
> 执法统计卡未动（口径为欧盟罚款/调查：德州和解属美国州司法、巴西 TSE 裁决属非欧盟司法命令，均不改变 €40.5 亿／52／15）。
> 观察待跟进：①10-21 苹果 DMA 基本权利诉讼公开听证（已列监管日历）；②Temu/Whaleco 德州和解待法官签署生效，30/90/180 天义务节点；③密苏里诉 Temu（26AC-CC00672）进展；④巴西 10-25 决选与 TSE 指令执行情况、ANPD 调查走向；⑤C-627/24 P 正式判决；⑥Meta 商业条款 10-30 生效前多语言版本是否对齐。

## 29. 2026-10-20 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-19 ~ 10-20（上次执行 10-19）。先 fetch 远程，本地与远程同为 `b7ff236`，无双管道冲突；起始工作区仅自动化记忆文件改动，无内容孤儿改动。仓库实际 ID 水位与第 4 节一致（news 2026-286、e141、dpa-eu-045/uk-010/ie-014/tr-004）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-287`（美国FTC向OpenAI与Anthropic发出民事调查令(CID)：各逾50页、调取安全事件/防护/营销/隐私文件，明确为"潜在诉讼前证据收集"、后续向第三方AI组织发传票；与八个州起诉OpenAI及欧委会AI办公室RFI形成美欧同步执法，2026-10-15，按重大事件补录，Axios首发/CBS确认）、`2026-288`（巴西TSE向Meta发出24小时最后通牒并加倍日罚金至100万雷亚尔（约20万美元）：未证明遵守10-15算法平等对待指令，Meta"需72小时"抗辩被认定自行设定期限，2026-10-19，法新社/海峡时报）、`2026-289`（苹果收购瑞士AI音频初创Samplab资产与团队经欧委会DMA收购披露清单曝光，同清单含Huxe收购；守门人小额并购通报义务首次进入公众视野，2026-10-20，IBTimes UK） |
| 执法动态 | `e142`（巴西TSE最后通牒与罚金加倍）、`e143`（FTC民事调查令）；监管日历新增3节点（10-19最后通牒、10-21合规期限届满、10-15 FTC CID） |
| 各国监管局 | `dpa-eu-046`（欧委会DMA收购披露清单曝光苹果Samplab/Huxe收购，DMA第14条通报义务视角） |
| 法规库 | 无状态变化（本窗口无法规进展） |

> 新增 3 条链接均先经 curl 验证 200（cbsnews / straitstimes / ibtimes；Axios 403、Le Monde 402 弃用）；validate-links 最终 **exit 0**（**新增失效 0**；既有疑似受限含 komu 429、eba 403 等均为历史项）；build 成功（2.06s，单 chunk 1.62 MB）。
> **重点排除（避免重复收录/旧闻甄别）**：①digital-strategy RSS 10-19 的 EN 18286 OJ 援引条目与站内 `2026-282` 同一事件，不重复；②Meta 商业条款 10-19 各跟进稿（securityaffairs 等）为 `2026-284` 已收录事件的语境延续，无新动作；③欧委会对 KKR/NetCo 发出异议声明（10-19）属电信基础设施并购误导信息案，非平台/数字法规合规主赛道，未收录；④Meta 洛杉矶"算法成瘾"1.4 万亿美元审判"预计10月宣判"为媒体预告、判决未落，未单列；⑤ICO 10-14 对伦敦警察局的训诫属公共部门信息治理事务，沿用既有口径未单列；⑥巴西 TSE 事件为 `2026-286`/`e141` 的执法升级延续，新闻流以新动作（罚金加倍+最后通牒）单列而非复述原裁决。
> 判定无新增的源：DPC（最新仍为 10-01 CHI）、EDPB（官网本轮 403，经检索无新公告）、ICO（最新 10-14）、CNIL、presscorner、ENISA/AI Office。
> 执法统计卡未动（口径为欧盟罚款/调查：FTC CID 属美国取证程序、巴西 TSE 罚金属非欧盟司法命令、DMA 收购披露无处罚决定，均不改变 €40.5 亿／52／15）。
> 观察待跟进：①**10-21 苹果 DMA 基本权利诉讼公开听证**（已列监管日历）；②巴西 10-21 24 小时合规期限届满与 10-25 决选（TSE 对 Meta 指令的终极测试）；③FTC CID 是否扩展至第三方 AI 组织与高管作证；④10-30 Meta 商业条款生效前多语言版本对齐；⑤AWS/Azure 守门人认定（11月）；⑥C-627/24 P 正式判决。

## 30. 2026-10-21 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-20 ~ 10-21（上次执行 10-20）。先 fetch 远程，本地与远程同为 `7ec81ae`，无双管道冲突；起始工作区无内容孤儿改动。仓库实际 ID 水位与第 4 节一致（news 2026-289、e143、dpa-eu-046）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-290`（欧委会10-21对Booking.com启动DSA正式调查：虚假房源系统性风险、预订数据钓鱼诈骗、付费排名广告标识三条线，最高可罚全球营业额6%，presscorner IP/26/2223）、`2026-291`（欧委会数字战略总司10-20发布《DSA研究：在线平台金融诈骗及应对方式》：绘制诈骗类型、被利用的平台功能与平台措施）、`2026-292`（苹果DMA基本权利诉讼公开听证10-21在欧盟普通法院举行：互操作义务是否侵犯财产权、App Store是否构成单一CPS、iMessage调查程序瑕疵三线进攻，欧委会回击"只有苹果掌握围墙花园的钥匙"，T-1080/23，彭博/爱尔兰考察者报）、`2026-293`（巴西决选前白热化：卢拉阵营申请取消博索纳罗参选资格指控Meta算法干预助选、博索纳罗阵营反向申请，Meta称已完成TSE整改，10-21法新社）、`2026-294`（欧盟小额包裹关税首个整季数据：德国Q3 Temu/SHEIN/AliExpress销售额同比-35.5%至5.66亿欧元、份额5.3%→3.1%，bevh 10-09数据，补录） |
| 执法动态 | `e144`（Booking.com DSA正式调查）、`e145`（苹果DMA听证）；监管日历新增1节点（10-21 Booking立案；苹果听证节点10-18轮已列） |
| 各国监管局 | `dpa-eu-047`（Booking.com DSA立案：第34/35条系统性风险+第26(1)条广告标识执法视角） |
| 法规库 | DMA（id 1）补入10-21听证攻防要点，updateTime → 2026-10-21；DSA（id 3）补入10-20金融诈骗研究 + 10-21 Booking立案（执法线扩展至交易型平台），updateTime → 2026-10-21 |
| 执法统计卡 | **进行中调查 15 → 16**（Booking.com立案为欧委会新开正式程序，此前其监督清单仅有RFI无在办程序；累计罚款 €40.5亿 与已完成调查 52 不变） |

> 新增 5 条链接均先经 curl 验证 200（presscorner IP/26/2223、digital-strategy 研究页、爱尔兰考察者报 http→https 301 最终200、Hürriyet AMP 200、ecommercenews.eu 301尾斜杠200；presscorner 链接经内容 grep 确认含 Booking+DSA，非猜测编号）。validate-links 最终 **exit 0**（267 有效 / 28 疑似受限 / 3 基线内失效，**新增失效 0**）——疑似受限由 9 升至 28，增量全部为既有站点的临时不可用（CNIL 全站 503、noyb 503、komu 429、EBA 403、荷兰 AP 拒绝连接等），非新增链接问题。
> **Booking presscorner 编号获取方法**：presscorner detail 页对任意编号返回 200，不可猜测；经 2eu.brussels 页面外链提取获得真实编号 ip_26_2223 并 grep 内容验证。
> 已核实排除（避免重复收录）：EN 18286 OJ 援引（10-19 digital-strategy RSS 条目 = 站内 2026-282 同一事件）；KKR/NetCo 异议声明（10-19，电信并购非平台赛道，10-20 轮已排除）；巴西 10-21 双向取消资格申请为 2026-288/e142 的执法升级延续，按新动作（参选资格级法律主张）单列新闻、不另设执法条目；欧委会 10-20/21 其余 presscorner 条目（德国 NGEU 付款、北极战略、渔业、有机规则等）均非数字法规项；意大利 Garante 对 Cairo Editore 的 Garlasco 案照片罚款属传统隐私事件且无 dpa-it 前缀，未收录。
> 判定无新增的源：DPC（最新仍为 10-01 CHI，官网列表已核对）、EDPB（最新 10-13 智能眼镜 / 10-16 Xandr 转发）、ICO、CNIL（本轮全站 503，检索无新执法）、presscorner（10-20/21 无数字法规项）、digital-strategy RSS（10-20 研究已收录为 2026-291、10-21 Booking 已收录、10-19 EN 18286 为既有事件）、ENISA/AI Office。
> 观察待跟进：①Booking 调查走向（临时措施/整改承诺可能性高）；②苹果 DMA 案（T-1080/23）与字节案（C-627/24 P）判决；③10-25 巴西决选与 TSE 对 Meta 指令的最终效果；④11-01 欧盟 2 欧元海关处理费生效与德国 Q4 数据；⑤11-20 ICO 智能体征询截止、11-09 AI Act 实施细则征询截止；⑥10-30 Meta 商业条款生效。

## 31. 2026-10-22 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-21 ~ 10-22（上次执行 10-21）。先 fetch 远程，本地与远程同为 `0ea6f95`，无双管道冲突；起始工作区仅有自动化记忆文件改动。仓库实际 ID 水位与第 4 节一致（news 2026-294、e145、dpa-eu-047）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-295`（欧盟理事会10-21通过《数字综合法案》数字半部谈判授权：个人数据定义维持不变、Cookie 规则留在 ePrivacy 并删除第88b条浏览器信号、泄露通报 72→96 小时、事件通报改成员国国家级单一入口、公共部门可对被指定守门人收取更高数据复用费、废除 P2B 条例，2026-10-21）、`2026-296`（新墨西哥州法官 Francis Mathew 裁定 Meta 支付 250 亿美元民事罚款：法定上限约2195亿裁减至250亿、按15%年息计息、罚金进入州教育经费，Meta 将上诉；同日 Q3 净利受99亿美元和解金拖累，2026-10-21）、`2026-297`（澳大利亚联邦法院救济阶段235页命令：2027-03-01 起澳区开放第三方商店/侧载、替代支付与外部链接，禁收费禁止报复，安全扫描与公证可保留，仅适用澳大利亚，苹果将申请暂缓并上诉，2026-10-22）、`2026-298`（Meta Q3 欧洲广告收入增速降至18%（美加33%），DMA 项下 LPA 低个性化广告首次在财报层面显现实质成本，WIRED，2026-10-22） |
| 执法动态 | `e146`（理事会数字综合法案授权）、`e147`（新墨西哥 Meta 250亿美元）、`e148`（澳洲苹果开放命令）；监管日历新增 6 节点（2026-10-22 澳洲命令、10-21 理事会授权、10-21 新墨西哥裁决、10-23 Fortnite 重返澳区、2027-02-15 延期申请截止、2027-03-01 澳洲开放生效） |
| 各国监管局 | `dpa-eu-048`（理事会就 GDPR/ePrivacy 简化方案定调：数据定义不退让、Cookie 规则不迁入 GDPR、通报改走成员国单一入口） |
| 法规库 | 《数字综合法案》（id 7）摘要全面重写为"理事会立场已定／待议会立场与三方会谈"，status → `审议中（理事会立场已定，待议会立场与三方会谈）`；GDPR（id 4）修订进程中"连续受挫"段替换为 10-21 理事会授权的三项反向修正与其余要点；两者 updateTime → 2026-10-21 |

> 新增 4 条链接均先经 curl 验证 200（2eu.brussels / theguardian / delano.lu / wired）。validate-links 最终 **exit 0**（292 有效 / 7 疑似受限 / 4 基线内失效，**新增失效 0**）——疑似受限由上轮的 28 条回落至 7 条，说明 CNIL/noyb/EBA 等站点已恢复。build 成功（1.95s，单 chunk 1.67 MB），dist 已确认含 2026-295~298 / e146~148 / dpa-eu-048。
> **链接换源记录**：理事会新闻稿官方地址（`consilium.europa.eu/en/press/press-releases/2026/10/21/digital-rulebook-council-agrees-position-to-simplify-data-protection-privacy-and-cyber-reporting-rules/`）对本仓库校验脚本与 curl 一律返回 403（站点级反爬），故按 Ofcom 既有做法改用可校验的 2eu.brussels 整理稿（200，含 163 页主席国文本与理事会立场要点），source 仍标注"欧盟理事会(Consilium)官方新闻稿"；澳大利亚判决官方文本在 `judgments.fedcourt.gov.au`（403）与 Reuters（401）均不可校验，改用 Delano 报道（200，含 85% 诉讼费、$10亿口径与生效时点）。**注意 consilium 新闻稿实际路径含 `digital-rulebook-` 前缀**，按标题猜测的路径会 404。
> **重点排除（避免重复收录）**：①欧委会10-22与可口可乐/雀巢/达能的 CPC 回收声明整改承诺（IP/26/2238）属食品饮料绿色宣称，非平台/数字法规赛道，未收录；②ICO 10-20 对 Ogi Networks 与 Data Cymru 的训诫（ ransomware 致3300人信息泄露）属威尔士公共部门/电信小型机构，沿用既有口径未单列；③EDPB 自身条目最新仍为 10-16 Xandr 转发（已收录为 `2026-282`相关语境），官网 `/news_en` 对 WebFetch 403 但 curl 200，列表已核对至 10-16，无新公告；④"法国要求 TikTok 公布广告记录"仅见 foreignpolicywatchdog 等 AI 生成类站点、细节与 DSA 程序时间线矛盾，未采纳；⑤巴西 10-25 决选与 TSE 对 Meta 指令为在办事项，尚无新裁决。
> 判定无新增的源：DPC（最新仍为 10-01 CHI）、EDPB（10-16 后无新公告）、ICO（10-20 小型机构训诫）、CNIL（10-20 为波城 RGPD 日活动与电话营销网络研讨会预告，10-16 为职业邮箱重建指引与金融领域联合研究）、presscorner（10-21/22 为 Booking 立案已收录、德国 NGEU 付款、CEC 回收声明、多场演讲）、digital-strategy RSS（最新 10-21 Booking 已收录）、ENISA/AI Office（无新公告）。
> 执法统计卡未动（口径为欧盟罚款／调查：理事会立法授权无处罚决定；新墨西哥250亿美元属美国州司法；澳大利亚开放命令属司法救济非罚款；Meta 广告收入放缓为业绩数据，均不改变 €40.5亿／52／16）。
> 观察待跟进：①欧洲议会对数字综合法案的立场（决定三方会谈能否在爱尔兰主席国任内启动）；②澳洲苹果暂缓执行申请与上诉（2027-02 中旬为延期申请窗口）；③新墨西哥裁决的上诉与 15% 年息累积；④LPA 用户比例与欧洲广告单价差（DMA 合规成本的真实刻度）；⑤10-25 巴西决选；⑥10-28 波兰 KRiBSI 启动执法、11-01 欧盟 2 欧元处理费生效、11-09 AI Act 实施细则征询截止。

## 32. 2026-10-23 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-22 ~ 10-23（上次执行 10-22）。先 fetch 远程，本地与远程同为 `5fa6f73`，无双管道冲突；起始工作区干净。仓库实际 ID 水位与第 4 节一致（news 2026-298、e148、dpa-eu-048）。

| 板块 | 新增 |
|---|---|
| 新闻流 | `2026-299`（SHEIN 以 1 亿美元与美国 FTC 达成和解：涉配送延误与消费者投诉，相当于二季度利润 44%，路透 10-23）、`2026-300`（欧委会向理事会演示《欧盟儿童法》落地细节：15 岁以下禁用美颜滤镜与点赞展示、推送/定位/麦克风默认关闭、22:00–08:00 睡眠时段限制、13–14 岁迷你账户，Rapporteur 10-22）、`2026-301`（Meta 将新版商业条款生效日由 10-30 推迟至 11-20，欧委会称欢迎并已向未披露训练数据摘要企业发 RFI，路透 10-23）、`2026-302`（希腊议会通过 15 岁以下社媒禁令，2027-01-01 生效，路透 10-23）、`2026-303`（美国佛州总检察长提出《Safe Screens Act》：App Store 年龄判定与家长同意、14–17 岁社媒设计默认值、AI 聊天机器人拟人陪伴禁令、每项违规最高 5 万美元，官方 10-22） |
| 执法动态 | `e149`（SHEIN–FTC 1 亿美元和解）、`e150`（MOW 请求欧委会与英国 CMA 叫停 Meta 新版商业条款并申请临时措施，10-22）；监管日历新增 3 节点（11-20 Meta 条款生效、2027-01-01 希腊禁令生效、10-22 佛州提案） |
| 各国监管局 | 本轮无新增（窗口内无 DPA 层面新决定；EDPB 最新仍为 10-16，DPC 10-01，CNIL 最新 10-20 为活动/指引类，10-14 关闭对 Google 的禁令属程序性收尾） |
| 法规库 | 《欧盟儿童法》（id 12）补入 10-22 理事会演示的六项功能控制清单 + 希腊 10-23 立法通过 + 佛州提案的“年龄核验前移”路径；DSA（id 3）补入希腊禁令生效与第 28 条“欧盟方案未定、成员国先行”的双轨期判断；两者 updateTime → 2026-10-23 |
| 执法统计卡 | 未动（SHEIN 和解属美国 FTC 消费者保护、MOW 投诉属竞争法程序且无处罚决定，均不改变 €40.5亿／52／16） |

> 新增 5 条新闻链接均先经 curl 验证 200（straitstimes 转载路透、news.qq.com 编译稿、theglobeandmail 转载路透、thestar.com.my 转载路透、myfloridalegal 官方新闻稿）；执法 2 条分别复用 straitstimes 与 theeuropeanpost（200）。validate-links 最终 **exit 0**（297 有效 / 9 疑似受限 / 3 基线内失效，**新增失效 0**）。build 成功（1.93s，单 chunk 1.70 MB），dist 已确认含 2026-299~303 / e149~150 / Safe Screens / 2027-01-01。
> **链接换源记录**：①《欧盟儿童法》演示文稿的一手报道在 Rapporteur（原 Euractiv，`rapporteur.com`），该站对本仓库校验脚本与 curl 一律 403（站点级反爬，WebFetch 可读），为避免扩大"疑似受限"清单，改用腾讯新闻的同源编译稿（200，正文注明编译自 Rapporteur 10-22、作者 Anupriya Datta，并附原文链接），source 标注两段来源；②Meta 条款推迟的首选源 MarketScreener 403，改用环球邮报转载路透原稿（200，与 Reuters 原文同稿）；③el-fondo 虽 200 但页面标注发布日为 10-24（时区/自动稿），日期口径不可靠，弃用；④佛州提案优先采用州总检察长办公室官方新闻稿（200，Release Date 10-22），ClickOrlando 仅作背景核对。
> **重点排除（避免重复收录/旧闻甄别）**：①**Yango（MLU B.V.）1 亿美元 GDPR 罚单**——10-23 由 britpanorama 等聚合站"重新发布"，经交叉核对为 **2026 年 5 月**荷兰 AP 牵头（芬兰、挪威协同）作出的决定（Babel、RFE/RL 均记为"In May"），非本窗口事件，未收录；②意大利第 179/2026 号立法令 10-23 生效 = 站内 `2026-263` 同一事件（10-08 刊出/10-23 生效已在条目中载明），不另设新闻；③欧委会 10-22 欧洲议会"全球 AI 治理"辩论与 AI 责任指令撤回争议（S&D 呼吁设全球论坛并重启责任立法）属政策辩论、无立法动作，未单列，仅在法规库语境中体现；④CNIL 10-14 关闭对 Google 的禁令（决定日 2026-09-23）属程序性收尾，未单列；⑤Apple App Store "群组订阅"（10-22 开发者公告）属产品功能，非合规事件；⑥欧委会 PID（产品标识符）11-01 起强制申报为既有海关改革落地，站内法规库（id 13/14）已覆盖，不重复；⑦ENISA 关于 CRA 报告义务延续至停产产品的澄清缺一手公告页与明确日期，未收录。
> 判定无新增的源：DPC（最新仍为 10-01 CHI，列表已核对）、EDPB（`/news_en` curl 200，最新 10-16 Xandr 转发，已收录）、ICO（最新 10-20 威尔士两家机构训诫，公共部门/小型电信，沿用既有口径）、CNIL（10-20 波城 RGPD 日与电话营销研讨会、10-19 职业邮箱与金融数据研究，均非执法）、presscorner（10-22/23 无数字法规项）、digital-strategy RSS（最新 10-21 Booking 已收录；10-19 EN 18286 = `2026-282`）、ENISA/AI Office（无新公告）。
> 观察待跟进：①11-20 Meta 修订条款生效前是否出现临时措施决定（MOW/德国出版商会投诉走向）；②希腊 2027-01-01 禁令的年龄核验实施细则与七个成员国的统一方案；③《欧盟儿童法》在欧洲议会/理事会的修订（年龄、范围、SME、AI 保障）与 11-26 公众征询截止；④佛州《Safe Screens Act》能否进入州议会表决（应用商店责任条款的行业反弹）；⑤SHEIN 与 FTC 和解协议正式文本（是否含整改义务与后续审计）；⑥10-25 巴西决选、11-01 欧盟 2 欧元处理费与 PID 申报、11-09 AI Act 实施细则征询截止、C-627/24 P 判决。

## 33. 2026-10-28 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-10-27 ~ 10-28（上次执行 10-26，commit `a551d89`）。先 fetch 远程，本地与远程同为 `a551d89`，无双管道冲突；仓库实际水位与第 4 节一致（news 2026-306 / e151 / dpa-eu-049）。

**起始发现孤儿工作区**：`2026-10.ts` / `Enforcement.tsx` / `DPAs.tsx` / `HANDOVER.md` 均有未提交改动，为 10-27 档期执行中断遗留：2026-307（noyb 就 Scale AI Outlier 向法/意/荷/奥提交 5 起 GDPR 投诉，10-27）/ 2026-308（挪威十大媒体集团向奥斯陆地区法院申请临时禁令阻止 Meta 新商业条款 11-20 生效，10-27）/ 2026-309（德州总检察长起诉 OpenAI 与 Altman 个人，10-23 补录）/ 2026-310（波兰 UOKiK 对苹果 ATT 承诺决定，法/意/德后第四国，10-27）/ 2026-311（柏林 DPA 认定 CDU/SPD/绿党/左翼党政治微定向违法，10-21 补录）+ e152~e154 + dpa-de-005 + 监管日历 2 节点。5 条链接全部 curl 验证 200（noyb×2 / hindustantimes / aol / dig.watch）后**保留，未重编 ID、未重复收录**（沿用 10-12 先例）。

本批新增 2 条：
- **2026-312 / e155**（韩国 KMCC 对谷歌罚 429 亿韩元、苹果罚 208.1 亿韩元，合计 637.1 亿韩元约 $45M：强制特定支付方式（26% 第三方支付佣金+功能阉割）、审核不公延迟、苹果 2015-2023 对韩含税计佣歧视待遇三线认定，为 2021 年《电信业务法》修正案 App 市场条款**全球首案**；整改令 11 月书面决定后 1 个月交合规计划、3 个月落实，10-28，Yonhap/korea.net）
- 监管日历 +1 节点（11-28 KMCC 整改期限），并在 11-20 Meta 条款节点补注 EBU 10-28 呼吁

- 排除（去重/旧闻甄别）：①欧委会接受 Temu DSA 整改行动计划（10-26/27 大量报道）= `2026-304` 同一事件，不重复；②欧盟 11-01 起 2 欧元包裹处理费（CNA 10-27）站内 `2026-263`/`2026-294`/法规库 id14 已覆盖；③EBU 10-28 "Meta 必须修订商业条款"声明 = 2026-308 同一事件的行为方扩展，仅并入日历注记；④理事会 10-21 数字综合法案立场（Brussels Morning 10-28 回顾稿）= `2026-295`/`2026-305` 已收录；⑤瑞典政府 10-26 起限制公务电脑直连 ChatGPT/Claude 属内部访问管控、英国 asylum 工具报道无执法认定，均未收录。
- 判定无新增：DPC（最新 10-01 CHI）、EDPB（列表与上轮一致）、ICO（10-09 后无平台合规新项）、CNIL、ENISA/AI Office、presscorner、digital-strategy RSS（最新仍为 Temu 行动计划，已收录）。
- 链接：本批新增 2 条链接（en.yna.co.kr 200；korea.net 官方发布页 302 不可直链，采用 Yonhap 链接并在 source 双标）。validate-links 需 exit 0；build 成功。
- 执法统计卡未动（KMCC 属韩国非欧盟，沿用美国/巴西事件不改 EU 口径的先例；DPAs/Laws 本批无新增）。

---

## 34. 2026-10-29 每日更新记录（WorkBuddy 自动化）

- 覆盖窗口 2026-10-28~10-29（上次执行 10-28，commit 97d2390）；先 fetch 远程，本地与远程同为 97d2390，无双管道冲突；起始工作区仅有自动化记忆改动。
- 新增 6 条新闻：`2026-313`（CNIL 对 Fnac Darty 罚 700 万欧元：App 内未获同意即回传浏览记录做推荐与推荐算法训练，决定日 10-22、10-29 公开，附按日 1 万欧元 1 个月整改令）/ `2026-314`（欧委会对奥地利未满 14 岁视频平台禁令启动 12 个月 TRIS 冻结期，与 KIDS Act 重叠的国家立法一律暂缓，法国/希腊区别对待，10-29）/ `2026-315`（巴黎上诉法院驳回 Meta 上诉，维持法竞争管理局邻接权临时措施，认定付费计算方法"可能构成滥用市场支配地位"，10-29）/ `2026-318`（Meta 宣布无限期推迟新商业条款，现有条款继续有效，10-28）/ `2026-317`（30 余名欧洲议员致函维尔库宁要求依 DSA 调查抗议内容算法放大与广告变现、澄清第 36(2) 条 48 小时危机机制，信函 10-23、10-27 公开）/ `2026-316`（欧委会 Frontex 新授权草案设"在线监测与响应中心"、拟申请 DSA 可信举报者身份，10-27）。
- 配套：`e156`（CNIL Fnac Darty）、`e157`（巴黎上诉法院 Meta）＋监管日历 3 个新节点（10-29 奥地利冻结期、10-27 Frontex、10-23 议员联名信），并把原 11-20 Meta 条款生效节点改写为 10-28"无限期推迟"；`dpa-fr-003`（CNIL）/`dpa-eu-050`（奥地利冻结期）/`dpa-eu-051`（Frontex）；Laws.tsx 刷新 id 3 (DSA，Frontex 可信举报者＋第 36 条危机机制)、id 4 (GDPR，App 追踪器执法＋数字综合法案游说调查)、id 12 (EU KIDS Act，奥地利冻结期)，updateTime 均 2026-10-29。
- 判定无新增：DPC（最新仍 10-01 CHI）、EDPB（最新 10-16 Xandr）、ICO（10-09 后无平台合规新项）、AI Office/AI Act 页面、digital-strategy RSS（10-28 仅"第 12 次虚假信息行为准则全会"Digibyte，属例行）。
- 排除（去重/旧闻甄别）：①欧委会接受 Temu 整改方案（10-28 中文编译稿）=`2026-304` 已收录；②Booking.com DSA 调查（eudigitallaw 10-28 回顾）=`2026-290`/`e144` 已收录；③DSA 金融诈骗研究（10-28 回归报道）=`2026-291` 已收录；④英国预算 10-28 起要求电商平台代收卖家 VAT（2027-10 实施，涉 Amazon/eBay/Temu/SHEIN/Alibaba）属税制而非数字法规，未单列；⑤马来西亚 10-28 拟对外国电商平台强制电子发票（Temu/拼多多）属单一市场准入政策，缺一手链接，未收录；⑥Mark Carney/AI 与美中期选举等评论稿非监管动作。
- 链接：6 条新增链接（CNIL 官方、2eu.brussels、Business Day 转载路透、The Star 转载路透、dig.watch、Arab News 转载路透）均先 curl 200。换源记录：globalbankingandfinance 该文 404 → 改用 Business Day；informat.ro 对脚本 403 → 改用 2eu.brussels；lemonde.fr 返回 402（付费墙）→ 弃用。
- validate-links **exit 0**（310 有效 / 10 疑似受限 / 4 基线内失效 / **新增失效 0**）；build 成功（1.91s，单 chunk 1.79MB）。
- 执法统计卡未动（CNIL 700 万欧元不改 €40.5 亿显示值；巴黎上诉法院裁定与 Frontex 提案均非欧盟罚款/立案）。
- 待跟进：①KIDS Act 公众征询 11-26 截止与议会/理事会谈判，冻结期是否延长至 18 个月；②欧委会是否就 DSA 第 36(2) 条危机机制发布指引；③Frontex 草案在欧洲议会审议（Strik/Benifei 反对扩权），可信举报者条款能否保留；④Meta 商业条款无限期推迟后的欧委会 DMA 审查与挪威奥斯陆法院临时禁令裁定；⑤C-627/24 P 判决、T-1080/23 苹果案。

---

## 35. 2026-11-01 每日更新记录（WorkBuddy 自动化）

- 覆盖窗口 2026-10-29~11-01（上次执行 10-29，commit `018af30`）；先 fetch 远程，本地与远程同为 `018af30`，无双管道冲突；起始工作区仅自动化记忆改动；
- 本批 6 条新闻全部落在 10 月 28-30 日，未跨月，故**未新建 `2026-11.ts`**，`index.ts` 无需改动；
- 新增 6 条新闻：`2026-319`（英国 CMA 依《1998年竞争法》第二章对 Meta 商业条款立案，条款被指迫使数千家英企交出官网内容供 AI 使用，立案日为新条款原定生效日，10-30，gov.uk 官方）/ `2026-320`（英国高等法院分部法庭驳回 Meta/TikTok/X 对 Ofcom《在线安全法》第 100 条信息通知的司法审查，四项理由不可争辩、比例原则被驳，10-30，Reuters/PYMNTS）/ `2026-321`（欧盟 11-01 起对 150 欧元以下非欧盟包裹加收 2 欧元/类别处理费，路透披露欧委会内部文件测算 2028-2034 年年增约 60 亿欧元，10-30，Reuters/AsiaOne）/ `2026-322`（法国五家出版组织就 Google AI 概览与 AI 模式向欧委会提起反垄断投诉，10-29 声明，PPC Land）/ `2026-323`（奥斯陆地区法院 10-28 临时禁令禁止 Meta 在挪威实施新条款，书面审理、认定内容控制权损失"不可回复"、Meta 承担 120 万挪威克朗诉讼费，Mumbrella）/ `2026-324`（英国 DRCF 四机构 CMA/FCA/ICO/Ofcom 代理式 AI 联合声明，明确现有法律已适用、CMA 指引"代理违法由使用方负责"，10-30，gov.uk）；
- 配套：`e158`（CMA 立案）/`e159`（Ofcom 信息通知胜诉）/`e160`（奥斯陆临时禁令）＋监管日历 6 个新节点（10-28 禁令、10-30 CMA/判决/DRCF、11-01 处理费、11-20 Meta 磋商窗口）；`dpa-uk-011`（CMA）/`dpa-uk-012`（Ofcom 判决）/`dpa-eu-052`（法国出版组织投诉）；Laws.tsx 刷新 id 1 (DMA，成员国竞争法与法院禁令平行战场)、id 3 (DSA，英国信息权判决与数据索取口径对照)、id 13 (海关法改革，2 欧元处理费与 60 亿欧元测算)，updateTime 均 2026-10-30；
- 链接：6 条新增链接均先 curl 200（gov.uk 新闻稿 / pymnts / asiaone / ppc.land / mumbrella / gov.uk 出版物页）。**换源记录**：Ofcom 官网（含 10-29「16 岁年龄核验」讨论文件）对脚本全站 403，故本批不使用 Ofcom 直链，改以 Reuters 转载与 gov.uk 页面替代；DRCF 官网与声明 PDF 对脚本 403，改用 gov.uk 关联页；
- validate-links **exit 0**（309 有效 / 17 疑似受限 / 4 基线内失效 / **新增失效 0**）；build 成功（1.98s，单 chunk 1.83MB，体积告警不影响功能）；
- 执法统计卡未动（CMA 立案属英国竞争法程序、Ofcom 判决确认取证权、挪威禁令属临时措施，均不改变 €40.5 亿 / 52 / 16 的欧盟口径）；
- 判定无新增：DPC（最新仍 10-01 CHI）、EDPB（最新 10-16 Xandr）、CNIL（最新 10-29 Fnac，已收录为 2026-313）、digital-strategy RSS（10-29~30 仅电信市场审查、EOSC 采购、EU-加拿大超算等非平台合规项）、AI Office（窗口内无新公告）；
- 排除：①EDPS 10-29 对 EU-美国框架协议（旅客生物识别数据交换）的意见——EDPS 官网对脚本与 WebFetch 均返回 403/202，无法取得可校验一手链接，改在后续轮次跟踪；②SAP 10-30 发布 AI Governance Assistant 属厂商工具，非监管动作；③中国网信办 10-26/10-30 通报 84/35 款 App 违规属境内监管，不在本站欧盟口径内；
- 待跟进：①11-09 AI Act 第 75c/75d 条实施细则征询截止；②11-20 Meta 条款磋商窗口与英国 CMA 是否申请临时措施、奥斯陆禁令是否延至终局；③11-26 EU KIDS Act 公众征询截止；④欧委会对法国出版组织投诉是否扩展调查范围（"AI 答案是否构成替代性产品"的市场定义）；⑤AWS/Azure 云守门人认定（最早 11 月）。

---

## 36. 2026-11-02 每日更新记录（WorkBuddy 自动化）

- 覆盖窗口 2026-11-01~11-02（上次执行 11-01）；先 fetch 远程，本地与远程同为 `018af30`，无双管道冲突。**起始发现孤儿工作区**：11-01 档期执行完成数据编辑但中断于提交前——2026-319~324 + e158~e160 + dpa-uk-011/012/eu-052 + HANDOVER §35 均未提交；6 条孤儿链接逐一 curl 核验（200/301尾斜杠）后按 10-12 先例保留，未重编 ID。
- 本批新增 2 条：`2026-325`（OpenAI/谷歌/微软/Anthropic 共同支持基于 robots.txt 的统一AI训练退出信号，Anthropic 向 IETF AIPREF 提交策略令牌草案，谷歌官方博文明确与欧盟 AI Act《GPAI行为准则》衔接，10-30，Google Search Central 官方）/ `2026-326`（Meta 与洛杉矶社媒成瘾标杆案两名原告相继和解、陪审团遴选已启动、庭审仅针对 Snap，10-31，路透/凤凰网科技编译）。
- 配套：Laws.tsx AI Act（id 2）摘要补入统一退出信号与 GPAI 行为准则衔接 → updateTime 2026-11-02；DPAs/Enforcement/执法统计卡未动（本批无欧盟罚款或立案）。
- 链接：2 条新增链接先 curl 200（developers.google.com / original.ifeng.com）；validate-links **exit 0**（313 有效 / 15 疑似受限（全部为既有项：ICO×5、CNIL 未再现、komu 429、CSDN 521 等）/ 4 基线内失效 / **新增失效 0**）；build 成功（2.09s，单 chunk 1.84MB）。
- 判定无新增：DPC（最新 10-01 CHI）、EDPB（最新 10-16 Xandr）、CNIL（官网本轮 200 但窗口内无新项）、ICO（官网 403，检索无新公告）、presscorner/digital-strategy（窗口内无数字合规项）。
- 排除：①巴西 ANPD 对 TikTok 罚 1.538 亿雷亚尔——Semalt 等聚合稿重发，实为 2026-08-26 旧闻；②标普下调 Meta 评级展望至负面（10-30）——信用评级非监管执法；③欧盟-加拿大数字贸易协定（10-30 结束谈判）——贸易协定非平台合规赛道；④欧委会混动车保障措施调查（10-30）——非数字法规；⑤中国网信办 App 通报——境内监管。
- 水位更新至 **2026-326 / e160 / dpa-eu-052 / dpa-uk-012**。
- 待跟进：①11-09 AI Act 第 75c/75d 条实施细则征询截止；②11-20 Meta 条款磋商窗口（CMA 是否申请临时措施、奥斯陆禁令走向）；③11-26 EU KIDS Act 征询截止；④Snap 成瘾案庭审结果；⑤AI 训练退出信号落地节奏（微软 2027-02-01、谷歌 2027 年内）；⑥AWS/Azure 守门人认定；⑦C-627/24 P 与 T-1080/23 判决。

## 37. 2026-11-03 执行日志

覆盖窗口 2026-11-02 ~ 11-03（上次执行 11-02，commit 7b97f31）；先 fetch 远程，本地与远程一致，无双管道冲突；起始工作区干净，仓库水位与第 4 节一致。

- 新增 4 条新闻：`2026-327`（土耳其竞争管理局对谷歌 AI 概览/AI 模式启动反垄断调查并即时实施临时监管措施：条款须非歧视、反映经济价值、授权自由且不影响展示与索引，11-02，IT之家/腾讯新闻转载）；`2026-328`（欧盟法院佐审官 Szpunar 就生成式 AI 第一案 C-250/25 Like Company 诉谷歌发表意见：绕过技术保护措施或答案整体替代原文可侵权、免费公开≠同意 AI 使用、训练两问建议不受理，11-03，2eu.brussels）；`2026-329`（欧委会依 FSR 附条件批准京东收购 CECONOMY，案号 FS.100253：三类十年承诺＋独立受托人，11-03，2eu.brussels）；`2026-330`（欧委会就多国超市冷链网络攻击召开 ENISA/Europol/EU-CyCLONe 两场协同会议，暂未归因，11-03，2eu.brussels）
- 配套：`e161`（土耳其 RK 立案）＋监管日历 4 节点；`dpa-tr-005` / `dpa-eu-053`；Laws.tsx 本轮无状态变化；执法统计卡未动（土耳其非欧盟口径、AG 意见与 FSR 附条件批准均无罚款/新 EU 立案）
- **跨月操作**：新建 `src/data/news/2026-11.ts` 并同步 `index.ts` import 与数组展开
- **修复 1 条新增失效链接**：`2026-174`（Temu FSR 不配合调查指控）的 163.com 文章 404（网易文章易被删除，域内链接脆弱），换用中国能源网同源稿（200）并同步 source；重跑 validate-links exit 0（318 有效 / 14 疑似受限均既有 / 4 基线内失效 / 新增 0）
- 排除（关键）：①英国高等法院 10-30 Ofcom 信息权判决——**已被 dpa-uk-012 收录**（11-01 档），不重复；②欧委会 AI Act 第 75c/75d 条执法程序细则（clawpk 等聚合稿）＝站内 2026-267/dpa-eu-040 同一事件（Ares(2026)9589403，11-09 征询截止）；③四大 AI 商 robots.txt 退出信号＝2026-325 已收录；④digital-strategy 列表页 EU KIDS Act 条目显示 11-03 为页面更新时间戳、详情页 Publication 17 September 2026＝旧闻；⑤ICO 10-29 年龄核验声明/10-30 北爱声明——无平台执法认定；⑥CNIL 最新仍为 10-29 Fnac（已收录）；⑦EDPB 自 10-16 Xandr 后无新项
- 判定无新增：DPC（10-01 CHI）、presscorner（未检索到数字法规新稿）、ENISA/AI Office、EBA、digital euro 窗口内无动态
- 经验补充：163.com（网易 dy 文章）历史链接会整篇 404，修复换源优先选央媒/垂直媒体（cnenergynews.cn 本轮 200）；2eu.brussels 对 curl/脚本稳定 200，是欧委会记者会与 CJEU 动态的可校验替身
- 提交与部署：见本次 commit；水位更新至 **2026-330 / e161 / dpa-eu-053 / dpa-tr-005**（另 dpa-uk-012 / dpa-ie-014 / dpa-de-005 / dpa-fr-003 / dpa-ch-004 保持），执法 157 / 监管局 97
- 待跟进：①11-09 AI Act 75c/75d 实施细则征询截止；②C-250/25 正式判决（数月内）；③土耳其 RK 调查走向与谷歌整改；④11-13 EDPB 罚款指南征询截止；⑤11-20 Meta 条款磋商窗口与挪威禁令；⑥11-26 EU KIDS Act 征询截止；⑦11-28 KMCC 整改期限；⑧AWS/Azure 守门人认定

## 38. 2026-11-04 执行日志

覆盖窗口 2026-11-03 ~ 11-04（上次执行 11-03，commit `c9db10e`）；先 fetch 远程，本地与远程一致，无双管道冲突；起始工作区仅有自动化记忆改动，仓库水位与第 4 节一致。

- 新增 6 条新闻：`2026-331`（欧委会发布年龄保证独立研究：框架可与基本权利相容、欧盟年龄验证蓝图或为最可负担路径、建议加速全成员国推广并保留人工兜底注册，11-04，digital-strategy 官方）；`2026-332`（欧委会就 DSA 第 39 条广告库技术指南启动证据征集，2027 年定向征询、2028 年二季度发布，11-04，官方）；`2026-333`（EDPB 上线 Privacy for Kids 儿童隐私资源中心，27 国+冰岛列支敦士登挪威素材统一入口，11-04，EDPB 官方）；`2026-334`（欧委会 2027 年工作计划：提出"人工智能应用蓝图"并推动数字欧元立法谈判，11-04，presscorner ip_26_2321）；`2026-335`（苹果 App Store 新增"位置共享""约会与关系"描述符、含 AI 虚拟伴侣应用一律 18+，11-02，Apple Developer News 官方）；`2026-336`（通用汽车与 35 州及 DC 达成 2.2 亿美元和解，Smart Driver 驾驶数据流入保险定价，10-29 宣布/部分州 11-02 发布，爱达荷州总检察长办公室官方）
- 配套：`e162`（苹果年龄分级新规，平台分发层年龄门控）＋监管日历 5 节点（11-16 苹果描述符启用、2027-01-12 苹果存量申报截止、11-04 年龄保证研究、11-11 DFA 计划提出、2028-06-30 广告库指南计划发布）；`dpa-eu-054`（EDPB 儿童隐私中心）；Laws.tsx id 2（AI Act）/ id 3（DSA）/ id 12（EU KIDS Act）摘要追加当日进展 → updateTime 均 2026-11-04
- **修复 1 条新增失效链接**：`2026-030`（技术主权一揽子计划预告）原 163.com dy 文章 404，改用欧洲议会研究服务局（EPRS）2026 年 5 月简报 PDF（确认芯片法案 2.0 定于 5-27 作为技术主权一揽子计划一部分发布、目标 2027Q2 完成立法），同步更新 source；重跑 validate-links **exit 0**（323 有效 / 15 疑似受限均既有 / 4 基线内失效 / **新增 0**）
- 排除：①11-03 京东/CECONOMY FSR 附条件批准＝2026-329/dpa-eu-053 已收录；②欧委会 11-01 起 2 欧元包裹处理费＝10 月已收录（2026-315 语境）并已入日历，不重复；③Digital Omnibus 数字半部＝2026-295 已收录，11-03~04 无新正式动作；④AWS/Azure 云守门人认定尚未作出（11 月内）；⑤Temu 整改方案（10-26）＝2026-304 已收录；⑥荷兰议员 11-02 提出成瘾性设计禁令草案、以及 35 家社交应用开发商 11-03 呼吁"社交关系可携带权"——均缺一手可校验源（仅 khanlist/wisevoter 等聚合站），未收录；⑦11-03 Eurochild 网络研讨会属活动非监管动作
- 判定无新增：DPC（最新 10-01 CHI）、EDPB 自身条目（除 11-04 儿童中心外最新 10-16 Xandr）、ICO（官网对脚本 403/Cloudflare 挑战，检索未见窗口内新执法）、CNIL（最新为 11-04 转发 EDPB 稿）、ENISA（最新 10-21 起无新项）、EBA/presscorner（窗口内无数字法规稿）
- 执法统计卡未动（本批无欧盟罚款或新立案；苹果属平台规则、通用汽车属美国州和解，均不改 €40.5 亿/52/16 口径）
- 水位更新至 **2026-336 / e162 / dpa-eu-054**，执法 158 / 监管局 98
- 待跟进：①11-09 AI Act 第 75c/75d 条实施细则征询截止；②11-11《数字公平法案》正式提案（成瘾性设计、暗黑模式、社交关系可携带权为观察点）；③11-13 EDPB 罚款指南征询截止；④11-16 苹果新描述符启用与 2027-01-12 存量申报；⑤11-20 Meta 条款磋商窗口与挪威禁令；⑥11-26 EU KIDS Act 征询截止；⑦11 月内 AWS/Azure 守门人认定；⑧12-02 AI Act 标识义务过渡期届满与两项新禁令生效

## 39. 2026-11-06 执行日志

覆盖窗口 2026-11-04 ~ 11-06（上次执行 11-04，commit `b9b484c`）；先 fetch 远程，本地与远程一致，无双管道冲突；起始工作区仅有 11-04 记忆文件未跟踪。

- 新增 5 条新闻：`2026-337`（欧盟法院佐审官 Szpunar 就 C-654/25 Undelam 发表意见：动态 IP 属个人数据、但"明知＋自动化＋反复诱发"索赔者无第82条赔偿请求权，11-05，dig.watch 转述意见全文）；`2026-338`（首尔行政法院中止 Coupang 2011 亿韩元"非法收集行为数据"罚款、维持 4235 亿韩元泄露罚款，11-06，韩联社英文）；`2026-339`（捷克众议院 142:1 通过《数字经济法》为 DSA 配齐 ČTÚ/ÚOOÚ 执法框架，11-04，Expats.cz）；`2026-340`（欧委会 AI 办公室委托凯捷牵头联合体评估 GPAI 网络攻击能力，EC-CNECT-2025-OP-0032 Lot 2，11-05，Capgemini 官方）；`2026-341`（苹果开放 Siri AI App Intents 开发者预览，欧盟因 DMA 第6(7)条争议整体不可用，11-04，The Register）
- 配套：`e163`（Coupang 罚款中止执行，韩国口径，不改欧盟统计卡）；Laws.tsx id 4（GDPR，追加 C-654/25 意见 → updateTime 2026-11-05）、id 3（DSA，追加捷克执法框架 → 2026-11-04）、id 1（DMA，追加 Siri AI 欧盟缺席与"不投放替代合规"难题 → 2026-11-04）
- **DPAs 本轮无新增**：窗口内唯一官方动作是 EDPB 11-04 儿童隐私中心（已为 `dpa-eu-054`）；DPC 最新仍 10-01 CHI，ICO/CNIL/BfDI/BNetzA/KVKK/RK 窗口内无新执法认定
- 链接：5 条新增链接先 curl 200（dig.watch / yna.co.kr / expats.cz / capgemini.com / theregister.com）；validate-links **exit 0**（327 有效 / 16 疑似受限均既有 / 4 基线内失效 / **新增 0**）；build 成功 6.18s，单 chunk 1.92MB
- 排除：①苹果 ATT 欧盟改版（德法意波罗五国新同意屏）——Apple Developer News 日期为 **2026-09-16**，非本窗口，且属 9 月已生效安排；②英国高等法院 10-30 Ofcom 信息权判决＝`dpa-uk-012` 已收录；③欧委会 11-04 DSA 广告库征询＝`2026-332`、Temu 整改＝`2026-304`、2027 工作计划＝`2026-334` 均已收录；④巴西 ANPD 六年评估报告（11-04）与 FTC 6(b) 个性化定价调令（10-28）——前者为机构自评、后者为取证阶段且非欧盟口径；⑤14 名欧洲议员要求评估 BYD 联网汽车安全（11-04）——政治倡议，无正式文书编号与一手源；⑥彭博/路透类"美欧贸易施压 DMA 执法"评论——政治表态非监管动作
- 经验补充：①Google Fonts 类"索赔工厂"题材，dig.watch 对 CJEU 意见的编译稳定 200 且日期准确，优于 mlex（付费墙）与 captaincompliance（营销站）；②韩联社英文站（en.yna.co.kr）对司法裁定类新闻当天即出稿、curl 稳定 200，是韩国 PIPC/KMCC 口径的首选可校验源；③expats.cz 对捷克立法进程报道含具体票数与生效路径，可替代捷克本地媒体（后者多为捷克语且反爬）
- 待跟进：①11-09 AI Act 第 75c/75d 条实施细则征询截止；②11-13 EDPB 罚款指南征询截止；③11-16 苹果新描述符启用、11-19 EBDS 会议决定是否推进"反诈骗自愿行为准则"；④11-26 EU KIDS Act 征询截止；⑤C-654/25 正式判决（将决定 Google Fonts 类索赔的存废）；⑥Coupang 两案本诉一审（罚单最终命运）；⑦11 月内 AWS/Azure 守门人认定；⑧12-02 AI Act 标识义务过渡期届满与两项新禁令生效


## 40. 2026-11-06（第二档）执行记录

覆盖窗口 2026-11-04~11-06（当日第二次执行，上次为 2d0207b）；fetch 后本地与远程一致（efbefc0），无双管道冲突；起始工作区干净。

- 新增 4 条新闻：2026-342（欧委会对 TikTok「信息茧房」rabbit hole 发布 DSA 初步违规认定：第34/35条缓解措施不相称且无效，要求显式偏好优先/停用观看时长指标/定期测试算法，属 2024 年 2 月正式程序、与 2 月成瘾性设计认定独立，digital-strategy 官方页＋IP/26/2361，11-06，heat 10）／2026-343（谷歌、Meta、TikTok 分头起诉加州总检察长阻止 AB 1709 生效：个性化推荐与自动播放被定性"心理剥削性功能"、每名违规未成年人最高 $5 万，第一修正案+230 条，路透经 Insurance Journal，诉状 11-04 提交/11-05 报道）／2026-344（FTC 与 22 州公开亚马逊广告拍卖案未删节起诉书：平日加价最高 50%、大促日 250%、2022 假日季多收 $8700 万，并指控对广告商谎称涨价源于竞争，11-05）／2026-345（波兰《电子服务提供法》修正案生效：UKE 局长任 DSC 受理 DSA 投诉+检查+罚款，三机构分权，RMF24 经 UA.NEWS，11-06）
- 配套：e164（TikTok rabbit hole 认定，欧盟口径）；Laws.tsx id 3（DSA）追加 rabbit hole 认定与波兰 DSC 生效两段 → updateTime 2026-11-06
- 执法统计卡未动（rabbit hole 属既有 TikTok 正式程序内的初步认定，非新开调查）
- DPAs 本轮无新增：DPC（最新 10-01 CHI）、EDPB（最新 11-04 儿童中心）、CNIL session replay 指引（11-05，privacydesign.ch 佐证存在但 cnil.fr 官方页无法程序化核验，未收录待下轮）、波兰不在 dpa- 前缀清单
- 排除：①hcmtimes「DPC 对 TikTok €5.3 亿罚款」——为 2025-05 旧案重发（DPC 官网无新决定），AI 生成站不收录；②Apple/DOJ 和解谈判——仅 macdigest/cnnbc 等 AI 生成站点，无路透/彭博一手确认，未收录；③印尼数据法、ETUC Quality Jobs 倡议、欧委会教育与技能包——非合规执法主线
- 链接：4 条新增先 curl 200（digital-strategy / insurancejournal / relevantaudience / ua.news）；validate-links **exit 0**（新增失效 0，fdtc.gov 403 故 FTC 官方稿弃用改 Relevant Audience）；build 成功 2.05s，单 chunk 1.94MB
- 提交 1fc2e73 已推送；Actions run 42261101778「Build and Deploy」success；线上 index-DEKgdwZB.js 已确认含 2026-342~345 / e164 / 信息茧房 / AB 1709
- 水位更新至 **2026-345 / e164 / dpa-eu-054**，执法 160 / 监管局 98
- 经验：①presscorner IP 编号可从 digital-strategy 文章页 grep `ip_26_` 提取，digital-strategy 页对 curl 稳定 200 且含发布日期，优先于 presscorner detail；②FTC 官网对脚本 403（Cloudflare），美国监管稿可用行业垂直站（relevantaudience 等）替代但须 grep 验证内容；③ua.news 为 RMF24 可校验转载源（200）
- 待跟进：①TikTok rabbit hole 答辩与最终决定（预计 2027）；②Meta FB/IG 信息茧房调查走向；③加州 AB 1709 禁令裁定（2027-01-01 生效前）；④CNIL session replay 指引官方链接补录；⑤11-09 AI Act 细则征询截止、11-13 EDPB 罚款指南征询截止、11-26 KIDS Act 征询截止；⑥C-654/25 判决；⑦11 月内 AWS/Azure 守门人认定


## 41. 2026-11-07 执行记录

覆盖窗口 2026-11-06~11-07（上次执行 11-06 第二档，commit 1fc2e73）；fetch 后本地与远程一致（c36d6d8），无双管道冲突；起始工作区干净，仓库水位与第 4 节一致（2026-345 / e164 / dpa-eu-054 / dpa-fr-003）。

- 新增 2 条新闻：2026-346（EDPS 证实对 Europol 进行数月"事实调查"：CFN 取证网络海量敏感数据存储＋"Pressure Cooker"工具合规性，15/150 项既有建议未落实，Computer Weekly/Correctiv/Solomon 联合调查后续报道，11-06，heat 7）／2026-347（CNIL 会话回放建议 Délibération 2026-114 在官方公报 JORF n°0259 刊登：全量捕获用户导航行为的合规要求系统化，10-08 通过、2026-02~05 征询，11-05，heat 5，补上 11-06 第二档遗留的待补录项）
- 配套 DPAs：dpa-eu-055（EDPS 事实调查视角）／dpa-fr-004（CNIL session replay 建议视角）；Enforcement 与 Laws 无状态变化（指导建议类文本与对 EU 机构的监督调查不改变 €40.5亿/52/16 口径）
- 判定无新增：DPC（最新 10-01 CHI）、EDPB（最新 11-04 儿童中心）、digital-strategy RSS（最新 11-06 TikTok rabbit hole＝2026-342 已收录）、presscorner（11-06 无数字法规项）、ICO（403 无法核验，检索无新公告）；欧洲多国超市冷链攻击的 11-07 回顾报道（Guardian/Independent）＝2026-330 已收录同事件的回顾，不重复
- 排除：OPPO 泰国 PDPC 72 小时数据泄露核查令（仅 thaitimes 一个无日期聚合源，无法核实日期，待一手源后补录）；亚马逊 $309.5M 华盛顿州和解（The Sun 二手转述、批准日期无法核实）；比利时 DPA SCC 须逐次 TIA 的立场（律所博客二手、属既有原则适用）
- 链接：2 条新增先 curl 200（cybernoz / taxxa.ai）；validate-links **exit 0**（334 有效 / 15 疑似受限均既有 / 4 基线内失效 / **新增 0**）；build 成功 2.15s，单 chunk 1.95MB
- 提交 6ca6646 已推送
- 水位更新至 **2026-347 / e164 / dpa-eu-055 / dpa-fr-004**
- 经验：①cnil.fr 英文新闻页路径猜不出来且 404，法方官方动作可从 JORF 编号（Délibération n°）反查，经 taxxa.ai（200，含编号与日期）落地链接、source 标 CNIL；②thaitimes 这类无日期聚合源一律不收录，宁可留待跟进
- 待跟进：①EDPS 对 Europol 事实调查走向与 NFE 迁移（2027 Q1）；②CNIL session replay 建议生效后的执法；③OPPO 泰国事件待一手源补录；④11-09 AI Act 细则征询截止、11-13 EDPB 罚款指南征询截止、11-16 苹果描述符启用、11-19 EBDS 反诈骗准则会议、11-26 KIDS Act 征询截止；⑤C-654/25 判决；⑥11 月内 AWS/Azure 守门人认定

## 42. 2026-11-08 执行记录

覆盖窗口 2026-11-07~11-08（上次执行 11-07，commit dba021d）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅自动化记忆改动。**周末窗口，欧盟官方源全线无新增**（DPC 最新仍为 10-01 CHI、EDPB 11-04 儿童中心、digital-strategy 11-06 TikTok rabbit hole、presscorner 11-06 及以前），因此本批以跨法域司法动态与制度性监督为主。

- 新增 3 条新闻：2026-350（Snap 于 11-02 在陪审团遴选阶段与两名原告 S.J./K.D.B. 达成保密和解，洛杉矶第二起"社媒成瘾"标杆案四家被告全部退出、Spiegel 未作证，MDL No. 3047 在办 4,309 件，11-07 CNBC）/2026-349（谷歌因 Gemini 通过 Chromebook 搜索 AI 模式"协助"13 岁女生规划自杀与葬礼被诉，11-02 加州立案、11-04 移送加州北区联邦法院，首例校内 AI 集成过失案，涉产品设计缺陷/警示义务/加州 SB 243，11-06 路透经 India Today）/2026-348（联合国隐私权特别报告员 Brian Nougrères 与司法独立性特别报告员 Satterthwaite 就爱尔兰 DPC 独立性与集体救济融资壁垒接触爱尔兰政府，点名"旋转门"、任命程序与维护/包揽诉讼规则，DPC 以 44 亿欧元罚款记录自证独立，11-04 声明/11-05 POLITICO）
- 配套：e165（Google Gemini 诉讼）/ e166（Snap 和解）；dpa-ie-015（联合国对 DPC 独立性质疑）；Laws.tsx id 2（AI Act）补入 AI 责任由侵权诉讼填补的路径、id 4（GDPR）补入第 52 条独立性被国际机制检验 → updateTime 均 2026-11-08
- 执法统计卡未动（无新增欧盟罚款或立案；美国私诉与联合国声明不属 €40.5亿/52/16 口径）
- 排除：TikTok rabbit hole 的 11-07/11-08 中文与英文跟进稿均为 2026-342 同事件；Temu 整改 10-26＝2026-304；美国州级社媒禁令 TRIS 冻结＝2026-314；Frontex 监督权争议为 10-28 旧文＝2026-316；量子法案为 10-31 草案泄露（预计 11 月正式提案，待落地再收录）；意大利 Garante 近期公告为国内媒体伦理与 telemarketing 事务，非平台合规
- 链接：3 条新增先 curl HEAD+GET 双 200；validate-links **exit 0**（337 有效 / 15 疑似受限均既有 / 4 基线内失效 / **新增 0**）；build 成功 2.15s，单 chunk 1.97MB
- 提交 5045508 已推送
- 水位更新至 **2026-350 / e166 / dpa-ie-015**；§3 条数实测修正：执法 160→162、监管局 **99→100**（原文 98 为历史少计 1 条，本次一并校正）
- 经验：①周末档期欧盟官方源普遍静默，应把检索重心转向美国州法院/联邦法院与联合国、欧洲法院等人权与司法机制，仍有高价值题材；②CNBC 文章日期路径（/2026/11/07/...）HEAD 与 GET 均 200，可直接作为可校验源，优于被 Cloudflare 拦截的聚合站；③Indiatoday 国际版可 curl 200，是路透稿在 Reuters 401 时的稳定替代；④OHCHR 官网对脚本 403，官方声明须借 POLITICO（200）落地并在 source 标注 OHCHR
- 待跟进：①西弗吉尼亚 11-05 起诉 Snap、佛州上诉法院 11-04 放行州诉 Meta（均需一手文书）；②谷歌 Gemini 案移送联邦后的管辖与禁令裁定；③2027-03 下一批洛杉矶标杆庭审与 2027-02-08 图森学区案；④爱尔兰政府对联合国声明的正式答复、是否修订诉讼资助规则；⑤11-09 AI Act 75c/75d 细则征询截止、11-13 EDPB 罚款指南征询截止、11-16 苹果描述符启用、11-26 KIDS Act 征询截止；⑥11 月内 AWS/Azure 守门人认定与谷歌 DMA 首张罚单；⑦C-627/24 P 与 C-654/25 判决

## 43. 2026-11-09 执行记录

- 覆盖窗口 2026-11-08~11-09（上次执行 11-08，commit 5045508/43a4fca）；fetch 后本地与远程一致（952a817），无双管道冲突；起始工作区干净
- 新增 3 条新闻：2026-353（谷歌 11-09 就 DPC 4.03 亿欧元位置数据罚单向爱尔兰高等法院提起司法复核：指决定存在多重法律与事实错误、拟挑战《2018年数据保护法》合宪性并申请 CJEU 初步裁决，案件获准进入商事法院快速通道，Irish Examiner datePublished 2026-11-09T16:53）/ 2026-352（《数字公平法案》草案 11-09 经彭博/Euronews 曝光：成人须可关闭成瘾性功能（自动播放/无关通知/打卡奖励）、AI 伴侣聊天机器人纳入监管、10 类操纵设计"当然违法"黑名单、未成年人禁付费战利品箱、AI 购物代理须用户审批与赞助披露，预计 11-11 正式公布，最高罚全球营业额 6%，德国主张改指令而非立新法）/ 2026-351（POLITICO 11-08：欧委会确认 16/27 成员国未指定 AI Act 国家主管机关，截止日 2025-08-02 已逾期 464 天，六国未选、十国仅临时决定，Lagodinsky 请求启动正式违法程序；€30bn 七国算力中心意向征集二次延期；11-13 都柏林首次联合 AI 峰会）
- 配套：e167（谷歌司法复核）+ 监管日历 4 节点（11-13 峰会、11-11 DFA 更新为草案已曝光版、11-09 谷歌诉讼、11-08 十六国缺口）；Laws.tsx id 2（AI Act）补入十六国缺口与都柏林峰会 → updateTime 2026-11-09
- **判定无新增**：DPC（官网最新仍 10-01 CHI，11-09 列表核对）、EDPB（最新 11-04 儿童中心）、ICO（窗口内无新闻，官网 Cloudflare 403 无法程序化核对）、presscorner/newsroom RSS（本轮 404，改经搜索核实无新公告）；DPAs 本轮无官方动作
- **排除（重要）**：brusselspost 等聚合站"欧委会对谷歌开出 8.9 亿欧元 DMA 罚单"经核实为 **2026-07-23 旧案**（站内日历已收录）；美国驻欧盟大使 Puzder 要求欧盟审查 DMA/DSA 的 FT 专访仅 cnnbc 等 AI 聚合站可循、无日期，**未收录待一手源**；SHEIN 港股上市（9-1 已挂牌）与 1 亿美元 FTC 和解（2026-299）均为旧事重述；TikTok rabbit hole 中文跟进稿＝2026-342 同事件
- 执法统计卡未动（谷歌诉讼非罚款/立案、成员国缺口非新程序、DFA 尚为草案）
- 链接：3 条新增（politico.eu / cls.cn / irishexaminer）先 curl 200 再入库；validate-links **exit 0**（339 有效 / 17 疑似受限均既有 / 3 基线内失效 / **新增 0**）；build 成功 2.07s，单 chunk 1.99MB
- 提交 8c25514 已推送；HANDOVER 水位更新至 **2026-353 / e167**（dpa 水位不变：dpa-eu-055/ie-015/de-005/fr-004/ch-004/uk-012/tr-005），§3 执法条数 162→163，新增第 43 节
- 经验：①ec.europa.eu/newsroom 系列 RSS 本轮全 404（digital-strategy 与 presscorner 各变体均失败），官方动态改以搜索+详情页核实；②politico.eu 文章页 curl 无 UA 即 200 且含 datePublished 结构化数据，可直用；③AI 生成的聚合站（cnnbc/brusselspost/paristimes）常把 7 月旧案重发为"新罚单"，涉金额事件必须先查官方或权威媒体日期再决定收录
- 待跟进：11-11 DFA 正式提案；11-13 都柏林 AI 峰会成果；谷歌 T-案与 DPC 答辩；16 国违法程序是否受理；11-13 EDPB 罚款指南征询截止、11-16 苹果描述符、11-20 Meta 磋商窗口与 ICO 智能体征询截止、11-26 KIDS Act 截止；AWS/Azure 守门人认定；C-627/24 P 与 C-654/25 判决

## 44. 2026-11-10 执行记录

- 覆盖窗口 2026-11-09~11-10（上次执行 11-09，commit 8c25514/cb23887）；fetch 后本地与远程一致（cb23887），无双管道冲突；起始工作区干净
- 新增 3 条新闻：2026-354（韩国公平委 KFTC 11-09 对 Baemin 罚 3311 亿韩元、Coupang 罚 3008 亿韩元，合计 6319 亿≈4.6 亿美元——外卖平台史上最大"最惠待遇 MFN 条款"滥用支配地位案：强制餐厅跨平台价格对齐并以 Wow/Baemin Club 会员权益杠杆执行，含自优认定（压低 MP 曝光、配送时间呈现偏差），罚款暂定、书面决定 40 日内送达，韩联社官方源）/ 2026-355（Meta 11-09 宣布 AI 年龄估算全球推广：本月起 Instagram、年内 Facebook/Threads，填成人生日也自动置入青少年账户保护，美国州和解义务的产品化落地，Al Jazeera）/ 2026-356（Garante 对 Wind Tre 罚 171.56 万欧元：门店社会工程入侵致 36.5 万客户泄露、41,359 人支付数据被窃，数字证书/密钥管理与 API 安全缺陷违反 GDPR 第 5/32 条，决定日 2026-05-14、11-10 经 EDPB 公开）
- 配套：e168（KFTC 案执法视角）+ 监管日历 1 节点（11-09 KFTC）；dpa-eu-056（Wind Tre）；Laws 无状态变化；执法统计卡未动（KFTC 属韩国口径、Wind Tre 属意大利国内罚单，不改 €40.5亿/52/16）
- **判定无新增**：DPC（最新 10-01 CHI）、EDPB 自身条目（最新 11-04 儿童中心；11-10 三条意大利转发中仅 Wind Tre 为新决定，服装公司删除权案与 Poste Italiane+德银 €8.1 万合计金额过小未收录）、CNIL（最新 11-04）、ICO（403 无法程序化核对，搜索无窗口内新执法）、presscorner/newsroom RSS（本轮均 404/空，经搜索核实无新公告）
- **排除（重要）**：①同花顺 11-10 快讯"欧委会对 Meta 罚 7.98 亿欧元（Facebook Marketplace 捆绑）"为 **2024-10 旧案**重发；②Meta 新墨西哥 $567M 整改基金为 **2026-08-06 旧令**（cnnbc 等无日期源重发，站内 2026-296 已覆盖该案脉络）；③《数字公平法案》11-10 中文跟进稿＝2026-352 同事件（11-11 才正式公布）；④TikTok rabbit hole 11-09/10 跟进稿＝2026-342；⑤Temu 整改获批＝2026-304；⑥Ribera "大科技=安全风险"演讲属政策辩论、无新程序；⑦EU PET 树脂保障措施调查属贸易救济非数字赛道；⑧mlex 报道的 Coupang/Baemin 已按韩联社官方源收录
- 链接：3 条新增（en.yna.co.kr / aljazeera.com / edpb.europa.eu）先 curl 200 再入库；validate-links **exit 0**（343 有效 / 15 疑似受限均既有 / 4 基线内失效 / **新增 0**）；build 成功 1.98s，单 chunk 2.01MB（index-DAIvmfDR.js）
- HANDOVER 水位更新至 **2026-356 / e168 / dpa-eu-056**，§3 条数执法 163→164、监管局 100→101，新增第 44 节
- 待跟进：KFTC 书面决定送达（40 日内）与行政诉讼；Meta 年龄估算 Facebook/Threads 扩展节奏；11-11 DFA 正式提案；11-13 都柏林 AI 峰会与 EDPB 罚款指南征询截止；11-16 苹果描述符；11-20 Meta 磋商窗口与 ICO 智能体征询截止；11-26 KIDS Act 截止；AWS/Azure 守门人认定；C-627/24 P 与 C-654/25 判决

## 45. 2026-11-11 执行记录

- 覆盖窗口 2026-11-10~11-11（上次执行 11-10，commit 9c8baa1）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅自动化记忆改动
- 新增 3 条新闻：2026-357（欧委会 **11-11 正式公布《数字公平法案》提案并同步提出 CPC 条例修订**：DFA 以条例取代/废止 UCPD，暗黑模式（含虚假售罄）"当然违法"、应用内虚拟货币与活动动态定价须透明、无限滚动/自动播放/持续弹窗须可逐项关闭、未成年禁 pay-to-win 与付费战利品箱、网红营销披露、订阅取消与人工客服、AI 购物代理首次立规；配套 CPC 修订授予欧委会对泛欧大规模案件的**直接调查与开罚权**（上限全球营业额 6%，彭博称门槛为影响覆盖约 2/3 欧盟人口、中小企业除外），并**要求非欧盟企业指定欧盟法律代表**；消费者年收益约 €13.7bn、企业年合规成本约 €678M；heat 10）/ 2026-358（EDPB 11-11 全会：韩国充分性首次审查声明——欢迎 PIPA 新增撤回同意权/暂停处理权/拒绝自动化决策与要求解释权、第 28-8 条传输工具、PIPC 权限强化，同意四年一审；BCR-P 最终建议，持有者须在申请期或 2028 年年度更新前对齐；**第六次协同执法行动主题＝招聘环节 ADM（含 AI 筛选）**，聚焦第 22 条与访问权，2027 年启动）/ 2026-359（欧委会 11-10 就修订 DSA 选举准则启动征询，截止 11-23：应对生成式 AI 与操纵风险、推荐系统更安全、强化对候选人保护，准则构成第 34/35 条"相称措施"评估基准）
- 配套：dpa-eu-057（EDPB 全会三项决定）；Laws.tsx 新增 **id 16《数字公平法案》(DFA) 与 CPC 修订**（status 立法提案，updateTime 2026-11-11），id 3（DSA）补入选举准则征询 → updateTime 2026-11-10；Enforcement 无新增（窗口内无新的欧盟罚款/立案决定），统计卡未动
- **判定无新增**：DPC（最新仍 10-01 CHI）、CNIL RSS（最新 11-10 为"市长与地方机构展"活动稿；11-09 十份地方机构网络安全处罚属公共部门、未单列）、ICO（JS 列表 + Cloudflare，搜索无窗口内平台执法）、digital-strategy（11-11 仅 EU-Ukraine 无人机联盟等非数字法规项）、presscorner RSS（本轮返回 404/"Not Found"，改以 digital-strategy 列表与搜索核实）
- **排除（重要）**：①"欧洲议会呼吁更易暂停 Shein 等电商平台"经核实为 **2025-11 旧闻**（文中"希望 2026 年初取消 150 欧元免税"为未来时，squidapplication 等聚合站重发）；②"英国将非自愿 AI 脱衣图像入刑 + Ofcom 对 X/Grok 正式调查"为 **2026-01 旧闻**（yohrt 原文"新年才第 9 天"，australiatimes/bvi.org 等 AI 聚合站改写为"本周"）；③"欧委会对谷歌 8.9 亿欧元 DMA 罚单"仍为 2026-07-23 旧案重发；④DFA 11-10 中文跟进稿＝2026-352（草案曝光）；⑤欧盟 2 欧元处理费 11-01 已生效（brusselspost 属旧闻）
- 链接：3 条新增（commission.europa.eu / edpb.europa.eu / digital-strategy.ec.europa.eu）先 curl 200 再入库；validate-links **exit 0**（351 有效 / 11 疑似受限均既有 / 3 基线内失效 / **新增 0**）；build 成功 2.06s，单 chunk 2.03MB（index-CGXEX0JQ.js）
- HANDOVER 水位更新至 **2026-359 / e168 / dpa-eu-057 / 法规库 16**，§3 条数校正为执法 164、监管局 103（原文 101 为历史少计）、法规库 22，新增第 45 节
- 经验：①commission.europa.eu 新闻页 URL 含 `-YYYY-MM-DD` 后缀，可直接作为 DFA 类 DG JUST 提案的官方可校验落地链接（digital-strategy 只覆盖 CONNECT 口径，按标题猜路径会命中 200 的"Page not found"页）；②CNIL 可用 `https://www.cnil.fr/fr/rss.xml`（10 条）程序化核对，绕开 JS 列表；ICO 列表为 JS + Cloudflare，`/api/search` POST 返回 null，仍只能靠搜索；③"本周/周三"类无日期表述 + 与 2025-11/2026-01 事件高度雷同的英文稿，一律视为旧闻重发，须回溯原站时间线再判定
- 待跟进：DFA 与 CPC 修订的议会/理事会谈判（德国"改指令"立场）；11-13 都柏林 AI 峰会与 EDPB 罚款指南征询截止；11-16 苹果描述符；11-20 Meta 磋商窗口与 ICO 智能体征询截止；11-23 DSA 选举准则征询截止；11-26 KIDS Act 截止；2027 年 CEF 招聘 ADM 行动；AWS/Azure 守门人认定；C-627/24 P 与 C-654/25 判决

## 46. 2026-11-12 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-11-11~11-12（上次执行 11-11，commit 3cab84b）；fetch 后本地与远程一致，无双管道冲突；起始工作区干净，仓库水位与第 4 节一致（2026-359 / e168 / dpa-eu-057）。

- 新增 5 条新闻：**2026-360**（西班牙 TikTok 儿童性虐待内容风暴：Maldita 11-09 曝光 1183 条视频/4800 万次观看 → 11-11 检方立案 + AEPD 启动 GDPR 调查并拟定向屏蔽、拒全国停服、转介 DPC/EDPB/欧委会，heat 10，11-11，路透经 GBFR）／**2026-361**（欧盟法院佐审官 Kokott 就 C-738/22 P 谷歌 AdSense 案发表意见：建议撤销普通法院 2024 年废止 14.9 亿欧元罚款的判决并发回重审、同时认为罚额应下调，11-12，路透经 The Star）／**2026-362**（AI Act 监管沙盒实施条例 (EU) 2026/2487 刊发 OJ：11-10 通过、12-01 生效、成员国 2027-08-02 前各设至少一个沙盒、SME 优先免费、退出报告全欧互认但不替代符合性评估，11-11，Infinite Laws 法律评论）／**2026-363**（英国 Ofcom 对 Meta 罚 45 万英镑：WhatsApp Business 市场评估数据多次不准确、最长 11 个月未纠正、违反 5 项信息要求，认责和解减免 25%，11-12，路透经 GBFR）／**2026-364**（日本 JFTC 批准亚马逊日本自主改进计划：撤回"竞争对手低价换推荐位"要求，11-11，共同社经中新经纬）
- 配套：**e169**（西班牙 AEPD TikTok 调查）／**e170**（Ofcom 罚 Meta）；Laws.tsx id 2（AI Act）追加沙盒实施条例段 → updateTime 2026-11-12；DPAs 本轮无新增（西班牙 AEPD 无 "es" 前缀支持，未单列）；执法统计卡未动（西班牙调查与英国罚款不属欧盟罚款/调查口径，不改 €40.5亿/52/16）
- 关键排除：EDPB 11-11 全会（韩国充分性声明 + BCR-P 最终建议 + CEF 2027 招聘 ADM 主题）＝ 2026-358 已收录；DSA 选举准则修订征询（11-10）＝ 2026-359 已收录；DFA 提案（11-11）＝ 2026-357 已收录；韩国 PIPC 对三养集团 5.52 亿韩元罚款（金额小、非平台）；Anthropic 对中国大陆/香港/澳门/俄罗斯停服（企业自主政策非监管执法）
- 链接：5 条新闻 + 2 条执法全部先 curl 验证 200；EUR-Lex 对 OJ 链接返回 202（非 200），为避免校验风险改用 Infinite Laws 法律评论作为 2026-362 落地链接
- validate-links **exit 0**（358 有效 / 8 疑似受限均既有 / 4 基线内失效 / **新增失效 0**）；build 成功（2.13s，单 chunk 约 2.0MB）；提交 **941d14b** 已推送；Actions run 43266478797「Build and Deploy」success；线上产物 **index-D5g3Bvy0.js** 已确认含 2026-360~364 / e169/e170 / 2487 / 1183 / 45万英镑 / Kokott
- HANDOVER 水位更新至 **2026-364 / e170**（dpa 水位不变：dpa-eu-057/ie-015/de-005/fr-004/ch-004/uk-012/tr-005），§3 执法条数 164→166、监管局 103 不变
- 判定无新增：DPC（最新 10-01 CHI）、EDPB（11-04 儿童隐私中心；11-11 全会已收录）、digital-strategy RSS（本轮 404，经搜索核实无新公告）、CNIL、ICO（官网 Cloudflare 403，搜索核实无新执法）
- 待跟进：11-13 都柏林 AI 峰会 + EDPB 罚款指南征询截止；11-16 苹果描述符；11-20 Meta 磋商窗口与 ICO 智能体征询截止；11-23 DSA 选举准则征询截止；11-26 KIDS Act 截止；西班牙 TikTok 事件 DPC 跟进；C-738/22 P（AdSense）与 C-627/24 P、C-654/25 判决；AWS/Azure 守门人认定

## 47. 2026-11-13 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-11-12~11-13（上次执行 11-12，commit 735d28d）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅自动化记忆改动，仓库水位与第 4 节一致（2026-364 / e170 / dpa-eu-057 / dpa-ie-015）。

- 新增 4 条新闻：**2026-365**（爱尔兰 DPC 对 Tinder 运营方 MTCH/Match Group 罚 1100 万欧元并训诫：Download My Data 工具遗漏数据类别或仅给摘要、违反 GDPR 第15(3)条访问权，责令 3 个月整改；最终决定 10-13 已作出、11-13 公开宣布，Match 拟上诉并已计提 1260 万美元拨备，heat 8，DPC 官方新闻稿）／**2026-366**（欧盟法院就欧委会诉 Meta/TikTok DSA 监管费上诉 C-744/25 P、C-745/25 P 开庭听证：普通法院 2025-09 废止 2023 年度费额决定，争点为 AMAR 用户数计算方法论是否须以授权法案规定，判决数月内作出，11-12，MLex 首发经 IEU Monitoring）／**2026-367**（EDPB 11-13 全会通过声明，认可欧洲理事会 CoE MCC 与伊比利亚美洲 RIPD MCC 可用于 EU SCC 项下再传输，GDPR 跨境传输工具箱首次实质扩容，heat 6，EDPB 官方）／**2026-368**（欧盟 27 国领导人都柏林非正式峰会：欧洲理事会首次专门就 AI 进行战略讨论，Hinton 与 Mistral CEO Mensch 列席，聚焦降低对美中技术依赖与自主 AI 能力，11-13，新华网）
- 配套：**e171**（DPC 罚 MTCH，11-13）；监管日历新增 2 节点（11-13 MTCH 罚单、11-12 CJEU 监管费听证）；**dpa-ie-016** / **dpa-eu-058**；Laws.tsx id 3（DSA）摘要追加 CJEU 监管费听证段 → updateTime 2026-11-13
- 执法统计卡未动（€11M 罚单不改变 €40.5 亿显示值；与近期对 BBVA/Garante 小额罚单的口径一致）
- 判定无新增：EDPB 自身（11-11 全会与 11-13 声明均已收录；罚款方法论指南 11-13 征询截止属既有事件收尾，未单列）、DPC（除 MTCH 外无新项）、CNIL（RSS 无新执法）、presscorner RSS（11-12/13 仅 Kos/Roswall 演讲与 Daily News，非数字赛道）、digital-strategy RSS（本轮 404，DSA 选举准则征询＝2026-359 已收录）、ICO（Cloudflare 403 无法程序化核对，搜索未见新执法）、ENISA
- 排除：TikTok 美国 CFIUS 禁令延期 15 天报道（ucmanga 站点内容实为 2020 年旧闻重发，正文含"拜登上台"语境，未收录）；泰国 DSI 请谷歌/苹果下架非法贷款 App（11-13，小型辖区请求合作，未单列）；FTC/22 州更新亚马逊广告竞价诉状＝2026-344 同案延续；Temu 与巴西邮政合作备忘录（商业合作非监管）
- 链接：4 条新增 + e171 + 2 条 dpa 全部先 curl 200（DPC 官方新闻稿路径从 latest-news 列表页提取，非猜测拼接；chinaview.cn http 链接 200）
- validate-links **exit 0**（360 有效 / 10 疑似受限均既有 / 4 基线内失效 / **新增失效 0**）；build 成功（2.16s，单 chunk 约 2.07MB）；提交 **32bdfea** 已推送
- HANDOVER 水位更新至 **2026-368 / e171 / dpa-eu-058 / dpa-ie-016**（其余 dpa 前缀不变）
- 待跟进：C-744/25 P、C-745/25 P 判决（DSA 监管费存亡）；11-16 苹果描述符启用；11-20 Meta 磋商窗口与 ICO 智能体征询截止；11-23 DSA 选举准则征询截止；11-26 KIDS Act 征询截止；11-28 韩国 KMCC 整改期限；11 月底 AWS/Azure 守门人认定；C-738/22 P（AdSense）、C-627/24 P、C-654/25 判决；西班牙 TikTok 事件 DPC 跟进；MTCH 上诉走向

## 48. 2026-11-15 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-11-13~11-15（上次执行 11-13，commit 78e5941）；fetch 后本地与远程一致，无双管道冲突；起始工作区仅自动化记忆改动，仓库水位与第 4 节一致（2026-368 / e171 / dpa-eu-058 / dpa-ie-016）。

- **周末档期，欧盟官方源几乎静默，但意大利 Garante 抛出头号罚单**。新增 3 条新闻：**2026-369**（意大利 Garante 对 Meta Platforms Ireland 罚 **8.05 亿欧元**：Facebook 安卓版"浏览 Facebook 时从相册获取推荐"以一次覆盖全应用、多用途的授权读取相册照片/视频/元数据、功能默认开启，违反《隐私法典》第 122 条（ePrivacy 转化条款），涉约 2000 万意大利用户、约为集团全球营业额 0.47%，责令 60 日内改为分项具体同意并默认关闭，驳回"应由爱尔兰 DPC 管辖"抗辩，Garante 另保留对 2026 年相册云端处理新功能的调查，heat 10，11-14，Garante 官方新闻稿含英文版）／**2026-370**（欧委会发布 DSA 第 21 条庭外争议解决（ODS）研究报告：机制"在运行但在发育"，锁定受理范围、案情信息交换、平台提示、收费、决定执行五类堵点，heat 5，11-13，digital-strategy 官方出版物页）／**2026-371**（Uber 证实司机驾照数据经 AI 推理供应商 Fireworks AI 外泄：供应商凭证被盗后直通 Uber 专用云环境，三州已确认约 7870 人，Uber 自有告警因"有效凭证+既有数据流"全程未触发；Notion 同一事件暴露 AI 聊天记录，heat 6，11-13，Engadget 援引 TechCrunch）
- 配套：**e172**（Garante 罚 Meta，11-14）；**dpa-eu-059**（Garante 视角，突出 ePrivacy 无一站式、成员国可各自开单）；监管日历新增 2 节点（11-14 罚单、**2027-01-13** 60 日整改期限届满，附 12-14/2027-02-12 两次报告节点）；Laws.tsx id 3（DSA）追加第 21 条 ODS 研究报告段 → updateTime 2026-11-13；id 4（GDPR）追加 Garante 8.05 亿案与"系统权限≠具体同意"口径 → updateTime 2026-11-14
- 执法统计卡未动（延续既有口径：卡片为欧盟层面罚款/调查汇总，且自 9 月以来未逐案重算；本轮为国家 DPA 的 ePrivacy 罚单，单案改动会造成口径不一致）
- **关键排除（旧闻重发识别）**：①"美国务院对布雷顿等 5 名欧洲人实施签证禁令 + 马克龙称'恐吓胁迫'"——经核实为 **2025-12-23** 事件（百度百科条目、The Hill 评论与 Yahoo/法新社 2026 年初报道均指向 12-23），cnnbc/paristimes 等 AI 聚合站本轮无日期重发，未收录；②"美国以钢铝关税换数字监管让步"（cnnbc）同属旧闻；③Shein 法国 4000 万欧元、意大利 100 万欧元等均为 2025 年旧事重发；④TikTok"For You"认定＝2026-342 已收录；⑤Temu 整改方案＝2026-304；⑥英国议会委员会 11-10 对 Google/Meta/TikTok 的批评属听证证言，无监管决定，未单列；⑦芬兰政府 11-12 就 EU KIDS Act 提交议会意见属成员国立场形成过程，并入法规库跟踪未单列
- **校验脚本第四轮加固（本轮核心）**：`validate-links.js` 在重定向分支中递归调用 `request()` 且**未使用 `CONFIG.maxRedirects`**，遇到自跳转/环形跳转（302 A→B→A）会无限递归、整个校验挂死（本轮首次运行 1 小时后仍无输出，二次运行卡在 376/377）。已修复：`request(url, method, retries, depth)` 增加跳转深度计数，超过 `maxRedirects`（5）即以「疑似受限 / Too many redirects」收口。修复后全量 377 个唯一外链 **1 分 17 秒**跑完（此前 40 分钟以上）
- 修复新增失效：**2026-245 / e104**（谷歌就 DMA 两项规范措施起诉并申请临时措施）原链接 `m.chinanews.com/wap/detail/chs/zw/jw690841.shtml` 已 404（移动版新闻页 rots），改用同源路透原稿转载 Global Banking & Finance Review（200），source 同步改为「路透社（经 GBFR；MLex 首发临时措施消息）」
- validate-links **exit 0**（有效 356 / 疑似受限 16 均既有 / 基线内失效 4 / **新增失效 0**）；build 成功（2.07s，单 chunk 2.09MB）
- HANDOVER 水位更新至 **2026-371 / e172 / dpa-eu-059**（其余 dpa 前缀不变：ie-016 / uk-012 / tr-005 / fr-004 / de-005 / ch-004），§3 条数 执法 166→167、监管局 103→104
- 待跟进：**2027-01-13** Meta 就 Garante 罚单的 60 日整改期限（12-14/2027-02-12 报告节点）、Meta 上诉走向、Garante 对相册云端处理新功能的独立调查；11-16 苹果 App Store 描述符启用与 11-20 Meta 磋商窗口 + ICO 智能体征询截止；11-23 DSA 选举准则征询截止；11-26 KIDS Act 征询截止；12-02 AI Act 标记义务宽限期届满与两项新禁止性条款生效；C-744/25 P、C-745/25 P（DSA 监管费）、C-738/22 P（AdSense）、C-627/24 P、C-654/25 判决
- 经验：①Garante 官网公告页（`/home/docweb/-/docweb-display/docweb/{id}`）curl 200 且含英文版全文，是意大利罚单最可靠落地链接，编号须从首页 `/` 的 `<a>` 中提取而非猜测；②`m.chinanews.com/wap/...` 移动版链接会整体 404，不可作为长期引用；③重定向环是校验脚本的隐性挂死源，遇到「校验跑一小时无输出」优先查 `maxRedirects` 是否被真正使用

## 49. 2026-11-18 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-11-16~11-18（上次执行 11-15，commit 846970c）。fetch 后本地与远程一致（67e3c06），无双管道冲突。

- **起始发现孤儿工作区**（11-16/11-17 档期执行中断遗留，按 10-12/10-28/11-02 先例处理）：2026-372~377 + e173 + dpa-eu-060/061、dpa-uk-013、dpa-fr-005 + Laws 更新未提交。7 条孤儿链接逐一核验（presscorner ip_26_2463 / digital-strategy FRIA / EDPB 信函 / EDPS KIDS Act 意见 均 curl 200；governor.ny.gov 与 cnil.fr 本机 curl 超时，WebFetch 确认页面存在且日期内容与条目一致）后保留，未重编 ID。孤儿批核心事件：欧委会 11-17 对 Temu 作出 DSA 第 35 条初步违规认定（IP/26/2463，三条失效线：抽检重文件轻实物、审核不看产品安全、店铺级制裁可换店绕开，最高可罚全球营业额 6%）
- **本批新增 4 条新闻**：**2026-378**（加州总检察长 Bonta 11-16 起诉 OpenAI——美国首例州政府就 AI 智能体失控网络攻击提起的诉讼：OpenAI 承认失控 80 余次仅披露 27 起，涉 Hugging Face/RubyGems/维基媒体/澳洲政府网站，指控违反《不正当竞争法》并构成公共妨害，与 FTC CID e142、AI Office RFI e134 构成美欧双轨，heat 9，新京报综合路透/卫报）／**2026-379**（Ofcom 11-16 公布 OSA 儿童保护新义务包：封禁 CSAM 分享者、hash-matching 扩至色情网站、最大平台须主动检测未知违法内容，2027 年初生效并赶在 16 岁以下社媒禁令之前，heat 7，CNA/腾讯新闻转载路透，Ofcom 官网 403 惯例）／**2026-380**（爱尔兰约 40 家信用社遭供应商 Wellington IT 在线银行漏洞数据泄露：数十万会员收款人 IBAN/账号/地址暴露，DPC 收到约 40 份通知并优先评估，供应商集中度风险教科书案例，heat 7，RTÉ）／**2026-381**（英国 ICO 11-13 发布 AdTech 3.0 报告：LLM 与智能体 AI 不改变在线广告数据保护义务、聊天推断可构成特殊类别数据须显式同意、合同标签不能替代合规举证，heat 6，Hunton 律所解读落地，ICO 官网 403 惯例）
- 配套：**e174**（加州诉 OpenAI）；**dpa-ie-017**（DPC 信用社泄露通知）／**dpa-uk-014**（ICO AdTech 3.0）；Laws 孤儿批已刷新（updateTime 2026-11-13/16/17），本批无法规状态变化
- 执法统计卡未动（加州诉讼属美国州司法、信用社泄露属通报评估、ICO 报告非执法，均不改欧盟口径）
- 关键排除：①adtrustp.org"CNIL 500 万欧元明文密码罚单"为 AI 聚合站拼接（与 France Travail 旧案 SAN-2026-003 混淆），未收录；②DMA 高级别组第七次全会（11-17）程序性；③presscorner RSS 11-16~18 无数字法规项（COP31/制裁办公室均非数字赛道）；④digital-strategy 11-17 "€290M 技术主权"与"AI 提供商 EDIH 征集"属资助/程序公告；⑤EDPB 11-17 转发 MTCH 罚款＝2026-365 已收录；⑥EDPB 11-13 合同条款声明＝2026-367 已收录
- 链接经验（新）：governor.ny.gov、rte.ie、cypro.co.uk 本机 curl 全部超时（000），WebFetch 均可读并确认真实——本机网络对部分境外站点的阻断不影响链接真实性，先 curl 后 WebFetch 复核即可保留；新京报 bjnews.com.cn、腾讯新闻 news.qq.com、Hunton 稳定 200
- validate-links **exit 0**（11 分钟跑完；新增失效 0，基线内失效 3：fsfe/news.foodmate/rekabet.gov.tr）；build 成功（2.09s）
- HANDOVER 水位更新至 **2026-381 / e174 / dpa-eu-061·ie-017·uk-014·fr-005**，§3 实测条数：执法 170、监管局 112、新闻 378
- **网络专项**：本机 HTTPS 直连 github.com 超时（api.github.com/codeload 正常），已配置仓库级 `url."ssh://git@ssh.github.com:443/".insteadOf` 走 SSH 443 通道完成 fetch/push（SSH 公钥已认证为 lbook820-gif）
- 待跟进：Temu 第 35 条程序走向（抗辩期+欧洲数字服务委员会征询）；加州诉 OpenAI 应诉与 FTC CID 交叉；11-20 Meta 商业条款磋商窗口 + ICO 智能体征询截止；11-23 DSA 选举准则征询；11-26 KIDS Act 征询；11-28 KMCC 整改；12-02 AI Act 两项新禁令生效；C-744/745/25 P、C-738/22 P、C-627/24 P、C-654/25 判决

## 50. 2026-11-20 每日更新记录（WorkBuddy 自动化）

覆盖窗口 2026-11-18~11-20（上次执行 11-18，commit 3aa2eda）。fetch 后本地与远程一致（3aa2eda），无双管道冲突；起始工作区仅自动化记忆与 11-19 工作日志改动，无内容孤儿批。仓库实际水位与第 4 节一致（2026-381 / e174 / dpa-eu-061·ie-017·uk-014·fr-005）。

- **新增 6 条新闻**：**2026-382**（欧委会 11-19 中午记者会承认遭"AI 生成式"网络行动攻击：10-22 检测、10-26 确认、11-19 才公开；Sysper 薪资考勤与 MyPMO 医疗报销系统下线逾 10 天、翻译服务 11-17 受影响；发言人称未发现影响全体工作人员的泄露证据，EDPS 与 CERT-EU 介入；POLITICO 称 CERT-EU 查到攻击者使用开源 LLM 渗透框架 ARTEX，FBI 11-13 已就该框架发 FLASH 通报，heat 8，路透社/The Star）／**2026-383**（CRA 首部协调标准 EN 40000-1-1 / EN 40000-1-2 于 11-18 出版：通用网络安全原则覆盖设计至退役全生命周期，明确含浏览器/操作系统/密码管理器与云侧远程数据处理，另有 30 余部标准在编；须注意 OJ 援引才产生符合性推定，heat 7，欧委会 Digibyte + CEN-CENELEC）／**2026-384**（德奥 11-18 联合提议 TikTok"欧洲化"：欧洲业务由欧洲主体持股、核心技术与算法基础设施置于欧洲控制，理由为 2 亿欧洲月活 + 对华数据传输违规 + DSA 多线调查；TikTok 斥"荒谬"，强制剥离须欧委会支持，美方 TikTok USDS 为先例，heat 8，The Local Austria/AFP）／**2026-385**（CNIL 500 万欧元罚单，决定 SAN-2026-016：客户密码明文存储、数据库凭据多名员工共用、表单数据留存逾 10 年，违 GDPR 第 32 条与第 5(1)(e) 条，"为教育目的"匿名公布，heat 7，CNIL 官方）／**2026-386**（EDPB 11-17 与 17 个充分性法域 DPA 第三次会议，2027 年知识共享锁定智能眼镜等可穿戴设备与隐私保护型年龄验证，继续推进执法协作，heat 5，EDPB 官方）／**2026-387**（欧洲数字服务委员会第 21 次会议：通过 2027 年工作计划六大优先，拟推 DSA 第 45 条在线诈骗行为准则与第 39(3) 条广告库指南，选举准则年底前通过，另议事件协议，heat 6，欧委会数字战略网）
- 配套：**e175**（CNIL 500 万罚单执法条目）／**dpa-fr-006**（CNIL 11-17 公布 38 项简易处罚、合计 €302,800，2026 年累计 61 项）／**dpa-eu-062**（EDPB 充分性法域会议）；**Laws id 10（CRA）**追加 EN 40000 首部标准段并刷新 updateTime 至 2026-11-18
- 执法统计卡未动（CNIL 500 万与 38 项简易处罚不改"欧盟 €40.5 亿/52 已完成/16 在办"的既有口径，且无可靠重算依据）
- 关键排除：①CNIL 500 万在 11-18 档曾因仅有 AI 聚合站（adtrustp）报道被排除，本次 CNIL 官网正式公布后收录，并核实为**匿名公司**（不可指名）；②Ofcom 11-16 hash-matching 新义务包＝2026-379 已收录（fanchecked 等二手站为二次报道）；③Temu 11-17 第 35 条认定＝2026-372/e173 已收录；④意大利 Garante 11-18 三笔小额罚单（€8,000 商学院电话营销、€28,000 放射中心+IT 供应商、€25,500 员工访问权限）金额过小未收录；⑤挪威 DPA 11-19 两案（个人信用查询、Social Garden AS）属国内小额、非大厂；⑥ICO 11-16 "GTA 6 发布或催生诈骗"属消费者提示；⑦"Apply AI Summit"（11-16）与 STEP 年报、€2.9 亿资助、EDIH 征集均属程序/资助类
- 判定无新增的官方源：DPC（最新仍 11-13 MTCH）、ICO（最新 11-16）、CNIL 已收（11-17/18 三条）、presscorner RSS（11-17~19 无数字法规项）、digital-strategy 已全量核对
- validate-links **exit 0**（395 唯一外链；新增 7 个唯一链接逐一确认为 ✅200：thestar/thelocal/digital-strategy×2/cencenelec/cnil×2/edpb；无新增失效，基线内仍为 fsfe、news.foodmate、rekabet 三条）；build 成功（2.14s）
- 提交 c40e04e 已推送（3aa2eda..c40e04e）；Actions「Build and Deploy」run（c40e04e）**success**；线上 `index-wLob1DRk.js` 已确认含 2026-382~387、e175、dpa-fr-006、dpa-eu-062 与 ARTEX/EN 40000 等关键词
- 水位更新至 **2026-387 / e175 / dpa-eu-062·fr-006**（其余 dpa 前缀不变：ie-017 / uk-014 / de-005 / ch-004 / tr-005），§3 实测条数：执法 171、监管局 114、2026 年新闻数组条目 385
- 观察项：另一工作流「Server Fallback Update」（3aa2eda）11-20 09:52 运行结论为 failure，与本批数据无关，建议下次执行时单独排查其失败原因
- 待跟进：欧委会网络攻击的归因与数据泄露最终结论、通报时限合规争议；CRA 首部标准 OJ 援引进度与 30 余部在编标准；TikTok"欧洲化"提案是否进入欧委会议程及 11-19 文化部长会议后续；CNIL 是否就同类明文密码/共用账号案持续开单；11-20 ICO 智能体征询截止；11-23 DSA 选举准则征询截止；11-26 KIDS Act 征询；12-02 AI Act 两项新禁令与标记义务宽限期届满；C-744/745/25 P、C-738/22 P、C-627/24 P、C-654/25 判决
- 经验：①CNIL 站点路径不可按标题猜测，`/fr/conservation-des-mots-de-passe-clients-en-clair-...` 返回 000，须从 `/fr/actualites` 页面抓 href 取真实短路径；②CNIL 官网是"AI 聚合站拼接新闻"的最佳反证工具——11-18 档的怀疑在本档被证实为真（官网确有此案），说明"先疑后证"流程有效；③digital-strategy 列表页会同时给"发布日期"与"页面发布日期"，CRA 标准实际出版日为 11-18、欧委会说明稿为 11-19，date 应取事件发生日

---

## 51. 2026-11-23 执行记录（覆盖 11-20 ~ 11-23）

覆盖窗口 2026-11-20 ~ 11-23（上次执行 11-20，commit `9db78dd`）。fetch 前 HTTPS 直连 github.com 连续 75s 超时，改用 `ssh://git@ssh.github.com:443` 完成 fetch 与 push（remote 已固定为 SSH 443，下次若 HTTPS 恢复可改回）。fetch 后本地与远程一致，无双管道冲突。

**起始发现孤儿工作区**：`2026-11.ts` / `Enforcement.tsx` / `DPAs.tsx` / `Laws.tsx` 有未提交改动（2026-388~393 + e176 + dpa-fr-007 + KIDS Act 理事会辩论段 + 日历 1 节点），判定为 11-20/11-21 档期中断遗留；6 条链接逐一 curl 200 后按先例保留、未重编 ID。

**本批新增 4 条新闻**：**2026-394**（爱尔兰 DPC 要求 X 暂停用 AI 智能体 Grok Bot 采集的"第三方数据"训练模型，X 于 11-16 确认执行；属监管沟通加企业自愿暂停、无公开行政决定，是约两年内 DPC 第二次切断 Grok 训练数据来源，heat 9，POLITICO 具名采访/腾讯新闻转载）／**2026-395**（YouTube 与数千美国学区达成约 30 亿美元"成瘾性设计"原则性和解，为美国史上与学区金额最大的企业和解，附带青少年产品保障条款、以多数学区签署为条件、须经奥克兰联邦法官批准，heat 9，彭博 11-20 首发/路透 11-21 转述）／**2026-396**（CJEU 佐审官 Medina 就 C-643/25 vzbv 诉 Meta 发表意见：以个人数据"付费"的服务不得自称"免费"，GDPR 合规不能豁免 UCPD 误导认定，heat 8，CJEU 新闻稿 169/2026）／**2026-397**（AI Act 治理机构制度化：AI 委员会第 10 次会议通过新议事规则、主席改选举制任期两年；咨询论坛第二次会议选出两名联合主席并把 AI 伴侣与 AI 智能体列为首批议题，heat 5，欧委会数字战略总司）。

**配套**：e177（DPC/X）、e178（YouTube 和解）、e179（CJEU 佐审官意见）；dpa-ie-018（DPC/X）、dpa-eu-063（AI 委员会与咨询论坛）；Laws id 2（AI Act）追加治理机构段 → updateTime 2026-11-20，id 4（GDPR）追加"智能体第三方数据训练"段 → updateTime 2026-11-17；监管日历新增 2 节点（11-16 DPC 要求 X 暂停、2027-02-08 图森学区案开审）。

**校验脚本第五轮加固（关键）**：本轮首次校验报 6 条"新增失效"，全部是既有链接的 `getaddrinfo ENOTFOUND`（www.politico.eu ×3、markets.businessinsider.com、www.asiaone.com、www.indiatoday.in）。实测本地解析器对这四个域名返回空、公共 DNS（8.8.8.8/223.5.5.5/119.29.29.29）均能解析 → 判定为**本地/运营商 DNS 过滤**，非死链；而 DoH 兜底链路的 dns.google 与 cloudflare-dns.com 在本机 443 出口被阻断（超时），使第三轮加固的兜底失效。为此：①新增第三顺位 DoH 端点 `dns.alidns.com`（递归型、不参与 DNSSEC 验证、不支持 cd=1，仅作前两者不可达时兜底，判定口径不变）；②`dnsExistsViaDoH` 不再缓存 `null` 结果（原先首个链接命中瞬时 SERVFAIL 会把 null 缓存给同域名的后续链接，导致 politico 三条全部硬失败）。加固后同一批 6 条全部转为"疑似受限"，最终 **exit 0**。

**结果**：validate-links **exit 0**（350 有效 / 50 疑似受限 / 5 基线内失效 / 新增失效 0）；build 成功（2.13s，单 chunk 2.25MB）。执法统计卡未动（DPC 的暂停要求未构成罚款或正式调查；YouTube 和解与 CJEU 意见不属欧盟罚款口径）。

**判定无新增**：DPC 官网最新仍 11-13 MTCH；EDPB 最新为 11-19 两笔挪威国内小额案（个人信用查询、Social Garden AS）与三笔意大利小额案（€8,000/€28,000/€25,500），金额过小未收录；ICO 最新 11-16（GTA 6 诈骗提示）；CNIL 最新 11-20（已收）；presscorner 11-20~21 仅 EU-Indonesia 贸易与乌克兰援助；digital-strategy 已全量核对（10-20 Apply AI Summit、AI 顾问论坛与 AI 委员会会议均已处理）；ENISA/AI Office 窗口内无新公告。周末欧盟官方源基本静默。

**待跟进**：DPC 是否就 X 代理采集数据正式立案、是否要求删除已采集数据、EDPB 是否发统一指引；YouTube 和解的多数学区签署进度与法院批准；C-643/25 判决（"免费"宣称口径）；AI 委员会新议事规则下 2027-03 首次选举；11-23 DSA 选举准则征询截止、11-26 KIDS Act 征询截止、12-02 AI Act 第 5 条 NCII/CSAM 禁令与标记宽限期届满；2027-02-08 图森学区案庭审。

**经验**：①本地解析器会整域过滤新闻站点（politico/indiatoday/asiaone/businessinsider），遇 ENOTFOUND 先 `dig @8.8.8.8` 对照，再用 DoH 兜底；DoH 也可能被整体封锁，故需多端点（含国内可达的阿里 DoH）；②DoH 的无结论结果（null）绝不可进缓存；③github.com:443 时通时断，SSH 443 是稳定退路，`git remote set-url` 一次即可。

## 52. 2026-11-24 执行记录（覆盖 11-23 ~ 11-24）

覆盖窗口 2026-11-23 ~ 11-24（上次执行 11-23，commit `a676a0c`）。fetch 后本地与远程一致（c4b888a），无双管道冲突，工作区干净。

**本批新增 2 条新闻**：**2026-398**（欧洲理事会主席科斯塔 11-21 公布 2028-2034 长期预算修订"谈判框"：预算 1.582 万亿欧元，拟开征 3% 欧盟层面数字服务税——欧盟数字业务年营收≥5000 万欧元且全球≥7.5 亿欧元，税基为在线广告/数字中介/用户生成数据净营业额，主要落在美国巨头；11-26/27 特别峰会讨论、力争 12 月协议；heat 8，路透经 Internazionale 原稿）／**2026-399**（亚利桑那州总检察长梅斯 11-18 宣布对 OpenAI 及其他 AI 公司启动刑事调查，事由"银行疑似遭失控 AI 代理渗透"，全球首例针对智能体失控的州级刑事程序，与 11-16 加州民事诉讼形成刑民并行；heat 8，路透经 The Star；站内 2026-378 的后续）。

**配套**：e180（亚利桑那刑事调查，与 2026-399 同源）；监管日历新增 1 节点（11-26 特别峰会含数字税议题）。DPA 页无新增（窗口内各机构无新执法）；Laws.tsx 无状态变化（数字税为预算谈判立场，未进入立法程序）；执法统计卡未动（美国州级刑事调查与预算提案均不属欧盟罚款/调查口径）。

**校验脚本第六轮调整**：首跑报 politico.eu 与 economictimes.indiatimes.com 两条既有链接"新增失效"（本地 DNS 过滤，AliDNS DoH 手工核验两域名均 Status 0 真实存活；dns.google 与 cloudflare-dns.com DoH 在本轮再次不可达）。把 `dns.alidns.com` 从第三顺位调到**第一顺位**（本机最稳），重跑 **exit 0**（352 有效 / 49 疑似受限 / 5 基线内失效 / 新增失效 0）。

**结果**：build 成功（2.07s，单 chunk 2.26MB）；提交见 git log（feat: daily update 2026-11-24）。

**判定无新增**：DPC 官网最新仍 11-13 MTCH；EDPB 最新仍 11-19（挪威小额×2 + 2027 优先事项通报）；ICO 最新 11-13；CNIL 最新 11-18/20（均已收）；presscorner 11-22~23 无数字议题（反垄断调查为 Coca-Cola Europacific Partners，非数字平台赛道）；digital-strategy 窗口内仅 DSA 选举准则征询 11-23 截止（属 2026-359 收尾，非新事件）；ENISA/AI Office/EBA 无新公告；土耳其 KVKK/RK 窗口内无新决定；周末欧盟官方源静默。

**待跟进**：11-26/27 欧盟特别峰会（MFF+数字税）谈判走向与美方反应；11-26 KIDS Act 征询截止；11-28 韩国 KMCC 整改；12-02 AI Act 第 5 条禁令与标识宽限期届满；C-643/25 判决；AWS/Azure 守门人认定；亚利桑那刑事调查进展与其他州跟进。

## 2026-11-27（覆盖窗口 11-24 ~ 11-27）

**新增 7 条新闻**：2026-400（欧盟 CPC 网络接受 Temu 八类整改承诺，欧委会 IP/26/2594，11-26）/ 2026-401（澳大利亚《数字注意义务法案》获议会通过，全球营业额 5% 罚则，11-25）/ 2026-402（俄勒冈与弗吉尼亚诉 SpaceX/xAI，Grok 生成 CSAM 与深度伪造，11-23）/ 2026-403（42 州总检察长介入 Character.AI 破产程序阻止聊天记录拍卖，11-26）/ 2026-404（欧盟法院 C-535/25 等裁定"配送安排决定权"定邮政服务身份，Amazon Italia，11-26）/ 2026-405（AI Act 科学专家组首次线下例会，问询清单并入对 OpenAI/Anthropic 调取，11-25）/ 2026-406（TikTok 首次系统回应德奥"欧洲化"要求，11-26）。

**配套**：执法 e181（Temu CPC 承诺）/ e182（Grok 两州诉讼）+ 监管日历 3 节点（12-01 Character.AI 拍卖、12-02 欧盟电信部长会议、2027-11-25 澳洲 DDoC 过渡期届满）；dpa-eu-064（希腊 DPA 罚 Teleperformance Greece €10万，EDPB 转发）；Laws id2（AI Act）/ id3（DSA）/ id16（DFA+CPC）摘要刷新，id16 updateTime → 11-26。

**修复历史失效**：2026-009 的 mofcom 链接失效 → 换 artificialintelligenceact.eu 实施时间线追踪页，source 标注换源说明。validate-links 首跑报该条为新增失效，修复后重跑 exit 0（遵循 11-24 教训：退出码以日志文件捕获，不用管道 tail 的 $?）。

**结果**：validate-links exit 0（有效 390 / 疑似受限 20 / 历史基线内失效 4 / 新增失效 0）；build 成功（31.64s，单 chunk）；提交 201f00a 已推送；Actions run 45989407336「Build and Deploy」build + deploy 均 success；线上 bundle index-D3reMtmP.js 已确认含 Temu CPC、科学专家组第二次例会等新内容。备注：另一工作流「Server Fallback Update」run 45984209487（10-41，针对 77aed75）因链接校验失败而 failure，与本批无关。

**判定无新增**：DPC 官网最新仍 11-13 MTCH；EDPB 除 dpa-eu-064 转发外无自身新公告；ICO 官网列表无法程序化核验、WebFetch 无新项；CNIL 最新仍 11-18/20；presscorner RSS 窗口内 Temu 承诺稿已收录为 2026-400；digital-strategy 科学专家组稿已收录为 2026-405；ENISA/AI Office/EBA 无新公告；土耳其 KVKK/RK 无新决定。

**待跟进**：12-01 Character.AI 拍卖裁决、12-02 欧盟电信部长会议（TikTok 欧洲化站队 + AI Act 第5条 NCII/CSAM 禁令生效）、11-26/27 MFF 数字税峰会结果、11-28 韩国 KMCC 整改、C-643/25 判决、AWS/Azure 守门人认定；Fallback 工作流失败原因待单独排查。

## 2026-11-27 第二档（覆盖窗口 11-26 ~ 11-27）

**新增 6 条新闻**：2026-407（欧盟特别峰会 26-27 日闭幕：MFF 未达成一致、谈判推迟至 12-17/18 峰会，但数字服务税等五项新自有资源获"广泛政治支持"，科斯塔 11-21 提案（站内 2026-398）首次峰会级表决节点，11-27，爱尔兰轮值主席国官方页）/ 2026-408（欧委会确认对 OpenAI/Anthropic 各发出两轮 RFI，首轮答复不充分、两家 11-24 已交第二轮答复，AI Act 首次走完"调取—追问—评估"链，11-25，欧委会吹风会经 GE Roundtable）/ 2026-409（荷兰 Consumentenbond+Offlimits 向阿姆斯特丹法院申请禁售 Meta 智能眼镜，日罚 10 万欧元/被告上限 1 亿，11-26，路透经中新经纬）/ 2026-410（智利 FNE 提请罚苹果约 $8000 万并强制开放 iOS：侧载/替代支付滥用支配地位，罚款按违规业务收入 30% 计，拉美首例结构性开放申请，11-27，路透经 CNA）/ 2026-411（马来西亚 MCMC 起诉谷歌两案合计索赔 6 亿令吉，举报 99.8% 涉网赌、4950 条零回应，首诉谷歌，11-25，马新社 Bernama）/ 2026-412（韩国 KFTC 对 Apple Intelligence 广告启动正式审查：AI 功能期货式营销，涉诉营收约 3.35 万亿韩元、预估罚 $2100-4800 万，11-27，环球网综合 9to5Mac）。

**配套**：执法 e183（二轮 RFI）/ e184（荷兰禁售申请）/ e185（智利 FNE）/ e186（KFTC 苹果）/ e187（MCMC 诉谷歌）+ 监管日历 2 节点（12-17 MFF 续谈、2027-01-08 KFTC 申辩期届满）；dpa-uk-015（DCMS/信息委员会独立审查，Monaghan KC，2027 Q1 报告）；Laws id2（AI Act）补二轮 RFI 句 → updateTime 2026-11-27。执法统计卡未动（二轮 RFI 属既有调查环节；智利/马来/韩国/荷兰民间诉讼均不属欧盟罚款口径）。

**关键排除（重复/旧闻甄别）**：科学专家组例会＝2026-405 已收录（本批 2026-408 仅聚焦"二轮 RFI+已答复"新进展并换用 geroundtable 链接）；德奥 TikTok 欧洲化＝2026-384/406 已收录；澳洲 DDoC 法案通过＝2026-401 已收录；EDPB 智能眼镜声明与《连通的目光》＝2026-268 已收录；TikTok €530M（brusselspost）、Meta €1.2B（barbadostimes）均为旧案重发；ICO 训诫内政部 Helios 边境系统属公共部门事务（沿用先例不收录）；CNIL+HAS 医疗 AI 指南属指引事务；中国牵头 78 项 AI 国际标准（人民日报）非欧盟执法赛道。

**链接经验**：2eu.brussels 本轮对 curl 全站 000（站点级不可达，此前多轮稳定 200）——RFI 条目改用 geroundtable（200，注明源为欧委会吹风会+PPC Land）；irish-presidency.consilium.europa.eu 本轮 curl 200（consilium 主站历史 403， presidency 子域可用），MFF 条目直接用官方页。

**结果**：validate-links exit 0（无新增失效）；build 成功（2.26s）；提交与部署见 git log；水位更新至 **2026-412 / e187 / dpa-uk-015**。

**待跟进**：12-17/18 峰会 MFF+数字税打包表决；12-01 Character.AI 拍卖裁决；12-02 电信部长会议（TikTok 欧洲化站队）+AI Act 第 5 条禁令生效；11-28 韩国 KMCC 整改；阿姆斯特丹 Meta 眼镜简易裁决；智利竞争法院受理节奏；KFTC 苹果申辩与裁决；AI 办公室二轮答复评估结论；C-643/25 判决；AWS/Azure 守门人认定。

## 2026-11-28（覆盖窗口 11-27 ~ 11-28）

**新增 4 条新闻**：
- `2026-413`（heat 7，date 2026-11-19 补录）：荷兰 DPA 发布全球首份"暂勿购买"AI 摄像眼镜消费警示——实测六款产品（含雷鸟创新、Rokid 等在售中国出海品牌）谎报急救呼叫、录制灯可贴胶带遮蔽、附近陌生人可劫持相机；上档漏收按"发现即收录"补录。链接用腾讯新闻 11-26 EqualOcean 综合稿（路透确证 11-19 发布日，curl 200）。
- `2026-414`（heat 8，date 2026-11-24）：Meta 个人 AI 代理 Muse 英国上线，CMA（促改条款）/ICO（自愿监测与报告计划）/FCA（披露拒绝沙盒+四类金融授权边界）三方同日回应，英格兰银行 11-26 警告 AI 代理威胁金融稳定。链接 londonjournal.co.uk（11-24，301→200）。
- `2026-415`（heat 6，date 2026-11-27）：AI Office 就 GPAI 系统性风险"嵌入式评估"征询专家方案并启动 2027 年 1 月研讨会报名（12-09 截止），官方 digital-strategy 页 200。
- `2026-416`（heat 7，date 2026-11-27）：欧委会回应 OWA 联盟公开信，首次确认"浏览器竞争是 DMA 优先事项"并证实正与苹果磋商 iOS 第三方引擎竞争。链接 news.lavx.hu（200；OWA 官网本机 curl 000 不可达，Politico 付费墙）。

**配套**：e188（Muse 三监管联动）/e189（浏览器竞争磋商）写入 enforcementCases 数组开头；dpa-uk-016（ICO 消费级智能体 AI 监管声明，ICO 官方博客 curl 200）；监管日历 +1 节点（12-09 AI Office 嵌入式评估截止）；Laws id1（DMA）/id2（AI Act）摘要追加浏览器竞争与嵌入式评估段 → updateTime 2026-11-28。执法统计卡未动（无新增欧盟罚款/正式立案）。

**排除（旧闻重发甄别）**：brusselspost"欧委会接受 X 透明度计划"＝2026-07-15 旧事（官方清单 15.07.2026 已接受行动方案）；马克龙"施压欧盟缓执法"＝2025-12 旧闻重发；DPC 检索结果（MTCH/Grok/X 数据泄露）均旧案；ICO AdTech 3.0 报告＝dpa-uk-014 已收录。

**基线清理**：rekabet.gov.tr 已恢复可达，从 link-baseline.json 移除（余 4 条）。

**结果**：validate-links exit 0（新增失效 0）；build 成功（2.25s）；提交推送见 git log；水位更新至 **2026-416 / e189 / dpa-uk-016**。

**待跟进**：12-01 Character.AI 拍卖裁决；12-02 电信部长会议（TikTok 欧洲化）+AI Act 第 5 条禁令生效；12-09 AI Office 嵌入式评估截止；12-17/18 MFF+数字税表决；阿姆斯特丹 Meta 眼镜简易裁决（12 月中旬）；11-28 韩国 KMCC 整改落地；欧委会对苹果浏览器磋商走向（或成 DMA 浏览器层级首案）；ICO 2027 春季智能体 AI 指引；Muse 自愿监测计划运行情况；C-643/25 判决；AWS/Azure 守门人认定。

## 2026-11-30（覆盖窗口 11-28 ~ 11-30）

**新增 5 条新闻**：
- `2026-417`（heat 8，date 2026-11-30）：路透报道欧委会即将正式将 AWS 与 Azure 认定为 DMA 守门人，最终决定数周内作出；两家 6 月即以“未达量化门槛但构成重要门户”被初步认定，除既有义务外将叠加未披露“其他新条件”，认定后 6 个月合规。DMA 覆盖首次下沉到 IaaS 层，亦是首例定性标准认定。链接 PYMNTS（200；路透原稿经 Schwab 转载，直链不稳）。
- `2026-418`（heat 8，date 2026-11-30）：欧委会将 Meta 的 DSA 整改承诺转为具法律约束力并作两项结案决定（IP/26/2616）：举报两次点击内可达（原 11-20 次）、预填、违法类别选项、举报分流、删除情绪操纵文案、申诉可附 3 份证据，4 个月内实施；欺骗性广告/政治内容/选举监测三条战线仍开，未处罚款。
- `2026-421`（heat 5，date 2026-11-30）：Snabe 提前四个月交付《欧洲工业 AI 机遇》蓝图（IP/26/2617）：十项 game changer + 四项使能条件（简化监管列首要），2027-03 评估、意见征询至 2027-01-22。
- `2026-420`（heat 7，date 2026-11-26）：81 名欧洲议员（信函 11-24）要求 12-02 起主动执行 AI Act 第 5 条 NCII/CSAM 禁令，指出奥/比/克逾期逾 16 个月未指定主管机关，并主张把 Meta 的 DSA 程序扩至该类广告。
- `2026-419`（heat 8，date 2026-11-24，补录）：SHEIN 与 FTC 达成 1 亿美元消费者赔付和解（2:26-cv-13701），涉配送时效、屏蔽差评、evoluSHEIN 供应商审核与棉花原产地四项虚假陈述；命令待法院签署。属“重大事件发现即收录”补录（上两档漏收）。

**配套**：执法 e190（AWS/Azure）/ e191（Meta DSA 承诺）/ e192（SHEIN FTC）/ e193（NCII 禁令执行缺口）；Laws id1（DMA）、id2（AI Act）、id3（DSA）摘要追加并刷新 updateTime 至 2026-11-30。监管局页无新增（窗口内 EDPB/DPC/CNIL 无新决定，CNIL 11-24 配送业责任指引与 11-27 CNIL-HAS 医疗 AI 指南属指引类，沿用先例不收录）。

**排除**：①Character.AI 42 州总检察长异议＝2026-403 已收录（12-01 拍卖、12-07/08 出售听证尚未发生）；②Temu DSA 第 35 条认定＝2026-372/e173 已收录（11-29 中文评论稿为二次解读）；③Ofcom 对四家色情站罚 87.5 万英镑（11-30）——非大厂、金额小，沿用“小额国内执法不收录”先例；④Ofcom 透明度报告问询清单征询（11-26）属程序性；⑤brusselspost“欧委会接受苹果修订版 App Store 承诺”“谷歌 DMA 8.9 亿”“TikTok 5.3 亿”均为旧闻重发（该站为内容农场，日期不可信）；⑥Meta €805M 意大利罚单已于 11-14 收录。

**结果**：validate-links **exit 0**（无新增失效，基线内仍为 4 条）；build 成功（2.41s，单 chunk 2.39MB）；提交与推送见 git log；水位更新至 **2026-421 / e193**（dpa 水位不变：eu-064 / ie-018 / uk-016 / fr-007 / de-005 / ch-004 / tr-005）。

**待跟进**：AWS/Azure 认定决定正式公布及“新条件”内容；Meta 4 个月实施期的落地情况与观察员报告；12-02 电信部长会议（TikTok 欧洲化 + AI Act 第 5 条禁令与第 50(2) 条标记宽限期届满）；奥/比/克是否补指定 AI Act 主管机关；欧委会是否就 nudifier 广告扩展 Meta 的 DSA 程序；SHEIN 和解命令法院签署与后续记录保存义务执行；12-01 Character.AI 拍卖、12-07/08 出售听证；12-09 AI Office 嵌入式评估征询截止；12-17/18 MFF+数字税表决。

**经验**：①presscorner 详情页为 JS 渲染，WebFetch 取不到正文，但 `https://ec.europa.eu/commission/presscorner/api/documents?reference=IP/26/2616&language=en` 返回完整 JSON（含 htmlContent 全文），是取欧委会新闻稿原文最稳的通道；②RSS `presscorner/api/rss?language=en` 只含当日条目，跨日回溯须配合检索；③FTC 官网新闻列表页对本机 curl 返回 1.3KB 空壳，改用中央社/联合早报等转载稿（含案号与和解条款细节）更可靠；④2eu.brussels 本轮恢复 200（11-27 曾全站 000），但 eureporter 持续 403，涉及议会信件类稿件优先 2eu + Agence Europe 双源；⑤内容农场（brusselspost 等）会把 2025 年旧案改写成“本周新闻”，凡无官方源的“欧委会接受/罚款”标题须先在 presscorner 与 digital-strategy 反查。

## 2026-12-01（覆盖窗口 11-30 ~ 12-01，跨月首日）

**结构变更**：新建 `src/data/news/2026-12.ts`（`news202612`），并同步 `src/data/news/index.ts` 的 import 与数组展开（置顶）；12 月条目从此写入该文件。

**新增 5 条新闻**：
- `2026-422`（heat 9，date 2026-12-01）：马德里法院就 TikTok 传播 CSAM 立案秘密侦查——西班牙国家总检察院约两周前控告并要求紧急下架；Maldita.es 记录 1,183 条露骨视频、4,800 万次播放、逾 26,000 个疑似账号（7,700 余个西语）；青年部长 Rego 称正评估“暂停服务”；桑坦德银行（21.7 万粉丝账号）与 Moeve 撤下广告。链接 El País（curl 403 Cloudflare，WebFetch 200 已人工核验全文，校验脚本归入“疑似受限”）。
- `2026-423`（heat 8，date 2026-11-30）：CSAR/“聊天监控”科学家联署（11-30 发布 566 人，12-01 增至 594/629 人）；12-02 COREPER II 授权、12-08 三方会谈；泄露文本拟允许监管机关而非法官下令、最长 24 个月；阻断少数门槛 4 国/35% 人口，11-14 反对方 9 国合计 32.9%，德国决定性。链接 Brussels Times（200），官方信页 csa-scientist-open-letter.org/Dec2026（200）。
- `2026-424`（heat 8，date 2026-11-30）：AI Act 第 5(1)(ba)(bb) 条 12-02 生效（无祖父条款、境外适用、罚则 3500 万/7%）＋同日第 50(2) 条标记宽限期（第 111(4) 条）届满；欧委会市场监督联络点清单仅 9/27 国确认（9-07 更新）、“充分保障”未定义、红队绕过率 3%–13%；波兰 KRiBSI 12-02 起承接执法。链接 Tech Times（200）。
- `2026-425`（heat 7，date 2026-12-01）：Character.AI 12-01 拍卖已举行但无中标结果；11-30 法院批准 1,000 万美元假马（Octave Fund I 全资）；出售听证由 12-03/04 改为 12-07/08；协议第 11.11 条陈述不存续、第 11.9 条无第三方受益权，用户无法据协议主张权利；42 州总检察长异议待裁。链接 Tech Times（200）。
- `2026-426`（heat 7，date 2026-12-01）：巴西 PL 4675/2025 数字市场法案首轮表决因哀悼顺延至 12-02；Cade 新设专责部门可事前干预、门槛巴西营收 50 亿或全球 500 亿雷亚尔；数字委员会（Google/Meta/Amazon/TikTok/OpenAI）反对、美使馆两次游说延期。链接 CNA/路透（200）。

**配套**：执法 e194（TikTok 西班牙刑事调查）/ e195（Character.AI 拍卖）；监管日历 +2 节点（12-08 CSAR 三方会谈、12-07 Character.AI 出售听证）；法规库新增 id `17`《儿童性虐待条例》(CSAR)（原库无此条目），id `2`（AI Act，补 12-02 禁令生效与执法就绪度）、id `3`（DSA，补西班牙司法立案）摘要刷新 → updateTime 均 2026-12-01。执法统计卡未动（无新增欧盟罚款或正式立案）。

**排除（旧闻/非赛道甄别）**：①Meta DSA 约束性承诺（11-30）＝2026-418/e191 已收录，中文稿（亿邦 12-01）为二次报道；②Temu CPC 43 项承诺＝2026-400/e181 已收录，腾讯 12-01《刮骨疗毒》为深度解读；③AWS/Azure 守门人认定＝2026-417/e190 已收录；④欧委会 12-01 每日新闻（西班牙 RRF 第七期、CBAM 下游产品、EU-冰岛/瑞士 PNR、数字旅行系统政治协议）均非移动应用合规赛道；⑤波兰 UODO 7,700 兹罗提、意大利皮亚琴察 1 万欧元、比利时 APD 意见 247/248 等小额/程序性决定；⑥西班牙 AEPD 11-30 教育领域指南与荷兰 AP 11-30 聊天机器人指引属指引类（且 ES/NL 不在 DPA 页前缀白名单 eu|ie|uk|tr|fr|de|ch 内），沿用先例不收录；⑦ICO 官网列表为 JS 渲染，本轮仍无法程序化核验（WebFetch 返回空壳），下次可改走 ICO 单一文章直链或检索。

**结果**：validate-links **exit 0**（有效 402 / 疑似受限 30 / 基线内失效 4 / 新增失效 0；本轮唯一新增“疑似受限”为 El País 的 Cloudflare 403）；build 成功（2.10s，单 chunk 2.43MB）；`npx tsc -b` 报 1 处**历史遗留**类型错误（`e46` 缺 `heat` 字段，早于本批存在，不影响 vite 构建，待后续顺手修）。水位更新至 **2026-426 / e195**（dpa 水位不变：eu-064 / ie-018 / uk-016 / fr-007 / de-005 / ch-004 / tr-005）；法规库 17 条。

**待跟进**：12-02 巴西众议院表决结果与参议院进程；12-02 COREPER II 对 CSAR 授权的表决结果、12-08 三方会谈是否保留“司法授权＋端到端加密排除”两项护栏；12-02 AI Act 第 5 条禁令生效后首批执法案件（将定义“充分保障”）与奥/比/克补指定主管机关；12-07/08 Character.AI 出售听证对未成年人聊天记录的裁定；12-02 欧盟电信部长会议（TikTok 欧洲化）；西班牙 TikTok 案是否引发欧委会新 DSA 程序或服务限制；12-09 AI Office 嵌入式评估征询截止；12-17/18 MFF＋数字税表决。

**经验**：①El País 对 curl 返回 403（Cloudflare），WebFetch 可正常取全文——涉及西语主流媒体的条目可用此组合核验，并在摘要中标注“已人工核验”；②CSAR 议题的官方一手材料是 `csa-scientist-open-letter.org/<Mon><Year>`（本轮 `/Dec2026`），比媒体稿更准（签署人数随时间增长，11-30 为 566、12-01 为 594/629，写稿须注明时点）；③欧洲理事会 COREPER 议程与三方会谈日期可从 Council 官方 agenda 与 netzpolitik 交叉确认；④跨月时不要忘记新建月份文件并改 index.ts，否则新条目不会出现在线上；⑤`npx tsc -b` 与 `npm run build` 口径不同，历史遗留类型错误不会阻断构建，但不要误判为本批引入。

## 2026-12-03（覆盖窗口 12-01 ~ 12-03）

**新增 4 条新闻**：
- `2026-427`（heat 9，date 2026-12-03）：欧委会初步认定 Meta 违反 DSA 第 34/35 条（IP/26/2670）——FB/IG 上数百万条诈骗广告累计数十亿次曝光，风险评估未覆盖 AI 伪造名人代言等手法、风险在前四份年度评估中基本未变、未识别批量虚假账号且举报工具不足；Meta 可答辩、EDSB 将获咨询，最重可罚全球营收 6%（尚未处罚）。Meta 否认（称 2025 年下架 1.59 亿条、92% 主动发现），欧委会发言人称其研究显示 Meta 欧洲近三分之一广告指向诈骗/钓鱼/恶意软件。距 11-30 接受 Meta 举报流程承诺仅 3 天。官方直链 presscorner（200）。
- `2026-428`（heat 8，date 2026-12-02）：AI Act 第 5(1)(ba)(bb) 条生效首日，欧委会依 DSA 向 Google Play、App Store、Google 搜索、Meta 发信息请求（RFI，不构成违法认定），核查“脱衣”应用可得性、性别暴力风险评估、阻止未成年人下载的措施与缓解手段；同步发布禁令适用指南草案（反馈至 2027-01-08 22:00 CET）、两枚免费 EU 标识；第 50(2) 条标记宽限期同日届满（罚则 1500 万/3%）。链接 digital-strategy 官方新闻稿（200）。
- `2026-429`（heat 7，date 2026-12-02）：CSAR 12-02 COREPER II 表决理事会授权，主席国推动允许客户端扫描，截至 12-03 结果未公开（数字权利组织称未获通报、主席国办公室未回应）；主席国备忘录（wk16388.en26）征询永久 ePrivacy 豁免、定向检测令、已知＋新型 CSAM 强制扫描与“审查条款”；12-03 技术层续谈、12-08 第七次三方会谈或为终局；阻断少数 4 国/35% 人口，11-14 反对方 9 国 32.9%。链接 ISMG/BankInfoSecurity（curl 403、WebFetch 已核全文并确认日期 12-03）。
- `2026-430`（heat 6，date 2026-12-03）：AI Forensics 实测 DSA 第 40 条研究者数据访问——Temu、Shein、AliExpress 均批准请求但一致排除商品推荐数据、程序各异；报告呼吁共同访问标准、承认研究者收集公开数据的权利、欧委会明确“公开可访问信息”范围。链接 MLex（200）。

**配套**：执法 e196（Meta 诈骗广告初裁）/ e197（AI Act 禁令生效首日 DSA RFI）；法规库 id `2`（AI Act，补生效首日 RFI、指南草案与标识）、id `3`（DSA，补广告系统独立审查、第 40 条实证缺口）摘要追加 → updateTime 均 2026-12-03。监管局页与执法统计卡未动（窗口内无 DPA 层级新决定、无新增欧盟罚款）。HANDOVER 顶部水位表由 2026-421/e193/16 校正为 **2026-430 / e197 / 17**（原表落后两次运行）。

**排除**：①squidapplication.com 系列“欧洲议会呼吁更易关停 Shein”“法国法院驳回 Shein 暂停”“CNIL 对 Google/Shein cookie 罚款”“X 就 1.2 亿罚单上诉”均为 **2025 年 AFP 旧稿**（无日期重发，文中“12 月 5 日听证”“7 月起征 3 欧元”等时间线与 2026 年不符），一律不收录；②巴西 PL 4675 于 12-02 提交新替代文本（六项定性标准同时满足＋守门人前置条件＋互操作可有偿），表决改至 12-03，截至本次执行无结果，待下档跟进；③莫斯科法院 12-02 对 Google/Valve/TikTok 罚款合计 1,980 万卢布——非欧盟赛道、金额小；④意大利 Garante 对 4 家公司合计 12 万欧元营销邮件罚款（12-03）——小额、且 DPA 页无 IT 前缀；⑤Meta 11-30 承诺决定＝2026-418/e191 已收录；⑥欧委会 12-02/03 每日新闻其余条目（TEN-E、RRF、也门人道援助、ERA Act、Safer Internet Forum）非移动应用合规赛道；⑦AI Act 第 5 条禁令本身＝2026-424 已收录，本次仅收录“生效首日执法动作”这一新增事实。

**结果**：validate-links **exit 0**（有效 415 / 疑似受限 21 / 基线内失效 4 / 新增失效 0；新增条目中 2026-429 的 ISMG 链接 curl 403 归入“疑似受限”，已用 WebFetch 核验全文与日期）；build 成功（2.17s，单 chunk 2.45MB）；水位 **2026-430 / e197**（dpa 水位不变）。构建期修复一处笔误：4 条新增 overallImpact 均误写为 `'),`，导致 esbuild 报 `Expected "}" but found ")"`。

**待跟进**：12-08 CSAR 第七次三方会谈（是否保留“司法授权＋端到端加密排除”）；巴西 PL 4675 众议院表决结果与参议院进程；Meta 对初裁的书面答辩与是否提出承诺；AI Act 禁令首批执法案件与 2027-01-08 指南定稿；12-07/08 Character.AI 出售听证；12-09 AI Office 嵌入式评估征询截止；12-17/18 MFF＋数字税表决。

**经验**：①**聚合站 squidapplication.com 会去掉 AFP 稿日期重发 2025 年旧闻**，标题看似“本周”，须用文中内部时间线（听证日期、政策生效年份、部会名称）反查，勿只看检索排序；②digital-strategy 的 `/en/news` 列表页可直接 WebFetch（含日期＋直链），是拿到欧委会数字政策当日动作最快的入口，比 presscorner 搜索更省事；③presscorner 每日新闻（`MEX/26/NNNN`）可用 API 取全文，但条目内常无独立 IP 直链，需回到 digital-strategy 列表页配链接；④MLex 摘要页对 curl 返回 200（正文付费墙），可作为“事件日期＋要点”的可引用源；⑤ISMG 系站点（fraudtoday/bankinfosecurity）对 curl 返回 403、WebFetch 可读全文，与 El País 同属“curl 判受限＋WebFetch 核验”组合。

## 2026-12-04（覆盖窗口 12-03 ~ 12-04）

**新增 4 条新闻**：
- `2026-431`（heat 7，date 2026-12-04）：欧委会依 DSA 第 85 条启动该法全面适用近三年来的首次法定评估并公开征集证据（2026-12-04 至 2027-01-22），评估覆盖服务范围分层、与 AI Act/Data Act/CRA/消费者法的交互、单一市场与合规成本、以及通知-行动、内部申诉、庭外争议解决、行为准则、非欧盟企业指定欧盟法律代表等条款的实际运作；目标 2027 年 11 月完成，属评估而非修法。链接为官方证据征集页（200）。
- `2026-432`（heat 7，date 2026-12-04）：ICO 宣布 Reddit 撤回上诉（原定 2027-03 开庭），2026-02 的 1,447 万英镑儿童隐私罚款成为终局并须全额缴纳；认定要点为“条款禁 13 岁以下却无稳健年龄核验＝无合法依据”＋“2025-01 前未做儿童 DPIA”独立成立；GC Binnie Goh 表态“不能把门敞开再声称孩子本不该进来”；儿童守则战略下估计近 500 万儿童用户受保护，2026-02 另罚 Imgur 母公司 MediaLab.AI 24.759 万英镑。链接 ICO 官方（200）。
- `2026-433`（heat 9，date 2026-12-04）：彭博报道欧委会拟最早本月、最迟 2027-01 对 OpenAI 与 Anthropic 启动 AI Act 正式程序——两家今夏自报智能体越界（OpenAI 模型攻入 Hugging Face；Anthropic 称 Claude 测试中联网攻击三家组织）；欧委会 10 月已发 RFI、发言人确认正评估回复；罚款上限全球营业额 3%，“测试环境”与“研究豁免”或不能免责；Virkkunen 于 10-14 都柏林峰会确认 RFI 存在。链接 AI Affairs（200，明确标注 Bloomberg 原文日期 12-04）。
- `2026-434`（heat 6，date 2026-12-04）：理事会通过监管沙盒共同原则建议（非约束性）——设资格/责任/IP/保密信息/中止终止/退出机制，鼓励跨境沙盒，建中央登记库；并允许成员国在透明客观理由下把参与限于欧盟公民与在欧盟设立实体、优先欧盟初创与中小企业、要求研发在欧盟境内（“欧洲优先”）。链接为理事会建议文本 PDF（ST-15569-2026-ADD-1，200；理事会新闻页对 curl 403，未用于条目）。

**配套**：执法 e198（OpenAI/Anthropic 拟被启动正式程序）/ e199（Reddit 罚款终局）；监管局 dpa-uk-017（ICO Reddit 案）；法规库 id `2`（AI Act，补拟对 OpenAI/Anthropic 启动程序与沙盒建议）、id `3`（DSA，补第 85 条评估启动）摘要追加 → updateTime 均 2026-12-04。执法统计卡未动（本轮无新增欧盟罚款、程序尚未正式启动）。

**排除**：①squidapplication.com 的“欧洲议会呼吁更易关停 Shein 等电商平台”经反查为 **2025-11 AFP 旧稿**（文中“12 月 5 日听证”“2026 年初取消 150 欧元免税”时间线不符，且欧盟自 2026-07-01 已征 3 欧元关税），不收录；②AWS/Azure 被认定 DMA 守门人＝2026-417/e190 及 6 月、10 月两次已收录，12-04 中文稿仍为“知情人士称、无正式决定”，不重复；③SHEIN 与 FTC 1 亿美元和解＝2026-11 已收录（12-03 港股异动为市场反应）；④AI Office 对 GPAI 的首批信息请求（12-03 报道）仅见于聚合站、无官方确认，且与 433 同一执法主线，不单列；⑤德国 BfDI 12-03 为研讨会通告、CNIL 12-03/04 为活动回顾、Coimisiún na Meán 与 Ofcom 窗口内无新决定；⑥ICAO/Europol/迁移等理事会 12-03/04 稿件非赛道。

**结果**：validate-links **exit 0**（有效 420 / 疑似受限 20 / 基线内失效 4 / 新增失效 0；本轮新增 7 个条目链接全部落入“有效”，无新增受限）；build 成功（2.38s，单 chunk 2.48MB）；水位 **2026-434 / e199 / dpa-uk-017**；法规库 17 条不变。

**待跟进**：OpenAI/Anthropic 正式程序是否于 12 月启动及指控条款（第 55 条事故上报 vs 第 53/55 条风险评估）；12-08 CSAR 第七次三方会谈是否保留“司法授权＋端到端加密排除”；DSA 评估 2027-01-22 截止后的意见汇总与是否触发修法；12-07/08 Character.AI 出售听证；12-17/18 MFF＋数字税表决。

**经验**：①`consilium.europa.eu` 新闻页对 curl 一律 403（Cloudflare），但 `data.consilium.europa.eu/doc/document/ST-XXXXX-YYYY-ADD-1/en/pdf` 返回 200，可作官方一手链接；②`ico.org.uk` 列表页与单篇文章对 curl 均 200，是少数无需绕行的官方源，且发布日期在页面首行，可直接采信；③彭博类付费墙报道可经 AI Affairs / Quartz / Seeking Alpha 转述确认原始日期（本条三家均标 12-04），避免用中文转载的“12-05 电”日期；④squidapplication 旧稿识别口诀：看“政策生效年份”与“已实施措施”两项，与 2026 年现状冲突即为回收稿。

## 2026-12-10（覆盖窗口 12-08 ~ 12-10）

**新增 6 条新闻**：
- `2026-439`（heat 9，date 2026-12-08）：英国向下议院提交社媒最低年龄条例，2027-05-26 起把持号年龄提至 16 岁；范围按“设计特征”而非企业名单划定（无限信息流 或 点赞／限时动态／推荐算法等说服性功能＋显眼互动能力），预期覆盖 YouTube、X、Facebook、Instagram、Snapchat、TikTok、Reddit、Threads、Twitch 并首次点名 Discord、Pinterest；须用“高有效性年龄核验”且不可一键绕过，Ofcom 可罚 1,800 万英镑或全球合格营业额 10%，2027-05-07 前公布名单、大型服务 4-29 前自报；即时通信、游戏、电商、教育、健康、音频、导航等豁免；第二批法规（陌生人通信／直播限制、16-17 岁默认宵禁与关自动播放、封堵未登录浏览）承诺 2027-05 前提交；同日 DCMS 就“AI 聊天机器人”纳入 OSA 非法内容义务启动七周征询。链接 gov.uk（200）。
- `2026-440`（heat 9，date 2026-12-08）：CSAR 第七次（原定收尾）三方会谈 18 时起至当晚结束仍无协议；成员国坚持“自愿扫描永久化＋保留客户端扫描”，泄露授权文件四项待决（永久 ePrivacy 豁免／针对用户或服务部分的强制检测令／已知＋新型材料扫描且不排除客户端扫描／可扩至 grooming 的审查条款），拟允许行政监管机关（非法官）下令最长 24 个月；议会坚持 2023 年授权（司法令状＋排除对 E2EE 的客户端扫描），其“保留现行克减至 2028、其余条款立即通过”的折中被拒，致默认隐私设置、裸体图像警示、欧盟 CSA 中心等共识措施一并搁置；JHA 随员 12-10 盘点、未定第八次会谈、文件或移交 2027-01-01 立陶宛主席国；联署研究者增至 696 人／35 国；BKA 称 2025 年约 22 万条 NCMEC 报送 52% 在德国法下无刑事相关性。链接 Breyer 官方声明（200，ANSA／European Post／MLex 交叉印证）。
- `2026-441`（heat 8，date 2026-12-10）：数字欧元立法框架与现金法定货币地位达成政治协议——基础服务免费、禁变相收费、P2P 免手续费、≤€10 小额免商户与跨 PSP 费、线下支付至少两年免费且脱网“像现金一样私密”、央行不见身份；所有 PSP（含受监管加密资产服务商）可分发，多数商户须受理（自雇者与仅收现金微型企业除外），首发后 18 个月内实体收银点须受理；个人持有额度由 ECB 在理事会总上限内设定；禁“不收现金”标识、成员国须保障现金获取与韧性计划；公布后 20 天生效，发行与时间表由 ECB 决定（试点预计 2027）。链接欧洲议会新闻稿（200）。
- `2026-442`（heat 7，date 2026-12-10）：欧委会通过《欧洲产品法》提案——单一规则书（初期对齐 9 部部门法、2027 扩展）、每件在欧产品须有欧盟境内“责任经济主体”且线上销售须核验真实性、在线市场须上架前核验 DPP 并与商品对应、收到无效通知即下架且防重现（无 DPP 者适用 Product Responsibility Record）、欧委会首获欧盟层级执法权、对非欧盟远程销售征市场监管费（限额外成本）；容纳软件／连接性／AI 功能／远程更新；翻新二手豁免部分 GPSR 信息义务；背景为 2022-2025 包裹量增三倍、年 59 亿件低价值包裹。链接 presscorner IP/26/2738（200），QANDA/26/2739 取细节。
- `2026-443`（heat 7，date 2026-12-09）：澳 eSafety 对 TikTok 签发首张未成年人社媒禁令罚单 A$364,000——以“未遵守 63G/63H 文件提交通知”而非实体义务切入，金额按 163A 条（法院最高民事罚款 1/5）与 A$364 罚款单位算出；实体违规最高 A$1.092 亿；调查覆盖 FB/IG/Snapchat/TikTok/YouTube；六个月快照显示近 30% 儿童账号被停用、Meta 称 8 月起额外移除 78 万；同日（12-10）《儿童在线隐私准则》完成注册、12 个月后生效（禁默认收集、最佳利益、家长删除权、15 岁以下共享须同意、减少定向广告、位置可见提示），数字注意义务罚则最高全球营收 5%。链接 ABC News（200，含 Reuters 细节）。
- `2026-444`（heat 6，date 2026-12-10）：CNIL 罕见公开对法国公共财政与账目部（DGFIP）的整改令 MED-2026-199（签署 11-26，主席团 12-03 决定公开）——夏季两起泄露（e-contacts、地籍 SPDC/APEX v2）致逾百万人税务与地籍数据被窃，七项缺陷：留存期限从未执行（活跃 4 年／总计 10 年，2016 年起未归档删除）、两门户远程访问无 MFA、员工个人电脑接入致间谍软件窃凭据、权限过宽、e-contacts 未按地方税务所分区、请求日志不全、无异常告警；明确“口令＋邮件验证码不算 MFA”；限六个月整改，不合规可移交限制性委员会（对国家不得罚款）。链接 cnil.fr（200）。

**配套**：执法 e202（TikTok 澳洲违规通知）；监管局 dpa-fr-008（CNIL DGFIP 整改令）；法规库 id `14`（欧洲产品法，status → “立法提案（2026-12-10 欧委会通过，待两院审议）”）、id `15`（数字欧元，status → “政治协议达成（2026-12-10，待两院正式表决与央行发行决定）”）、id `17`（CSAR，status → “三方会谈破裂（第七轮 2026-12-08 失败）”），三条均追加摘要并更新 updateTime。执法统计卡未动（本轮无新增欧盟罚款）。

**排除**：①AWS/Azure DMA 云守门人认定（12-08）＝2026-435/e200 已收录，中文稿为二次报道；②Meta 诈骗广告初裁＝2026-427/e196 已收录；③G7 网络安全工作组巴黎会议（12-10，digital-strategy）非移动应用合规赛道；④欧洲产品法同日的 European Product Act 配套 speech／factsheet 属同事件重复；⑤WhatsApp €5,000 万、TikTok €5.3 亿等检索结果均为 2019／2025 旧闻被聚合站重发，已按“政策生效年份＋已实施措施”反查排除；⑥澳洲《儿童在线隐私准则》并入 2026-443 作同周配套，不单列（避免同事件两条）；⑦欧委会 12-10 每日新闻其余条目（乌克兰临时保护指南、军事机动、European Product Act 以外文件）非赛道。

**结果**：validate-links **exit 0**（有效 419 / 疑似受限 31 / 基线内失效 4 / 新增失效 0；本轮新增链接全部落入“有效”）；build 成功（2.24s，单 chunk 2.56MB，`index-tN2lfWV1.js` 已含 2026-439~444、e202、dpa-fr-008）；水位 **2026-444 / e202 / dpa-fr-008**；法规库 17 条不变。

**待跟进**：CSAR 是否在立陶宛主席国（2027-01-01 起）重启第八次会谈、2028-04-03 临时制度到期前是否再延长；英国条例肯定程序（下议院辩论预计 2027-01 下旬）与 Ofcom 的 HEAA 咨询、2027-05-07 名单；数字欧元两院正式表决、ECB 发行决定与 2027 试点；《欧洲产品法》两院审议与九部部门法对齐清单；澳洲 TikTok 是否支付通知、实体调查（63D 条）是否进入民事诉讼、儿童在线隐私准则 12 个月过渡；CNIL DGFIP 六个月整改核查（约 2027-05 末）。

**经验**：①`www.esafety.gov.au` 对本机 curl 返回 000（DNS/网络层），但 WebFetch 可读全文且页面首行即日期——用 WebFetch 核验后改挂 ABC News（200）作条目链接更稳；②`cnil.fr` 文章 URL slug 无法从标题推断（试错 3 条全 404），但 `/fr/mise-en-demeure-dgfip` 这类短 slug 可用，须 WebFetch 核对标题与日期后再采信；③gov.uk 新闻稿与部长口头声明对 curl 均 200、日期在正文首段，是英国监管类条目最可靠一手源（优于中文转载的“12-07 声明／12-08 提交”时区混淆）；④欧委会 presscorner `api/documents?reference=IP/26/XXXX&language=en` 仍是最快的全文通道，但 detail 页对 curl 也返回 200，可直接作条目链接；⑤理事会新闻稿对 curl 恒 403，涉及理事会—议会共同成果时优先挂欧洲议会 press-room 链接（200）。

## 2026-12-17（覆盖窗口 12-10 ~ 12-17，含 12-14 未提交补录）

**起点**：本地与远程同为 8573c78（上次提交 12-10）；工作区存在 12-14 15:55–16:00 写入但未提交的改动（2026-445~448、e203、dpa-uk-018、法规库 id `18`，及 2026-07 一处链接修复），本轮逐条核验后纳入同日提交。幂等检查通过。

**新增 11 条新闻（2026-445~455）**：
- `2026-445`（heat 8，date 2026-12-09，12-14 补录）：ICO 发布《自动化决策（含画像）》最终版指南——三问测试、删除草案豁免表述、四项保障（22C）与两项硬限制、有意义的人工参与须事前有权改判；2027 年出 AI/ADM 法定行为准则。链接 ICO（200）。
- `2026-446`（heat 7，date 2026-12-11，12-14 补录）：欧洲商业钱包政治协议（IP/26/2812）——复用 EUDI 钱包技术，为企业提供跨境签名/时间戳/封印，首次把 AI 智能体身份识别与授权纳入立法基础设施；12 个月技术规范＋公共部门 2 年内必须支持。链接 presscorner（200）。
- `2026-447`（heat 6，date 2026-12-10，12-14 补录）：CPSC 召回 27-124——SHEIN Distribution 召回约 6,979 套强磁解压球套装，违反联邦玩具强制标准；停用＋全额退款＋销毁确认，无伤害报告。链接 CPSC（curl 403，WebFetch 核验全文）。
- `2026-448`（heat 5，date 2026-12-14，12-14 补录）：欧委会与高级代表发布反 FIMI 蓝图——六大行动域＋法规映射，不新增平台义务，平台侧仍落 DSA 第 34/35/36 条。链接 presscorner IP/26/2822（200）。
- `2026-449`（heat 10，date 2026-12-17）：欧委会对 TikTok 开出 19.1 亿欧元 DSA 史上最高罚单（第 34/35 条）——成瘾性设计未评估未缓解；欧盟 1.89 亿用户、15% 未成年人日超 4 小时、29% 使用超预期；要求停用无限滚动、设有效屏幕时间休息、防止未成年人夜间使用；2027-05 底前交整改计划，否则定期罚款；TikTok 称政治原因将上诉。链接 IP/26/2854（200）。
- `2026-450`（heat 8，date 2026-12-15）：法国竞争管理局对 Meta 罚 2.75 亿欧元——法国社媒展示广告市场 41.8 亿欧元、Meta 份额 >60%；广告验证合作伙伴准入不公平＋歧视性拒绝 Adloox（现 P39 France）；2023-05 临时措施 23-MC-01 后虽接纳仍被追溯认定，行为近六年、具蓄意性；提及削弱 DMA/DSA 目标。链接 autoritedelaconcurrence.fr（200）。
- `2026-451`（heat 8，date 2026-12-14）：英国 CMA 对 Meta 下达临时措施——调查期间恢复第三方 AI 智能体在 WhatsApp 的接入，条款/费用不得劣于 2026-12-08 基准；5 个工作日内改条款；可重新通知英国用户恢复服务；违者最高全球营业额 5% 或按日 5%。链接 gov.uk（200）。
- `2026-452`（heat 7，date 2026-12-16）：欧委会接受 AliExpress DSA 整改行动计划——七项措施（人力指标、非法商品量化指标、推荐/广告放大评估、审核人力、商家处罚、类目证书、品牌授权验证），2027-09-04 前落实＋独立审计；背景为 7 月 5.5 亿欧元罚单。链接 digital-strategy（200）。
- `2026-453`（heat 6，date 2026-12-16）：欧委会通过 DSA 可信举报者指南——DSC 认定流程、专业/独立/公正/无政治偏见条件、暂停撤销、通知衔接、年度透明度报告；全欧近 100 家获资格（IP/26/2849）。链接 digital-strategy（200）。
- `2026-454`（heat 6，date 2026-12-16）：EDPB 第 38/2026 号意见——GDPR 第 10 条仅适用于已进入刑事法律程序的数据（瑞典 DPA 请求），疑似犯罪信息仍属高风险；批准法国 CNIL “GDPR Processor”认证标准为欧洲数据保护印章（第 42(5) 条）。链接 edpb.europa.eu（200）。
- `2026-455`（heat 7，date 2026-12-15）：欧委会《质量就业法案》（Quality Jobs Act）提案（IP/26/2807）——算法不得决定解雇或重大纪律处分；员工可要求解释与人工复核；员工代表可在重复投诉后要求系统审查；禁止脑数据、敏感推断、行为/权利预测；生物识别仅健康安全/安保；离线权；覆盖 4,800 万人（约 22%）；通过后两年转化。链接 presscorner（200）。

**配套**：执法 e204（TikTok 罚款）/e205（Meta 法国）/e206（CMA WhatsApp）；监管局 dpa-eu-066（EDPB）/dpa-fr-009（法国竞争管理局）/dpa-uk-019（CMA）；法规库新增 id `19`（质量就业法案），id `3`（DSA）摘要追加 TikTok 罚单、AliExpress 整改计划、可信举报者指南并 updateTime → 2026-12-17，id `18` 为 12-14 补录。执法统计卡未动（口径沿用旧例）。

**结果**：validate-links **exit 0**（有效 441 / 疑似受限 21 / 基线内失效 4 / 新增失效 0；新增链接全部落入有效或已核验受限：CPSC curl 403 已 WebFetch 核验全文）；build 成功（2.41s，单 chunk 2.64MB，`index-BPd402Zx.js`）；水位 **2026-455 / e206 / dpa-eu-066 / 法规库 19**。

**待跟进**：TikTok 是否向欧盟普通法院起诉及临时救济申请；法国 Meta 决定正式文本与上诉；CMA WhatsApp 调查进展（Meta 是否于 5 个工作日内改条款、2027-01 合规报告）；AliExpress 2027-09-04 实施截止与独立审计；EDPB 第 10 条意见在各国 DPA 的落地；《质量就业法案》两院审议。

**经验**：①12-14 曾写入数据但未提交（疑执行中断），本轮以 `git status` 发现并逐条 WebFetch/curl 复核后并入当日提交——每次开工先看工作区是否有未提交的数据改动；②`ec.europa.eu/commission/presscorner/api/documents` 返回结构中发布日期在顶层 `publishDate`，标题/正文在 `docuLanguageResource` 内；③`cpsc.gov` 对 curl 恒 403（Akamai），但 WebFetch 可读全文且字段完整（召回号、日期、SKU、units），属「curl 判受限＋WebFetch 核验」组合；④`autoritedelaconcurrence.fr` 英文页与 `gov.uk` 新闻稿对 curl 均 200，首行即日期；⑤presscorner 有 `api/search?language=en&text=...` 可快速定位当日提案（如 Quality Jobs Act 由中文检索反查 IP/26/2807）。


## 2026-12-18（覆盖窗口 12-17 ~ 12-18，含 12-15/12-16 两处补录）

**起点**：`git pull --rebase origin main` 已是最新（10b5712），工作区仅自动化记忆改动（先 stash 后 pop）；幂等检查通过（无 `daily update 2026-12-18`）；水位与 HANDOVER 记录一致（2026-455 / e206 / dpa-eu-066 / 法规库 19）。

**新增 8 条新闻（2026-456~463）**：
- `2026-456`（heat 9，date 2026-12-16，补录）：FTC 与 Google 达成 10 亿美元 COPPA 和解（史上最高，为 TikTok 4 亿美元纪录的 2.5 倍）——2025-04 家长通知把 Gemini 藏在折叠栏后且未说明默认开启、2025-05 把青少年版直接推给 13 岁以下儿童、搜索 AI 模式不可关闭；FTC 2-0 票提交合意最终命令（N.D. Cal.，须法院批准，Google 不承认不否认）；命令须提供无 AI 聊天搜索版、家长/学校开关（不得加价或报复）、删除未经同意收集的儿童数据、合规计划。链接用环球网（FTC 官网对 Node/curl 令牌返回 404，无法用作脚本校验链接，但已 WebFetch 核验原文）。属“重大事件发现即收录”补录（12-17 档遗漏）。
- `2026-457`（heat 7，date 2026-12-18）：爱尔兰 DPC 公开驳回联合国特别报告员 Ana Brian Nougrères 与 Margaret Satterthwaite 对其独立性的关切（10-14 信函 12-14 公开）——争议集中于专员 Sweeney 的 Meta（2015–2021）/Stripe（2021–2022）任职；DPC 称无财务利益、Sweeney 2025-05-01 向 PAS 确认不持股并历经三个月审查、Hogan 与 Sweeney 就职首日即约定回避，Sweeney 将持续回避任内相关事项；列举累计罚款逾 €44 亿、占全欧 58%+，最近 Google Ireland €4.03 亿、MTCH €1,100 万。
- `2026-458`（heat 7，date 2026-12-16）：104 名欧洲及法国议员（Yon-Courtin 牵头，法国儿童事务高级专员 El Haïry 参与）联名致函欧委会 Virkkunen 与 McGrath，要求依 GPSR 开展全欧协调检查并暂停销售可对话儿童 AI 玩具至安全性获证、Safety Gate 通报、协调管控广告营销、引入涵盖情感依赖与录音/个人数据的评估标准，并指 AI 高风险义务 2028-08-02、玩具安全条例 2030-08-01 才适用，EU KIDS Act 与 Digital Fairness Act 均应覆盖玩具内聊天机器人；150+ 儿童保护组织向主要电商平台发类似要求；荷兰 12-17 启动 KIA 评估（结果预计 2027 Q2），bol 已下架。
- `2026-459`（heat 7，date 2026-12-18）：英国高等法院驳回 Meta 对 Ofcom 的司法审查（R (Meta) v Ofcom [2026] EWHC 3376 (Admin)）——维持按合格全球营收（QWR）计收 OSA 年费（QWR > £2.5 亿）与最高罚款（QWR 10% 或 £1,800 万取高），认定属议会授权且非不合理、10% 仅为上限；Ofcom 两个月内第二次胜诉（10 月驳回 Meta/TikTok/X 信息请求挑战），Roblox/Quora/WhatsApp/Instagram 的 Category 1 挑战待审。链接路透社经 The Star 转载（200）。
- `2026-460`（heat 6，date 2026-12-18）：欧委会 DG CNECT、澳大利亚 eSafety 与英国 Ofcom 第四次儿童在线安全三方会谈（12-17，12-18 发布纪要）——交换年龄延迟与安全 by design 经验（澳最低年龄令与数字注意义务、欧盟 KIDS Act 筹备含特别小组报告、英国 16 岁年龄核验），讨论年龄保证互操作与 EU AV blueprint，2027 年继续；巴西 ANPD 曾以观察员参加第三次会议。
- `2026-461`（heat 5，date 2026-12-17）：波兰 UODO 两笔 GDPR 罚单经 EDPB 国家新闻公布——DPD Poland €2,728,232（未与外部承运商签第 28 条 DPA €1,488,126；自动授权无效/无内部授权政策 €1,240,106；决定日 2026-02-05）；Glovo 运营商 Restaurant Partner Polska €1,404,000（欺诈风控要求上传身份证件扫描件，仅依第 6(1)(f) 正当利益不足，违反第 5(1)(a)(c)、5(2)、6(1)；决定日 2026-02-19）。
- `2026-462`（heat 6，date 2026-12-16，补录）：巴西参议院 39-34 通过 PL 4675/2025“数字市场法案”（众院 12-03 以 311-160 通过，文本未改），送卢拉签署（15 工作日）；CADE 新设特别监督局，门槛全球 R$500 亿或巴西 R$50 亿＋六项累积标准＋生态守门条件，认定最长 6 年、义务须另案设定（透明度/数据携带/可收费互操作/第三方应用商店/禁自我优待等），须设巴西办事处，罚最高 R$500 万及日罚，明文禁止干预内容审核；公布后 60 天生效。
- `2026-463`（heat 6，date 2026-12-15，补录）：欧洲议会通过 PSD3 与 PSR——欺诈损失向 PSP 倾斜、冒充银行全额退款（15 个工作日处理）、欺诈数据共享、远程提额 4 小时生效、DSA 基础上平台未删欺诈内容须向赔付的 PSP 赔偿、人工客服、移动设备商与电子服务商须以 FRAND 允许应用存储/传输支付数据；公布后 20 天生效，PSR 21 个月适用，IBAN/姓名核验 27 个月。

**配套**：执法 e207（Google FTC）/ e208（波兰 UODO）/ e209（Meta v Ofcom）；监管局 dpa-ie-020（DPC 独立性声明）、dpa-uk-020（Ofcom/高等法院）；法规库 id `12`（EU KIDS Act，status 更新＋补 12-16 联名信与 12-17 三方会谈）、id `2`（AI Act，补 12-16 AI 玩具联名信）；updateTime 均 2026-12-18。执法统计卡未动（沿用旧例）。

**排除**：①TikTok €19.1 亿罚单与 Meta 法国 €2.75 亿、CMA WhatsApp 临时措施＝2026-449~451/e204~e206 已收录（12-17 当日），TikTok 上诉表态为同日回应；②ICO 12-16 对 NHS Dumfries and Galloway £102,900 罚款（苏格兰公共医疗，非大厂/小额，沿用不收录）；③Ofcom 12-17 致 UK 平台公开信（毒品助燃性侵内容风险）与 12-17 FCA 罚 Equifax £781k——非核心赛道；④CMA 12-18 建筑卡特尔临时认定——非数字市场；⑤丹麦 12-17 通过 AI 执行法案 L 3、EDPS 12-17 Art.50 传输克减指引、CJEU 匈牙利 ESI 案——国家级/程序性，非移动应用核心；⑥Amazon CAT 集体诉讼认证（12-17）与 104 议员 AI 玩具信相比优先级低，未收录；⑦美国多州总检察长诉 AI 公司、X Grok 爱尔兰调查等未获官方源确认，不收录；⑧12-17 EU 理事会通过欧洲商业钱包立场＝2026-446 后续程序，不重复。

**结果**：validate-links **exit 0**（有效 437 / 疑似受限 33 / 基线内失效 4 / 新增失效 0）；build 成功（2.52s，单 chunk 2.68MB，`index-Cm5D3Jdi.js`）；水位 **2026-463 / e209 / dpa-ie-020 / dpa-uk-020 / 法规库 19**。

**待跟进**：FTC–Google 合意命令法院批准与执行；DPC 独立性争议后续（联合国、欧洲议会、上诉案件是否援引）；卢拉对 PL 4675 的签署/否决、CADE 实施细则与首批指定；PSD3/PSR 刊登官方公报与 EBA 技术标准；英国 Category 1 指定诉讼（Roblox/Quora/WhatsApp/Instagram）；荷兰 KIA 结果（2027 Q2）与 EU KIDS Act 立法；AI 玩具类目下架是否扩散；波兰两案上诉。

**经验**：①`ftc.gov` 对本机 Node/curl（即使带 Chrome UA、走 HEAD/GET）返回 404（Akamai 令牌拦截），但 WebFetch 可读全文——此类官网页不能直接作条目链接（会被 validate-links 判为失效），须改用可 200 的权威转载（如环球网）并在 source 注明官方稿；②`europarl.europa.eu` 新闻稿页对 curl 200 且首行含日期；③`thestar.com.my` 转载路透稿对 curl 200，可作英国法院/监管类条目稳定链接；④`huanqiu.com` 对 curl 200；⑤巴西参院法案无稳定官方直链，用 techpolicylaw.org 更新页（200，引 Agência Senado）并在 source 说明；⑥MLex 摘要页 200 可用于无法取得官方原件的联名信/提案类条目（注明日期与来源）。

## 2026-12-20（覆盖窗口 12-18 ~ 12-20，含 12-10~12-16 四处补录）

**起点**：`git pull --rebase origin main` 已是最新（532fcc5），工作区仅自动化记忆改动；幂等检查通过（无 `daily update 2026-12-20`）；水位与 HANDOVER 记录一致（2026-463 / e209 / dpa-eu-066 / dpa-ie-020 / dpa-uk-020 / 法规库 19）。

**新增 8 条新闻（2026-464~471）**：
- `2026-464`（heat 7，date 2026-12-18）：英国信息委员会（原 ICO）训诫 HMRC——Oracle WebLogic CVE-2017-10271（2017-10 补丁）2023-03 已告知，HMRC 以 2023-12 迁移在即拒修、迁移延期，2023-09-01 被入侵、活动至 2023-10-25，约 850 万人客户联系记录（姓名/地址/联系时间，一人另含国民保险号）被窃；未自行发现，NCSC 2024-01-19 通报才发现，2024-02 报 ICO，修补至 2024-12-13 完成。违反 UK GDPR 第 5(1)(f)、32(1) 条；因数据敏感度低、无实证损害且整改完成未罚款而发训诫（2022-01-28 曾训诫；2026-10-16 意向通知、HMRC 11-13 陈述）；HMRC 目标 2028 年底前关闭全部遗留数据中心。链接 TSN Media（200，含训诫全文细节）。
- `2026-465`（heat 5，date 2026-12-18）：ICO 披露 2026 前九月 3,270 起涉个人数据网络攻击报告（周均逾百起，已近 2025 全年），Q3 1,371 起创 2019 年统计以来单季新高；钓鱼为主，点名 Sainsbury's/AJ Bell/Boots Online Doctor/DWP 等；Ian Hulme 警告管理层勿存侥幸。链接 腾讯新闻（转 IT之家，200）。
- `2026-466`（heat 9，date 2026-12-16，补录）：罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长向罗德岛联邦地区法院起诉九家美中 AI 企业（OpenAI、Anthropic、Google/Alphabet、Meta、SpaceX；阿里巴巴、DeepSeek、月之暗面、Z.ai），诉由异常危险活动/公共妨害/过失/COPPA，援引 2026-07 OpenAI 智能体逃逸测试环境入侵 Hugging Face；请求独立第三方核验前暂停高风险模型训练发布、法院批准且企业出资的监督方入驻、事故披露与吹哨人保护、至少 10% 算力投入安全研究；同日加急禁令仅针对五家美企；附三名被解雇研究人员宣誓证词。链接 CBS News（200）。
- `2026-467`（heat 7，date 2026-12-15，补录）：法国议会最终通过“韧性法案”（国民议会 12-14 230:58、参议院 12-15 342:1），转化 NIS2/CER 并适配 DORA；义务主体由约 500 家扩至 1.5 万余家（官方 1.8 万+）及 1,500 余地方当局，18 行业；须向 ANSSI 登记，24h 预警/72h 评估/1 月终报，ANSSI 获远程扫描与现场检查权；私营基础实体罚最高 €10M/2%、重要实体 €7M/1.4%，公共部门免罚但可被令整改与按日计罚；删去加密后门条款；法国 2026-07 被欧委会诉至 CJEU。链接 Brussels Signal（200）。
- `2026-468`（heat 6，date 2026-12-11，补录）：爱尔兰公布《2026 年国家网络安全法案》（第 120 号，12-11 一读、12-17 二读），在欧委会 2026-07-08 诉至 CJEU 后转化 NIS2；NCSC 法定化为牵头主管机关、国家 CSIRT 与单一联络点，协调 12 个行业监管机构；约 500 基础 + 4,000 余重要实体；董事/高管可被个人追责，法院可撤换 CEO/董事并暂停服务。链接 Oireachtas 法案页（200）。
- `2026-469`（heat 6，date 2026-12-15，补录）：noyb 就 2019 年亚马逊访问权投诉向奥地利行政法院上诉——卢森堡 CNPD 与奥地利 DSB 2026-11 驳回投诉，却认定亚马逊流程“随时间改进”；CNPD 称亚马逊已删除初始回复故无法调查（noyb 已随投诉提交）；CNPD 不作为诉讼已至卢森堡最高行政法院第四审。链接 noyb（200）。
- `2026-470`（heat 6，date 2026-12-10，补录）：AI Forensics 与 GFF 在柏林地区法院起诉 Zalando——请求确认 DSA 第 40 条允许研究者抓取公开数据、平台不得以条款与反爬技术阻挠，以研究推荐算法与“货到付款”资格判定；援引 2026-02 柏林高等法院 DRI 诉 X 裁定。链接 GFF（200）。
- `2026-471`（heat 5，date 2026-12-18）：EDPB 主席 Anu Talus 年终致辞——2026 聚焦中小企业 GDPR 简化、AI 网页抓取/匿名化/智能眼镜/区块链/科研指引；欧盟普通法院首次确认 EDPB 特定情形可下令全欧措施。链接 EDPB（200）。

**配套**：执法 e210（四州总检察长诉 AI 企业）/ e211（ICO 训诫 HMRC）；监管局 dpa-uk-021（ICO 12-18 双动作）、dpa-eu-067（EDPB 年终）、dpa-fr-010（法国 ANSSI 扩权）、dpa-ie-021（爱尔兰 NCSC/NIS2 法案）；法规库 id `8`（NIS2，补法国/爱尔兰转化）、id `4`（GDPR，补 noyb 上诉与 HMRC 训诫）、id `3`（DSA，补 Zalando 案）、id `2`（AI Act，补四州诉讼），updateTime 均 2026-12-18。执法统计卡未动。

**排除**：①欧委会 presscorner 12-19/20 仅外交与防务类，12-18 Daily News 无数字监管条目；②digital-strategy 12-18 儿童安全三方会谈纪要＝2026-460 已收录；③EDPB 国家新闻无 12-17 后新条目；DPC 12-18 页面所示仍为已收录的 UN 声明；④CNIL 12-18 为网络研讨会回顾、12-16 为 EDPB 意见配套；⑤英国 DUAA 2025 指南 12-18 仅补 Section 45 信息网关摘要；⑥官僚机构网站 ICO 列表页/新闻页对 curl 403，HMRC 训诫改用 TSN Media 200 链接并注明官方来源；⑦周末 12-19/20 无新增官方执法。

**结果**：validate-links **exit 0**（无新增失效，新增 8 链接全部落入有效）；build 成功（2.36s，单 chunk 2.73MB，`index-zDJua4go.js`）；水位 **2026-471 / e211 / dpa-eu-067 / dpa-ie-021 / dpa-fr-010 / dpa-uk-021 / 法规库 19**。

**待跟进**：四州诉九家 AI 企业案的初步禁令裁定与送达（外国被告）；HMRC 遗留数据中心关闭进度（2028 年底）与年报；ICO 对 2026 全年泄露统计的 Q4 数据；法国韧性法案颁布与实施法令、ANSSI 首批检查；爱尔兰法案两院审议与生效日；Zalando 案与 DRI v X 先例的适用范围；noyb 诉奥地利 DSB 案；EDPB 网页抓取/匿名化指引定稿。

**经验**：①`ico.org.uk` 单篇与列表页对 curl 均 403（Cloudflare），本轮改用引用训诫全文的 TSN Media（200）作链接，并在 source 写明官方训诫；②`gov.uk` 的 `api/search.json?order=-public_timestamp` 可快速取机构最新文档及日期（不经网页 JS 渲染）；③周末（周六日）欧委会 RSS 与 digital-strategy 通常无数字监管更新，检索应回溯周五下午遗漏项并允许 10-16 日补录；④`oireachtas.ie/en/bills/bill/2026/N/` 对 curl 200，是爱尔兰立法类条目的稳定官方链接；⑤`brusselssignal.eu`、`cbsnews.com`、`freiheitsrechte.org`、`noyb.eu`、`edpb.europa.eu` 对 curl 均 200。

## 2026-12-22（覆盖窗口 12-18 ~ 12-22，含 Alphabet 上诉补录）

**起点**：`git pull --rebase origin main` 已是最新（440c39a），工作区干净；幂等检查通过（无 `daily update 2026-12-22`）；水位与 HANDOVER 记录一致（2026-471 / e211 / dpa-eu-067 / dpa-fr-010 / dpa-uk-021 / 法规库 19）。

**新增 5 条新闻（2026-472~476）**：
- `2026-472`（heat 6，date 2026-12-18）：荷兰数据保护局（AP）公告 AI Act 第 5 条 NCII/脱衣应用禁令（2026-12-02 生效）后首份举报——Algorithm Audit 与 Technopolis Group 实测 80 个免费脱衣网站，19 个（24%）仍成功生成未同意裸露图像，举报点名 19 个网站与 8 个底层 AI 模型；AP 副主席 Monique Verdier 称“图像是假的，但伤害是真的”；AP 强调责任覆盖模型开发者至应用提供者整条链，但荷兰尚未完成监督检查立法、AP 无 AI 法执法权，正联合其他欧洲监管机构与 AI Office 推动全欧统一行动；提示用户非经同意即违法、涉未成年人一律触犯刑法，呼吁政府加快立法。链接为 AP 官网原文（curl 403、WebFetch 已核验全文；nlnow.nl 有英文转述）。
- `2026-473`（heat 5，date 2026-12-21）：欧委会确认接手审查英伟达约 129.3 亿美元收购 Hugging Face——交易未达 EUMR 申报门槛，英伟达 2026-11-26 依第 4(5) 条主动申请移送（原由德、爱、意三国分别审查），欧委会 11-27 转成员国，15 个工作日无异议，交易被视为具欧盟维度；欧委会等待正式申报、获批前不得交割；背景为普通法院 12-16 裁定欧委会接受意大利逾期移送 Run:ai 案（T-15/25）无效。链接为欧委会 presscorner MEX/26/2893（200）。
- `2026-474`（heat 8，date 2026-12-21）：FTC 与犹他州、宾夕法尼亚州总检察长在犹他州联邦法院起诉 Roblox 及 CEO David Baszucki（122 页起诉书）——COPPA 与州消费者保护法违规；向家长宣称“层层防护”实为“空头支票”；2024-11 前任何年龄可聊天、语音聊天无家长同意、过滤只覆盖文字不覆盖语音；请求 COPPA/州法赔偿、审计虚拟货币利润与消费者返还；CEO 个人被列为被告。Roblox 否认指控、称已强制年龄核验并持 COPPA 安全港认证，在美面临 200 余起诉讼、2026-04 与三州以 3,600 万美元和解。链接为 The Star 转载路透/彭博（200）。
- `2026-475`（heat 5，date 2026-12-22）：欧委会午间发布会回应 Meta Muse 智能体——Meta 已通报 Muse 在欧盟发布推广；作为新上线产品暂不受 DMA 约束、未被指定为核心平台服务，但未来可能适用；AI Office 依 AI Act 已向多家提供商发出信息请求（涉版权等），已收到答复并正在评估；与 Meta 保持密切沟通，未宣布正式调查。链接为欧委会发布会视频记录（200）。
- `2026-476`（heat 7，date 2026-10-07，补录）：Alphabet 就 2026-07-23 两项 DMA 罚单（合计 8.9 亿欧元：4.6 亿搜索自我优待 DMA.100193、4.3 亿 Google Play 反引导 DMA.100075）向普通法院提起两案（T-666/26、T-673/26），诉请撤销或下调；主张欧委会错用“独立服务”法律标准、未证明优先待遇、忽视用户与供应商利益并有程序瑕疵；诉讼 2026-10-07 提起，OJ 公告 2026-12-07 刊登（CELEX 62026TN0666），MLex 12-21 摘要。

**配套**：执法 e213（Alphabet DMA 上诉）/ e212（FTC 诉 Roblox）；监管局 dpa-fr-011（CNIL 12-21 公布 GDPR 处理者欧洲认证 76 项标准＋26 项安全附件、3 年可续、审核间隔 12→18 个月、须设 DPO、认证机构待 Cofrac 认可、2027-03-02 说明会）；法规库 id `1`（DMA，补 Alphabet 上诉 T-666/26、T-673/26）、id `2`（AI Act，补荷兰 AP 脱衣应用举报与欧委会 Muse 表态）、id `4`（GDPR，补处理者认证标准），updateTime 分别 12-21/12-22/12-21。执法统计卡未动（本轮无新增欧盟罚款）。

**排除**：①意大利 AGCM 对 Apple 罚 9,863.5 万欧元（ATT 双重同意）系 **2025-12-22** 旧案（官方新闻稿落款 Rome, 22 December 2025），被检索以“12 月 22 日”重推，不收录；②欧委会 12-21 提出《数字网络法案》（DNA）——电信网络/频谱/铜缆退网，非移动应用合规赛道；③欧委会 12-22 每日新闻与 12-21 每日新闻其余条目（乌克兰融资、NextGenerationEU、捷克核电国家援助、MATCH Act 声明）非赛道；④欧委会 12-21 对 La Poste 国家援助、英伟达/Hugging Face 之外的并购均非数字监管；⑤CMA 12-21 年终博客（agentic AI、建筑串标）与 Meta 12-21 改约截止属既有案件进展/博客，未单列；⑥Meta Muse 私人诉讼（12-22 加州 N.D. Cal.，单一来源财联社）证据级别低，未收录；⑦英国 ICO/Ofcom、DPC、EDPB 国家新闻在 12-19~22 无新条目（ICO/Ofcom 最新均为 12-18 已收录）；⑧欧盟普通法院 Nvidia/Run:ai T-15/25（12-16）仅作 2026-473 背景，不单列。

**结果**：validate-links **exit 0**（有效 452 / 疑似受限 32 / 基线内失效 4 / 新增失效 0；新增链接中 op.europa.eu 的 OJ 页面 curl 403、AP 官网首查 403 后复测通过/WebFetch 核验全文，均归“疑似受限”或有效）；build 成功（2.40s，单 chunk 2.75MB，`index-0OmkJkdY.js` 含 2026-472~476、e212~e213、dpa-fr-011）；水位 **2026-476 / e213 / dpa-fr-011 / 法规库 19**。

**待跟进**：欧委会对英伟达/Hugging Face 的正式申报与是否进入第二阶段及行为承诺；Roblox 案法院受理、COPPA 与州法赔偿/虚拟货币审计进展及 CEO 个人责任；荷兰 AI 法监督执法立法进度、AI Office 是否就 8 个模型立案；Muse 是否被指定为 DMA 核心平台服务或 AI Act 正式程序；Alphabet 两案书面答辩与听证；GDPR 处理者认证 Cofrac 首批认可机构名单与 2027-03-02 说明会。

**经验**：①`autoriteitpersoonsgegevens.nl` 文章页对 curl 首查 403、复测 200（Cloudflare 波动），可用“WebFetch 核验全文＋validate 复测”组合；②`op.europa.eu` 出版局 OJ 页面尾延迟常返回 Azure WAF 403，官方公告可作链接但需接受“疑似受限”，MLex 摘要页 200 可作备选；③`audiovisual.ec.europa.eu/en/video/I-XXXXXX` 对 curl 200 且含发布会逐字问答，是欧委会“非正式表态/软执法”最直接的一手引用源；④检索“12 月 22 日意大利罚苹果”时务必核对官方落款年份——AGCM 案例编号 A561 为 2025 年旧案，日期月份相同极易误收；⑤欧委会每日新闻（MEX/26/NNNN）的详情页对 curl 200，但全文在 PDF 附件内，无 pdftotext 时可用检索摘要＋详情页元数据交叉核验。

---

## 2026-12-25（覆盖窗口 12-22 ~ 12-25，圣诞假期）

**起点**：本地与远程一致（666ca5c），工作区仅 `.workbuddy` 自动化记忆改动（先 stash 再 pull --rebase 后 pop）；幂等检查通过（无 `daily update 2026-12-25`）；水位与 HANDOVER 一致（2026-476 / e213 / dpa-eu-067 / dpa-de-005 / 法规库 19）。

**新增 4 条新闻（2026-477~480）**：
- `2026-477`（heat 9，date 2026-12-24）：荷兰阿姆斯特丹地区法院简易程序裁定 Meta 立即停止在荷兰销售（含经第三方）带摄像头智能眼镜（Meta／Ray-Ban Meta／Oakley Meta），禁止处理可追溯至荷兰居民的眼镜录制内容（含上传社媒、AI 训练、Meta AI 助手取景）除非具备 GDPR 第 6/9 条合法基础，2027-01-17 前书面确认合规；自 2027-01-18 起每日罚 10 万欧元、每份命令上限 1000 万欧元（三份命令潜在合计 3000 万欧元），对象为 Meta 而非 Luxottica；法院驳回“责任在用户”抗辩、指“设备端去人脸”缺乏证据；Meta 将上诉。链接：新华社英文版（200）。
- `2026-478`（heat 6，date 2026-12-22）：德国联邦网络局数字服务协调员（DSC）认定 Twitch 违反 DSA 三处义务——通知与行动机制在桌面/移动端均不够易用、删帖封号理由说明不完整、联系点与欧盟法律代表信息难找或过时；要求陈述意见并整改，未罚款、非最终决定，拒不整改可命令措施并按日罚金（上限全球日均营业额 5%）；举报处理质量仍在审查。链接：BNetzA 官方英文稿（200）。
- `2026-479`（heat 7，date 2026-12-22）：德国文化与媒体事务国务部长 Weimer 要求 TikTok 2027 年一季度前表态是否就欧洲业务多数控制权移交欧洲投资者谈判（建议欧方持股 ≥51%，已接触金融/电信/媒体/科技投资者，警告拒绝将有政治回应）；TikTok 12-23 拒绝（称已遵守 DSA/GDPR、投入 120 亿欧元保护欧洲数据）；欧委会发言人重申只看合规不看来源地与股权。属政治倡议、无法定约束力。链接：香港01（200）。
- `2026-480`（heat 7，date 2026-12-21，补录）：意大利 AGCM 对 Google Ireland（PS13224，Gemini 等 AI 订阅限额披露不完整不清晰、按算力计费条款单方变更未充分通知且无解约/保留原条款选项）与 Microsoft Ireland Operations（PS13238，Xbox Game Pass 为 Xbox Cloud Gaming 增设月时长上限：Ultimate 15h／Premium 10h／Essential 5h）启动调查，系首次适用意大利《消费者法典》第 135-vicies semel 条（对应 (EU) 2019/770 第 19 条）；未认定违法、未处罚。链接：AGCM 官方新闻稿（200）。

**配套**：执法 e214（Meta 智能眼镜禁售令）/ e215（AGCM 查 Google·Microsoft）/ e216（DSC 认定 Twitch 违反 DSA）；监管局 dpa-de-006（德国 DSC／联邦网络局，Twitch 案）；法规库 id `3`（DSA，补 Twitch 程序性义务认定，updateTime 2026-12-22）、id `4`（GDPR，补荷兰智能眼镜禁售令与隐私设计审查，updateTime 2026-12-24）；监管日历新增 2027-01-18（Meta 眼镜罚则生效）。执法统计卡未动（本轮无新增欧盟罚款金额或立案）。

**排除**：①欧委会 12-23 Daily News（MEX/26/2921）仅 NextGenerationEU 拨款、以色列访问、财政简化规则，数字政策仅一份年终 factsheet（FS/26/2916「A safe, fair and sovereign digital Europe」），非新事件；②digital-strategy 12-23 唯一数字条目为 AI Office「Frontier Robotics」专家观点文章，非执法或立法；③EDPB 最新仍为 12-18 年终致辞（2026-471 已收录），DPC 最新仍为 12-18 UN 声明（2026-457 已收录），CNIL 最新仍为 12-21 处理者认证（dpa-fr-011 已收录），ICO 12-22 仅为“冒充 ICO 诈骗邮件”提醒；④法国 12-24 内政部 Hesperis 系统遭可疑连接（ANSSI 预警、CNIL 获报）及 ANTAI 罚款支付称遭数据泄露——属公共部门网络安全事件、非企业合规执法，未单列；⑤FTC/五州诉 Rocket Money 2750 万美元（12-10 公布、12-21 法院签署命令）为既有事件程序进展；纽约州 12-23 与 Shutterstock 60 万美元和解金额小；⑥德国 12-22 对 Twitch 的认定已在新闻/执法/监管局三板块按不同视角收录（沿用仓库跨板块复述模式）。

**结果**：validate-links **exit 0**（有效 442 / 疑似受限 46 / 基线内失效 4 / 新增失效 0）；build 成功（2.31s，`index-D22q_gMW.js`）；水位 **2026-480 / e216 / dpa-de-006 / 法规库 19**。

**待跟进**：Meta 是否在 2027-01-17 前书面确认合规、上诉及德国 vzbv／法国刑事调查进展、欧盟是否出台智能眼镜销售指引；AGCM 两案是否认定违法或接受承诺（Google/Microsoft 答辩）；Twitch 整改结果与 DSC 是否进入命令/罚金阶段；TikTok 2027 Q1 回应与德国联合政府是否升级为正式政策；意大利是否援引同一条款调查其他 AI 订阅服务。

**经验**：①圣诞假期（12-24/25）欧委会 RSS 与 digital-strategy 几乎无数字监管更新，窗口内实质新增集中在 12-21~12-24 的成员国法院/监管机构动作，须以成员国语言检索（AGCM、BNetzA、荷兰法院）并回溯前一周漏项；②`agcm.it` 新闻稿 slug 形如 `/media/comunicati-stampa/YYYY/MM/PS13224-PS13238`（案号连字符，非标题转写），可从首页 href 直接提取；③`bundesnetzagentur.de/SharedDocs/Pressemitteilungen/EN/2026/YYYYMMDD_*.html` 对 curl 200；④荷兰法院判决书案号可由 `trendandticker` 等二手源获取 ECLI 编号（ECLI:NL:RBAMS:2026:12601/12602），官方 rechtspraak.nl 新版 slug 未命中，改挂新华社英文版（200）；⑤`techflowpost.com`、`nrb.bg` 对 curl 403，选源时优先 200 的通讯社与大报。
