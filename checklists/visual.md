# 视觉 / UI bug 嗅觉清单

每项格式：**动作** -> 预期 -> 异常表现。异常即记 bug。截图是视觉 bug 的必备证据。

每项标注能力依赖：
- `[DOM可测]` 用 `browser_evaluate` 跑 JS 检测，无视觉能力也能测
- `[视觉必测]` 必须看图，无视觉能力的模型跳过并在盲区声明
- `[两者皆可]` DOM 优先，视觉辅助

## 响应式（仅电脑端）

测试矩阵：**1920×1080、1680×1050、1366×768** 三个分辨率，各测 **80%、100%、200%** 缩放，共 9 个场景。不测移动端/平板。

**操作方式**：
- 切分辨率用 `browser_resize`。
- 切缩放用 `browser_evaluate` 跑 `document.body.style.zoom = 0.8`（或 1 / 2）。
- 每个场景先 resize 再设 zoom，再 `browser_take_screenshot` 存证。

**判定标准**：
- **1920×1080 / 100%** 是美观基准，必须美观。不美观记 🔴。
- **其余 8 个场景**只要求功能可用。功能不可用记 🔴，能用但有明显瑕疵记 🟡。

**9 个场景清单**（截图命名如 `resp-1920x1080-100.png`）：
1. 1920×1080 + 100%（美观基准）2. 1920×1080 + 80% 3. 1920×1080 + 200%
4. 1680×1050 + 100% 5. 1680×1050 + 80% 6. 1680×1050 + 200%
7. 1366×768 + 100% 8. 1366×768 + 80% 9. 1366×768 + 200%

**各场景检测项**：

- `[DOM可测]` **横向溢出**：`browser_evaluate` 跑 `document.documentElement.scrollWidth > window.innerWidth`。
  - 预期：false（无横向滚动条）。
  - 异常：true -> 🔴。无视觉也能精确判定。

- `[DOM可测]` **关键按钮可点性**：`browser_evaluate` 跑 `getBoundingClientRect()` 检查关键按钮是否在视口内、未被遮挡（`document.elementFromPoint` 验证）。
  - 预期：按钮中心点 elementFromPoint 命中自身。
  - 异常：命中的是别的元素（被遮挡）-> 🔴。

- `[DOM可测]` **fixed 元素遮挡**：检查 fixed/sticky 元素是否覆盖关键内容区域。
  - 预期：fixed 元素不挡主要内容。
  - 异常：fixed 头部挡住表格首行、侧边栏挡内容 -> 🔴。

- `[视觉必测]` **美观度（仅基准场景）**：看 1920×1080/100% 截图，判断布局是否舒展、留白是否协调、元素是否拉伸失真。
  - 预期：美观。
  - 异常：大留白、拉伸失真、间距失衡 -> 🔴。无视觉能力跳过并声明。

- `[两者皆可]` **弹窗超出视口**：DOM 看 `getBoundingClientRect()` 是否超出 `innerWidth/innerHeight`，视觉辅助看是否无法关闭。
  - 预期：弹窗在视口内可关闭。
  - 异常：超出视口、关闭按钮不可点 -> 🔴。

## 文案与 i18n

- `[DOM可测]` **i18n key 未翻译**：`browser_evaluate` 跑 JS 扫所有可见文本节点，找形如 `xxx.yyy` / `common.xxx` / `button.save` 的字符串。
  - 检测脚本：`Array.from(document.querySelectorAll('*')).filter(e=>e.children.length===0 && /\b[a-z]+\.[a-z]+\b/i.test(e.textContent||'')).map(e=>e.textContent.trim()).filter(Boolean)` 
  - 预期：无点分 key（排除合理的小数/域名）。
  - 异常：出现 i18n key -> 🟡。无视觉也能精确抓。

- `[DOM可测]` **文案溢出**：`browser_evaluate` 跑 `Array.from(document.querySelectorAll('*')).filter(e=>e.children.length===0 && e.scrollWidth>e.clientWidth).map(e=>({text:e.textContent.slice(0,30), scroll:e.scrollWidth, client:e.clientWidth}))`。
  - 预期：无溢出元素（或已用 text-overflow 处理）。
  - 异常：scrollWidth > clientWidth 且未截断 -> 🟡。

- `[DOM可测]` **占位符/空状态裸值**：`browser_evaluate` 扫页面文本是否含 `undefined`/`null`/`NaN`/`[object Object]`。
  - 预期：无裸值显示给用户。
  - 异常：出现这些 -> 🟡。

- `[DOM可测]` **loading 永转**：触发加载后，DOM 看 loading 元素是否长时间不消失（配合等待 + 二次检查）。
  - 预期：数据加载完 loading 消失。
  - 异常：数据已到 loading 仍在 -> 🟡。

## 布局与对齐

- `[DOM可测]` **弹窗遮罩残留**：关闭弹窗后 `browser_evaluate` 检查 `.semi-modal-mask, [class*="mask"], [class*="overlay"]` 是否还 visible。
  - 预期：遮罩消失。
  - 异常：关闭弹窗后遮罩仍挡点击 -> 🔴。

- `[DOM可测]` **层级 z-index 穿透**：弹窗/下拉出现时，`browser_evaluate` 用 `document.elementFromPoint(x,y)` 在浮层区域点击，看是否命中下层元素。
  - 预期：命中浮层自身。
  - 异常：穿透到下层按钮 -> 🔴。

- `[DOM可测]` **图片 broken**：`browser_evaluate` 跑 `Array.from(document.images).filter(i=>i.complete && i.naturalWidth===0).map(i=>i.src)`。
  - 预期：无 broken 图片。
  - 异常：naturalWidth===0 -> 🟡。无视觉精确抓。

- `[视觉必测]` **对齐一致性**：看截图判断表单标签、卡片网格、按钮组是否对齐规整、间距统一。
  - 预期：对齐规整。
  - 异常：错位、间距忽大忽小、基线不齐 -> 🟡。无视觉跳过声明。

- `[视觉必测]` **留白与拉伸**：看截图判断是否有大留白、元素拉伸失真。
  - 预期：布局协调。
  - 异常：大片空白、拉伸 -> 🟡。无视觉跳过声明。

## 交互反馈

- `[DOM可测]` **按钮可点击性**：`browser_evaluate` 检查按钮是否 `disabled`、是否绑定事件、点击是否有 DOM 变化。
  - 预期：可点击且有反馈。
  - 异常：看着可点实则 disabled 或无事件 -> 🟡。

- `[DOM可测]` **loading 态存在性**：触发耗时操作后，DOM 看是否出现 loading 指示元素。
  - 预期：有 loading。
  - 异常：无任何反馈 -> 🟡。

- `[视觉必测]` **暗色模式适配**：切到暗色看全站截图。
  - 预期：所有区域配色适配，文字可读。
  - 异常：部分区域仍亮色、对比度过低 -> 🟡。无视觉跳过声明（可辅助用 `browser_evaluate` 检查 `color-scheme` 但不准）。

## 无视觉能力模型执行策略

若模型无视觉能力：
1. 执行所有 `[DOM可测]` 项，这些不依赖看图，能发现大量视觉 bug。
2. `[两者皆可]` 项走 DOM 检测路径。
3. `[视觉必测]` 项全部跳过，在探索步骤报告的"盲区"声明："因模型无视觉能力，以下视觉项未测：对齐一致性、留白拉伸、暗色模式、美观度基准。建议用多模态模型重测。"
4. 截图照样存（`browser_take_screenshot` 不需模型看），作为给人类复查的证据，但模型不基于截图判断。
