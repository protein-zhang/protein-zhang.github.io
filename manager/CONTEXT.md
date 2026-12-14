<!-- 定位：项目上下文索引，L1 启动时加载的唯一索引文件，回答"是什么、做到哪、详情在哪" -->

# 蛋白酱 · DBJ 个人网站 - 上下文索引

## 项目身份

- **目标**：0 成本、纯前端的个人名片/博客站，托管于 GitHub Pages

- **技术栈**：Vite 5 + React 18 + TypeScript（GitHub Actions 自动构建部署）

- **创建时间**：2026-09-03

## 当前状态
- **阶段**：S4-个人名片博客化改造（已完成，已推送，等待 Actions 发布）
- **进度**：100%
- **正在做**：无；等待 GitHub Actions 完成发布
- **已确认现状**：首页以想法、实践和工具笔记为主，不再展示长篇个人介绍；联系方式只保留邮箱和微信
- **验证**：pass；`npm run build` 通过，未做浏览器逐项回归
- **阻塞项**：无（知犀链接用途仍待确认，但已不在首页展示）

## 已完成阶段摘要

| 阶段 | 做了什么                                                  | 详情                                      |
| -- | ----------------------------------------------------- | --------------------------------------- |
| S1 | 单文件站 → Vite+React 工程化，接入 CI 自动部署并上线                   | → stages/s1-rebuild.md                  |
| S2 | 新增 hash 路由文章详情页（可返回）+ 真实联系方式 + project-manager 技能介绍文章 | → stages/s2-router-contact-post.md      |
| S3 | 详情改弹窗化（页面不跳转）+ 瀑布流文章列表 + 四大区块滚动渐入渐出 + 淡雅黄昏主题切换        | → stages/s3-modal-masonry-fade-theme.md |
| S4 | 首页从个人名片改为博客入口：移除长篇简介，文章增加分类/主题标签，联系方式收敛为邮箱和微信 | → stages/s4-blog-redesign.md |

## 导航规则

- 修改页面/样式/文章 → 读 src/content/site.ts 与 src/components/Hero.tsx、Posts.tsx、Contact.tsx

- 排查线上渲染/部署问题 → 读 docs/troubleshooting.md

- 了解整体架构/构建产物 → 读 docs/architecture.md

- 需要本地开发/部署操作 → 读 user-manual/development.md + setup.md

- 遇到 `{{占位符}}` 或需写入敏感信息 → 读 privacy.md

## 遗留问题

- 自定义域名/CDN 国内加速为可选项（未做）

- 浏览器/CDN 缓存可能导致更新后短暂白屏，需硬刷新（详见 docs/troubleshooting.md）

- 知犀思维导图 skill（zhixi-manager-skill）链接已登记 privacy.md，是否展示到网站待用户确认
