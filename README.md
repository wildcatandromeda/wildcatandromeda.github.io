# michaelholdsworth.com

Jekyll site on GitHub Pages. DNS is at Porkbun. The original setup steps are in this repo's git history.

## New post

Add `_posts/YYYY-MM-DD-short-title.md`:

```
---
title: "Post Title"
---

Text goes here.
```

The date comes from the file name. The site rebuilds in about a minute.

## Photos

Upload to `assets/images/`, then in a post: `![description](/assets/images/photo.jpg)`

## Design

Layouts are in `_layouts/`. Styles are in `assets/css/style.scss` (colors at the top).
