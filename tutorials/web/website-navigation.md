---
layout: page
title: "Building and organizing a multipage website"
permalink: /tutorials/web/website-navigation/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Beginner · GitHub Pages · Browser only**

A website can contain several documents connected by hyperlinks. A navigation menu makes those documents accessible from a consistent location. What we sometimes call a website tab is usually a link to another page, not a browser tab or an interactive tab widget. No JavaScript is needed.

This tutorial explains how to extend an existing website. The page names and content below are illustrative; the same procedure works for a manifesto, bibliography, methods page or other research content.

## 1. Identify your website structure

Open your public website repository on GitHub. Do not use your private research repository. Check **Settings → Pages** to identify the publishing branch and folder. Work in that folder on that branch (normally `main` and `/ (root)` for the website created in our [first GitHub Pages tutorial]({{ '/tutorials/git/github-pages/' | relative_url }})).

If your homepage is a standalone `index.html` containing `<html>`, `<head>` and `<body>`, follow Sections 2–5. If your site uses Jekyll layouts or a theme, read Section 6 instead. Do not change a working deployment configuration simply to add a page.

## 2. Create a new HTML page

From the publishing folder, choose **Add file → Create new file**. Name it `manifesto.html`, for example. Use lowercase filenames without spaces. Paste this complete illustrative document:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Manifesto | My Research Project</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <nav aria-label="Main navigation">
      <a href="index.html">Home</a>
      <a href="manifesto.html" aria-current="page">Manifesto</a>
    </nav>
  </header>
  <main>
    <h1>Research Manifesto</h1>
    <p>Introduce the principles guiding your research here.</p>
  </main>
</body>
</html>
```

Replace the illustrative content with your own public-facing material. The `title` appears in the browser tab; the `h1` appears in the page itself. Set `lang` to the language of your page. Choose **Commit changes**, enter a descriptive message and commit to the publishing branch (or merge the change through a pull request if required).

## 3. Connect the homepage and new page

Open your existing `index.html` and choose the pencil icon to edit it. Preserve its research content. Insert the following inside `<body>`, before the main content (or extend an existing navigation menu):

```html
<header>
  <nav aria-label="Main navigation">
    <a href="index.html" aria-current="page">Home</a>
    <a href="manifesto.html">Manifesto</a>
  </nav>
</header>
```

Commit the change. Both pages now contain links to both destinations. `aria-current="page"` identifies the current page for assistive technologies; place it only on the corresponding link in each document.

The `href` attribute specifies the destination. `manifesto.html` is a relative path: it identifies a file in the same directory as the current page. Avoid `/manifesto.html` on a GitHub project website, because the leading slash points to the domain root rather than the repository's website directory.

## 4. Share a stylesheet

A single stylesheet can control the presentation of several pages. In the homepage's existing `<head>`, add the following if equivalent elements are not already present:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="style.css">
```

Commit the change. Create `style.css` alongside the two HTML files if it does not already exist. If it exists, adapt its rules instead of replacing it. For example:

```css
body {
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  max-width: 72ch;
  margin: 0 auto;
  padding: 1rem;
  color: #222;
  background: #fff;
}
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding-block: 1rem;
  border-bottom: 1px solid #aaa;
}
nav a { color: #245b78; }
nav a[aria-current="page"] { font-weight: bold; }
a:focus-visible { outline: 2px solid currentColor; }
```

Commit the stylesheet. Your publishing folder now contains:

```text
index.html
manifesto.html
style.css
```

Changing a CSS rule in this shared file affects both pages. Changing an HTML heading affects only the document containing it. See the [HTML and CSS reference]({{ '/tutorials/web/html-css/' | relative_url }}) for further syntax and design principles.

## 5. Publish, verify and extend

Open **Settings → Pages** and follow the published website link after deployment completes. The Actions tab can show deployment progress or failures. Navigate from Home to Manifesto and back. Check the browser title, stylesheet, keyboard navigation and narrow-screen readability. If you see old content, wait for deployment and refresh.

To add another page, repeat the same procedure with a new filename and title, reuse the stylesheet, and add the new link to the navigation on **every** page. For example, `methods.html` can be linked with `<a href="methods.html">Methods</a>`. Keep the order and labels consistent and update the current-page attribute on each page.

For larger sites, repeating navigation manually becomes difficult to maintain. A shared template can generate the same menu across pages; this is one reason to use a static site generator such as Jekyll.

## 6. If your existing website uses Jekyll

This section is an alternative for an already functioning Jekyll website, not a requirement to install or migrate to Jekyll.

Inspect an existing page's YAML front matter and the site's `_config.yml`, layouts and includes where available. Create a Markdown page in the publishing folder using the same layout as an existing content page. For example, if the site has a `page` layout:

```markdown
---
layout: page
title: Manifesto
permalink: /manifesto/
---

# Research Manifesto

Introduce your research principles here.
```

Some layouts already display the title as a heading; omit the extra heading in that case. Commit the page. Its permalink determines its generated URL.

Navigation depends on the theme. Some themes discover pages automatically; others use a list in `_config.yml`, a data file or a shared navigation include. Inspect the existing convention and add the new page using the same structure. For a theme using `header_pages`, for example, append `manifesto.md` to the existing list (do not remove existing entries):

```yaml
header_pages:
  - index.md
  - manifesto.md
```

Only use this setting if your theme supports it. If you maintain your own shared HTML navigation, use Jekyll's `relative_url` filter to preserve the website's base path:

{% raw %}
```html
<nav aria-label="Main navigation">
  <a href="{{ '/' | relative_url }}">Home</a>
  <a href="{{ '/manifesto/' | relative_url }}">Manifesto</a>
</nav>
```
{% endraw %}

The exact Home URL and layout must match your site. Commit the navigation changes, wait for deployment and verify both pages. If your theme manages navigation internally, consult its documentation rather than replacing its layouts.

## 7. Troubleshooting

| Problem | What to check |
|---|---|
| New page returns 404 | Filename, case, publishing branch/folder, permalink and deployment status. |
| Link works in one direction only | Navigation was not updated on both pages. |
| Styles appear on only one page | Both HTML documents link to the same stylesheet using the correct relative path. |
| Link opens the wrong website | Remove an unintended leading slash or use the appropriate Jekyll base-path filter. |
| Jekyll page exists but is absent from menu | Check the theme's navigation convention. |
| Private information appears publicly | Remove it promptly and contact the instructor; deleting a file does not necessarily erase Git history. |

Consult the [portfolio design guide]({{ '/tutorials/web/portfolio-design/' | relative_url }}) for decisions about page organization, scholarly content, accessibility and public research communication.
