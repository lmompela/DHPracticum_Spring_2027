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

## 1. Navigate and edit files

Use Explorer to open existing files or create files and folders with the context menu. The filename extension helps VS Code identify the language or format. For example, `notes.md` is a Markdown document and `analysis.py` is a Python script. Open existing files rather than replacing them unintentionally.

Save with File → Save (Ctrl+S or Cmd+S). Open multiple files in editor tabs to compare them.

## 2. Preview Markdown

Open a `.md` file. Use the Command Palette (F1 or Ctrl+Shift+P / Cmd+Shift+P) and select **Markdown: Open Preview to the Side**. The editor displays the source; the preview displays its formatted representation.

## 3. Search and navigate

Use Ctrl+F or Cmd+F to search the current file. Use the Search panel to search across the workspace. Review matches before using replacement operations across multiple files.

## 4. Use the terminal

Select Terminal → New Terminal. Commands such as `pwd` and `git status` execute in the terminal, not in the document editor. Check your working directory before running commands that access files.

## 5. Extensions and source control

The Extensions panel provides additional language and tool support. Install trusted extensions only when needed. The Source Control panel displays Git changes; saving a file does not create a commit. See [Terminal Git]({{ '/tutorials/git/git-terminal/' | relative_url }}) for recording changes.

For more information, consult the [VS Code documentation](https://code.visualstudio.com/docs).
