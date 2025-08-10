If you want to become part of the blog society, you should first know about the logistic of our blog.

# Requirement

Our Blog Structure is organized like as is followed:

**Blog_name**

> Blog_name.mdx

> Blog_images

> > image_1.png

> > image_2.png

> > ,,,

So we courage you to use the `.mdx` post-fix file to achieve more interactive and flexible layout of our awesome blog.

For the front matter of our blog, the most used and standard format is:

```
---
title: 'The Title of Your Blog'
publishDate: 2025-08-01
updatedDate: 2025-08-01
description: 'A short description for out-view of your blog as a teaser'
tags:
  - Foundation Model
  - Embodied AI
language: 'En/中文/...'
heroImage: {src: './Day15-Blog/image3.png'}
author: "ACondaway"
authorAvatar: "https://avatars.githubusercontent.com/u/115391544?v=4"
---
```

In this part, the `tags` field should follow the previous dictionary and if you want add a new one, you can contact us for a simple explanation, we really hope a distinguished new tag can extend the boundary of our community; the `heroImage` means the teaser picture that will be shown in the blog page and the top of your blog; the `authorAvatar` is the avatar to show who you are in the blog page and can be navigated to all you blogpost.

# How-to

The best way to quickly produce a valid blog is to git clone our repository and then follow the building process in the [official website](https://astro-pure.js.org/docs). And you will find that