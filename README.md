# Vanitas

这是使用 GitHub Pages 与 Jekyll 搭建的个人博客。

## 发布文章（无需安装软件）

1. 在 GitHub 仓库中打开 `_posts` 文件夹，选择 **Add file → Create new file**。
2. 文件名使用 `年-月-日-英文短标题.md`，例如 `2026-12-20-first-post.md`（小写英文与连字符）。
3. 把以下模板复制到编辑框，修改标题、摘要和正文。英文文章用 `lang: en`，中文文章用 `lang: zh-CN`。

```markdown
---
title: "我的第一篇文章"
description: "在首页展示的简短摘要。"
lang: zh-CN
tags: [随笔, 阅读]
---

在这里开始写正文。

## 小标题

新的段落。
```

4. 点击 **Commit changes**，确认保存到 `main` 分支。GitHub 会自动更新网站，通常需要几分钟。

现有两篇文章是参考图中的排版示例。你可以打开对应文件、点击铅笔按钮修改，并保存自己的文章。首页和 Posts 会自动生成列表，不需要手动编辑链接。

在文章开头的 `tags` 中填写分类名称，可为一篇文章添加多个分类。Tags 页面会自动汇总分类与文章。

修改 About 页面请编辑 `about.md`。修改首页简介请编辑 `index.html`。字体和配色由 `style.css` 与 `_layouts/default.html` 管理。

博客名称采用 Fraunces，英文文章标题和正文采用 Newsreader，导航等其他英文采用 Bodoni Moda，中文采用思源宋体的 Google 同源版本 Noto Serif SC。字体文件已保存在 `fonts` 中，随网站一起加载。开源许可文本也保存在该目录。
