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
