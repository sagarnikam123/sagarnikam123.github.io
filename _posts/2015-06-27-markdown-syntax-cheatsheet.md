---
title: "Ultimate Markdown Cheatsheet: Complete Syntax Guide with Examples"
description: "Master Markdown syntax with this practical cheatsheet. Includes text formatting, code blocks, tables, links, images, and advanced features."
author: sagarnikam123
date: 2015-06-27 12:00:00 +0530
categories: [Programming, Markdown]
tags: [markdown-cheat-sheet, markdown-syntax, markdown-formatting, markdown-guide, markdown-tables]
math: true
image:
  path: assets/img/posts/20150627/markdown-syntax-cheatsheet-guide.webp
  lqip: data:image/webp;base64,UklGRrQAAABXRUJQVlA4IKgAAABQBACdASogACAAPzmUv1ovKiYkKAgB4CcJbACsAExE5RgB9/2JSZQVeNQAAKt5MeZuWq73fcE/eWF9pFhzr34/tJ3xHeP6u+x/7lKGnV+zJJnlMRybg4hZKnV4TMcaPI28P5O7PPPPf/sQX1shoQuzSvAzG6u9BLyf5Ch7hIv04qhXHv0qnC/IDqwaVg+LuH+EjKDjiNvnB1c01rre5/FI0ttrRvIwAAA=
  alt: Ultimate Markdown Cheatsheet - Complete Syntax Guide with Examples
---

