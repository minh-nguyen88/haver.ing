# haver.ing

Minh’s notebook, published at [haver.ing](https://haver.ing).

## Write a note

Add a Markdown file in `src/content/posts/`.

```yaml
---
title: Title
description: One sentence for the index and the feed.
date: 2026-12-02
tags:
  - notebook
draft: false
---
```

`draft: true` shows up while you run the site locally and is left out of the production build. A file whose name starts with `_` is ignored.

## Preview

```bash
npm install
npm run dev
```

## Publish

```bash
npm run build
```

The built site is pushed to the `gh-pages` branch, and GitHub Pages serves it at haver.ing.
