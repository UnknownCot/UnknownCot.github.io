---
title: Hello World：博客开张
published: 2026-11-25
description: 第一篇文章，聊聊为什么想写博客、这里会写些什么，以及这个博客是怎么搭起来的。
tags: [随笔, 博客]
category: 随笔
---

# Hello World

欢迎来到 **UnknownCot ICU**，这是这里的第一篇文章。

## 为什么想写博客

一直觉得需要一个属于自己的地方来存放文字。

社交平台太碎片化，笔记软件又太封闭，想来想去，还是自己搭一个博客最自由：
内容在自己手里，排版自己说了算，也不用担心哪天平台改规则或者跑路。

## 这里会写什么

目前的想法很简单：

- **技术笔记**：踩过的坑、学到的东西，记录一下免得下次再踩
- **折腾日志**：配置、工具、自建服务之类的过程记录
- **生活碎片**：偶尔的心情和碎碎念

写得不好也没关系，重要的是开始写。

## 博客是怎么搭的

这个博客用 [Astro](https://astro.build) 构建，主题是
[Fuwari](https://github.com/saicaca/fuwari)，部署在 GitHub Pages 上。
写完 Markdown 推送到仓库，GitHub Actions 会自动构建并发布。

新建一篇文章只需要：

```bash
pnpm new-post 我的新文章
```

然后在 `src/content/posts/` 里写内容就可以了。

::github{repo="UnknownCot/UnknownCot.github.io"}

## 最后

希望这个博客能一直更新下去。

如果你恰好路过，欢迎来 [GitHub](https://github.com/UnknownCot) 找我。

Hello, World!
