---
layout: page
title: "HTML and CSS for structured research documents"
permalink: /tutorials/web/html-css/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**First introduced:** Session 5

## Structure and presentation
HTML represents document structure; CSS controls presentation. Elements have semantic roles, attributes describe or identify them, and nesting expresses relationships. Use meaningful elements rather than styling every paragraph manually.

Create `index.html` in a disposable practice directory:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Research materials</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main>
    <h1>Research materials</h1>
    <article id="doc-01" class="document">
      <h2>Sample letter</h2>
      <p>Genre: correspondence</p>
      <blockquote lang="es">Volver a casa parecía imposible.</blockquote>
    </article>
  </main>
</body>
</html>
```

Create `style.css` beside it:

```css
body { font-family: system-ui, sans-serif; line-height: 1.6; }
main { max-width: 70ch; margin: auto; padding: 1rem; }
.document { border: 1px solid #777; padding: 1rem; }
#doc-01 { background: #f5f5f5; color: #222; }
```

A tag selector matches elements, `.document` matches a class, and `#doc-01` matches an ID (unique within the page). Inspect the browser's developer tools to see the DOM and applied styles. Disable CSS to compare structure and presentation. Use the private preview procedure in the [Pages tutorial]({{ '/tutorials/git/github-pages/' | relative_url }}).

Use descriptive links, image alt text, logical headings and readable contrast. Do not use color alone to convey meaning. Validate markup and test on a narrow screen.

Resources: [Understanding Web Pages and HTML](https://programminghistorian.org/en/lessons/viewing-html-files), [MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML), [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS), [CSS Diner](https://flukeout.github.io/) (optional selector practice).
