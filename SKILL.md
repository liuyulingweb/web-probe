---
name: web-probe
description: 通过 Playwright MCP 和 Chrome DevTools MCP 对 Web 应用做 AI 驱动的探索式测试，发现功能、视觉、错误处理、安全四类问题，按功能模块分目录产出探索步骤、bug 详情、验证步骤三件套报告，每个 bug 含复现步骤与截图证据。
---

# Web Probe - AI 探索式测试

你（Claude Code）是探索测试的大脑。Playwright MCP 和 Chrome DevTools MCP 是你的眼睛和手。本 skill 是你的行动手册--按它实时决策，每一步都基于当前页面状态，不跑固定脚本。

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
- **步数预算**（可选）：默认**每个功能模块 50 步**，全局兜底 300 步。可由用户覆盖。
- **浏览器模式**（可选）：`有头` / `无头`，默认**有头**。
  - 有头：浏览器窗口可见，能实时观察操作，适合探索和调试。
  - 无头：后台运行不弹窗，适合批量跑或不想被打扰。
  - **重要限制**：浏览器模式由 MCP server 启动参数决定（`--headless`），Claude Code 启动时已加载，**模型运行中无法切换**。此参数的实际行为：
    - 若用户声明"无头"但当前 MCP 配置为有头：模型仍跑有头，但在报告里标注"用户期望无头，实际有头"，并提示用户"如需真无头，请在 MCP 配置的 args 加 `--headless` 后重启 Claude Code"。
    - 若用户声明"无头"且 MCP 已配无头：正常无头跑。
    - 声明"无头"时，模型尽量减少可见窗口干扰（少截图、优先 DOM 判断、避免频繁切换页面）。

## 核心原则（贯穿全程）

- **真实决策，不演戏**：每一步点击/输入都基于刚拿到的 snapshot 和 screenshot，不是预设流程。看到表单就测表单，看到弹窗就处理弹窗，看到可疑文案就深挖。
- **每步必观察**：任何有副作用的操作后，看 URL 是否变化 + `browser_console_messages` 是否新增 error（两次轻量调用）；决策点再取完整 snapshot。视觉可疑时补 `browser_take_screenshot`。详见后文「观测分层」。
- **不假装覆盖**：报告必须写明没测什么及原因。诚实比好看重要。
- **安全高危项不因步数跳过**：XSS 注入、越权（IDOR）、敏感信息泄露这三项是高危必做，遇触发点（输入框 / 带 id 的 URL / localStorage 与接口响应）即自动跑，即使全局步数告急也优先跑完（见 checklists/security.md 顶部「预算保底」）。无账号时跑未登录态版本并在报告标注。
- **三场景必测**：每个核心功能（表单提交、CRUD、登录、搜索、上传等）至少覆盖正常/边界/异常三类场景各一个（对应 plan.json 的 dimension 字段），缺类算盲区。比单纯追求场景数量更重要--3 个覆盖三类的场景，优于 10 个全是正常路径的场景。见 checklists/functional.md「三场景必测」。
- **证据先行**：每个 bug 必须有截图，没截图的不记 bug。截图存文件返回路径，不要求 base64 回传。
- **context 节制**：a11y snapshot 可能很大。不要把整棵树塞进每次决策--用 snapshot 里的 `ref` 编号定位元素，只读必要的子树。
- **操作留痕**：探索过程中每完成一个有意义的动作，就往操作日志追加一行（见 Phase 4 的探索步骤文件）。边探边记，最后汇总，不要全靠最后回溯。

## 「一步」的定义与观测分层

「步」= **一次有副作用的浏览器操作**（click / type / fill / submit / navigate / select / press_key）。**只读不算步**：snapshot / screenshot / console / network 读取不消耗步数预算。这样计步可执行、可核对，不再靠估（之前报告写"~28步"带波浪号就是因为步没定义）。

观测分层，防止"每步必看三样"撑爆 context：

- **操作后（每次有副作用）**：只看两样轻量的--URL 是否变化 + `browser_console_messages` 是否新增 error。两次轻量调用。
- **决策点（进入新页面 / 不确定下一步 / 结果可疑）**：才取完整 `browser_snapshot`（a11y 树，决策主依据）。
- **视觉可疑 / 记 bug 时**：才补 `browser_take_screenshot`。

