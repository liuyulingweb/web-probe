# Web Probe

AI 驱动的 Web 应用探索式测试技能。通过 Playwright MCP 和 Chrome DevTools MCP，发现**功能、视觉、错误处理、安全**四类问题，按功能模块分目录产出报告。

## 它能做什么

不像传统脚本测试只数 DOM 元素，这个技能由 AI 实时决策：看页面状态 -> 判断该测什么 -> 操作 -> 观察结果 -> 记录问题。能发现：

- **功能 bug**：CRUD 残缺、表单校验缺失、按钮状态错乱、跨页数据不一致
- **视觉 bug**：i18n 未翻译、布局溢出、响应式断裂、broken 图片
- **错误处理 bug**：API 失败无提示、console 报错、白屏
- **安全 bug**：XSS、越权、敏感信息泄露、注销未清理

每个 bug 都带**复现步骤 + 截图证据**，还附带**验证步骤报告**供修复后验收。

## 前置要求

1. **Claude Code**（CLI 或桌面端）
2. **Node.js 18+**
3. **两个 MCP server**，配置在 `~/.claude.json` 的 `mcpServers`：

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    },
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    }
  }
}
```

配置后**重启 Claude Code**，用 `/mcp` 确认两个都 connected。

> 浏览器模式：默认**有头**（能看到浏览器窗口实时操作）。想无头后台跑，给 playwright 加 `"--headless"` 参数。

## 使用方法

在 Claude Code 里输入：

```
/web-probe https://你的站点/
```

带账号测登录态：

```
/web-probe https://你的站点/ 账号: 用户名 密码: 密码
```

可选参数：
- **重点维度**：`功能` / `视觉` / `错误` / `安全`，可多选，默认全测
- **步数预算**：默认每功能模块 50 步、全局 300 步兜底，可覆盖
- **浏览器模式**：`有头` / `无头`，默认**有头**（窗口可见）

> **关于无头模式**：浏览器模式由 MCP server 启动参数决定，Claude Code 启动时已加载，运行中无法切换。若要真无头，需在 MCP 配置的 args 加 `--headless` 后重启 Claude Code。声明"无头"参数时，模型会尽量减少可见窗口干扰（少截图、优先 DOM 判断），并在报告标注实际模式。

## 产出

测试完在 `reports/<微服务>/` 目录产出，**按功能模块累积组织**（同微服务同模块的 bug 历史聚在一起，跨次探索合并）。微服务名和模块名都来自 `templates/targets.example.yaml` 配置，不由探索自动命名：

```
reports/用户中心/
├── 00-探索步骤-用户中心-20260711-1430.md   # 怎么测的、测得多全、盲区、下次建议（一次性，按 runId）
├── 00-功能树-用户中心-20260711-1430.md     # 功能树文档（配置模块 + 探索发现的未配置页面）
├── 00-截图-用户中心-20260711-1430/         # 本次全局截图
├── 验证步骤-用户中心-20260711-1430.md       # 本次每个bug的验收清单（修复后用）
└── 账号登录/                              # 按配置模块名分目录（累积，跨次合并）
    ├── bugs-索引.md                           # analyst 统一维护的累积索引
    ├── 2026-07-08-默认过期时间1970.md          # 单个bug：问题+复现+截图
    └── 截图/
