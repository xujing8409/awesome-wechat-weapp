# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is an **awesome-list** — a curated collection of links and resources for WeChat Mini Program (微信小程序) development. There is no application source code. The entire content is in `README.md`, written in Chinese.

## Build

The only build step converts `README.md` to HTML using Gulp:

```bash
# Requires Node.js and gulp installed globally or via npx
npm install          # installs gulp and gulp-markdown (no package.json exists; install manually if needed)
gulp                 # outputs rendered HTML to html/README.html
```

The `gulpfile.js` uses `gulp-markdown` to pipe `README.md` → `html/` directory.

There are no tests, no linter, and no CI configuration in this repository.

## README Structure

The `README.md` is organized into these sections (in order):

- **官方文档** — Official WeChat Mini Program docs and developer tools
- **新闻报道** — News articles about Mini Programs (2016 launch era)
- **社区** — Developer communities and forums
- **工具** — Development tools and frameworks (WePY, Labrador, WEPT, etc.)
- **插件** — Editor plugins (Vim, Sublime, IntelliJ, WebStorm)
- **文档** — Additional documentation links
- **分析** — Technical analysis articles
- **讨论** — Discussion threads (Zhihu, V2EX, etc.)
- **教程** — Written tutorials
- **视频教程** — Video tutorials
- **文章** — Articles and blog posts
- **代码** — Example projects and demo apps
- **轮子** — Reusable UI components and libraries

## Conventions for Adding Entries

- Each entry is a Markdown list item: `- [display text](url)`
- Entries considered highly recommended use the `:100:` emoji suffix
- Outdated or broken links are struck through with `~~...~~` rather than removed
- New sections should be added to the table of contents at the top of `README.md`
- The language of entry descriptions is Chinese