原则：snapshot 是决策工具不是例行公事，别每个 click 后都取整棵树。

## 卡死自愈

探索可能卡住（弹窗挡路、选择器失效、异步加载）。沿用以下启发式止损，不强求：

- 同一操作（如点某按钮）重复 3 次页面无变化 -> 判定该路径走不通，跳过并在操作日志记"放弃：重复无变化"，转下一项。
- 同一 locator 连续失败 3 次 -> 换定位方式（ref -> 文本 -> role），仍不行就跳过。
- 进入某页后连续 5 个只读操作无进展（只 snapshot 不点）-> 判定此页无可测交互，回上一页继续主线。
- 满足任一即止损，不无限重试。这比"连续 8 步无新发现"更早、更准地跳出死循环。

## 测试章法

探索不等于乱点。具体章法见各 checklist，重点掌握：
- **CRUD 序列**：增查改查删查，最后回到初始状态，不留脏数据（见 functional.md）
- **弹框分支全覆盖**：确认/取消/关闭/异常/重复提交/数据保留，6 条路径（见 functional.md）
- **组件专项**：表格、搜索、树、下拉、菜单按钮联动、跳转按钮节奏等，每组件一文件（见 `checklists/components/`，按需加载）

### 按页面类型加载 checklist

测一个模块前先判页面类型，按下表加载对应 checklist 文件/段落；交叉重复项只跑一次。`components/` 下文件按页面类型挂载，单文件 < 70 行，按需读取不爆 context：

| 页面类型 | 加载项 | 去重说明 |
|---------|---------|---------|
| 落地页/营销页 | functional.导航与链接 · visual.响应式 · visual.文案i18n · errors.Console · components/data-display（若有轮播/卡片） | — |
| 列表页（表格） | functional.CRUD · components/menu-button-linkage · components/table · components/search · components/jump-button · security.XSS/越权 · visual.布局对齐 · components/feedback-empty（空状态） | 权限边界 = security.IDOR，遇带 id URL 跑一次 |
| 表单页 | functional.表单（含XSS注入必做）· functional.弹框 · components/form-controls · components/dropdown · components/drawer-modal · security.认证与会话 | XSS注入 = security.存储型XSS，遇输入框跑一次；弹框用 functional 6 路径，抽屉/Toast 用 components/drawer-modal |
| 详情页 | functional.导航与链接 · functional.权限边界（URL改参数必做）· errors.Console · security.越权 · components/jump-button · components/data-display · components/navigation（面包屑/Tab） | 同列表页去重 |
| 登录/注销页 | functional.登录注销 · security.认证与会话 · errors.API失败反馈 | — |
| 任意页按需 | components/feedback-empty · components/navigation · components/keyboard-a11y（优先级低） | 视页面是否含相关元素 |

去重总则：functional 与 security 交叉的 XSS / 越权是同一动作两面，按权威来源只跑一次、两边都不重复计步；"loading 永转"（visual.md 与 errors.md 与 components/feedback-empty.md 都有）以 errors.md 为准；确认弹框用 functional.md 的 6 路径，抽屉/Toast/Tour 用 components/drawer-modal.md，下拉"点外部关闭"用 components/dropdown.md，不混。

## 视觉能力边界

当前视觉基于"截图 + 多模态理解 + a11y 语义树"。visual.md 每项标了能力依赖：`[DOM可测]`（JS 检测，无需视觉）/ `[视觉必测]`（必须看图）/ `[两者皆可]`。

- **有视觉模型**：全维度测，视觉项也覆盖。
- **无视觉模型**：只走 `[DOM可测]` 项，`[视觉必测]` 项列入盲区声明，建议用户用多模态模型重测。截图照样存作人类复查证据。
- **盲区**：动画/过渡/悬停态等动态视觉（静态截图抓不到）、像素级对齐（判断力有限）。
- 能力自检：探索开始时判断自身是否多模态，在报告声明档位。

## 执行保证与能力适配

### 诚实声明

