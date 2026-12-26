---
layout: page
title: "Recording research changes with terminal Git"
permalink: /tutorials/git/git-terminal/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner**

In Session 1, GitHub recorded your browser edits. In Codespaces, you first save a working file, then explicitly record and send a version. The terminal lets you inspect each step.


![Four stages of recording and sharing a document]({{ '/public/images/tutorials/session-03/git-cycle.png' | relative_url }})


## 1. Inspect

Open Terminal → New Terminal in your research repository. Run one command at a time:

```bash
git status
```


This reports your current branch and changed files. If you have not started editing and the working tree is clean, retrieve remote changes using `git pull --ff-only origin main` on the confirmed main branch. If the branch differs, or pull fails, ask the instructor. Do not discard work.

## 2. Select and review

Save `research/proposal.md` in the editor. Run `git status` again. A new file may appear as untracked; an existing edited file as modified. Open it and verify its content. Then run:

```bash
git add research/proposal.md
git diff --staged
```

`git add` selects the current saved content. The second command shows the changes selected for the next commit, including new files. Lines beginning with `+` are additions and `-` are removals. Press `q` if a scrollable display opens. If unrelated files are already staged, stop and ask before committing.

## 3. Record and send

```bash
git commit -m "Draft research proposal"
git push origin main
```

These examples assume the instructor confirmed `main` and `origin`. A commit records a version in the Codespace repository. Push sends it to GitHub. Open the repository in the browser and verify the new commit and file. `git status` should no longer list the committed file as changed, unless you edited it again.

