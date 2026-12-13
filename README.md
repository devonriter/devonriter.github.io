# devonriter.com

Personal site of Devon Riter, a Detroit chemistry teacher who builds the tools his classroom runs on.

The home page is one hand-written HTML file (`index.html`). GitHub Pages builds the rest with Jekyll, with no extra setup.

## Publishing an essay

Add one file to `_posts/`, named `YYYY-MM-DD-short-title.md`:

```
---
layout: post
title: "The title of the essay"
description: "One sentence that shows under the title on the Writing page."
---

The essay, in plain Markdown.
```

Commit it to `main`. About a minute later it is live at `/writing/short-title/` and listed at the top of `/writing/`. Nothing else needs editing.

The look is described in `STYLE.md`; the shared pieces are in `_includes/` and the essay page is `_layouts/post.html`.
