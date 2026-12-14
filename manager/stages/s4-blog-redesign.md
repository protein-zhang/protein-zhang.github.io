<!-- 定位：项目事件记录，记录个人名片改造成博客入口的目标、决策、结果和验证证据 -->

# S4：个人名片博客化改造

## 目标

把首页从包含大量个人介绍的名片页调整为个人博客入口，用于沉淀想法、实际应用和工具笔记；公开身份只使用网名“蛋白酱 / DBJ”，联系方式仅保留邮箱和微信。

## 关键决定

- 移除 `About` 区块和旧的 bio、skills、meta 数据，首页不再展示长篇履历、技能清单或工作背景。
- Hero 改为博客导语，保留网名、简短站点说明、主题标签和文章入口；不再提供“关于我”按钮。
- 文章数据增加 `category` 与 `topics`，文章卡片显示分类、日期和主题标签，并按日期倒序排列；通过保留源索引确保 hash 详情路由不串文。
- 联系方式从微信、QQ、邮箱、GitHub 收敛为邮箱和微信，页面不再提供其他公开联系入口。
- 页面标题和 description 改为“个人博客”，Footer 改为“记录想法与实践”；未引入新依赖。

## 变更

- `src/content/site.ts`：删减个人资料模型，更新博客导语，并补充文章分类与主题标签。
- `src/App.tsx`：移除 About 区块。
- `src/components/Hero.tsx`、`Posts.tsx`、`Contact.tsx`、`Footer.tsx`：改为博客首页结构、文章元数据卡片和精简联系方式。
- `src/components/About.tsx`：删除未再使用的个人介绍组件。
- `index.html`、`src/index.css`：更新页面元信息并补充键盘焦点与选中文字样式。

## 验证

- `npm run build`：通过，TypeScript 检查和 Vite 构建均成功。
- `git diff --check`：通过；仅有 Windows 工作区换行符提示。
- 内容复核：源码中首页未再出现 QQ、GitHub 联系项、长篇 bio 或“个人名片”标题；网名只保留“蛋白酱 / DBJ”。
- 未覆盖：浏览器逐项视觉回归、GitHub Actions 远程发布结果。

## 遗留

- 已提交并推送：`d939e01 refactor: turn personal site into blog landing page`；需要继续观察 GitHub Actions 是否完成 Pages 发布。
- `manager/skill.md` / `manager/SKILL.md` 在本次现场不存在；本次记录依据已加载的 project-manager 规则完成。
