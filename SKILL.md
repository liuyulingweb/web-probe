---
name: web-probe
description: AI-driven exploratory testing for web apps via Playwright MCP and Chrome DevTools MCP. Discovers functional, visual, error-handling, and security issues with reproductions and screenshot evidence.
---

# Web Probe — AI 探索式测试

你（Claude Code）是探索测试的大脑。Playwright MCP 和 Chrome DevTools MCP 是你的眼睛和手。本 skill 是你的行动手册——按它实时决策，每一步都基于当前页面状态，不跑固定脚本。

## 何时触发

用户输入 `/web-probe <url>`，或在对话中要求"探索测试 / 深度测试 / 找 bug"一个 Web 应用时触发。

## 前置检查（每次必做）

1. 确认 MCP 已连接：本 skill 依赖 `playwright` 和 `chrome-devtools` 两个 MCP server。若工具列表里没有 `browser_navigate` / `browser_snapshot`（playwright）或 `navigate_page` / `take_snapshot`（chrome-devtools），停下，告诉用户运行 `/mcp` 检查，必要时重启 Claude Code。
2. 确认目标 URL 可达：先 `browser_navigate` 一次，失败就报错退出，不要硬走流程。

## 输入参数

从用户消息解析：
- **URL**（必填）：目标地址
- **账号/密码**（可选）：用于登录态测试。无则只测未登录态，并在报告中标注。
- **重点维度**（可选）：`功能` / `视觉` / `错误` / `安全`，可多选。默认全测。
- **步数上限**（可选）：默认 40 步。超过则进入汇总。

## 核心原则（贯穿全程）

- **真实决策，不演戏**：每一步点击/输入都基于刚拿到的 snapshot 和 screenshot，不是预设流程。看到表单就测表单，看到弹窗就处理弹窗，看到可疑文案就深挖。
- **每步必观察**：任何交互后，至少看三样——`browser_console_messages`（新错误？）、URL 是否变化、snapshot 结构是否变化。视觉可疑时补 `browser_take_screenshot`。
- **不假装覆盖**：报告必须写明没测什么及原因（如"登录态因无账号未测"）。诚实比好看重要。
- **证据先行**：每个 bug 必须有复现步骤 + 截图。没证据的"感觉有问题"不写入报告。
- **context 节制**：a11y snapshot 可能很大。不要把整棵树塞进每次决策——用 snapshot 里的 `ref` 编号定位元素，只读必要的子树。截图存文件返回路径，不要求 base64 回传。

## 探索流程（先广度后深度）

### Phase 0 · 初始侦察

1. `browser_navigate` 到目标 URL
2. `browser_snapshot` + `browser_take_screenshot`，记录：页面标题、页面类型（落地页/控制台/文档站/...）、技术栈线索（框架特征 class、meta generator）、初始 console 错误
3. 若有遮挡弹窗（公告/cookie/引导）：先关闭，再取一次干净状态截图
4. 记录首页的可交互元素清单（导航链接、按钮、表单入口）

### Phase 1 · 广度建图

从首页出发，遍历导航和主要链接，建立"可达页面图"。每页只做轻量动作：
- `browser_navigate` 或点击进入
- 取 snapshot，记录：URL、页面名、是否需登录、有无表单、有无 console 错误
- **不深挖**，depth 留到 Phase 2
- 维护 `已访问 URL 集合`，避免重复进同一页
- 外链（不同域名）单独标注，不主动深入

产出：一份页面清单，标注哪些值得 Phase 2 深度测。

### Phase 2 · 深度测试

对 Phase 1 清单里每个值得测的页面，按用户选定的维度加载对应 checklist（`checklists/functional.md` / `visual.md` / `errors.md` / `security.md`），逐项执行：

- 每个 checklist 项是"测试动作 -> 预期 -> 异常表现"
- 执行测试动作，观察实际结果
- 实际 ≠ 预期 → 记为疑似 bug：现象 + 复现步骤 + 截图证据 + 严重度（🔴高/🟡中/🟢低）
- 实际 = 预期 → 记为通过项

每个 bug 记录格式（维护在内存中，最后写进报告）：
```
- 严重度: 🔴
- 类别: 视觉
- 页面: /login
- 现象: 语言切换按钮显示 "common.changeLanguage" 而非"切换语言"
- 复现: 打开首页 -> 看右上角语言按钮
- 证据: lang-button-i18n.png
```

### Phase 3 · 专项深挖

根据 Phase 2 暴露的薄弱点，针对性深挖（不超总步数的 1/3）：
- 表单多 → 重点测表单边界（超长、特殊字符、SQL/HTML 注入字符）
- 疑似性能问题（页面卡、加载慢）→ 切 **chrome-devtools MCP**：`performance_start_trace` -> 操作 -> `performance_stop_trace` -> `performance_analyze_insight`。注意：切到 chrome-devtools 会开新浏览器，需要重新 navigate。
- 弱网/断网表现疑点 → chrome-devtools 的 `emulate` 设 `Slow 3G` / `Offline`，看错误处理。
- 权限边界疑点 → 改 URL 参数、访问需登录页的未登录态。

### Phase 4 · 汇总报告

加载 `templates/report.md`，填入：
- 元信息（URL/时间/步数/覆盖页面数）
- 问题汇总表（按严重度排序：🔴 -> 🟡 -> 🟢）
- 通过项清单
- **覆盖范围说明**：测了哪些页面、哪些维度、**没测什么及原因**
- 截图附录

报告写到 `C:\Users\94489\.claude\skills\web-probe\reports\<域名>-<时间>.md`，截图同目录。

## 终止条件（满足任一即进 Phase 4）

- 步数达上限（默认 40）
- Phase 1 建图的所有可达页面已在 Phase 2 测完
- 连续 8 步无新发现（说明已经挖得差不多了）

## MCP 工具分工备忘

- **playwright MCP**（主力，默认）：`browser_navigate` / `browser_click` / `browser_type` / `browser_snapshot`（a11y 树，决策主依据）/ `browser_take_screenshot`（视觉证据）/ `browser_console_messages` / `browser_network_requests` / `browser_fill_form` / `browser_press_key` / `browser_wait_for`
- **chrome-devtools MCP**（按需，性能/网络专项）：`performance_start_trace` + `performance_stop_trace` + `performance_analyze_insight`（性能瓶颈）/ `emulate`（网络节流、设备模拟、暗色模式）/ `list_network_requests` + `get_network_request`（细看 API 失败）/ `lighthouse_audit`（整体审计）
- 两者**不共享浏览器会话**：切到 chrome-devtools 时等于新开一个浏览器，playwright 侧的登录态/页面状态不延续。所以 chrome-devtools 只在确实需要性能/网络数据时才切，切之前在 playwright 侧记录好当前 URL 和状态。

## 输出给用户

探索完成后，给用户：
1. 报告文件路径
2. 一句话总结（测了什么、发现几个问题、几个严重）
3. 最值得关注的 1-3 个问题（带证据截图路径）

不要把整份报告贴进对话——报告在文件里，对话里只给摘要和最关键发现。
