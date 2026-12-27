---
layout: page
title: "Creating your first GitHub Pages website"
permalink: /tutorials/git/github-pages/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 1 · Beginner · Browser only**

A repository stores files. GitHub Pages makes selected files available as a website. You will publish a practice page, then change it and observe the result. The sample interest statement is not a source quotation.

## 1. Create a separate portfolio repository

Create a repository named `LASTNAME-research-portfolio` under your own account. Initialize it with a README. On a free personal account, Pages generally requires a public repository. Use Public. Never publish your private research repository or feedback.

## 2. Create a webpage

In the repository, choose **Add file → Create new file**. Name the file `index.html` (exactly). Paste:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Research Project</title>
</head>
<body>
  <h1>My Research Project</h1>
  <p>This website will document my research.</p>
  <h2>Research Interests</h2>
  <p>I am interested in representations of belonging.</p>
</body>
</html>
```

Commit the file with `Create first portfolio page`. HTML describes the structure of a webpage. For now, notice that `h1` marks a main heading and `p` marks a paragraph. We will study the structure in Session 5.

## 3. Enable GitHub Pages

Open the repository's **Settings → Pages**. Under Build and deployment, select **Deploy from a branch**. Choose `main` (or the branch containing your file), select `/ (root)`, and save.

![Example Pages deployment settings]({{ '/public/images/tutorials/git/pages-settings1.png' | relative_url }})

*Illustration: Example Pages deployment settings.*

Wait for deployment. Return to Settings → Pages and open the website URL GitHub displays. It may take several minutes.

![Example Pages deployment settings]({{ '/public/images/tutorials/git/pages-settings2.png' | relative_url }})


What you are seeing is your own website using Github Pages and it is live!

![Example of the published webpage]({{ '/public/images/tutorials/git/website.png' | relative_url }})

*Illustration: Example of the published webpage.*

## 4. Change the website

Return to `index.html`, edit the paragraph, and commit with `Revise portfolio introduction`. Wait for the new deployment and refresh the published site.


## If something does not work

- No Pages settings: check permissions and eligibility with the instructor.
- Page not found: check the selected branch, root folder, exact filename and deployment status.
- Old content: wait for deployment, then refresh.

In Session 5 we will revisit this page to understand HTML, CSS and research portfolio design.

[Official GitHub Pages documentation](https://docs.github.com/en/pages).
