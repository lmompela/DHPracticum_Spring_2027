---
layout: page
title: "Markdown for research documentation"
permalink: /tutorials/writing/markdown/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner**

Markdown lets you express the structure of a document in plain text. You already edited a README in Session 1. Now use Markdown to organize research notes and proposals.

| Write | Meaning |
|---|---|
| `# Research proposal` | Main heading |
| `## Materials` | Subheading |
| `**Observation**` | Strong emphasis |
| `*Interpretation*` | Emphasis |
| `- Novel A` | List item |
| `[Project Gutenberg](https://www.gutenberg.org/)` | Link with descriptive label |
| `> Quotation` | Block quotation; include its source |

## Block structure and spacing

Leave blank lines between paragraphs, headings, lists, tables and fenced code blocks. Use heading levels to express hierarchy, not merely visual size.

## Lists, tables and code

Numbered lists begin with `1.`; unordered lists begin with `-`. Indent nested items consistently. A Markdown table uses pipes to separate cells and a delimiter row beneath the headings:

```markdown
| Field | Description |
| --- | --- |
| Title | Work title |
```

Leave a blank line after the table before continuing with prose. Use single backticks for inline code and triple backticks for fenced code blocks. A language identifier after the opening fence can enable syntax highlighting.

## Links and images

Links use `[label](URL)` and images use `![alternative text](path)`. Relative paths can link files within a project. Provide meaningful alternative text for images and document source attribution.

## Preview and verification

Save the document and open Markdown Preview in VS Code. Different Markdown renderers may support different extensions. Check the rendered website as well as the editor preview when publishing.

AI-assisted formatting should preserve wording, citations and qualifiers. Compare the result against the original and do not send restricted research materials to external services. Formatting is not evidence of scholarly quality.

Further reading: [Getting Started with Markdown](https://programminghistorian.org/en/lessons/getting-started-with-markdown).
