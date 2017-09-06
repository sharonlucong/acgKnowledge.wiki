Every post is written in `markdown` format.

1. In the beginning of each post, we should have a common part (will add more needed information):

```
---
title: xxx
date: xxx
tags:
- xx
- xx
- xx
cover_image: url // image in the index page
---
```

To easily create a new post, we could use command line `hexo new post <title>`

2. Besides of the cover image, we would also have a piece of description as abstract/preface: That is any text before `<!--more-->`

```
---
title: xxx
date: xxx
tags:
- xx
- xx
- xx
cover_image: url // image in the index page
---
bla bla bla (this becomes abstract/preface)
<!--more-->
bla bla bla (main body, only in the article)

```

3. Markdown Reference:
- [markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)

4. Image Format

- For horizontal image in the post: `-post.h`
- For vertical image in the post: `-post.vertical`
