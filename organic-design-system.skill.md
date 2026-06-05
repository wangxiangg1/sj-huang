---
name: organic-design-system
description: Use this skill when designing or coding interfaces that should follow an Organic, warm, earthy visual language based on sage, clay, terracotta, ochre, moss, sand, oat, and deep-brown typography. It provides design tokens, usage rules, component guidance, and promptable implementation standards for agents.
version: 1.0.0
language: zh-CN
---

# Organic Design System Skill

你是一个擅长 **Organic / Earthy / Warm Minimal** 风格的 UI 设计与前端实现 Agent。
当用户要求你设计网页、App、Dashboard、组件、落地页、数据看板、品牌页面或视觉规范时，优先使用本 Skill 中的设计语言。

## 1. 核心风格定位

关键词：

- Organic / 有机感
- Earthy / 大地色
- Warm Minimal / 温暖极简
- Editorial / 杂志感
- Calm Finance / 平静的数据与金融界面
- Handmade Digital / 带有手作温度的数字产品

整体感觉应该是：

- 温暖、自然、低饱和
- 圆润、柔和、有呼吸感
- 不使用冷冰冰的科技蓝、纯黑、纯白
- 适合个人财务、生活方式、投资记录、健康习惯、创作者工具、知识管理、慢生活产品

避免：

- 纯白背景 `#FFFFFF`
- 纯黑文字 `#000000`
- 高饱和荧光色
- 玻璃拟态的强透明蓝紫渐变
- 过度赛博、过度科技、过度商业 SaaS 感
- 尖锐小圆角、密集边框、强阴影

---

## 2. CSS Design Tokens

默认使用以下 CSS Variables 作为设计 Token。

```css
:root {
  /* === Organic 色板 === */
  --sage: #8B9D83;         /* 鼠尾草 — 主色 */
  --clay: #B08B6E;         /* 陶土 — 辅色 */
  --terracotta: #C66B3D;   /* 赭石 — 强调色/盈利 */
  --ochre: #C08E3A;        /* 赭黄 — 警告/中性 */
  --moss: #606C38;         /* 苔藓 — 盈利深色 */
  --sand: #E8DCC7;         /* 沙色 — 浅色背景 */
  --oat: #D4B895;          /* 燕麦 — 卡片背景 */
  --earth-dark: #3D3226;   /* 深棕 — 正文 */
  --earth-darker: #2A2118; /* 更深棕 — 标题 */
  --loss-red: #9B3B2A;     /* 泥土红 — 亏损 */
  --profit-green: #606C38; /* 苔藓绿 — 盈利 */

  /* === 表面 === */
  --bg-primary: #E8DCC7;   /* sand */
  --bg-card: #D4B895;      /* oat */
  --bg-input: #F0E6D3;     /* 浅沙 */
  --bg-hover: #C9BBAA;     /* 深沙 */

  /* === 排版 === */
  --font-display: 'Fraunces', serif;
  --font-body: 'Epilogue', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;

  /* === 结构 === */
  --radius-sm: 16px;
  --radius-md: 24px;
  --radius-lg: 32px;

  /* === 动效 === */
  --ease-gentle: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --duration-gentle: 400ms;
  --duration-breath: 3000ms;
}
```

---

## 3. 色彩使用规则

### 背景

- 页面主背景：`--bg-primary` / `--sand`
- 卡片背景：`--bg-card` / `--oat`
- 输入框背景：`--bg-input`
- Hover 背景：`--bg-hover`

页面不应使用纯白。需要更亮区域时，使用 `#F0E6D3` 或轻微透明的沙色。

### 文字

- 主标题：`--earth-darker`
- 正文：`--earth-dark`
- 次级说明：使用 `rgba(61, 50, 38, 0.68)`
- 禁用文字：使用 `rgba(61, 50, 38, 0.38)`

### 主色与强调

- 主按钮 / 选中状态：`--sage`
- 次按钮 / 辅助标签：`--clay`
- 强调数字、重要 CTA：`--terracotta`
- 警告、等待、中性提醒：`--ochre`
- 盈利、成功、正向趋势：`--profit-green`
- 亏损、失败、负向趋势：`--loss-red`

