# Web Probe 架构设计

本文档记录 web-probe skill 的架构决策:为什么这么设计、subagent 怎么拆、产物契约怎么定、什么没拆及原因。给未来的维护者看,免得重新踩坑。

## 架构演进

web-probe 经历了三个阶段:

1. **单 agent skill**(初始):Claude Code 读 SKILL.md 行动手册,自己用 Playwright MCP 全程跑。简单,但单 context 压力大。
2. **第0档·产物契约**:定义 state/ 目录 + 5 个 JSON Schema(run-manifest/snapshot/research/plan/execution-log),让探索过程的中间产物结构化落盘。为 subagent 协作铺路。
3. **第1档·analyst subagent**:Phase 4 报告生成拆给 analyst subagent(独立 context),主 Claude 编排,以 run manifest 作为唯一入口。

当前状态:主 Claude 跑 Phase 0/1/2/3 + 编排 analyst + 写 memory;analyst subagent 跑 Phase 4 报告。

## 为什么不全拆成多 subagent

借鉴 explorbot(单进程多 agent,内存共享对象)的分工,但 Claude Code subagent 是**隔离进程、不能共享对象**,所以不能照搬。核心约束:

- **subagent 之间不能直接通信**,必须经主 Claude 中转(文件落盘或 prompt 传文本)
- **浏览器会话不能跨 subagent 共享**--执行测试段(Phase 2)必须留在主 Claude,否则登录态/页面状态丢失
- **输出契约是 prompt 级软约束**(Claude Code 无 frontmatter schema 字段),靠 system prompt 强约束 + JSON Schema 文件 + 主 Claude 兜底校验

因此只拆**不需要浏览器、纯分析、可并行**的角色:

| 角色 | 形态 | 理由 |
|------|------|------|
| 侦察/建图/执行/专项(Phase 0/1/2/3) | 主 Claude | 需连续浏览器会话,subagent 做不到 |
| 报告生成(Phase 4) | **analyst subagent** | 纯只读分析,不需浏览器,context 大户拆出减负 |
| 记忆读写 | 主 Claude | 轻量,不需拆 |

## 产物契约(state/ 目录)

`reports/` 是给人看的最终报告(markdown)。`state/` 是机器读的中间产物(JSON),用于步骤间传递状态、跨次复用、subagent 协作。两者分离。

```
state/
├── runs/<runId>.json                 # 本次运行 manifest(主Claude维护,analyst主入口)
├── snapshots/<模块>-<hash>.json      # 页面快照(主Claude采集)
├── research/<模块>.json              # UI 地图(分析快照产出)
├── plans/<模块>.json                 # 测试计划(读UI地图产出)
└── execution/<模块>-<runId>.jsonl    # 执行日志(边测边写,JSONL)
```

每个 JSON 文件遵循 `templates/` 下对应 schema。schema 即契约:写时校验字段齐全,读时按字段解析。

**为什么机器读用 JSON 不用 markdown**:借鉴 explorbot--它的 Planner 产物用 Zod schema 校验 JSON(最可靠),只有给人看的 Analyst 报告用 markdown。subagent 间传递的产物必须结构化可解析,JSON 比 markdown 可靠。

**产物流转**:
1. Phase 0:主 Claude 生成 runId,初始化 `state/runs/<runId>.json`
2. Phase 0/1:主 Claude 采集 -> `snapshots/*.json`,路径登记到 manifest
3. Phase 1:分析 -> `research/*.json` -> 规划 -> `plans/*.json`,路径登记到 manifest
4. Phase 2/3:主 Claude 读计划执行,边测边写 `execution/*-<runId>.jsonl`;发现 bug 时写单 bug 文件和截图,路径登记到 manifest
5. Phase 4:analyst 读 manifest + execution-log + bug 文件 + plan -> `reports/` 报告,并统一维护 `bugs-索引.md`

**跨次复用**:`research/` 和 `plans/` 按模块累积(非按 runId),下次探索若模块未变(hash 命中)可直接复用,跳过分析规划。`snapshots/` 和 `execution/` 按 runId 不复用。`runs/<runId>.json` 是一次运行的索引卡,只串路径和状态,不承载大正文。

## analyst subagent 设计

定义在 `.claude/agents/web-probe-analyst.md`。

