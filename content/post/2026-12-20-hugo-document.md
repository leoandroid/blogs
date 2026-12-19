---
title: Hugo 博客本地搭建与发布备忘
date: 2026-12-20T01:30:00+08:00
tags:
  - Hugo
  - GitHub Pages
  - Stack
---

> 基于本仓库实际配置整理的备忘：Hugo 静态站点 + Stack 主题 + GitHub Actions 自动发布到 GitHub Pages。内容以本机当前环境为准，命令、路径、版本都对应仓库现状。

## 一、技术栈概览

- **站点生成器**：[Hugo](https://gohugo.io/)（Go 编写的静态站点生成器），需要 **extended** 版本（编译 SCSS 用）。
- **主题**：[Stack](https://github.com/CaiJimmy/hugo-theme-stack)，内置在 `themes/Stack`，非 Git submodule。
- **源码格式**：文章用 Markdown，放在 `content/post/`。
- **托管**：GitHub Pages，由 GitHub Actions 在推送 `main` 后自动构建并部署。
- **在线地址**：<https://leoandroid.github.io/blogs/>

## 二、环境准备

本地安装 Hugo extended（当前 CI 用 `0.148.2`，本地建议同版本）：

```bash
# macOS
brew install hugo

# 确认版本（需要带 extended）
hugo version
```

版本基线：

| 环境 | Hugo 版本 | 说明 |
|---|---|---|
| 本地 | 0.148.1 + extended | 用于预览、构建 |
| CI（Actions） | 0.148.2 + extended | 发布时实际构建版本 |
| Stack 主题 | v3.34.0 | 最低要求 Hugo 0.123.0，兼容当前 0.148 |

> 注意：Stack v4.x / master 要求 Hugo ≥ 0.157，与当前 CI 的 0.148 不兼容，不要随意升级到 v4.x；如要升级需先把 CI 的 `HUGO_VERSION` 提到 0.157+。

## 三、目录结构

```
blogs/
├── archetypes/            # hugo new 生成文章时的模板
├── assets/               # 站点级静态资源（图标、图片、jsconfig.json）
├── content/
│   ├── post/             # 博客文章（Markdown）
│   ├── archives/         # 归档页（layout: archives）
│   └── page/             # 独立页面（搜索页等）
├── static/               # 原样拷贝到产物的资源（favicon、正文配图）
├── docs/                 # 本地/CI 构建产物（publishDir）
├── themes/Stack/         # 内置主题
├── hugo.yaml            # 站点配置（标题、菜单、参数、社交链接等）
├── resources/           # Hugo 构建缓存（已 gitignore，不入库）
└── .github/workflows/   # GitHub Actions 发布流程
```

## 四、站点配置（hugo.yaml）

配置文件是 `hugo.yaml`（Hugo 默认会自动识别）。常用关键项：

| 配置项 | 作用 |
|---|---|
| `baseurl` | 站点访问地址，仓库名或用户名变化时要同步修改 |
| `theme` | 主题名，对应 `themes/Stack` 目录 |
| `title` / `copyright` | 站点标题与版权 |
| `hasCJKLanguage` | 中文内容，正确统计字数与摘要 |
| `DefaultContentLanguage` | 默认语言 `zh-cn` |
| `permalinks` | 文章与独立页面的 URL 规则 |
| `params.mainSections` | 首页列表读取的内容目录（`post`） |
| `params.sidebar` | 侧边栏 emoji、副标题、头像 |
| `params.article` | 目录、阅读时长、数学公式、标题锚点、许可协议开关 |
| `params.widgets` | 首页 / 文章页侧边栏组件 |
| `params.comments` | 评论开关与服务商（当前关闭） |
| `params.colorScheme` | 明暗模式：auto / light / dark，及是否允许切换 |
| `menu.social` | 社交图标链接（GitHub） |
| `markup.goldmark.renderer.unsafe` | 允许正文内嵌原生 HTML 渲染 |
| `markup.highlight` | 代码块高亮、行号、缩进等设置 |

URL 规则：

```yaml
permalinks:
  post: /post/:slug/
  page: /:slug/
```

## 五、本地预览

> 必须在**仓库根目录**（含 `hugo.yaml`）下运行；在子目录启动会报 `Unable to locate config file or config directory`。

启动开发服务器，改动实时刷新：

```bash
hugo server -D
```

`-D` 表示同时渲染草稿（`draft = true`）文章。

由于 `baseurl` 带 `/blogs/` 子路径（线上 Pages 地址需要），本地站点同样挂在该子路径下：

```
http://localhost:1313/blogs/
```

若想在本地用根路径访问，启动时临时覆盖 baseURL（不改配置文件，线上仍走 `/blogs/`）：

```bash
hugo server -D -b http://localhost:1313/
```

然后打开 http://localhost:1313/ 即可。

本地完整构建（产物输出到 `docs/`）：

```bash
hugo --gc --minify -d docs
```

- `--gc`：清理未被引用的缓存文件。
- `--minify`：压缩 HTML / CSS / JS。
- `-d docs`：指定产物目录。

## 六、新增一篇文章

### 方式一：命令行生成（推荐）

```bash
hugo new post/2026-12-20-my-new-post.md
```

生成的文件带默认 front matter（YAML 格式，文件开头与结尾用 `---` 包裹）：

```yaml
date: '{{ .Date }}'
draft: true
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
```

### 方式二：直接新建文件

在 `content/post/` 下新建 `.md` 文件，文件名建议带日期前缀，如 `2026-12-20-git-tips.md`。front matter 最少写：

```yaml
title: "文章标题"
date: 2026-12-20
tags:
  - Git
```

### Front Matter 字段说明

文章开头 `---` 之间的元信息分两类：**Hugo 内置字段**通用，换主题不用改；**主题私有参数**只对当前主题生效。

#### Hugo 内置字段（通用）

| 字段 | 作用 |
|---|---|
| `title` | 文章标题 |
| `date` | 发布日期（`YYYY-MM-DD` 或带时区） |
| `draft` | `true` 为草稿，默认不发布 |
| `tags` | 标签列表 |
| `categories` | 分类列表 |
| `description` | 摘要描述（SEO / 列表页） |
| `weight` | 列表排序权重，越小越靠前 |
| `slug` | 自定义 URL 末尾 |
| `aliases` | 旧地址跳转别名 |
| `summary` | 手动指定列表摘要（不填则自动截取正文） |
| `images` | 封面图路径列表 |
| `layout` | 指定覆盖主题布局模板 |
| `publishDate` / `lastmod` | 发布时间 / 最后修改时间 |

#### Stack 私有参数（文章级可覆盖站点默认）

| 参数 | 作用 |
|---|---|
| `article.toc` | 是否显示目录 |
| `article.readingTime` | 显示阅读时长 |
| `article.math` | 是否启用 KaTeX 数学公式 |
| `article.headingAnchor` | 标题锚点链接 |
| `article.license.enabled` | 是否显示文章许可协议 |
| `comments.enabled` / `comments.provider` | 评论开关与服务商 |

> 旧主题/旧平台残留的私有约定（如旧订阅开关、GitLab 的 `[[_TOC_]]`）在新主题下无效，应清理；不认识的主题字段会被忽略、不报错但不生效。

## 七、发布流程

1. 写完文章，本地预览确认无误：

   ```bash
   hugo server -D
   ```

2. 确认要上线的文章已去掉 `draft = true`（或改为 `false`）。

3. 提交并推送到 `main`：

   ```bash
   git add -A
   git commit -m "post: 新增 xxx 文章"
   git push origin main
   ```

4. 推送后 GitHub Actions 自动执行 `.github/workflows/hugo.yml`：
   - 检出代码 → 安装 Go / Node / Dart Sass / Hugo 0.148.2 → `hugo --gc --minify` 构建 → 上传 Pages 产物；
   - 构建成功后自动部署到 GitHub Pages；
   - 也可以在仓库 Actions 页面手动触发 `Build and deploy`（`workflow_dispatch`）。

5. 在 Actions 页面确认构建为绿色，发布完成后访问站点。

## 八、常用排查

### `Unable to locate config file`

不在仓库根目录运行了。`cd` 到含 `hugo.yaml` 的根目录再执行命令。

### 本地访问根路径 404

`baseURL` 带 `/blogs/` 子路径，本地默认访问 `http://localhost:1313/blogs/`；想根路径访问用：

```bash
hugo server -D -b http://localhost:1313/
```

### 草稿文章不显示

检查 front matter 是否还是 `draft = true`；预览时加 `-D` 才能看到草稿，正式发布前要删除该标记。

### CI 构建失败

- 先看 Actions 里 `Build the site` 步骤的报错日志；
- 主题是内置目录，无需递归拉 submodule；
- SCSS / TS 由 Hugo extended 内置工具链编译，不依赖 `npm install`；
- Node 20 deprecated 只是警告，不阻断构建。

## 九、相关链接

- [Hugo 官方文档](https://gohugo.io/)
- [Stack 主题](https://github.com/CaiJimmy/hugo-theme-stack) ｜ [演示站点](https://demo.stack.jimmycai.com)
- [Hugo 主题列表](https://themes.gohugo.io/)