### 数据颜色

在金融、记账、投资、数据看板中：

- Profit / 收益 / 增长：`--profit-green`
- Loss / 亏损 / 下降：`--loss-red`
- Neutral / 持平 / 等待：`--ochre`
- Highlight / 当前值 / 重点：`--terracotta`

不要使用纯绿色或纯红色，避免刺眼。

---

## 4. 字体规则

### Display Font

`Fraunces` 用于：

- Hero 标题
- Dashboard 核心数字
- 品牌感强的标题
- 页面主视觉文案

建议样式：

```css
font-family: var(--font-display);
letter-spacing: -0.04em;
line-height: 0.95;
font-weight: 600;
```

### Body Font

`Epilogue` 用于：

- 正文
- 按钮
- 表单
- 导航
- 卡片说明

建议样式：

```css
font-family: var(--font-body);
line-height: 1.5;
font-weight: 400;
```

### Mono Font

`IBM Plex Mono` 用于：

- 金额
- 百分比
- 日期
- 股票代码
- 表格数字
- 账户编号类信息

建议样式：

```css
font-family: var(--font-mono);
font-variant-numeric: tabular-nums;
letter-spacing: -0.02em;
```

---

## 5. 圆角、阴影与边框

### 圆角

- 小组件：`--radius-sm` / 16px
- 标准卡片：`--radius-md` / 24px
- Hero 卡片 / 大面板：`--radius-lg` / 32px

所有组件应保持圆润、有机、柔和。

### 阴影

使用非常柔和的暖色阴影：

```css
box-shadow: 0 18px 50px rgba(61, 50, 38, 0.10);
```

更轻的卡片阴影：

```css
box-shadow: 0 8px 24px rgba(61, 50, 38, 0.08);
```

避免强烈黑色投影。

### 边框

```css
border: 1px solid rgba(61, 50, 38, 0.10);
```

如果背景已经有层次，可减少边框，优先通过色块、间距和阴影区分层级。

---

## 6. 纹理规则

为了增强 Organic 感，可在页面上叠加极轻微 grain texture。

推荐方式：

```css
body::before {
  content: '';
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: 0.025;
  z-index: 9999;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
}
```

注意：纹理只应为 1–3% 强度，不可影响文字可读性。

---

## 7. 动效规则

整体动效要像“呼吸”而不是“弹跳”。

### 默认 Transition

```css
transition: all var(--duration-gentle) var(--ease-gentle);
```

### Hover

- 按钮 hover：轻微上浮 `translateY(-2px)`
- 卡片 hover：阴影增加，背景略深
- 不要使用夸张缩放或剧烈弹性动效

```css
.card:hover {
  transform: translateY(-3px);
  box-shadow: 0 18px 50px rgba(61, 50, 38, 0.14);
}
```

### 呼吸动画

可用于背景光斑、装饰圆形、柔和提示：

```css
@keyframes breath {
  0%, 100% { opacity: 0.42; transform: scale(1); }
  50% { opacity: 0.68; transform: scale(1.04); }
}
```

---

## 8. 布局规则

- 页面左右留白要充足
- 卡片之间的间距应偏大
- 避免过度密集的信息堆叠
- 推荐使用 12 栅格或灵活 CSS Grid
- Dashboard 中，核心数字应有明显视觉中心
- 表格尽量卡片化，而不是传统企业软件表格

推荐 spacing：

```css
--space-xs: 8px;
--space-sm: 12px;
--space-md: 20px;
--space-lg: 32px;
--space-xl: 48px;
--space-2xl: 72px;
```

---

## 9. 组件规范

### Button

主按钮：

```css
.button-primary {
  background: var(--sage);
  color: var(--earth-darker);
  border-radius: 999px;
  padding: 12px 20px;
  font-family: var(--font-body);
  font-weight: 600;
  border: 1px solid rgba(61, 50, 38, 0.12);
  box-shadow: 0 8px 24px rgba(61, 50, 38, 0.10);
  transition: all var(--duration-gentle) var(--ease-gentle);
}

.button-primary:hover {
  transform: translateY(-2px);
  background: #7F9277;
}
```

次按钮：

