# agent.md

本文件给在本仓库工作的 AI 编程代理阅读。开始修改前先读这里，并遵守其中的约定。

## 项目概览

- lczhuigz 的个人主页：Astro 7 静态站点，使用原生 CSS 和少量内联脚本，没有 Tailwind，也没有 UI 框架。
- 站点正文和界面主要使用中文；代码注释、提交信息沿用仓库已有的中文风格。
- 构建产物输出到 `dist/`，部署在 Vercel。`dist/`、`.astro/`、`node_modules/` 等均为本地或生成内容，不要提交。

## 常用命令

```bash
npm install          # 安装依赖
npm run dev          # 本地开发，默认 http://localhost:4321
npm run build        # 构建到 dist/
npm run preview      # 预览构建产物，需要先 build
npm run verify       # 截图检查横向溢出，需要 preview 在运行且有 Chrome / Edge
npm run audit:links  # 检查站内、站外链接行为
```

- 修改代码后至少运行 `npm run build`。涉及样式或交互时，尽量再用 `npm run verify` 检查。
- 只有在任务确实涉及数据刷新时才运行 `npm run data`、`npm run stats` 或 `npm run blog`。
- 仓库没有单元测试脚本；以构建和 `scripts/` 下的验证脚本为准。

## 目录与配置

- `src/data/site.ts`：站点配置中心。站点名、简介、头像、品牌标记图片、社交链接、导航、关于页内容都在这里。
- `src/data/projects.ts`、`src/data/friends.ts`、`src/data/posts.ts` 等：各自的页面内容。
- `src/layouts/Base.astro`：`<head>`、SEO、全局布局、导航和页脚。
- `src/components/Nav.astro`：吸顶导航与移动端抽屉。
- `src/components/Footer.astro`：页脚。
- `src/styles/global.css`：设计令牌和全站样式。
- `src/pages/`：各页面及构建期生成的 `robots.txt`、`sitemap.xml`。
- `scripts/`：数据抓取与本地验收脚本，不参与页面运行时。
- `README.md`：面向站主的完整使用与部署说明。

### 品牌标记图片

- 浏览器标签页 favicon、导航栏、移动端抽屉和页脚左上角的品牌标记都读取 `src/data/site.ts` 中的 `site.brandMarkImage`。
- 当前值是站内根路径 `/avatar.jpg`（与 `public/avatar.jpg` 是同一张图），也可以改成完整的图片 URL。想换图只改这个值，不要改组件里的图片地址；本地静态资源要使用 `/` 开头的站点根路径，不要写成 `public/...`。
- 该值为空字符串时，三个品牌标记位置回退显示 `site.name` 的首字母，favicon 与 apple-touch-icon 分别回退到 `public/favicon.svg` 与 `public/avatar.jpg`。
- 该图片以 `<img class="brand__mark" alt="">` 渲染，大小为 32×32，圆角与 `object-fit: cover` 由 `src/styles/global.css` 的 `.brand__mark` 控制。它是装饰元素，紧邻的品牌文字负责提供可访问名称。
- `site.avatar` 是首页个人头像的独立配置，当前与品牌图恰好使用同一张图片；改其中一项不会自动改另一项。不要把品牌图与 `public/og.png` 混淆。

### 其他配置位置

- 站点域名：`astro.config.mjs` 的 `site`，可用环境变量 `SITE_URL` 覆盖。
- 主题色与设计令牌：`src/styles/global.css` 顶部的 CSS 自定义属性。
- 外链属性统一使用 `src/lib/links.ts` 中的辅助函数，不要在各处手写不一致的 `target` / `rel`。

## 数据与生成文件

- `src/data/github-stats.json`、`src/data/blog.json` 由 GitHub Actions 每天运行抓取脚本更新，除非任务明确要求，否则不要手改，也不要把无关的数据更新混进本次改动。
- `scripts/fetch-stats.mjs` 写入 GitHub 统计快照；`scripts/fetch-blog.mjs` 写入博客快照。
- `public/og.png` 由 `scripts/make-og.py` 生成，不要手改二进制内容。
- `public/avatar.jpg`、`public/favicon.svg`、`public/grain.svg` 是静态资源。

## 开发约定

- 只做任务要求的最小改动，不顺手重构、格式化或重写无关文件；保留已有的用户改动。
- 内容优先配置在 `src/data/site.ts`，不要在多个组件里重复写死同一份数据。
- 预渲染静态 HTML 优先；不要无必要地引入客户端框架、依赖或运行时接口。
- 样式保持原生 CSS，新的设计值优先复用 `global.css` 中已有的自定义属性与类。
- 页面内中文文案和注释保持简洁；组件逻辑使用 TypeScript，注意 `astro check` 与类型标注。
- 改动提交前用 `git diff` 核对自己的改动范围，确保没有夹带生成物、截图、浏览器配置目录或无关数据。

## 提交信息

- 使用 Conventional Commits 风格，例如 `feat: 品牌标记支持自定义图片 URL`、`docs: 添加 agent.md 开发指引`、`fix: 修复移动端导航抽屉`。
- 一次提交只包含一个主题；数据机器人的提交格式为 `chore: 更新站点数据 YYYY-MM-DD`，不要手动模仿或修改它们。