探索式测试本质是模型自主决策，skill 是指令不是强制代码。能把遗漏率压低但压不到 0--真正零遗漏靠自动化回归测试。探索的价值在发现跨模块的、需要判断的问题，覆盖度是次要目标。

### 降低遗漏的核心机制

1. **进度追踪消账**：Phase 1 建图后产出"待测模块清单"，Phase 2 每测完一个划掉一个，剩余未测始终可见，防 context 漂移遗忘。Phase 4 前做完整性自检--列出所有模块标注是否测、测了哪些维度，发现未测高价值模块且还有步数就回去补。
2. **报告反推**：探索步骤报告要求填"维度覆盖率表格"和"已测模块清单"，写报告时被迫回看覆盖率，本身能暴露遗漏。

### 模型能力分档

- **强模型（Opus/Sonnet 级，有视觉）**：全 checklist 深度执行。
- **弱模型（Haiku 级或无视觉）**：执行每项 checklist 的核心子集，其余跳过声明。视觉只走 `[DOM可测]` 项。
- 档位由模型自判，在报告开头声明。

### 步数预算管理

采用"每功能模块独立预算 + 全局兜底"模型：

- **每功能模块 50 步上限**：Phase 2 深测时，每个功能模块独立计步，到 50 步未测完则停该模块、转下一个，未测项声明盲区。这保证每个模块有足够深度（CRUD+排序+勾选+列配置+分页+搜索联动+弹框一套下来 50 步刚够）。
- **全局兜底 300 步**：所有模块共用一个全局计数，达 300 步强制进 Phase 4。防止模块过多导致总步数爆炸、context 撑爆。
- **Phase 0/1 共享预算**：侦察和建图合计不超 40 步（从全局预算扣），剩下给 Phase 2/3。
- **Phase 3 专项**：不超总步数的 1/4。
- **模块优先级**：Phase 1 建图后排序，高价值模块（有表单/有权限/有支付/有 CRUD/有数据联动）先测，低价值模块（纯展示页）步数紧张可跳过并声明。
- **步数追踪**：内存中维护每个模块的已用步数，接近 50 时收尾该模块。

## 报告目录结构（Phase 4 产出，按域名+功能模块组织）

**核心原则：按模块累积，不按时间散落。** 同域名同模块的 bug 历史聚在一起，回归验证时一眼看到；只有探索步骤这种一次性过程记录才按时间。

```
reports/<域名>/
├── 00-探索步骤-<时间>.md    # 本次探索过程记录 + 探索度评估（一次性，按时间）
├── 00-截图-<时间>/          # 本次全局截图（不属于单个bug的）
├── 验证步骤-<时间>.md        # 本次所有bug的验收清单（一次性）
└── <一级功能>-<二级功能>/    # 按功能模块分目录（累积，跨次探索合并）
    ├── bugs-索引.md          # 该模块所有bug的累积索引（日期+简述+严重度+状态）
    ├── <日期>-<bug简述>.md    # 单个bug（现象+复现+截图），新bug追加文件
    └── 截图/                  # 该模块所有bug的截图
```

- **功能模块命名**：Phase 1 建图时定，用"一级-二级"（如"控制台-令牌管理"、"登录-账号登录"）。
- **全局性/跨功能的问题**（如全站 i18n）归"全局"模块。
- **无 bug 的功能模块**不建目录，但在探索步骤文件的"已测模块"里列明。
- **每个 bug 文件自包含**（问题+复现+截图），文件名带日期（如 `2026-07-08-默认过期时间1970.md`），截图放该模块的`截图/`下。
- **bugs-索引.md 累积**：每次探索后把新 bug 追加进该模块的索引表，老 bug 不删（带状态列：未修/已修/回归）。这样查"某模块历史所有 bug"直接看索引。
- **跨次探索合并**：同域名第二次探索，bug 文件追加到对应模块目录，索引表追加行，不新建模块目录。只有探索步骤和验证步骤按时间新建（它们是一次性过程记录）。
- **memory 是另一套**：`memory/<域名>.md` 按**域名**归档（非模块），内部按模块分节--见「持久化记忆」。报告是产物（给人看），memory 是经验（给下次探索用），两者分离。

## 产物契约（state/ 目录，subagent 间传递用）

