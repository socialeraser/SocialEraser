# SocialEraser 官网 SEO 合规指南与降权风险应对

> 依据：Google Search Central《SEO Starter Guide》、《Creating helpful, reliable, people-first content》、垃圾内容政策（Spam Policies）、核心更新官方指引，以及 2026 年 8 月垃圾更新 / 12 月核心更新的公开信息。
> 分析对象：`packages/marketing-website/`（纯静态 HTML 站点，Cloudflare Pages 托管，主域 `socialeraser.app`）。
> 结论先行：**技术层 SEO 底座扎实，但存在一个结构性事实问题——为尚未上线的 3 个平台写了完整功能页和教程（约占全站 URL 三分之一），叠加 8 语言全量翻译，是当前最大的降权暴露面。**

---

## 目录

1. [现状盘点：已达标项](#一现状盘点已达标项)
2. [Google 的核心要求拆解](#二google-的核心要求拆解)
3. [降权风险点与应对](#三降权风险点与应对按优先级)
4. [2026 年 12 月核心更新的针对性策略](#四2026-年-12-月核心更新的针对性策略)
5. [关键页面逐页优化建议](#五关键页面逐页优化建议)
6. [执行清单（可勾选）](#六执行清单可勾选)

---

## 一、现状盘点：已达标项

对照官方指南逐条核查源码，以下项**已做对，无需改动**：

| 项 | 官方要求 | 现状 | 代码位置 |
|---|---|---|---|
| 唯一规范地址 | 同一内容只暴露一个 URL | 旧 `.html` URL 全部 301 到规范裸路径；canonical/hreflang/sitemap 三处同源，无 URL 分裂 | `_redirects`（6 个 leaf 页 + 5 个 guide 页逐条 301） |
| canonical | 每页声明规范地址 | 每页自引用 canonical，无跨页错指 | 各页 `<head>`，如 `platforms/youtube/index.html` L11 |
| hreflang 互指 | 多语言互指且指向真实 URL | 8 语言全量互指（en/zh/ja/es/fr/de/pt/ko）+ x-default；语言页位于 `/zh/`、`/ja/` 等子目录，URL 真实存在 | 各页 `<head>` L12–L19 |
| 内链结构 | 相关页面互链 | 首页导航/移动菜单/平台卡/Guides 卡三重内链；平台页有 BreadcrumbList | `index.html` L192–L219 |
| 内容体量 | 为人写内容而非薄页 | 5 篇指南每篇约 4,000 词，H1→H2 层级清晰，含备份提醒、边界说明、FAQ | `guides/*.html` |
| 真实数据信号 | 展示第一手经验 | 内容含可验证的实测数据（0.9 秒/项、1,000 条约 15 分钟），是天然 E-E-A-T 资产 | `index.html` FAQ、各平台页 |
| 诚实标注缺失 | 不夸大 | FAQ 明确写"不隶属 X Corp./任何平台"、"使用批量工具风险自负"；未写 `aggregateRating`（全站 0 处） | `index.html` L155、全站 |
| 隐私叙事差异化 | 内容独特价值 | "100% 本地运行、无密码、无 API key、可自行抓包验证" 是竞品页面没有的独特主张 | 全站统一叙事 |
| 301 与安全头 | — | Cloudflare Pages `_redirects` + `_headers`（CSP/HSTS/缓存策略齐全） | `_redirects`、`_headers` |
| 预渲染 | 爬虫能看到完整内容 | 纯静态 HTML，内容直接在源码可见，无 JS 渲染依赖 | 整站 |
| AI 搜索（GEO） | — | `/llms.txt` 已覆盖全部核心页面并带一句话描述，随功能更新维护即可 | `llms.txt` |
| 结构化数据 | 与可见文本一致 | SoftwareApplication / Organization / FAQPage / ItemList / HowTo / BreadcrumbList，内容与页面文本对齐 | 各页 `<head>` 尾部 JSON-LD |

**小结：技术基线全部达标，部分项（schema 与可见文本一致、诚实免责声明、真实数据叙事）比多数同类独立开发者站点更严格。风险不在技术层，在内容事实层。**

---

## 二、Google 的核心要求拆解

### 2.1 垃圾内容政策（2024–2026 演进）

2024 年 3 月起，三条政策并入核心垃圾政策体系，2026 年 8 月垃圾更新继续收紧：

1. **规模化内容滥用（Scaled Content Abuse）——本站结构性风险**
   - 定义：无论人写、AI 生成还是机翻，**以规模化方式大量产出对用户无独特价值的页面**。政策明确说「与是否使用自动化工具无关」。
   - 本站暴露面：18 个索引页/语言 × 8 语言 ≈ **144 个 URL**。其中**为未上线平台写的页面**（`platforms/youtube`、`platforms/instagram`、`platforms/facebook` + `guides/youtube`、`guides/instagram`、`guides/facebook`）= 6 × 8 = **48 个 URL，占全站三分之一**——这批页面描述的功能在 `extensions/`（仅 chrome-x、chrome-tiktok、edge-x、edge-tiktok）中不存在。
   - 非英语版本若质量差，信号会**整站拉低**，不是只扣那部分 URL。

2. **站点声誉滥用 / 过期域名滥用**
   - 本站不存在此形态，无需动作。

3. **链接垃圾（Link Spam）**
   - 应对红线：不做付费外链、不交换友链、不做 PBN。推广走 Chrome Web Store、开源 GitHub、真实社媒运营号即可。

### 2.2 核心更新官方指引

Google 对核心更新的标准说法是「无需针对性动作，持续产出高质量内容」。官方《帮助内容指南》自查清单映射到本站：

| 官方自查问题 | 本站现状 |
|---|---|
| 内容是否展示第一手经验 | ✅ 已有（0.9s/项等实测数据），但**缺少可见的"Last updated"日期**，新鲜度信号不外显 |
| 是否有明确署名与联系页 | ⚠️ 有 About/Support 页，指南无署名 |
| 同一搜索意图下是否更有价值 | ✅ 平台页（产品意图）与指南页（操作意图）分工清晰，无互相争抢 |
| 是否存在「为搜索量写」的页面 | 🔴 **是**——3 个未上线平台的页面/教程正是"为搜索量写"的典型形态 |
| 标题是否夸大 | ✅ 标题写实，无 clickbait |

### 2.3 结构化数据专项规则

- **与可见文本逐字一致**：FAQPage schema 内容必须与页面渲染文本一致——目前一致，保持"改文案必同步 schema"的纪律即可。
- **HowTo 富结果已下线**：Google 于 2023-09 全面移除。首页与各平台页的 HowTo schema 保留无害（AI 引擎仍会抽取步骤），**不要再投入精力优化它**。
- **FAQPage 富结果已收紧**：2023-08 起只对政府/健康类站点展示，本站只剩 AI 抽取价值。
- **红线**：任何页面在拿到真实商店评分之前，不得写 `aggregateRating`。

---

## 三、降权风险点与应对（按优先级）

### 🔴 风险 1：为未上线平台写了完整功能页与教程（最高优先级）

**机理**：`platforms/youtube|instagram|facebook` 和 `guides/youtube|instagram|facebook` 以"已上线产品"的口吻详列功能、FAQ、HowTo、step-by-step 教程，但 `extensions/` 目录只有 X 和 TikTok 四个扩展。首页 FAQ（`index.html` L156）明确说"X and TikTok are live. YouTube, Instagram, and Facebook coming"——**同一站点内部自相矛盾**。描述不存在的产品页面，在质量评估里等同于"误导性内容 + 门页"，48 个 URL 全量进入 sitemap，是整站信任的最大扣分项。

**应对**（三选一，按 ROADMAP 节奏定）：

1. **推荐：收缩为"即将上线"占位页**。未上线平台的 platform 页改为单屏 coming-soon 页（说明规划 + 邮件订阅/等待名单），并加 `noindex`；对应的 3 篇指南（每篇 4,000 词 × 8 语言）**暂时从 sitemap 移除 + noindex**，待扩展真实发布后再放开。工具上：`scripts/build-sitemap.js` 加一个 `UNSHIPPED` 目录过滤集合即可，HTML 模板加条件 meta。
2. 或者：若短期内（1 个月内）确定发布，则保留页面但首页 FAQ 先改口径，统一为"5 平台支持中"。
3. **无论哪种**：指南/平台页的 JSON-LD（SoftwareApplication 的 featureList、HowTo）随页面收缩同步调整，schema 描述不存在的产品比页面本身更糟。

### 🔴 风险 2：robots.txt 屏蔽了渲染资源

`robots.txt` 中 `Disallow: /assets/` 把 `styles.css`、`app.css`、全部图标挡在抓取之外。Googlebot 渲染时拿不到 CSS，移动优先索引下页面以"渲染残缺"状态被评估，直接影响质量判断；同时 sitemap 里 `image:loc` 指向 `/assets/` 下的 OG 图，与禁令自相矛盾。

**应对**：robots.txt 改为只拦截真正无需抓取的路径（如调试产物），放开 assets。本站无 admin/私有路径，可以直接 `Allow: /` 全放，或精确放行 `/assets/styles.css`、`/assets/app.css`、`/assets/icons/*`。

### 🟡 风险 3：x-default 全部指向首页（模板级 bug）

每个子页（如 `guides/twitter.html`）的 `<link rel="hreflang" x-default>` 都指向 `https://socialeraser.app/`，而非该内容的英文对应页（`https://socialeraser.app/guides/twitter`）。正确做法：x-default = 该内容的默认语言版本（通常英文）。现状会让 hreflang 集群校验失败（GSC 报 alternate 错误），削弱 8 语言互链权重。

**应对**：全站 HTML 由模板/脚本生成或批量维护——把 x-default 的 href 从写死的 `/` 改为与 canonical 同路径（en 版对应 URL），一次性脚本替换 144 个文件即可。

### 🟡 风险 4：8 语言全量翻译的规模化判定

**机理**：Google 的多语言质量系统跨语言评估。非英语版本若是机翻底子、无本地化补充，整站质量分被拉低。144 个 URL 里若一半"收录但永远不排名"，会摊薄整站信号。

**现状抽样**：日语版质量是合格的——标题、keywords、description 均本地化而非直译（`ja/guides/twitter.html`："ツイートを一括削除する方法"），不是简单机翻形态。其余语言（es/fr/de/pt/ko/zh）需按 GSC 数据逐语言验证。

**应对**（利用现有机制，无需新功能）：

1. **GSC 建立基线**：页面索引报告按语言前缀（`/zh/`、`/ja/`…）分组，统计"已抓取 - 尚未编入索引"占比。某语言 > 50% → 该语言收缩（从 sitemap/hreflang 移除，页面保留但 noindex）。
2. **收缩闸门落在 build-sitemap.js**：加 `LIVE_LOCALES` 数组，sitemap 与 hreflang 生成共用同一判定，收缩时改一处配置。
3. **本地化而非直译**：非英语版本补充目标市场独有内容（当地平台的界面差异、当地用户关心的合规问题），这是"独特价值"的最廉价来源。
4. **验收标准**：非英语指南让该语言使用者抽查 1 篇，能读通、术语对，才保留在 sitemap。

### 🟡 风险 5：sitemap lastmod 停滞 + 薄页混入

`scripts/build-sitemap.js` 的 `LASTMOD_DATE` 钉死在 `2026-07-07`，5 个多月未动，而内容实际在更新——永远不变的 lastmod 会被视为不可信信号。`/success`（装后欢迎页）是薄内容页，不该进 sitemap。

**应对**：

1. lastmod 改为取文件 git 提交日期（脚本内 `git log -1 --format=%cs -- <file>`），真实反映每次修订；脚本注释里的"统一日期"策略保留但每次发布时真实 bump。
2. `/success` 从 sitemap 移除并加 `noindex`（工具性欢迎页，无搜索价值）。

### 🟢 风险 6：E-E-A-T 外显不足

指南内容本身有经验数据，但页面无可见"Last updated"日期（仅 JSON-LD `dateModified: 2026-07-04`）、无署名。Google 对平台 UI 类教程的新鲜度极敏感——X/TikTok 界面常变，旧教程 = 失效内容。

**应对**：每篇指南正文顶部加"Last updated: YYYY-MM"（与 JSON-LD dateModified 同源）；About 页补开发者真人介绍（一句话背景即可）；平台 UI 大改时真实更新指南并 bump 日期。

---

## 四、2026 年 12 月核心更新的针对性策略

12 月核心更新（12 月 2 日开始滚动，约 12 月底结束；官方说明两点改进）：**更擅长理解长而复杂的查询** + **个性化搜索结果改进**。

### 4.1 长而复杂的查询正是指南页的主场

用户面对"清空数年社交历史"这类任务，搜索句天然又长又复杂（如 "will bulk deleting tweets get my account suspended"、"how to delete tweets older than 2019 without losing followers"）。落地动作：

1. **FAQ 问题改用真实问法**：现有 FAQ 多为短问句（"Is SocialEraser really free?"）。去 GSC「效果报告 → 查询」取实际触达的查询原话，把 FAQ 问题与 H2 措辞对齐这些长问法。
2. **一页完整回答一个复杂问题**：官方强调内容完整性。指南页已做到"备份 → 操作 → 过滤 → 安全 → FAQ"闭环，保持这个模式，**不要**把同一意图拆成多篇浅薄页（doorway 风险）。
3. **补决策型/场景型内容**：与平台页（卖功能）、指南页（教操作）错开意图，补"求职前清理社交历史"、"数字足迹清理"这类"为什么 + 怎么办"内容——无近义重复风险，且正好命中长复杂查询。

### 4.2 个性化带来的排名波动是常态

- 别为单日排名波动做反应；盯 GSC 周级趋势线。
- 长尾词排名会更分散，转化率（安装量）而非单一排名位次是更稳的北极星。
- **时序纪律**：rollout 结束（约 12 月底）前不做大改；改动在 2027 年 1 月核心更新开始前落地，结束后用 GSC 对比更新前后基线。

---

## 五、关键页面逐页优化建议

| 页面 | 建议动作 | 优先级 |
|---|---|---|
| `platforms/youtube` / `instagram` / `facebook`（×8 语言） | 未上线 → 收缩为 coming-soon 占位 + noindex，JSON-LD 同步收缩；或统一"已上线"口径（见风险 1） | **高** |
| `guides/youtube` / `instagram` / `facebook`（×8 语言） | 同上，发布前 noindex，从 sitemap 移除（48 个 URL） | **高** |
| `robots.txt` | 放开 `/assets/` 渲染资源 | **高** |
| 全站 x-default | 从 `/` 改为各页英文对应 URL，脚本一次性修正 | **高** |
| `scripts/build-sitemap.js` | lastmod 改真实修订日期；移除 `/success`；加 LIVE_LOCALES 闸门 | **高** |
| `guides/twitter` / `tiktok`（×8 语言） | 加可见 "Last updated" 日期；FAQ 问题对齐 GSC 真实查询词；平台 UI 变化时真实更新 | 中 |
| `/`（首页） | FAQ 与平台实际上线状态永远保持一致（现在是唯一说真话的页面，改版别改丢）；精简 meta keywords（Google 忽略，可删） | 中 |
| 各平台页 OG 图 | X/TikTok 已有专属图；YT/IG/FB 收缩后，上线时再补专属 1200×630 图（当前 TODO 保留） | 低 |
| HowTo / FAQPage schema | 不再投入维护；保留现状即可（AI 引擎仍抽取） | 低 |
| `/success` | noindex + 移出 sitemap | 中 |

---

## 六、执行清单（可勾选）

### 第一批（本周可做，小改为主）

- [ ] robots.txt 放开 `/assets/`，恢复 Googlebot 正常渲染
- [ ] 全站 x-default 修正为各页英文对应 URL（脚本批量替换 + 抽查 3 个页面）
- [ ] 未上线 3 平台的 48 个 URL 决策并落地（noindex + 移出 sitemap，或统一上线口径）
- [ ] `/success` noindex + 移出 sitemap
- [ ] build-sitemap.js lastmod 改为 git 修订日期，随本次发布 bump 一次

### 第二批（内容策略，持续）

- [ ] GSC 建立基线：页面索引报告按语言前缀统计"已抓取-尚未编入索引"占比，每月复核
- [ ] 按 LIVE_LOCALES 闸门收缩零收录语言；非英语指南母语者抽查
- [ ] 指南加可见 "Last updated"，与 JSON-LD dateModified 同源维护
- [ ] FAQ/H2 措辞对齐 GSC 真实查询原话；补 1–2 篇场景型长问题内容
- [ ] 12 月核心更新结束后（约 12 月底）用 GSC 对比更新前后基线

### 红线（禁止项，随时自查）

- ❌ 不为凑平台数量/语言数量保留"描述不存在产品"的页面
- ❌ 不做付费外链 / 交换友链 / PBN
- ❌ 不写 `aggregateRating`（直到 Chrome Web Store 有真实可引用评分）
- ❌ schema 内容不得与页面可见文本不一致（改文案必同步 JSON-LD；收缩页面必同步收缩 schema）
- ❌ 不批量生成无真实功能支撑的教程页——**先有扩展，再有页面**
- ❌ 核心更新滚动期间（12/2–12 月底）不做大规模内容/结构调整

---

## 参考来源

- [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Spam Policies](https://developers.google.com/search/docs/essentials/spam-policies)（scaled content abuse / link spam）
- [Google Core Updates guidance](https://developers.google.com/search/docs/appearance/google-search-ranking-updates)
- [Creating helpful, reliable, people-first content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google Search Status Dashboard](https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history)（2026 年 12 月核心更新：12 月 2 日开始，聚焦长复杂查询与个性化；2026 年 8 月垃圾更新：8 月 18 日开始，全球全语言）
- Search Engine Land / PPC Land / Wireboard 2026 年 12 月核心更新报道

---

*文档生成时间：2026-12-19。下一次复核建议：2026 年 12 月核心更新滚动完成（约 12 月底）后，用 GSC 对比更新前后的收录与排名基线，并复核风险 1 的平台上线状态。*
