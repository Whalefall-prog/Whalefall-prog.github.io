# Whalefall Blog

Whalefall 的安全学习博客，记录 CTF、Pwn 与二进制安全相关内容。使用 [Hexo](https://hexo.io/) 构建，通过 GitHub Actions 部署到 GitHub Pages。

访问地址：<https://whalefall-prog.github.io/>

## 目录结构

```text
.
├── _config.yml              # Hexo 站点配置
├── package.json             # 依赖与脚本（含 hexo 字段，供 CLI 识别）
├── source/
│   ├── _posts/              # 文章
│   ├── about/               # 关于页
│   ├── images/              # 文章与头像图片
│   └── css/custom.css       # 深色终端风样式（覆盖 landscape 主题）
├── themes/landscape/        # 定制后的 landscape 主题（页头头像等）
├── .github/workflows/       # GitHub Actions 部署工作流
└── LICENSE
```

## 本地预览

需要 Node.js 18+。

```bash
npm install
npm run server      # 即 hexo server
```

浏览器访问 <http://127.0.0.1:4000/>。

生成静态文件：

```bash
npm run build       # 即 hexo generate，产物在 public/
```

## 写文章

在 `source/_posts/` 下新建 `标题.md`，添加 front matter（日期写在 front matter 里，URL 会自动带年月日）：

```yaml
---
title: 文章标题
date: 2026-01-01 12:00:00
categories:
  - CTF解题
tags:
  - CTF
  - Pwn
description: 文章摘要
---
```

正文图片统一放在 `source/images/`，直接用站点根路径引用：

```markdown
![图片说明](/images/example.png)
```

## 部署

推送到 `main` 分支后，`.github/workflows/deploy.yml` 会自动构建 Hexo 并把 `public/` 发布到 `gh-pages` 分支。

仓库 **Settings → Pages** 中需设置：

- Source：Deploy from a branch
- Branch：`gh-pages` / `/ (root)`

> 本仓库命名为 `Whalefall-prog.github.io`，作为用户页发布，根路径为空。若绑定自定义域名，请在 `themes/landscape/source/` 或工作流中添加 `CNAME` 文件。

## License

[MIT](LICENSE)
