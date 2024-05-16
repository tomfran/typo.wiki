[Home](https://github.com/tomfran/typo/wiki) | [Setup](https://github.com/tomfran/typo/wiki/Setup)

---

**Table of contents**

- [1 Homepage](#1-homepage)
  - [1.1 Intro Section](#11-intro-section)
  - [1.2 Social Icons](#12-social-icons)
  - [1.3 Display a Collection](#13-display-a-collection)
- [2 Header](#2-header)
- [3 Dark and Light Mode](#3-dark-and-light-mode)
  - [3.1 Choosing a Theme](#31-choosing-a-theme)
  - [3.2 Dark and Light Mode Images](#32-dark-and-light-mode-images)
- [4 Collections](#4-collections)
  - [4.1 Pagination](#41-pagination)
  - [4.2 Date Format](#42-date-format)
  - [4.3 Summary Toggle](#43-summary-toggle)
- [5 Single Page Parameters](#5-single-page-parameters)
  - [5.1 Table of Contents](#51-table-of-contents)
  - [5.2 Sections Auto-numbering](#52-sections-auto-numbering)
  - [5.3 Math Rendering](#53-math-rendering)
  - [5.4 Tags](#54-tags)
  - [5.5 Display Read Time](#55-display-read-time)
  - [5.6 Hide Back to Top](#56-hide-back-to-top)
- [6 Other Parameters](#6-other-parameters)
  - [6.1 Breadcrumbs](#61-breadcrumbs)
  - [6.2 Comments](#62-comments)


## 1 Homepage

The homepage offers minimal customization options, you can specify an intro, a collection to display, and social icons.

### 1.1 Intro Section

By setting those two parameters in your `hugo.toml` config you can control the text to display after the header on the homepage. Note that the body is interpreted as markdown.

```toml
[params]
homeIntroTitle = 'Hi!'

homeIntroContent = """
I am an Italian Software Engineer with a strong foundation in computer science and a passion for solving complex problems. 
I am interested in a range of topics, including algorithms, distributed systems, databases, and information retrieval.
"""
```

Note that you can omit one of the two if you want.

### 1.2 Social Icons

You can include social icons after the intro like follows.

```toml
[[params.social]]
name = "linkedin"
url = "https://www.linkedin.com/in/user/"

[[params.social]]
name = "medium"
url = "https://medium.com/@user"
```

If some icons are missing, feel free to open a request or a PR.
### 1.3 Display a Collection

You can decide to include a collection in your homepage:

```toml
[params]
homeCollectionTitle = 'Posts'
homeCollection = 'posts'
```

The above example includes the `/posts` collection. Note that you can omit the title if you prefer.

## 2 Header

To pick pages to include in the header you must add the following elements:

```toml
[[params.menu]]
name = "home"
url = "/"

[[params.menu]]
name = "posts"
url = "/posts"
```

## 3 Dark and Light Mode

Typo has a built-in dark and light mode, you can decide the default one and control images on both modes.

### 3.1 Choosing a Theme

By default the mode in use is auto, if you want, you can hard-code a color scheme.

```toml
[params]
theme = 'auto | light | dark'
```

### 3.2 Dark and Light Mode Images

Sometimes images don't look good in both light and dark mode. You can annotate the import path with a special tag to ensure an image is only shown on a specific color scheme.

```md
![sstable](sstable-l.webp#light)
![sstable](sstable-d.webp#dark)
```

In the above example, the light image is a transparent background with dark lines, while the dark one has light ones.

If you omit the `#dark` or `#light` tags an image is always shown.

## 4 Collections

Here are some parameters regarding collections, those apply to both the home displayed one and to the dedicated folder pages.
### 4.1 Pagination

Specify the maximum number of posts per page.

```toml
[params]
paginationSize = 100
```

### 4.2 Date Format

The date format can be tweaked with a format string.

```toml
[params]
listDateFormat = '2 Jan 2006'
```

### 4.3 Summary Toggle

Summaries can be turned on and off with this setting.

```toml
[params]
listSummaries = true
```

## 5 Single Page Parameters

The following parameters apply to single pages, they are meant to be inserted in the `.md` files introductions.

### 5.1 Table of Contents

Show a table of contents at the beginning of the post.

```md
toc: true
```

### 5.2 Sections Auto-numbering

Auto-number headings.

```md
autonumber: true
```

Note that headings should start from level two.
### 5.3 Math Rendering

Enable math rendering.

```md
math: true
```

### 5.4 Tags

Create tags associated with the post and decide to show them.

```md
tags: ["database", "java"]
showTags: false
```

### 5.5 Display Read Time

Choose to display reading time.

```md
readTime: true
```

### 5.6 Hide Back to Top

Choose to display back to top at the end of the page.

```md
hideBackToTop: true
```

## 6 Other Parameters

Miscellaneous settings.

### 6.1 Breadcrumbs

Show breadcrumbs on pages.

```toml
[params]
breadcrumbs = true
```

### 6.2 Comments

Enable comments on your posts using [Giscus](https://giscus.app/).

```toml
[params.giscus]
enable = false
repo = "your/repo"
repoid = "id"
category = "category"
categoryid = "categoryId"
mapping = "pathname"
theme = "preferred_color_scheme" 
```

Tip: use `preferred_color_scheme` theme to have a consistent dark and light appearance.