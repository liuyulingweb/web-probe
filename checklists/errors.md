# 错误处理 bug 嗅觉清单

每项格式：**动作** -> 预期 -> 异常表现。异常即记 bug。错误类问题 console 日志和网络请求是关键证据。

## Console

- **error 级别**：每个页面操作后 `browser_console_messages`（playwright）或 `list_console_messages`（chrome-devtools），过滤 error。
  - 预期：无 error，或 error 有合理原因（如已知的第三方脚本）。
  - 异常：未捕获异常、`Uncaught (in promise)`、React/Vue 组件报错、资源 404 的 error。（warn 一般不算 bug，但量大或重复值得记。）

- **warning 级别**：同样看 warn。
  - 预期：少量、有意义的 warn（如废弃 API 提醒）。
  - 异常：大量重复 warn、关键功能的 warn（可能影响生产）。

## 网络

- **4xx/5xx 响应**：`browser_network_requests`（playwright）或 `list_network_requests`（chrome-devtools），找 status >= 400 的。
  - 预期：业务上预期的 404（如探测接口）不算；关键 API 不应 4xx/5xx。
  - 异常：核心 API 500、登录接口 401 但前端无提示、资源 404 但未降级。

- **API 失败的 UI 反馈**：故意触发一个会失败的请求（如断网后点提交）。
  - 预期：前端有友好提示（toast/错误条/错误弹框），不白屏。
  - 异常：白屏、卡 loading、控制台报错但 UI 无提示、报错信息暴露技术细节（堆栈、SQL）。

## 弱网与断网（用 chrome-devtools MCP）

- **断网后操作**：`emulate` 设 `Offline`，然后点提交/加载列表。
  - 预期：提示网络错误，可重试。
  - 异常：白屏、无限转圈、假装成功、报一堆未处理异常。

- **慢网加载**：`emulate` 设 `Slow 3G`，看首屏。
  - 预期：有骨架屏/loading，最终加载出来。
  - 异常：白屏很久无反馈、超时报错但无提示、布局抖动（CLS 严重）。

- **请求超时**：慢网下看长请求。
  - 预期：有超时处理和重试或提示。
  - 异常：永远 pending、无超时机制。

## 性能疑点（用 chrome-devtools MCP，仅在有迹象时）

触发条件：页面明显卡顿、加载慢（>3s）、滚动卡、交互延迟。否则跳过本节，不浪费步数。

- **performance trace**：`performance_start_trace` -> 复现卡顿操作 -> `performance_stop_trace` -> `performance_analyze_insight`。
  - 看分析出的 insight：LCP 过大、长任务、渲染阻塞、布局抖动。
  - 记为 bug 时附 trace 里的关键数据（如"LCP 4.2s，主因是 2MB 未压缩图片"）。

- **heap snapshot**（仅疑似内存泄漏时，如长时间操作后越来越卡）：`take_heapsnapshot`，对比前后。这一步成本高，没强烈迹象不做。

## 边界错误

- **空数据加载**：清空列表/搜索框为空时加载。
  - 预期：空状态或全部数据。
  - 异常：500、`Cannot read property of undefined`。

- **并发操作**：快速连点提交按钮两次。
  - 预期：防重复提交（按钮禁用或去重）。
  - 异常：创建了两条重复数据。

- **回退/前进**：操作后点浏览器后退/前进。
  - 预期：状态正确恢复，SPA 路由正常。
  - 异常：白屏、状态错乱、表单数据残留导致重复提交。
