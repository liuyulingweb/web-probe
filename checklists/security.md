# 安全 bug 嗅觉清单

每项格式：**动作** -> 预期 -> 异常表现。安全类 bug 多为 🔴 高危，发现即重点记录。

## XSS（跨站脚本）

- **存储型 XSS**：在输入框（评论、个人简介、标题）输入 `<script>alert(1)</script>` 或 `<img src=x onerror=alert(1)>`，提交后在页面查看。
  - 预期：被转义为文本显示，不执行。
  - 异常：弹窗执行、DOM 被注入（🔴 高危）。

- **反射型 XSS**：把 `<script>` 放进 URL 参数（如 `?q=<script>alert(1)</script>`），看页面是否原样渲染。
  - 预期：参数被转义。
  - 异常：执行脚本（🔴 高危）。

- **DOM 型 XSS**：看页面是否用 `innerHTML` 直接拼接用户输入（snapshot 里找可疑结构，必要时 `browser_evaluate` 检查）。
  - 预期：用 textContent 或框架的自动转义。
  - 异常：直接 innerHTML 拼接（🔴 高危）。

## 敏感信息泄露

- **localStorage/sessionStorage**：`browser_evaluate` 跑 `JSON.stringify({...localStorage, ...sessionStorage})`，看里面有什么。
  - 预期：不放敏感凭证，或 token 有合理过期。
  - 异常：明文存密码、长期不过期的 access token、API key 写在前端（🔴 高危，token 放 localStorage 本身是中风险，权衡记录）。

- **源码/注释泄露**：`browser_evaluate` 取 `document.documentElement.outerHTML`，扫视有无泄露的内部信息。
  - 预期：无敏感注释。
  - 异常：注释里有内部 API 地址、测试账号、密钥、TODO 暴露逻辑。

- **接口响应**：`list_network_requests` + `get_network_request`，看 XHR/fetch 响应体是否泄露多余字段。
  - 预期：只返回前端需要的字段。
  - 异常：返回密码 hash、其他用户信息、内部字段（🔴 高危）。

- **报错信息**：触发一个错误（如畸形请求），看报错页面/响应。
  - 预期：通用错误提示，不泄露技术细节。
  - 异常：完整堆栈、SQL 语句、文件路径、框架版本（🟡 中危，便于攻击者侦察）。

## 越权（IDOR）

- **水平越权**：把详情/列表 URL 里的 id 改成其他值（如 `/api/user/1` 改 `/api/user/2`，或 `/order/123` 改 `/order/124`）。
  - 预期：拒绝访问或返回自己的数据。
  - 异常：返回他人数据（🔴 高危）。

- **垂直越权**：普通用户访问管理接口/路径（如 `/admin` `/api/admin/users`）。
  - 预期：403。
  - 异常：返回管理数据（🔴 高危）。

- **未登录访问受保护资源**：未登录直接打受保护 API。
  - 预期：401。
  - 异常：返回数据（🔴 高危）。

## 传输安全

- **HTTPS**：确认站点是否强制 HTTPS，HTTP 访问是否跳转。
  - 预期：HTTP 自动跳 HTTPS。
  - 异常：HTTP 可直接访问且不跳转（🟡 中危）。

- **混合内容**：HTTPS 页面里是否有 HTTP 资源（图片/脚本）。
  - 预期：全 HTTPS。
  - 异常：HTTP 脚本被浏览器拦截（🟡 中危，可能导致功能失效）。

## 认证与会话

- **token 过期处理**：（若能观察到）模拟 token 过期，看请求行为。
  - 预期：跳登录或刷新 token。
  - 异常：用过期 token 反复发请求、不处理 401。

- **注销后 token**：注销后看 localStorage/network 是否还带旧 token。
  - 预期：token 清除。
  - 异常：注销后仍带 token、可继续访问（🔴 高危）。

- **CSRF**：状态变更请求（POST/PUT/DELETE）是否有 CSRF 防护。
  - 预期：有 CSRF token 或 SameSite cookie。
  - 异常：纯 cookie 鉴权且无 CSRF 防护（🟡 中危，需进一步确认）。

## 注意

- 安全测试只测"存在性"和"可复现性"，**不深入利用**（不真删数据、不横向移动、不持久化植入）。发现即记录，交由开发者修复。
- 涉及真实账号的越权测试，只用自己注册的账号测，不用他人账号。
