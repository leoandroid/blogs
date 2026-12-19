# [Leo Blogs](https://leoandroid.github.io/blogs/)

基于 [Hugo](https://gohugo.io/) 的个人技术博客，源码用 Markdown 编写，推送 `main` 分支后由 GitHub Actions 自动构建并发布到 GitHub Pages。

- 在线地址：<https://leoandroid.github.io/blogs/>

- 主题：[hugo-PaperMod](https://github.com/adityatelange/hugo-PaperMod)（已内置在 `themes/PaperMod`，非 submodule）
- 站点配置：`config.toml`
- 文章目录：`content/post/`
- 本地构建产物：`docs/`（`publishDir`）
- 发布工作流：`.github/workflows/hugo.yml`

## 目录结构

```
blogs/
├── archetypes/            # hugo new 生成文章时的模板
├── content/
│   ├── post/              # 博客文章（Markdown）
│   └── archives/          # 归档页
├── docs/                  # 本地 hugo 构建产物（CI 也会重新构建）
├── themes/PaperMod/       # 内置主题
├── config.toml            # 站点配置（标题、菜单、参数、社交链接等）
└── .github/workflows/    # GitHub Actions 发布流程
```

## 环境准备

本地需要安装 Hugo **extended** 版本（当前 CI 用 `0.148.2`，本地建议同版本）：

```bash
# macOS
brew install hugo

# 确认版本
hugo version
```

## 本地预览

> 必须在**仓库根目录**（含 `config.toml`）下运行；在子目录启动会报 `Unable to locate config file`。

在仓库根目录启动开发服务器，改动实时刷新：

```bash
hugo server -D
```

由于 `config.toml` 的 `baseURL` 带 `/blogs/` 子路径（线上 Pages 地址需要），本地站点同样挂在该子路径下，访问：

```
http://localhost:1313/blogs/
```

若想在本地用根路径访问，启动时临时覆盖 baseURL（不改配置文件，线上仍走 `/blogs/`）：

```bash
hugo server -D -b http://localhost:1313/
```

然后打开 http://localhost:1313/ 。`-D` 表示同时渲染草稿（`draft = true`）文章。

## 新增一篇文章

### 方式一：命令行生成（推荐）

```bash
hugo new post/2026-12-20-my-new-post.md
```

生成的文件带默认 front matter：

```toml
+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
+++
```

### 方式二：直接新建文件

在 `content/post/` 下新建 `.md` 文件，文件名建议带日期前缀，如 `2026-12-20-git-tips.md`。front matter 最少写：

```toml
---
title: "文章标题"
date: 2026-12-20
tags:
  - Git
---
```

### 发布前检查

- 草稿文章默认不发布。确认要上线时，把 front matter 里的 `draft = true` 删掉或改为 `false`。
- 正文用标准 Markdown；旧文章里内嵌的原生 HTML 已通过 `config.toml` 的 `markup.goldmark.renderer.unsafe = true` 允许渲染。

## Front Matter 字段说明

文章开头 `---` 之间的元信息分两类：**Hugo 内置字段**通用，换主题不用改；**主题私有参数**只对 PaperMod 生效，换主题需对照新主题文档。

### Hugo 内置字段（通用）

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

### PaperMod 私有参数（换主题需核对）

只在当前主题生效，文章级覆盖站点默认配置：

| 参数 | 作用 |
|---|---|
| `ShowToc` | 是否显示目录 |
| `TocOpen` | 目录默认展开 |
| `hideSummary` | 列表页隐藏摘要 |
| `hideMeta` | 隐藏作者/日期等元信息 |
| `hideFooter` | 隐藏文章页脚 |
| `ShareButtons` | 是否显示分享按钮 |
| `ShowReadingTime` | 显示阅读时长 |
| `ShowPostNavLinks` | 显示上一篇/下一篇 |
| `ShowCodeCopyButtons` | 代码块复制按钮 |
| `ShowWordCount` | 显示字数 |
| `comments` | 开关评论 |

### 换主题注意事项

- 内置字段（上表第一部分）换到任何 Hugo 主题都能直接用。
- 私有参数（第二部分）新主题可能不识别或改名，不认识的字段会被忽略、不报错但不生效，需按新主题文档对照改写。
- 旧主题/旧平台残留的私有约定（如旧订阅开关、GitLab 的 `[[_TOC_]]`）在新主题下无效，应清理。

## 更新与发布

1. 写完文章，本地预览确认无误：

   ```bash
   hugo server -D
   ```

2. 提交并推送到 `main` 分支：

   ```bash
   git add -A
   git commit -m "post: 新增 xxx 文章"
   git push origin main
   ```

3. 推送后 GitHub Actions 自动执行 `.github/workflows/hugo.yml`：
   - 检出代码 → 安装 Hugo 0.148.2 → `hugo --gc --minify` 构建 → 上传 Pages 产物；
   - 构建成功后自动部署到 GitHub Pages。
   - 也可以在仓库 Actions 页面手动触发 `Build and deploy`（`workflow_dispatch`）。

4. 在 Actions 页面确认构建为绿色；发布完成后访问站点（地址见仓库 Settings → Pages，或 `config.toml` 的 `baseURL`）。

## 常用配置（config.toml）

- `baseURL`：站点访问地址，仓库名变化时要同步修改。
- `[params.homeInfoParams]`：首页标题和简介。
- `[[params.socialIcons]]`：社交图标链接。
- `[menu]`：顶部导航菜单（归档 / 标签 / 分类）。
- `ShowToc`、`ShowCodeCopyButtons`、`enableSearch` 等：文章页开关。

## 相关文档

- [Hugo 官方文档](https://gohugo.io/)
- [PaperMod 主题说明](https://github.com/adityatelange/hugo-PaperMod)
- [Hugo + GitHub Pages 搭建个人博客](https://jianzhnie.github.io/post/hugo_site/)
- [Hugo 主题列表](https://themes.gohugo.io/)
