# Blog content guide

## Where content lives

- `source/_posts/`: articles and notes that appear in the blog feed.
- `source/about/`, `source/album/`, `source/essay/`, `source/music/`, and other top-level folders under `source/`: standalone site sections.

## Organizing articles

Give each article one primary `category`; use `tags` for more specific topics. Existing articles use `个人`, `学习`, and `比赛`. For technical notes, use or add categories such as `机器人` and `服务器`.

```yaml
---
title: "Article title"
date: 2026-12-13 15:10:00
categories:
  - 学习
tags:
  - Linux
---
```

Hexo generates the category and tag archives from this metadata. Keep one category for a clear main section, and add multiple tags when an article spans topics.

## Writing and previewing

Create a post with `npx hexo new post "Article title"`, edit the generated Markdown file under `source/_posts/`, then preview with `npm run server` at `http://localhost:4000`.

## Publishing

Push changes to the `hexo-source` branch to trigger the GitHub Pages workflow. The published site is `https://galaxy10243.github.io/`.
