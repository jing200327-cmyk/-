# 任务记录

## 公共宝石库硬币堆叠重设计

**日期**: 2026-07-24

**目标**: 将公共宝石库从上至下按钮形式改为硬币堆叠形式。

### 设计要点

| 元素 | 说明 |
|------|------|
| 硬币本体 | 圆形，印有宝石 SVG 图标，四周带对应颜色圆环边框（`var(--gem-color)`），径向渐变高光模拟立体感 |
| 堆叠方式 | 最多固定 3 枚硬币从上至下竖向堆叠；库存 >= 3 时固定显示 3 枚，库存 1~2 时显示实际枚数 |
| 计数徽章 | 硬币堆左上角白底圆形徽章，黑色粗体数字表示实际库存数量 |
| 交互状态 | 可选择时带颜色发光阴影 + hover 上浮；已选中时金色边框 + 高亮发光 |

### 改动文件

#### `js/ui/components.js` — `createGemToken` 函数重写

- 移除旧的 `token-stack` + `gem-discs` + `token-count` + `token-name` 结构
- 新 DOM 结构：
  ```
  button.token.coin-stack.gem-{color}
    ├── span.coin-badge > strong (白底圆 + 库存数)
    ├── span.coin-stack-visual (--stack-count 控制堆叠高度)
    │   └── span.gem-coin > img.coin-gem-icon (×1~3)
    └── span.coin-gem-name (宝石名 · 已选数)
  ```
- 保留 `data-gem`、`aria-label`、`aria-pressed` 属性，交互逻辑不变

#### `css/board.css` — 新增硬币堆叠样式

- `.token.coin-stack` — 硬币容器：`flex: 0 0 auto`，`overflow: visible` 允许徽章溢出，宝石色边框与背景
- `.coin-badge` — 绝对定位左上角 `top: -.45rem; left: -.45rem`，白色圆形，`box-shadow` 立体阴影
- `.coin-stack-visual` — 相对定位容器，高度 = `2.6rem + (--stack-count - 1) * 0.5rem`
- `.gem-coin` — 绝对定位居中圆形硬币：`2.5rem × 2.5rem`，颜色环边框，径向渐变高光
- `.gem-coin:nth-child(1/2/3)` — z-index 递减 + top 递增实现物理叠放透视
- `.is-selectable` / `.is-selected` — 颜色发光 / 金色边框交互反馈

### 技术约束

- 纯 CSS 堆叠，无额外 DOM 嵌套
- 颜色系统复用 `cards.css` 中已有的 `--gem-color` / `--gem-bg` CSS 变量
- SVG 图标路径不变（`view-helpers.js` 中 `gemAssetPath` / `gemIconElement`）
- 点击事件通过 `data-gem` 属性照常触发，`event-handlers.js` 无需修改
- 响应式布局通过 `flex-wrap` 和 `flex: 0 0 auto` 自动适配
