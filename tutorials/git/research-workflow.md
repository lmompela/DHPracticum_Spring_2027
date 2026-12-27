---
layout: page
title: "Managing your research repository"
permalink: /tutorials/git/research-workflow/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner**

The course website provides instructions. Your private research repository holds your investigation and feedback. Your separate portfolio communicates selected public-safe results.

## Each research activity

Before editing, open the Codespace associated with your private research repository. Check `git status`. If clean, and the instructor has confirmed `origin/main`, run `git pull --ff-only origin main` to retrieve updates. If not clean or if pull fails, ask before proceeding.

Complete the specified files. Save, inspect, stage only the intended files, review `git diff --staged`, commit and push using the [terminal Git tutorial]({{ '/tutorials/git/git-terminal/' | relative_url }}). Verify the commit on GitHub. A push is a submission only when the instructor confirms that procedure and can access the repository.

## Feedback and revision

The instructor will identify the feedback location and submission procedure. If feedback is committed to your repository, retrieve it using the same pull procedure when your working tree is clean. Read it, revise your original document, and record a new commit. Do not overwrite the feedback itself.

Example: feedback asks you to specify what makes your corpus representative. Replace an unsupported claim with a description of the actual selection criteria. Commit `Clarify corpus selection criteria` and verify the revision on GitHub.

**Check:** a saved file, a commit, a pushed commit and an assessed submission are distinct. Never commit passwords, restricted texts, copyrighted PDFs or sensitive interviews. Keep private research and individual feedback out of your public portfolio. Download course resources directly from the course website as needed.
