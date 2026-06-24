---
name: report-html-style
description: 生成蓝灰商务风格的中文单页 HTML 汇报文件。Use when the user asks to create, rewrite, polish, or style an HTML report, 汇报页, 总结页, OKR 汇报, 方案汇报, or wants output matching report.html.
---

# Report HTML Style

## 适用场景

当用户要求生成或改写“汇报型 HTML 文件”时使用本 Skill。目标是产出一个可直接打开的单页 HTML：结构清晰、叙事克制、视觉偏商务汇报，适合 OKR、方案说明、复盘总结、推进计划、机制设计等内容。

## 核心风格

- 使用简体中文，语气判断明确、短句为主，避免营销腔。
- 页面整体是“深蓝 Hero + 浅灰背景 + 白色卡片”的商务风。
- 主色使用深蓝与中蓝：`#1e3a5f`、`#2d6a9f`；正文深灰：`#4a5568`；背景浅灰：`#f7f8fa`。
- 内容宽度控制在 `860px` 左右，留出充足呼吸感。
- 用卡片承载观点，用标签、对比卡、角色卡辅助表达，不堆砌大段文字。
- 使用系统中文字体：`"PingFang SC", "Microsoft YaHei", "Helvetica Neue", sans-serif`。

## 页面结构

优先采用以下结构：

1. Hero：只放一个主标题，不生成 eyebrow、副标题、署名、组织名称或材料说明。
2. OKR/摘要卡：用 2-4 行标签化信息说明目标、抓手、衡量、结论。
3. 核心逻辑卡：用 1-2 段解释判断，并用 `.key-point` 提炼一句核心结论。
4. 机制/路径模块：用编号胶囊卡展示 2-3 个关键机制。
5. 分章节内容块：每章一个 `.section-title` 加一个 `.content-block`。
6. 对比或责任边界：有“推荐/不推荐”“覆盖到位/覆盖不足”等二分判断时使用 `.compare-grid`。
7. 角色或落地分工：有多方责任时使用 `.role-grid`。

## HTML 生成要求

- 生成完整 HTML 文件，包含 `<!DOCTYPE html>`、`lang="zh-CN"`、`meta viewport` 和内联 `<style>`。
- CSS 写在页面内，便于单文件交付。
- 默认不依赖外部图片、字体、图标库或 JS。
- 类名沿用本模板：`.hero`、`.container`、`.okr-section`、`.section-title`、`.insight-card`、`.key-point`、`.mechs`、`.mech-pill`、`.content-block`、`.tag-row`、`.compare-grid`、`.role-grid`。
- 移动端使用 `@media (max-width: 640px)`，将两栏网格改为单栏。
- 避免在 HTML 中使用 Markdown 符号；强调内容用 `<strong>`。

## 组件规范

### Hero

- 背景：`linear-gradient(135deg, #1e3a5f 0%, #2d6a9f 100%)`
- 标题：`38px`、`700`、白色、居中。
- 上下留白：约 `64px 0 52px`。
- 标题必须是单段式，只使用一个 `<h1>`。
- 不要生成 `.eyebrow`、`.sub` 或类似副标题元素。
- 不要在 Hero 中展示“团队/部门名称”“面向业务交流的技术分享材料”“汇报材料”等说明性文字；这些信息如确实必要，应放入摘要卡正文。

### 内容容器

- `.container` 设置 `max-width: 860px; margin: 0 auto; padding: 0 24px 80px;`
- 主要卡片圆角为 `16px`，阴影使用轻量透明黑：`rgba(0,0,0,0.06)` 到 `rgba(0,0,0,0.08)`。

### OKR/摘要卡

用 `.okr-section` 从 Hero 下方轻微上浮：`margin-top: -28px`。每行采用两列：

```html
<div class="okr-row">
  <div class="okr-label">目标</div>
  <div class="okr-content">一句话说明目标，关键数字用 <strong>强调</strong></div>
</div>
```

### 章节标题

章节标题由中文序号和完整标题组成。标题文本必须连续书写，不要为了局部强调把标题拆成多个词或多个标签，也不要在标题中间插入空格。

```html
<div class="section-title">
  <div class="badge">二、</div>
  <h2>核心逻辑</h2>
</div>
```

标题保持 `22px`、`700`，不要使用过多颜色。序号默认深色即可。避免生成 `整体 <span>建设目标</span>`、`核心 <span>判断</span>` 这类结构；应写成 `整体建设目标`、`核心判断`。

### 核心观点卡

`.insight-card` 用于放置最重要的判断，段落控制在 1-2 段，随后用 `.key-point` 单独突出结论：

```html
<div class="insight-card">
  <p>先解释背景和因果关系，关键判断用 <strong>强调</strong>。</p>
  <div class="key-point">推进核心：一句可复述的结论</div>
</div>
```

### 机制胶囊卡

适合展示 2 个并列机制：

```html
<div class="mechs">
  <div class="mech-pill">
    <div class="num">1</div>
    <div class="text">
      <strong>机制名称</strong>
      <span>一句解释它为什么有效</span>
    </div>
  </div>
</div>
```

### 内容块

`.content-block` 用于常规章节，段落间距大，适合 2-4 段加少量标签或对比卡。

标签使用：

```html
<div class="tag-row">
  <div class="tag blue">关键抓手</div>
  <div class="tag gray">补充说明</div>
</div>
```

### 两栏对比

有明确正反、责任分界、前后变化时使用：

```html
<div class="compare-grid">
  <div class="compare-card good">
    <div class="card-head">覆盖到位</div>
    <p>认定为系统性问题</p>
  </div>
  <div class="compare-card bad">
    <div class="card-head">覆盖不足</div>
    <p>认定为过程不合规</p>
  </div>
</div>
```

### 角色分工

角色卡用于“开发/测试”“业务/平台”“Owner/协同方”等分工：

```html
<div class="role-grid">
  <div class="role-card dev">
    <div class="role-name">开发者</div>
    <h3>承担代码质量主要责任</h3>
    <ul>
      <li>职责一</li>
      <li>职责二</li>
    </ul>
  </div>
</div>
```

## 写作方法

- 先提炼“目标、现状、矛盾、机制、落地”五类信息，再写页面。
- 每个章节只表达一个核心判断。
- 核心结论用“推进核心：”“关键变化：”“落地原则：”这类短语开头。
- 卡片标题尽量是名词短语，正文解释因果。
- 重要数字、责任边界、机制名称用 `<strong>`。
- 不要把页面写成 PPT 大纲；每段要能独立说明一个判断。

## 质量检查

交付前检查：

- HTML 可单文件打开，无外链依赖。
- 页面在桌面端为 860px 内容宽度，移动端两栏变单栏。
- 标题层级清楚：Hero 仅一个主标题，下面是章节标题和卡片标题。
- Hero 不包含 eyebrow、副标题、署名、组织名称或材料说明。
- 每个卡片文字不过密，段落通常不超过 4 行。
- 至少有一个 `.key-point` 提炼全文最重要结论。
- 颜色、圆角、阴影与 `report.html` 保持一致，不新增高饱和杂色。