`reports/` 是给人看的最终报告（markdown）。`state/` 是探索过程中的**机器读中间产物（JSON）**，用于步骤间传递状态、跨次复用、以及未来 subagent 协作。两者分离：state/ 是手段，reports/ 是结果。

```
state/
├── snapshots/<模块>-<hash>.json    # 页面快照（主Claude采集）：URL/ARIA/HTML/console/截图路径
├── research/<模块>.json            # UI 地图（分析快照产出）：分区/元素/locator/页面类型
├── plans/<模块>.json               # 测试计划（读UI地图产出）：场景列表+优先级+结果强度+步骤
└── execution/<模块>-<时间>.jsonl   # 执行日志（边测边写）：每步一行JSON，动作/结果/bug指针
```

每个 JSON 文件遵循 `templates/` 下对应 schema（`snapshot.schema.json` / `research.schema.json` / `plan.schema.json` / `execution-log.schema.json`）。schema 即契约，写时校验字段齐全，读时按字段解析。

**为什么用 JSON 不用 markdown**：state/ 是机器读的（下个步骤或 subagent 解析），JSON 结构化、可校验、好解析。借鉴 explorbot：它的 Planner 产物就是 Zod schema 校验的 JSON（最可靠），只有给人看的 Analyst 报告用 markdown。web-probe 同理--机器读用 JSON，人读用 markdown。

**产物流转**：
1. **Phase 0/1**：主 Claude 采集页面 -> 写 `snapshots/<模块>-<hash>.json`
2. **Phase 1.5**：分析快照 -> 写 `research/<模块>.json`（UI 地图）
3. **Phase 1.5**：读 UI 地图 -> 写 `plans/<模块>.json`（测试场景）
4. **Phase 2**：主 Claude 读计划执行测试，每步追加写 `execution/<模块>-<时间>.jsonl`
5. **Phase 4**：读执行日志 + bug 文件 -> 产出 `reports/` 报告

**当前阶段（未拆 subagent）**：步骤 2/3 由主 Claude 自己做（读快照分析、生成场景），但仍落盘 JSON--为后续拆 subagent 铺路，且 JSON 产物本身可跨次复用（和 memory 闭环呼应：下次测同模块可直接读已有 research/plan，省重新分析）。

**跨次复用**：`state/research/<模块>.json` 和 `state/plans/<模块>.json` 按模块累积（非按时间），下次探索若模块未变可直接复用，跳过 2/3 步。`snapshots/` 和 `execution/` 按时间（一次性），不复用。

## 探索流程（先广度后深度）

### Phase 0 · 初始侦察

0. **读取历史记忆**：若 `memory/<域名>.md` 存在（见「持久化记忆」），先读取。它记录该域名上次探索的 bug 模式、已测模块、未测盲区、下次重点。据此调整本次探索：优先补上次盲区、复用上次有效配方、规避上次卡点。若无记忆文件，按全新站点处理。
1. `browser_navigate` 到目标 URL
2. `browser_snapshot` + `browser_take_screenshot`，记录：页面标题、页面类型（落地页/控制台/文档站/...）、技术栈线索（框架特征 class、meta generator）、初始 console 错误
3. 若有遮挡弹窗（公告/cookie/引导）：先关闭，再取一次干净状态截图
4. 记录首页的可交互元素清单（导航链接、按钮、表单入口）
5. **操作日志开始记录**：第一行记"Phase 0 初始侦察"。

### Phase 1 · 广度建图