```

- **探索步骤-<runId>.md**：操作日志、探索度评估、盲区声明（诚实标注没测什么）。一次性，按 runId。
- **功能树-<runId>.md**：本次功能树文档。配置模块清单 + 探索实际访问页面，标注每个模块状态和未配置页面。
- **各 bug 文件**（`<日期>-<bug简述>.md`）：自包含，问题 + 复现步骤 + 截图 + 预期。归模块目录下，跨次探索累积追加。
- **bugs-索引.md**：每个模块一个累积索引表，由 analyst 在汇总阶段统一追加，查"该模块历史所有 bug"一眼到位，带状态列（未修/已修/回归）。
- **验证步骤-<runId>.md**：每个 bug 的可执行验收步骤 + 通过标准。一次性。

另有 `state/runs/<runId>.json`（本次运行 manifest，串联模块、plan、execution、bug、报告路径）和 `memory/<微服务>.md`（持久化记忆，跨次探索学习，Phase 0 读 Phase 4 写）。

## 工作流程

1. **侦察**：生成 runId 和 manifest，打开站点，记录初始状态，处理弹窗
2. **建图**：按 targets.yaml 配置模块逐个访问，URL 匹配归档，产出功能树文档
3. **深测**：每个模块按 checklist 测，bug 即时归档到对应目录，执行日志和 bug 路径登记到 manifest
4. **专项**：针对薄弱点深挖（性能 trace、弱网、越权）
5. **汇总**：analyst 读取 manifest 生成三件套报告，并统一维护 `bugs-索引.md`

## 测试章法

技能内置固定章法，不是无目的乱点：

- **CRUD 序列**：增查改查删查，最后回到初始状态，不留脏数据
- **弹框全覆盖**：确认/取消/关闭(×/遮罩/Esc)/异常/重复提交，6 条路径
- **组件专项**：表格（排序/勾选/列配置/分页）、搜索（简单+高级联动）、节点树、下拉、菜单按钮联动、表单控件（日期/上传/穿梭框）、抽屉/Toast、Tab/面包屑/步骤条、空状态/骨架屏、卡片/轮播/标签——每组件一文件，按页面类型按需加载
- **跳转按钮**：看一眼就回来，不跟跳转跑偏
- **视觉能力适配**：DOM 可测项配 JS 脚本，无视觉模型也能测大部分视觉 bug

## 不擅长什么

诚实说：

- **不能 100% 无遗漏**：探索式测试本质是 AI 自主决策，会有漏。真正零遗漏靠自动化回归测试。
- **动态视觉盲区**：动画、过渡、悬停态，静态截图抓不到。
- **像素级对齐**：AI 视觉判断力有限，细微对齐问题可能漏。
- **移动端不测**：只测电脑端 1366-1920 分辨率。

## 文件结构

```
web-probe/
├── SKILL.md              # 核心行动手册
├── ARCHITECTURE.md       # 架构设计决策（subagent 拆分/产物契约/什么没拆及原因）
├── _meta.json            # 元数据
├── .claude/agents/       # subagent 定义（analyst 报告生成 agent）
├── checklists/
│   ├── functional.md     # 功能 bug 清单
│   ├── visual.md         # 视觉 bug 清单（含DOM检测脚本）
│   ├── errors.md         # 错误处理 bug 清单
│   ├── security.md       # 安全 bug 清单
│   └── components/       # 组件专项清单（每组件一文件，按页面类型按需加载）
│       ├── menu-button-linkage.md  # 菜单/按钮与表格数据联动
│       ├── table.md                # 表格（排序/勾选/列配置/分页）
│       ├── search.md               # 搜索（简单+高级）
│       ├── tree.md                 # 节点树
│       ├── dropdown.md             # 下拉框
│       ├── jump-button.md          # 跳转类按钮探索节奏
│       ├── keyboard-a11y.md        # 键盘可访问性（优先级低）
│       ├── form-controls.md        # 表单控件（日期/上传/开关/滑块/穿梭框）
│       ├── drawer-modal.md         # 抽屉/Toast/引导
│       ├── navigation.md           # Tab/面包屑/折叠/步骤条
│       ├── feedback-empty.md       # 空状态/骨架屏/错误边界
│       └── data-display.md         # 卡片/轮播/标签/Tooltip/徽标
└── templates/
    ├── exploration.md              # 探索步骤模板（给人看，md）
    ├── bug.md                      # 单bug模板（给人看，md）
    ├── verification.md             # 验证步骤模板（给人看，md）
    ├── memory.md                   # 持久化记忆模板（跨次探索学习，md）
    ├── snapshot.schema.json        # 页面快照 schema（机器读，JSON）
    ├── research.schema.json        # UI 地图 schema（机器读，JSON）
    ├── plan.schema.json            # 测试计划 schema（机器读，JSON）
    └── execution-log.schema.json   # 执行日志 schema（机器读，JSONL）
```

> 运行时还会生成三个不入库的目录：
> - `reports/`（测试报告，按 `<微服务>/<模块>/` 累积归档，给人看，markdown）
> - `memory/`（跨次探索记忆，按 `<微服务>` 累积，下次探索自动读取，越用越聪明）
> - `state/`（探索中间产物：运行清单/页面快照/UI地图/计划/执行日志，机器读 JSON，步骤间传递+跨次复用）

> 目录名（微服务名、模块名）来自 `templates/targets.example.yaml` 配置，不由探索自动生成。探索时按 URL 匹配清单确定模块归属。

## 许可

MIT
