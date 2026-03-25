# 王振宇星际档案库 (WZY Personal Website)

## 项目概述

这是一个以科幻星际主题为设计风格的个人作品集/简历网站。网站采用"星际飞船控制台"的沉浸式UI设计理念，将传统的简历展示转化为星际档案库的交互体验。

- **项目名称**: 王振宇 | 星际档案库
- **技术栈**: 纯 HTML5 + CSS3 + 原生 JavaScript
- **项目类型**: 静态单页应用 (SPA)
- **语言**: 中文

## 文件结构

```
WZYpersonalWEBSITE/
├── index.html    # 主页面文件（约 40KB，包含结构、内容和 JavaScript）
└── style.css     # 样式文件（约 28KB，包含所有 CSS 变量、动画和响应式设计）
```

**注意**: 这是一个极简的静态网站项目，没有使用任何构建工具、包管理器或现代前端框架。

## 技术栈详解

### 核心技术
- **HTML5**: 语义化标签，单页应用架构
- **CSS3**: 
  - CSS 变量（主题色彩系统）
  - Flexbox 和 Grid 布局
  - 复杂动画（@keyframes）
  - 3D 变换效果
  - 响应式设计（媒体查询）
- **原生 JavaScript (ES6+)**:
  - Class 语法（ModuleController, TextScramble）
  - async/await 异步处理
  - DOM 操作和事件监听
  - 动态元素生成

### 设计系统

#### 色彩变量
```css
--color-deep-space: #0a0a.f      /* 深空色 */
--color-space-black: #050508     /* 太空黑 */
--color-star-gold: #ffd700       /* 星战金 */
--color-star-gold-dim: #b8860b   /* 暗金色 */
--color-neon-blue: #00bfff       /* 霓虹蓝 */
--color-neon-cyan: #00ffff       /* 霓虹青 */
--color-plasma-white: #e0f7ff    /* 等离子白 */
--color-hologram: rgba(0, 191, 255, 0.3)  /* 全息色 */
```

#### 动画时长变量
```css
--transition-fast: 0.3s
--transition-normal: 0.5s
--transition-slow: 0.8s
--transition-cinematic: 1.5s
```

## 架构设计

### 页面模块

网站包含三个主要功能模块，通过导航按钮切换：

1. **个人信息 (Personal)**
   - 3D 旋转行星动画
   - 姓名全息文字效果
   - 联系方式（带文字扰码特效）
   - 身份徽章

2. **职业简介 (Career)**
   - 舱门开启动画
   - 技能领域标签
   - 能力进度条
   - 任务履历时间线

3. **技能展示 (Skills)**
   - 超空间跃迁特效
   - 能量光球炸裂动画
   - 技能卡片网格布局
   - SVG 图标

### 核心 JavaScript 类

#### `ModuleController`
管理模块切换和过渡动画的控制器类。

**主要方法**:
- `handleNavClick(e)` - 处理导航点击
- `performTransition(from, to)` - 执行模块间过渡
- `transitionPersonalToCareer()` - 星际扫描效果
- `transitionCareerToSkills()` - 超空间跃迁效果
- `transitionSkillsToPersonal()` - 行星归位效果

#### `TextScramble`
实现文字扰码特效的类，悬停时产生解码动画。

### 特效系统

1. **星空背景** (`createStarfield`)
   - 动态生成 200 颗星星
   - 随机大小和闪烁频率
   - 窗口大小改变时自动重绘

2. **扫描线效果** (`scanLineEffect`)
   - 全屏扫描动画
   - 模块切换时使用

3. **舱门动画** (`hatchOpenEffect`)
   - 左右舱门滑动开启
   - 用于职业模块展示

4. **超空间效果** (`hyperspaceEffect`)
   - 50 条动态线条模拟跃迁
   - 随机位置和动画延迟

5. **文字扰码** (`TextScramble`)
   - 悬停时随机字符解码效果
   - 应用于联系方式

## 开发指南

### 本地运行

由于这是纯静态网站，无需构建步骤：

```bash
# 方法 1: 直接打开文件
open index.html

# 方法 2: 使用 Python 简易服务器
python3 -m http.server 8000

# 方法 3: 使用 Node.js 的 npx
npx serve .
```

### 修改内容

#### 修改个人信息
编辑 `index.html` 中的以下区域：
- 姓名: `<h1 class="name">` 下的 `.name-char` 元素
- 电话: `<span class="value" data-scramble>13919043436</span>`
- 邮箱: `<span class="value" data-scramble>13919043436@163.com</span>`
- 职位: `<span class="badge-text">大数据应用顾问</span>`

#### 修改技能数据
在 `index.html` 的 `skills-grid` 区域：
- 技能名称: `.skill-name`
- 技能描述: `.skill-desc`
- 熟练度: `.level-dots` 下的 `span.active` 数量（1-5 个）

#### 修改主题颜色
编辑 `style.css` 中的 CSS 变量（`:root` 选择器内）。

### 添加新模块

1. **HTML**: 在 `<main class="content-display">` 内添加新的 `<section class="module">`
2. **CSS**: 为新模块添加对应的样式规则
3. **JavaScript**: 
   - 在 `ModuleController.modules` 中添加新模块引用
   - 在导航中添加对应的按钮
   - 添加模块间的过渡动画方法

## 响应式断点

```css
/* 平板设备 */
@media (max-width: 1024px) { ... }

/* 手机横屏/小平板 */
@media (max-width: 768px) { ... }

/* 手机竖屏 */
@media (max-width: 480px) { ... }
```

## 性能注意事项

1. **星空背景**: 200 颗星星使用绝对定位，大量重绘可能影响低端设备性能
2. **动画**: 大量使用 CSS 动画和变换，已使用 `will-change` 优化
3. **事件监听**: 使用事件委托，避免过多监听器

## 浏览器兼容性

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

需要支持以下特性：
- CSS 变量 (Custom Properties)
- CSS Grid 和 Flexbox
- ES6 Class 和 async/await
- Backdrop Filter

## 部署

此项目可部署到任何静态网站托管服务：

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages
- 传统 Web 服务器 (Apache/Nginx)

**部署步骤**:
1. 上传 `index.html` 和 `style.css` 到服务器
2. 确保两个文件在同一目录下
3. 配置默认首页为 `index.html`

## 故障排除

### 动画不流畅
- 检查浏览器是否启用了"减少动画"偏好设置
- 在低端设备上可减少星星数量（修改 `starCount` 变量）

### 文字扰码效果不工作
- 确认元素有 `data-scramble` 属性
- 检查 JavaScript 是否在 DOM 加载后执行

### 布局错乱
- 确认 CSS 文件正确加载
- 检查浏览器是否支持 CSS Grid 和 Flexbox

## 版权和许可

此项目为个人作品集网站，所有设计元素和代码均为项目作者原创。