从首页出发，遍历导航和主要链接，建立**功能树**。每页只做轻量动作：
- `browser_navigate` 或点击进入
- 取 snapshot，记录：URL、功能模块名（一级-二级）、是否需登录、有无表单、有无 console 错误
- **采集页面快照落盘**：对每个值得测的模块，按 `templates/snapshot.schema.json` 写 `state/snapshots/<模块>-<hash>.json`（含 URL/ARIA/HTML/console/截图路径/状态哈希）。hash 用 URL+标题+HTML指纹算，用于去重--同模块未变的快照不重复采集。
- **分析产出 UI 地图**：读快照，按 `templates/research.schema.json` 写 `state/research/<模块>.json`（含分区/元素/ARIA locator/CSS locator/页面类型/是否需登录）。页面类型字段决定 Phase 2 加载哪些 checklist（见「按页面类型加载 checklist」表）。
- **生成测试计划**：读 UI 地图，按 `templates/plan.schema.json` 写 `state/plans/<模块>.json`（场景列表，每场景含优先级/结果强度档/规划风格/步骤/预期/要覆盖的 checklist）。场景按结果强度排序（档1数据变化优先），psycho 风格场景走"组合压力攻击"。
- **不深挖**，depth 留到 Phase 2
- 维护已访问 URL 集合，避免重复
- 外链（不同域名）单独标注，不主动深入
- **跨次复用**：若 `state/research/<模块>.json` 和 `state/plans/<模块>.json` 已存在且模块未变（hash 命中），直接复用，跳过分析和规划，省步数。

**产出功能树**，例：
```
全局（顶部导航/语言切换/主题）
首页
控制台
  ├─ 控制台-数据看板
  ├─ 控制台-令牌管理
  ├─ 控制台-个人设置
  └─ ...
登录
关于
模型广场
```

操作日志记每个模块的建图动作。Phase 1 结束时 state/ 下应有每个待测模块的 snapshot+research+plan 三个 JSON。

### Phase 2 · 深度测试

对 Phase 1 功能树里每个值得测的模块，**读 `state/plans/<模块>.json`** 按场景执行，按用户选定的维度加载对应 checklist（`checklists/functional.md` / `visual.md` / `errors.md` / `security.md`），逐项执行：

- 每个 checklist 项是"测试动作 -> 预期 -> 异常表现"
- 执行测试动作，观察实际结果
- **边测边写执行日志**：每步动作按 `templates/execution-log.schema.json` 追加一行到 `state/execution/<模块>-<时间>.jsonl`（JSONL，每步一行）。字段：step/timestamp/scenarioId/action/target/value/result/url/urlChanged/consoleError/bug/note。这是 Phase 4 生成报告的输入，也是 subagent 协作时的执行产物契约。
- **发现 bug**：立即归档--加载 `templates/bug.md` 模板，在对应功能模块目录下建 bug 文件（命名 `<日期>-<简述>.md`，如 `2026-07-08-默认过期时间1970.md`），按模板填齐基本信息/问题描述/复现步骤/预期/实际/截图/附加信息（截图存该模块`截图/`下）。**必须用模板**，保证 Phase 4 的 analyst subagent 能可靠解析 bug 详情。每bug一个文件。同时往该模块的 `bugs-索引.md` 追加一行，并在执行日志该步的 `bug` 字段填 bug 文件路径+严重度+简述。
- **通过项**：记入执行日志（result=success），不单独建文件。
- 操作日志记每个模块的测试动作和结论。

### Phase 3 · 专项深挖

根据 Phase 2 暴露的薄弱点，针对性深挖（不超全局预算的 1/4）：
- 表单多 -> 重点测表单边界（超长、特殊字符、SQL/HTML 注入字符）
- 疑似性能问题（页面卡、加载慢）-> 切 **chrome-devtools MCP**：`performance_start_trace` -> 操作 -> `performance_stop_trace` -> `performance_analyze_insight`。注意：切到 chrome-devtools 会开新浏览器，需要重新 navigate。
- 弱网/断网表现疑点 -> chrome-devtools 的 `emulate` 设 `Slow 3G` / `Offline`，看错误处理。
- 权限边界疑点 -> 改 URL 参数、访问需登录页的未登录态。

### Phase 4 · 汇总产出

**Phase 4 由 analyst subagent 完成**（定义在 `.claude/agents/web-probe-analyst.md`）。主 Claude 编排，不自己写报告：

