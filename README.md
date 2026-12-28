# ZekSua's Blog（本地源码）

- 线上地址：https://saiz26.github.io/ZekSua.github.io/
- GitHub 仓库：https://github.com/SaiZ26/ZekSua.github.io
- 技术栈：Hexo 7 + NexT 7.8.0（Gemini 配色），GitHub Pages 托管

## 目录说明

| 路径 | 作用 |
| --- | --- |
| `source/_posts/` | **所有博客文章**（Markdown），平时只改这里 |
| `source/about/` | 「关于」页面 |
| `source/tags/`、`source/categories/` | 标签页、分类页 |
| `source/images/` | 站内图片（`jl.jpg` 是头像） |
| `_config.yml` | 站点配置（标题、网址、部署分支） |
| `_config.next.yml` | NexT 主题外观配置（配色、菜单、搜索、统计） |
| `public/` | 生成的静态站点（自动生成，不用手改） |
| `themes/next` | 主题实体（已从 node_modules 复制进来，可直接改模板） |
| `themes/next/layout/home.ejs` | **Bento 首页**模板 |
| `themes/next/layout/*.ejs` | 内页模板：`post` 文章、`page` 关于/普通页、`archive` 归档、`tag` 标签、`category` 分类、`notfound` 404 |
| `themes/next/layout/_bento/` | 共享外壳与样式：`head`（顶栏+搜索面板）、`foot`（页脚+搜索脚本）、`style`（全站 CSS） |
| `themes/next/_disabled/` | NexT 原始 swig 模板备份，想退回默认外观时用 |

> 发布用的分支是仓库的 **`main`**（GitHub Pages 从 `main` 的根目录取文件）。

## 日常流程

### 1. 写新文章

```bash
cd /d/github-blog
npm run new -- "文章标题"
```

会在 `source/_posts/` 下生成 `文章标题.md`，用任意编辑器打开，写好正文：

```markdown
---
title: 文章标题
date: 2026-12-28 18:30:00
categories:
  - 个人分享
tags:
  - Python
---

正文……

<!-- more -->

首页摘要之后的正文……
```

- `categories` / `tags` 没想好就留空 `tags: []`
- 文章 URL = `年/月/日/文件名`，**文件名一旦发布就不要再改**，否则旧链接失效（想改标题就只改 `title:`）
- 图片放到 `source/images/`，正文写 `![](/ZekSua.github.io/images/xxx.jpg)`

### 2. 本地预览

```bash
npm run server
```

浏览器打开 http://localhost:4000/ZekSua.github.io/ ，改文件会自动刷新。

### 3. 一键发布

```bash
npm run publish     # = hexo clean && hexo generate --deploy
```

它会把 `public/` 推送到仓库 `main` 分支，1~2 分钟后线上生效。

看一眼线上状态：

```bash
gh api repos/SaiZ26/ZekSua.github.io/pages/builds/latest --jq .status
```

### 4. 备份源码（可选但建议）

```bash
git add -A && git commit -m "新文章：xxx" && git push
```

源码在仓库的 `src` 分支（`main` 只放生成后的网页，不要手改）。


## 首页（Bento 版）

首页不是 NexT 默认的文章列表，而是自定义的 Bento 布局：

| 想改什么 | 改哪里 |
| --- | --- |
| 首页文案（箴言 / 自我介绍） | `_config.yml` 里的 `home: motto / bio` |
| 首页版式、配色、卡片 | `themes/next/layout/home.ejs` 的 `<style>` |
| 哪篇文章放「置顶」大卡 | 那篇文章 frontmatter 加 `sticky: true`（只能有一篇生效，取最新的一篇） |
| 首页显示几篇近期文章 | `home.ejs` 顶部 `slice(0, 3)` 里的 3 |

全站（首页 + 文章页 + 关于 + 归档 + 标签 + 分类 + 404）现在共用 `_bento/style.ejs` 这一套 CSS，
改配色只要改它顶部的 CSS 变量（`--accent` 是主色）。

说明：
- 代码块自带「复制」按钮：样式在 `_bento/style.ejs` 的 `.copybtn`，逻辑在 `_bento/foot.ejs` 末尾；
  复制取的是 `td.code` 的纯代码文本（不含左侧行号），失败会尝试 `execCommand` 兜底并提示「复制失败」。
- `themes/next/layout/index.ejs` 只有一行 `include('home')`，是入口。
- 内页要加新的排版样式，加在 `_bento/style.ejs` 的 `.prose` 那一段。
- NexT 原本的首页 `index.swig` 被移到了 `themes/next/_disabled/index.swig.default`，想还原默认首页就把它移回 `themes/next/layout/` 并删掉 `index.ejs`。
- 首页搜索框读的是 `search.xml`（由 `hexo-generator-searchdb` 生成），输入即搜、`/` 键聚焦、Esc 关闭。
- 文章内页仍是 NexT Gemini 皮肤，没有跟着换成 Bento——首页「卡片风 + 无侧栏」，内页「左侧栏 + 长文」，两者的取舍是刻意的：长文阅读靠 NexT 更稳。

## 静态资源

主题里 NexT 原有的 `source/css`、`source/js`、`source/lib` 和装饰图已被删除——现在没有任何页面引用它们，
部署产物从 53 个文件降到 20 个（只剩页面 + 头像 + 3 个站点图标）。

代价：想退回 NexT 默认外观时，不能只把 `_disabled/` 里的 swig 模板挪回来，还要装回主题资源：

```bash
npm i hexo-theme-next@7.8.0
cp -r node_modules/hexo-theme-next/source/{css,js,lib} themes/next/source/
```

## 网络（重要）

国内直连 `github.com` 常常超时（`Failed to connect to github.com port 443` / `Empty reply from server`）。
这台机器上有一个本地代理在 `127.0.0.1:7897`，推到 GitHub 时套上它：

```bash
# 发布
HTTPS_PROXY=http://127.0.0.1:7897 HTTP_PROXY=http://127.0.0.1:7897 npm run publish

# 备份源码
git -c http.proxy=http://127.0.0.1:7897 push
```

（`api.github.com` 一般能直连，所以 `gh` 命令通常不需要代理。）

## 仓库分支约定

| 分支 | 内容 |
| --- | --- |
| `main` | 生成好的网页，Pages 从这里发布。**不要手改**，由 `npm run publish` 自动覆盖 |
| `src` | 本工程的源码（`source/`、`_config*.yml` 等），也就是你本地这份 |

仓库默认分支已设为 `main`。

## 常见问题

- **新文章没上线？** 确认 `_config.yml` 里 `deploy.branch` 是 `main`（Pages 的发布分支）。
- **样式全乱了？** 先 `npm install`，再 `npm run build`。
- **换了台电脑？** `git clone` 后 `git checkout src && npm install` 即可继续写。
- **想换主题外观？** 只改 `_config.next.yml`，不要直接改 `node_modules/hexo-theme-next/_config.yml`（重装会丢）。