Markdown is the most popular lightweight markup language used by developers, writers, and content creators worldwide. Created by [John Gruber](https://daringfireball.net/projects/markdown/), this **ultimate markdown cheatsheet** provides complete syntax examples for text formatting, code blocks, tables, links, images, and advanced features. Whether you're writing documentation, README files, or blog posts, this guide covers everything you need to master markdown syntax.

## Table of Contents

- [Text Formatting](#text-formatting)
- [Headers](#headers)
- [Lists](#lists)
- [Links](#links)
- [Images](#images)
- [Code](#code)
- [Tables](#tables)
- [Blockquotes](#blockquotes)
- [Horizontal Rules](#horizontal-rules)
- [Line Breaks](#line-breaks)
- [HTML Elements](#html-elements)
- [Media](#media)
- [Special Features](#special-features)
- [Math Expressions](#math-expressions)
- [Footnotes](#footnotes)
- [Comments](#comments)
- [Collapsible Sections](#collapsible-sections)
- [Anchor Links](#anchor-links)
- [Popular Markdown Editors](#popular-markdown-editors)
- [Markdown Flavors](#markdown-flavors)
- [Best Practices](#best-practices)
- [Conclusion](#conclusion)

## Text Formatting

### Emphasis

**Bold text**
```markdown
**Bold text** or __Bold text__
```

*Italic text*
```markdown
*Italic text* or _Italic text_
```

***Bold and italic***
```markdown
***Bold and italic*** or **_Bold and italic_**
```

~~Strikethrough~~
```markdown
~~Strikethrough~~
```

### Superscript and Subscript

Einstein's equation: E=mc<sup>2</sup> (superscript)
```
E=mc<sup>2</sup>
```

Water molecule: H<sub>2</sub>O (subscript)
```
H<sub>2</sub>O
```

### Escape Characters

Use backslash to escape special characters: \*literal asterisks\*
```markdown
\*literal asterisks\*
```

---

## Headers

### ATX Style (Recommended)

<div role="presentation" style="border-left: 3px solid #6c757d; padding-left: 1rem; margin-bottom: 1rem;">
  <p style="font-size: 1.75rem; font-weight: 700; margin: 0.25rem 0;">H1 Header</p>
  <p style="font-size: 1.5rem; font-weight: 700; margin: 0.25rem 0;">H2 Header</p>
  <p style="font-size: 1.25rem; font-weight: 600; margin: 0.25rem 0;">H3 Header</p>
  <p style="font-size: 1.1rem; font-weight: 600; margin: 0.25rem 0;">H4 Header</p>
  <p style="font-size: 1rem; font-weight: 600; margin: 0.25rem 0;">H5 Header</p>
  <p style="font-size: 0.9rem; font-weight: 600; margin: 0.25rem 0; color: #6c757d;">H6 Header</p>
</div>

```markdown
# H1 Header
## H2 Header
### H3 Header
#### H4 Header
##### H5 Header
###### H6 Header
```

### Setext Style (H1 and H2 only)

<div role="presentation" style="border-left: 3px solid #6c757d; padding-left: 1rem; margin-bottom: 1rem;">
  <p style="font-size: 1.75rem; font-weight: 700; margin: 0.25rem 0;">Header 1</p>
  <p style="font-size: 1.5rem; font-weight: 700; margin: 0.25rem 0;">Header 2</p>
</div>

```markdown
Header 1
========

Header 2
--------
```

*Note: Setext style only supports H1 (=) and H2 (-) headers. Use ATX style for H3-H6.*

---

## Lists

### Unordered Lists

- Item 1
- Item 2
  - Nested item
  - Another nested item
- Item 3

```markdown
* Item 1
* Item 2
  * Nested item
  * Another nested item
* Item 3
```

### Ordered Lists

1. First item
2. Second item
   1. Nested item
   2. Another nested item
3. Third item

```markdown
1. First item
2. Second item
   1. Nested item
   2. Another nested item
3. Third item
```

### Task Lists

- [x] Completed task
- [ ] Incomplete task
- [x] Another completed task

```markdown
- [x] Completed task
- [ ] Incomplete task
- [x] Another completed task
```

---

## Links

### Inline Links

This is a [Google](https://www.google.com "Google Homepage") link.
```markdown
[Google](https://www.google.com "Google Homepage")
```

### Reference Links

This is a [reference link][1] and another [reference link][google].

[1]: https://www.google.com "Google"
[google]: https://www.google.com

```markdown
[reference link][1]
[reference link][google]

[1]: https://www.google.com "Google"
[google]: https://www.google.com
```

### Automatic Links

<https://www.google.com>
```markdown
https://www.google.com
```

---

## Images

### Inline Images

![Markdown Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Markdown-mark.svg/150px-Markdown-mark.svg.png "Markdown Logo")
```markdown
![Markdown Logo](https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Markdown-mark.svg/150px-Markdown-mark.svg.png "Markdown Logo")
```

### Reference Images

![HTML5 Logo][html5-logo]

[html5-logo]: https://www.w3.org/html/logo/badge/html5-badge-h-solo.png "HTML5 Logo"

```markdown
![HTML5 Logo][html5-logo]

[html5-logo]: https://www.w3.org/html/logo/badge/html5-badge-h-solo.png "HTML5 Logo"
```

---

## Code

### Inline Code

Use `backticks` for inline code.
```markdown
Use `backticks` for inline code.
```

### Code Blocks

```
Plain code block
```

````markdown
```
Plain code block
```
````

### Syntax Highlighting

```javascript
function hello() {
    console.log("Hello World!");
}
```

````markdown
```javascript
function hello() {
    console.log("Hello World!");
}
```
````

### Indented Code Blocks

    This is an indented code block
    using 4 spaces or 1 tab

```markdown
    This is an indented code block
    using 4 spaces or 1 tab
```

### Line Numbers in Code Blocks

*Note: Line numbers syntax varies by platform. Some use `{linenos=true}`, others use different attributes.*

```javascript
function hello() {
    console.log("Hello World!");
    return true;
}
```

````markdown
```javascript {.line-numbers}
function hello() {
    console.log("Hello World!");
    return true;
}
```
````

---

## Tables

| Left Aligned | Center Aligned | Right Aligned |
|:-------------|:--------------:|--------------:|
| Left         | Center         | Right         |
| Text         | Text           | Text          |

```markdown
| Left Aligned | Center Aligned | Right Aligned |
|:-------------|:--------------:|--------------:|
| Left         | Center         | Right         |
| Text         | Text           | Text          |
```

### Simple Table

Column 1 | Column 2 | Column 3
---------|----------|----------
Data 1   | Data 2   | Data 3
Data 4   | Data 5   | Data 6

```markdown
Column 1 | Column 2 | Column 3
---------|----------|----------
Data 1   | Data 2   | Data 3
Data 4   | Data 5   | Data 6
```

---

## Blockquotes

> This is a blockquote.
>
> It can span multiple lines.
>
> > Nested blockquotes are also possible.

```markdown
> This is a blockquote.
>
> It can span multiple lines.
>
> > Nested blockquotes are also possible.
```

---

## Horizontal Rules

Three or more dashes, asterisks, or underscores:

---

***

___

```markdown
---
***
___
```

---

## Line Breaks

End a line with two or more spaces, a trailing backslash (`\`, CommonMark), or `<br>` for a line break:

First line\
Second line

```markdown
First line  
Second line

First line\
Second line
```

---

## HTML Elements

### Definition Lists

<dl>
  <dt>Term 1</dt>
  <dd>Definition 1</dd>
  <dt>Term 2</dt>
  <dd>Definition 2</dd>
</dl>

```html
<dl>
  <dt>Term 1</dt>
  <dd>Definition 1</dd>
  <dt>Term 2</dt>
  <dd>Definition 2</dd>
</dl>
```

### Preformatted Text

<pre>
Preformatted text
preserves   spaces
and line breaks
</pre>

```html
<pre>
Preformatted text
preserves   spaces
and line breaks
</pre>
```

---

## Media

### YouTube Videos (HTML)

<a href="https://www.youtube.com/watch?v=mCG1tvUuCTo" target="_blank" rel="noopener">
  <img src="https://img.youtube.com/vi/mCG1tvUuCTo/0.jpg" alt="Video Thumbnail" width="240" height="180">
</a>

```html
<a href="https://www.youtube.com/watch?v=mCG1tvUuCTo" target="_blank" rel="noopener">
  <img src="https://img.youtube.com/vi/mCG1tvUuCTo/0.jpg" alt="Video Thumbnail" width="240" height="180">
</a>
```

### YouTube Videos (Markdown)

[![Video Thumbnail](https://img.youtube.com/vi/mCG1tvUuCTo/0.jpg)](https://www.youtube.com/watch?v=mCG1tvUuCTo)

```markdown
[![Video Thumbnail](https://img.youtube.com/vi/mCG1tvUuCTo/0.jpg)](https://www.youtube.com/watch?v=mCG1tvUuCTo)
```

---

## Special Features

### Emoji

😄 ❤️ 👍 🐙 (Unicode) or :smile: :heart: :thumbsup: :octocat: (shortcodes)

```markdown
😄 ❤️ 👍 🐙 (Unicode)
:smile: :heart: :thumbsup: :octocat: (shortcodes - requires jemoji plugin)
```

[Emoji Cheatsheet](https://github.com/ikatyang/emoji-cheat-sheet)

### Highlighting

<mark>Highlighted text</mark>

```html
<mark>Highlighted text</mark>
```

### Keyboard Keys

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.

```html
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.
```

---

## Math Expressions

### Inline Math

This is inline math: $$ E = mc^2 $$ and here's another example with the quadratic formula $$ x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$.

```markdown
$$ E = mc^2 $$
```

### Block Math

$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$

```markdown
$$
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
$$
```

### Equation Numbering

$$
\begin{equation}
E = mc^2 \label{eq:einstein}
\end{equation}
$$

You can reference the equation above using \eqref{eq:einstein}.

```markdown
$$
\begin{equation}
E = mc^2 \label{eq:einstein}
\end{equation}
$$

Reference with \eqref{eq:einstein}
```

### Math in Lists

1. First equation: \$$ a^2 + b^2 = c^2 $$
2. Second equation: \$$ \sum_{i=1}^{n} i = \frac{n(n+1)}{2} $$
3. Third equation: \$$ \lim_{x \to \infty} \frac{1}{x} = 0 $$

```markdown
1. \$$ a^2 + b^2 = c^2 $$
2. \$$ \sum_{i=1}^{n} i = \frac{n(n+1)}{2} $$
3. \$$ \lim_{x \to \infty} \frac{1}{x} = 0 $$
```

*Note: This site uses MathJax for rendering mathematical expressions. The Chirpy theme requires `math: true` in the front matter and specific syntax rules: use `$$ math $$` for inline math (no blank lines), `$$ math $$` with blank lines for block math, and escape the first `$` in lists with `\$$`.*

---

## Footnotes

This text has a footnote[^1].

[^1]: This is the footnote content.

```markdown
This text has a footnote[^1].

[^1]: This is the footnote content.
```

---

## Comments

<!-- This is a comment that won't be visible -->

```html
<!-- This is a comment that won't be visible -->
```

---

## Collapsible Sections

<details>
<summary>Click to expand</summary>

This content is hidden by default and can be expanded by clicking the summary.

- Item 1
- Item 2
- Item 3

Code example:

<pre><code>function example() {
    console.log("Hello from collapsible section!");
}
</code></pre>

</details>

```html
<details>
<summary>Click to expand</summary>

This content is hidden by default.

Code example:

<pre><code>function example() {
    console.log("Hello from collapsible section!");
}
</code></pre>

</details>
```

---

## Anchor Links

### Custom ID Headers {#custom-header}

[Link to custom header](#custom-header)

```markdown
### Custom ID Headers {#custom-header}
[Link to custom header](#custom-header)
```

---

## Popular Markdown Editors

Choose the right Markdown editor for your workflow:

### Online Editors

- **[StackEdit](https://stackedit.io/)** - Full-featured online editor with live preview, export to HTML/PDF, and cloud sync
- **[Dillinger](https://dillinger.io/)** - Clean web-based editor with export to HTML, styled HTML, PDF, and Markdown
- **[HackMD](https://hackmd.io/)** - Collaborative editor with real-time sync, presentation mode, and team features

### Desktop Applications

- **[Typora](https://typora.io/)** - WYSIWYG editor with instant live preview and export capabilities
- **[Obsidian](https://obsidian.md/)** - Knowledge management with Markdown support and graph visualization

### IDE Extensions

- **[Vim Markdown](https://github.com/preservim/vim-markdown)** - Vim plugin for Markdown syntax highlighting and folding

---

## Markdown Flavors

Different platforms use variations of Markdown with additional features:

### [CommonMark](https://commonmark.org/)

Standardized specification for consistent Markdown parsing across platforms. Visit the [CommonMark spec](https://spec.commonmark.org/) for complete documentation.

### [GitHub Flavored Markdown (GFM)](https://github.github.com/gfm/)

Extends CommonMark with:

- Tables
- Task lists
- Strikethrough
- Autolinks
- Syntax highlighting in code blocks

### Extended Syntax

Many processors support additional features:

- Footnotes
- Definition lists
- Table alignment
- Abbreviations
- Math expressions (LaTeX)

*Note: Always check which Markdown flavor your target platform supports.*

## Best Practices

1. **Use consistent formatting** throughout your document
2. **Add blank lines** around headers and sections for readability
3. **Use descriptive alt text** for images
4. **Include titles** for links when helpful
5. **Test your markdown** in your target renderer
6. **Use reference links** for repeated URLs
7. **Indent nested lists** properly with 2-4 spaces
8. **Use semantic headers** (H1 for title, H2 for main sections)
9. **Keep line length reasonable** (80-120 characters)
10. **Preview before publishing** to catch formatting issues

## Conclusion

This markdown cheatsheet covers all essential syntax from basic text formatting to advanced features like math expressions and collapsible sections. Bookmark this reference for quick lookup while writing documentation, README files, or blog posts. Remember to test your markdown in your target environment since different renderers may have slight variations in support.

For deeper guides, explore [The Markdown Guide](https://www.markdownguide.org/), our [Complete Jekyll & GitHub Pages Guide]({% post_url 2016-06-11-jekyll-github-pages-complete-installation-guide %}), and our [Complete Git Workflows Guide]({% post_url 2023-01-31-git-workflows-guide %}).