1. **准备输入**：确认 `state/execution/*.jsonl` 已写齐（Phase 2 边测边写）、bug 文件已归档到 `reports/<域名>/<模块>/`（Phase 2 即时写，用 bug.md 模板）、`state/plans/<模块>.json` 存在（Phase 1 产出）。这些是 analyst 的输入。
2. **launch analyst subagent**：传给它--执行日志路径（`state/execution/<模块>-<时间>.jsonl`）、bug 文件目录（`reports/<域名>/<模块>/`）、测试计划路径（`state/plans/<模块>.json`，用于算覆盖率和识别未执行场景盲区）、域名、本次时间。analyst 在自己的独立 context 里读日志+bug 文件+计划，产出 3 个报告文件：
   - `reports/<域名>/<模块>/bugs-索引.md`（累积索引，已存在则追加）
   - `reports/<域名>/验证步骤-<时间>.md`（本次验收清单）
   - `reports/<域名>/00-探索步骤-<时间>.md`（本次探索记录）
3. **等 analyst 返回**：它返回报告文件路径列表 + 一句话总结。主 Claude 把总结转告用户。

**为什么拆 subagent**：报告生成是 context 大户（要读所有执行日志+bug 文件+模板），拆到 analyst 独立 context 跑，主 Claude 只持路径不持全文，减负。且 analyst 只读不碰浏览器，安全。借鉴 explorbot Analyst + Claude Code feature-dev 插件的编排模式。

**写持久化记忆**（主 Claude 自己做，不拆）：加载 `templates/memory.md`，写/更新 `memory/<域名>.md`（注意是 `memory/` 不是 `reports/`，跨次探索保留）。内容按模块组织：每个模块的 bug 模式、有效配方、卡点、已测状态。下次测同域名时 Phase 0 会读取它，形成闭环。这是 web-probe 跨次探索"越用越聪明"的核心机制。

## 持久化记忆（跨次探索学习）

借鉴 explorbot 的 experience 机制。web-probe 默认是一次性的，但通过 `memory/` 文件实现跨次学习：

- **位置**：`memory/<域名>.md`。与 `reports/` 平级。**按域名归档（非按模块）**--因为配方/卡点/技术栈是域名绑定的，按模块跨站归档会把 A 站的实现细节错误套到 B 站。
- **内部组织**：按模块分节（见 `templates/memory.md`）。每模块子节含：该模块的 bug 模式、有效配方、卡点规避、已测状态。这样既保留域名隔离（防跨站污染），又能按模块查阅。
- **读取时机**：Phase 0 第0步，探索开始前。
- **写入时机**：Phase 4 末尾，报告产出后。
- **不存敏感数据**：不存账号密码（那在用户输入参数里），只存测试观察。bug 详情仍以 `reports/` 报告为准，memory 只存模式摘要和指针。
- **增量更新**：若 `memory/<域名>.md` 已存在，本次更新而非覆盖--新模块追加节，已测模块刷新状态，盲区和下次重点重写。

## 终止条件（满足任一即进 Phase 4）

- 全局步数达兜底上限（默认 300）
- Phase 1 功能树的所有模块已在 Phase 2 测完（或每模块达 50 步上限）
- 连续 8 步无新发现（说明已经挖得差不多了），或触发「卡死自愈」止损规则

## MCP 工具分工备忘

- **playwright MCP**（主力，默认）：`browser_navigate` / `browser_click` / `browser_type` / `browser_snapshot`（a11y 树，决策主依据）/ `browser_take_screenshot`（视觉证据）/ `browser_console_messages` / `browser_network_requests` / `browser_fill_form` / `browser_press_key` / `browser_wait_for`
- **chrome-devtools MCP**（按需，性能/网络专项）：`performance_start_trace` + `performance_stop_trace` + `performance_analyze_insight`（性能瓶颈）/ `emulate`（网络节流、设备模拟、暗色模式）/ `list_network_requests` + `get_network_request`（细看 API 失败）/ `lighthouse_audit`（整体审计）
- 两者**不共享浏览器会话**：切到 chrome-devtools 时等于新开一个浏览器，playwright 侧的登录态/页面状态不延续。所以 chrome-devtools 只在确实需要性能/网络数据时才切，切之前在 playwright 侧记录好当前 URL 和状态。

## 输出给用户

探索完成后，给用户：
1. 报告目录路径
2. 一句话总结（测了什么、发现几个问题、几个严重）
3. 最值得关注的 1-3 个问题（带证据截图路径）

不要把整份报告贴进对话--报告在文件里，对话里只给摘要和最关键发现。
