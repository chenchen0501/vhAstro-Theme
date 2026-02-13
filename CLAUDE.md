# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

vhAstro-Theme 是一款基于 Astro 构建的优雅响应式博客主题，支持 Markdown/MDX 文章、评论系统、搜索功能等。

在线演示：https://www.vvhan.com

## 常用命令

```bash
# 安装依赖
pnpm install

# 本地开发（默认 http://0.0.0.0:4321）
pnpm dev

# 构建生产版本
pnpm build

# 预览构建结果
pnpm preview

# 创建新文章
pnpm newpost "文章标题"

# 开启/关闭开发工具栏
pnpm ondev
pnpm offdev
```

## 核心架构

### 配置系统

- **主配置文件**：`src/config.ts` - 包含网站标题、导航、主题颜色、评论系统、广告等所有配置
- **内容配置**：`src/content.config.ts` - 定义博客文章的 frontmatter schema

### 内容管理

- **文章存储**：`src/content/blog/` - 按年月组织（如 `2025/02/文章名.md`）
- **页面数据**：`src/page_data/` - 存放友链、动态、圈子等页面的静态数据
  - `Link.ts` - 友情链接
  - `Talking.ts` - 说说动态
  - `Friends.ts` - 圈子（RSS订阅）

### 文章 Frontmatter 格式

```yaml
---
title: 标题
categories: 分类
tags: ['标签1', '标签2']
id: 唯一ID
date: YYYY-MM-DD HH:mm:ss
updated: YYYY-MM-DD HH:mm:ss  # 可选
cover: 封面图URL  # 可选，为空则随机使用 /public/assets/images/banner 中的图片
recommend: false  # 是否推荐
top: false  # 是否置顶
hide: false  # 是否隐藏
---
```

### 目录结构

```
src/
├── components/      # Astro 组件（ArticleCard、Comment、Search 等）
├── content/
│   └── blog/       # 博客文章（按年/月组织）
├── layouts/        # 布局组件（Layout、PageLayout、ToolLayout）
├── page_data/      # 页面静态数据（友链、动态、圈子）
├── pages/          # 路由页面
│   ├── about/      # 关于页面
│   ├── archives/   # 归档页面
│   ├── article/    # 文章详情页
│   ├── categories/ # 分类页面
│   ├── friends/    # 圈子页面
│   ├── links/      # 友链页面
│   ├── message/    # 留言页面
│   ├── tag/        # 标签页面
│   ├── talking/    # 动态页面
│   └── [...page].astro  # 首页分页
├── plugins/        # Markdown 自定义插件
├── scripts/        # 客户端脚本
├── styles/         # 全局样式
├── utils/          # 工具函数
└── config.ts       # 主配置文件
```

### 技术栈

- **框架**：Astro 5.x + TypeScript
- **路由过渡**：@swup/astro（视图过渡动画）
- **Markdown**：支持 MDX、数学公式（KaTeX）、自定义指令
- **样式**：Less
- **包管理器**：pnpm

### 关键特性

1. **视图过渡**：使用 Swup 实现页面切换动画，配置在 `astro.config.mjs`
2. **阻尼滚动**：通过 Lenis 库实现丝滑滚动效果，速度配置在 `config.ts` 的 `ScrollSpeed`
3. **SVG 图标**：所有图标使用 SVG，存放在 `public/assets/images/svg/`，通过 `Svg.astro` 组件引用
4. **评论系统**：支持 Twikoo 和 Waline，只能同时启用一个
5. **自定义 Markdown 指令**：
   - `:::note` - 文章描述块
   - `::btn[文本]{link="链接" type="info"}` - 按钮组件

### 路径别名

使用 `@/` 作为 `src/` 的别名，配置在 `tsconfig.json` 和 `astro.config.mjs`

### 部署

支持部署到 Vercel、Netlify、Cloudflare Pages、GitHub Pages 等静态托管平台。

构建输出目录：`dist/`
静态资源目录：`dist/vh_static/`