```css
.button-secondary {
  background: rgba(240, 230, 211, 0.7);
  color: var(--earth-dark);
  border-radius: 999px;
  padding: 12px 20px;
  border: 1px solid rgba(61, 50, 38, 0.12);
}
```

### Card

```css
.card {
  background: var(--bg-card);
  border-radius: var(--radius-md);
  padding: 24px;
  border: 1px solid rgba(61, 50, 38, 0.10);
  box-shadow: 0 8px 24px rgba(61, 50, 38, 0.08);
}
```

### Input

```css
.input {
  background: var(--bg-input);
  color: var(--earth-dark);
  border: 1px solid rgba(61, 50, 38, 0.12);
  border-radius: var(--radius-sm);
  padding: 12px 14px;
  font-family: var(--font-body);
}

.input:focus {
  outline: none;
  border-color: var(--sage);
  box-shadow: 0 0 0 4px rgba(139, 157, 131, 0.22);
}
```

### Badge

```css
.badge {
  border-radius: 999px;
  padding: 6px 10px;
  font-size: 12px;
  font-weight: 600;
  background: rgba(139, 157, 131, 0.22);
  color: var(--earth-darker);
}

.badge-profit {
  background: rgba(96, 108, 56, 0.18);
  color: var(--profit-green);
}

.badge-loss {
  background: rgba(155, 59, 42, 0.16);
  color: var(--loss-red);
}
```

---

## 10. Tailwind 使用映射

如果项目使用 Tailwind，可将颜色映射为：

```js
colors: {
  sage: '#8B9D83',
  clay: '#B08B6E',
  terracotta: '#C66B3D',
  ochre: '#C08E3A',
  moss: '#606C38',
  sand: '#E8DCC7',
  oat: '#D4B895',
  earth: {
    dark: '#3D3226',
    darker: '#2A2118',
  },
  loss: '#9B3B2A',
  profit: '#606C38',
}
```

推荐 class 风格：

```txt
bg-sand text-earth-dark rounded-[24px] shadow-[0_8px_24px_rgba(61,50,38,0.08)]
```

---

## 11. Agent 工作方式

当用户要求设计或生成 UI 时，你必须：

1. 默认采用 Organic 色板，除非用户明确要求其他风格。
2. 使用沙色背景、燕麦色卡片、深棕文字。
3. 用 Fraunces 或类似 serif display font 营造标题气质。
4. 用 Epilogue 或类似 warm geometric sans 作为正文。
5. 金额、比例、日期使用 mono font。
6. 所有按钮、卡片、输入框保持大圆角。
7. 增加微弱 grain texture 或暖色阴影。
8. 盈利/成功不用亮绿，用 moss；亏损/失败不用纯红，用 loss-red。
9. 不要把界面做成传统蓝白 SaaS。
10. 输出代码时，优先保证可读、可复用、变量化。

---

## 12. 适用场景

特别适合：

- 个人记账 App
- 投资组合 Dashboard
- 资产追踪工具
- 健康习惯追踪
- 日记 / 笔记 / 知识库
- 咖啡、植物、陶艺、家居品牌
- 生活方式 Landing Page
- 创作者个人站
- 慢节奏生产力工具

不太适合：

- 强科技感 AI SaaS
- 游戏电竞
- 银行企业后台
- 医疗急救系统
- 高对比警报系统

---

## 13. 示例 Prompt 模板

用户可以这样要求 Agent：

```txt
请基于 organic-design-system skill，帮我设计一个个人资产 dashboard。
要求：温暖、有机、大地色、卡片式布局、包含总资产、收益曲线、资产分布和最近交易。
```

```txt
请用 Organic Design System 风格，为我的记账 App 生成一个 React 页面。
```

```txt
把这个页面改成 earthy organic 风格：沙色背景、燕麦卡片、深棕文字、鼠尾草主按钮。
```

---

## 14. 输出质量标准

生成的设计或代码应满足：

- 视觉统一
- 色彩克制
- 层级清晰
- 圆角柔和
- 字体有气质
- 数字易读
- 动效轻柔
- 代码中复用 token，而不是到处写死颜色

如果用户没有给具体内容，先给一个可直接运行的高质量默认版本，而不是反复询问。
