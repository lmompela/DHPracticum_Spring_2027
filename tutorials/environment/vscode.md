---
layout: page
title: "Finding your way around VS Code"
permalink: /tutorials/environment/vscode/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner**

VS Code is an editor, not a programming language. In Codespaces it displays and edits files on the remote computer.


![The Explorer, editor, preview and terminal]({{ '/public/images/tutorials/session-03/vscode.svg' | relative_url }})

*Illustrative diagram, not a live screenshot.*

## Create a research document

Open the Explorer on the left. Find the `research` folder created for your manifesto. If it does not exist, use New Folder to create it at the repository root. Right-click the folder, select New File and enter `proposal.md`. If the file already exists, open it instead of replacing it.

Type:

```markdown
# Preliminary research proposal

## Research question

How is belonging represented in selected novels?
```

Save using File → Save (Ctrl+S or Cmd+S). Open the Command Palette (F1, or Ctrl+Shift+P / Cmd+Shift+P) and choose **Markdown: Open Preview to the Side**. Compare the source and rendered heading.

Open Terminal → New Terminal. Type `git status` and press Enter. The terminal is where commands run; typing in the editor only changes a document.

**Check:** you can find the file in Explorer, see the formatted heading, and identify the new or modified file in Git status. Saving does not create a commit.

If the preview is missing, confirm the filename ends in `.md`. If the terminal reports a different folder, ask the instructor before continuing. No extensions or interpreter configuration are required today.
