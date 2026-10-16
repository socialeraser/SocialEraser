# SocialEraser — 项目经验 (lessons-learned)

> 本文件对应 `README.md` 中长期引用但**此前缺失**的 `docs/lessons-learned.md`。
> 建立日期: 2026-10-16(从 README 的「Project Experience」一节恢复)。
>
> 跨项目成立的经验在全局 agent `MEMORY.md`, 本文件只留**绑定本项目的具体坑**。

## 为什么要有这个文件

`README.md` 里有 3 处引用本文件(`## Project Experience`、`Last six practical cases`、
`Why not jest?` 段), 但文件一直不存在 —— 5 条核心原则只以列表项的形式活在 README 里。
**README 一改写, 这些原则就没了。** 本文件是它们的正式落点。

本文件很小(约 4 KB), **可以整读**, 不需要 grep。

---

## 5 条核心原则

### 1. KISS > 过度设计

**能用 5 行做完的, 别写 50 行。**

代价不是代码行数, 是**接手的人要验证的假设数量**。
一个 50 行的通用抽象里通常藏了 10 个「为将来考虑」的分支, 而每个分支都是一个
「这里为什么这么写」的疑问。**简化代码是简化理解成本, 不是打字成本。**

### 2. 状态变化走 sticky, 不是 poll

**检测一次就缓存, 唯一的翻转信号 = 明确的用户动作。**

反面案例(本项目真实发生): 登录态检测里叠了「sidebar 10s 重试循环」+「静默轮询」两层,
**这两层本身就是误判来源** —— 它们会把「还没加载完」误报成「未登录」。
最终改成 sticky 状态机才根治: `content.js` 维护 `cachedIsLoggedIn`, 一次正向检测后锁定,
只有 `checkIsLoginPage()`(URL 进入登录页)能翻转。

**为什么轮询是错的**: 轮询把「暂时没测到」和「确实没有」混成同一个状态。
sticky 把两者分开 —— 未确认 / true / false 是三个态, 不是两个。

### 3. 状态机要有 3 个态: `null`(未确认) / `true` / `false`

只有 2 个态时, 「还没测到」必然被折叠成「否」。
于是启动瞬间所有依赖该状态的 UI 都会先闪一次错误态 —— 用户看到的就是「界面自己乱跳」。

检测信号: 代码里有 `let cached = false` 这种**初始化即断言**的写法。

### 4. 选择器不可信 —— 必须有语义锚点

**不能全靠 `data-testid`。** X 的 UI 一改版, 整套 `data-testid` 就可能漂移或消失。

优先级: **href / URL 片段 / ARIA role** > 稳定的 class 片段 > `data-testid` > 可见文案。
文案最不可靠 —— 它是 i18n 的, 一换语言就漏(本项目支持 8 语种)。

配套手段: **远程 config**(`config/*.json`)让选择器可以在不发版的情况下热修,
但**远程 config 是止血带不是解决方案** —— 别让它变成选择器永久漂移的借口。

### 5. 删代码就是改进

**fallback 重试 / 静默轮询 / 旧 API 兼容 shim 需要定期复查。**

真实案例: `runCleanupWithRetry` 在 0 命中时会无条件 sleep 4s 再跑一遍,
和 `waitForArticles(3000)` 的职责重复。结果 0-likes 用户每页跑两遍,
likes + bookmarks 加起来把 22 秒里的 8 秒浪费掉了。**直接删掉, 不是调参数。**

**判别标准**: 一段代码如果存在的原因是「以前出过 bug」而不是「现在有需求」, 它就该被删。
兼容 shim 尤其危险 —— 它会变成事实上的架构, 所有人都开始依赖它。

---

## 6 个实战案例

| 案例 | 问题 | 修法 | 防回归 |
|---|---|---|---|
| 登录态检测 | 重试 + 轮询两套逻辑互相打架 | sticky 状态机 | `scripts/verify-login-detection.js` (37 asserts) |
| cleanup 重复执行 | `runCleanupWithRetry` 与 `waitForArticles` 职责重叠 | 删掉 retry, cleanup 只跑一次 | `scripts/verify-no-retry.js` (14 asserts) |
| sidepanel 元素漏绑定 | 新加的 4 个元素没在 `afterLangLoaded()` 里绑 `els.xxx`, 子选项永远不显示, **且不报错** | 补绑定 + 加断言 | `scripts/verify-sidepanel-bindings.js` (6 asserts) |
| dailyUsage 竞态 | 读-改-写并发 | 单飞串行链 `_dailyUsageChain` | `scripts/verify-daily-usage-chain.js` (9 asserts) |
| processTweets 增量设计 | — | 双模扫描 + 8 语种固定检测 | `check-schema.js`(含 `moreButtons` 数组升级) |
| setConfig 字段合并 | 远程 config 缺 key 时整包替换 DEFAULT | 逐层浅合并 `_mergeConfig` | `scripts/verify-setconfig.js` (13 asserts) |

---

## 为什么用 grep 脚本而不是 jest

本项目的 verify 脚本是 **grep 源码 + `assert()` + `process.exit(0/1)`** 的纯静态扫描,
不是单元测试。理由:

- **跑得快, 零依赖**(不需要 jsdom)
- **容易写「防 X 改版」类型的锁**: 直接扫源码里有没有残留的旧选择器 / 旧的 retry 调用,
  而不是断言函数返回值 —— 函数测试挡不住「有人又加了一个 fallback」
- **13 个脚本 + check-schema** 统一入口 `npm test`(`scripts/run-verify.js`)

**核心思想: 断言比注释活得久。** 注释会在改代码时被删掉或变成谎言,
而「源码里不准出现 `runCleanupWithRetry`」这条断言会一直生效。

---

## 一条已经提升到全局记忆的经验

**目标站校验 `event.isTrusted` 时, content script 派发的所有合成事件都会被静默拒绝。**

X 的 Messages 列表只允许**右键**打开删除菜单, 且监听 `contextmenu`/`mousedown` 时校验
`isTrusted`。四种派发方式(`dispatchEvent` / `mousedown`+`mouseup`+`contextmenu` /
完整 PointerEvent 序列 / ...)全部 `isTrusted=false` 被忽略 —— **不报错, 只是「点了没反应」**。
只有 CDP 内核命令 `Input.dispatchMouseEvent` 有效。

这是**跨项目**教训(任何浏览器自动化都可能撞上), 已提炼后放进全局 agent 记忆。
本项目侧的结论: Messages/DM 功能在不发版拿到 `debugger` 权限的前提下**不可实现**;
其余类型(推文/点赞/书签/关注)用普通 `.click()`, 不受影响。

---

## 新增条目的规矩

- 踩到新坑 → **加到这个文件**, 不要加到全局 agent 记忆
- 如果坑的内核是「换个项目也成立」的判断方法 → 那部分提炼后进全局, 这里保留现场细节
- 记得**同时补 verify 脚本**, 否则下一个人会重新踩一遍