- **工具**:Read + Glob + Write(只读 state/+bug 文件,只写 reports/)
- **输入**(主 Claude 传):`state/runs/<runId>.json` manifest + 微服务名 + runId
- **输出**:报告文件(bugs-索引.md / 验证步骤.md / 探索步骤.md)+ 返回路径列表+一句话总结
- **输出契约**:system prompt 强制报告 schema(借鉴 explorbot Analyst + Claude Code Delta Card 模式)
- **约束**:只写 reports/、不碰浏览器、不碰 state/memory、bug 详情从 manifest 指向的文件读不臆造、按根因聚类缺陷(借鉴 explorbot:多个测同一控件的失败聚成一个缺陷带多引用)、`bugs-索引.md` 由 analyst 单写，Phase 2 不写索引

**为什么 analyst 最该先拆**:纯只读、不需浏览器、Phase 4 才调(不影响测试主流程)、报告生成是 context 大户。是验证 subagent 机制的最安全拆分点。

## 主 Claude 的编排写法(Phase 4)

借鉴 Claude Code 官方 feature-dev 插件的 Phase 结构。SKILL.md 的 Phase 4 写"launch analyst subagent,传 manifest 路径/runId/微服务名,等返回",主 Claude 照做。关键:
- 编排 skill **不能 context: fork**(必须留在主 context 才能 spawn 子 subagent)
- 文件落盘中转是官方推荐做法(大产物落盘 + 路径传递,省主 context token)
- 并行 fan-out 小 N 直接 launch,大 N 用 Workflow 工具

## 什么没拆及原因

**researcher/planner subagent(第2档,未做)**:把 Phase 1 的"分析页面"和"生成计划"拆给 subagent 并行跑。
- 收益:多模块并行建图 + 主 context 不装分析过程
- 没做的原因:实地验证发现,Phase 1 采集快照阶段主 Claude 仍要用浏览器 snapshot 拿到 HTML/ARIA 才能落盘给 subagent,拆 researcher/planner **省不掉采集阶段的 context 压力**,只能省"分析+规划"阶段。而分析+规划在主 Claude 里不算 context 大户(产出后 snapshot 可不续留 context)。收益不如 analyst 档大,复杂度却上升明显(并行 fan-out + UI 地图契约要严 + planner 解析失败要兜底)。
- 何时做:真遇到"单 context 撑不住"的大型站点场景再拆。

**执行段(Phase 2)永远不拆**:需要连续浏览器会话,subagent 隔离进程做不到。explorbot 自己也是 Tester 单 context 跑(30 次迭代循环),没拆执行段。

**Pilot 监督角色(未拆)**:explorbot 的 Pilot 靠拿 Tester 会话对象取摘要,Claude Code subagent 做不到(不能传对象)。web-probe 用启发式止损规则(重复3次无变化止损)代替,留在主 Claude。

## 实地验证(demoqa.com)

2026-07-11 拿 demoqa.com 的 Forms-PracticeForm 模块实地验证了完整链路:
- 第0档:5 个 JSON 产物全部按 schema 落盘且校验合法
- 第1档:analyst subagent 成功读 manifest + execution-log + bug 文件,产出报告并维护索引
- subagent 机制跑通:skill 编排 + 文件落盘中转 + 输出契约 全部验证可行

验证产物在 `state/` 和 `reports/demoqa.com/`(gitignore,不入库,本地可查作示例)。

## 关键设计借鉴

| 借鉴自 | 借鉴点 | 用在哪 |
|--------|--------|--------|
| explorbot Researcher | UI 地图半结构化格式 | research.schema.json |
| explorbot Planner | Zod schema 强结构化场景 | plan.schema.json |
| explorbot Analyst | 按根因聚类缺陷、区分产品缺陷vs自动化问题 | analyst subagent |
| explorbot experience | 文件落盘做跨次记忆 | memory/<微服务>.md |
| explorbot 结果强度排序 | 数据变化>状态变化>仅UI | plan.json strength 字段 |
| explorbot psycho 风格 | 同场景攻所有控件再提交 | functional.md 组合压力攻击 |
| Claude Code feature-dev 插件 | Phase 结构编排 subagent | SKILL.md Phase 4 |
| Claude Code Delta Card | 强分隔符模板做输出契约 | analyst system prompt |

## 不借鉴的(因架构差异)

- explorbot 的内存对象共享(Plan/Test/Conversation 经 DI 容器)--Claude Code subagent 做不到,改用文件落盘
- explorbot 的 Pilot 拿 Tester 会话对象取摘要--subagent 不能传对象,改用启发式止损
- explorbot 的 ATTACH_* 按需注入标记--依赖同进程函数回调,文件驱动场景不适用
