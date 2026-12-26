---
layout: page
title: "Understanding Git and version control"
permalink: /tutorials/git/introduction-git-github/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 1 · Beginner · Browser only**

Research changes over time. You may refine a question, correct a transcription or revise a classification. Version control helps you reconstruct those decisions.

| Term | Meaning |
|---|---|
| Git | A system that records versions of files |
| GitHub | A service that hosts Git repositories |
| Repository | A collection of files and their recorded history |
| Commit | A recorded snapshot with a descriptive message |
| GitHub Pages | A service that publishes a website from repository files |

## Why version control?

Think about how you normally work on a research paper. You might create several copies of the same document as your research progresses:

```
research-proposal.docx
research-proposal-v2.docx
research-proposal-revised.docx
research-proposal-final.docx
research-proposal-final-revised.docx
```

Each file represents a different stage of your work. However, identifying what changed between these versions, why a particular modification was made, or which version contains a specific passage can become increasingly difficult.

Version control offers a different approach. Instead of creating a new copy of a document every time you modify it, you maintain a working document and periodically record its state.

```
research-proposal.md
```

Git maintains a history of the recorded versions of this document and the other files in your repository.

Each recorded version is called a **commit**.

## What does a commit contain?

A commit records the state of the tracked files in a repository at a particular moment.

Associated with each commit is information that helps us understand the development of the project:

- An identifier that distinguishes it from other commits.
    
- Information about who authored the changes.
    
- A date and time.
    
- A message describing the purpose of the commit.
    
- A relationship to the preceding commit or commits.
    

By comparing successive commits, we can identify which files were added, modified or removed, and inspect the differences between their contents.

A commit is therefore more than a backup. It represents a documented stage in the development of a project.

## A worked example: documenting a developing research project

In this course, your research repository will develop alongside your investigation. Your README will initially introduce your research interests and will gradually become an entry point to your project.

Let us examine how version control can document this evolution.

### Step 1 — Establish an initial research description

Open the `README.md` file in the repository you created using the [Creating your first GitHub repository]({{ '/tutorials/git/creating-a-repository/' | relative_url }}) tutorial.

Imagine that your initial research description looks like this:

```
# Digital Humanities Research Project

## Research interests

I am interested in the representation of migration
and belonging in contemporary literature.
```

This is a perfectly reasonable starting point for a research project. It identifies an area of interest without yet establishing a precise research question or methodology.

Adapt this example to your own disciplinary interests.

Record your changes with a descriptive commit message:

```
Document preliminary research interests
```

### Step 2 — Develop your research description

As you begin exploring the topic, you may identify a particular dimension that you would like to investigate.

Return to your README and develop your initial description. For example:

```
# Digital Humanities Research Project

## Research interests

I am interested in how contemporary novels represent
experiences of migration through relationships
between characters and places.

## Preliminary research question

How do literary representations of home contribute
to the construction of belonging and displacement?

## Potential research materials

Contemporary novels dealing with migration and exile.
```

Notice that the project has evolved. The original topic has become more specific, a preliminary research question has emerged, and potential research materials have been identified.

Record this new stage with another commit:

```
Refine research focus and introduce preliminary question
```

You have not created a second README. You have created a new recorded version of the same document.

### Step 3 — Examine the history of your document

Open your `README.md` on GitHub and select **History**.

You should be able to identify the successive commits associated with your document.

Select the most recent commit and examine the displayed changes.

GitHub uses a visual representation of the differences between versions, commonly called a **diff**:

- Lines highlighted in red indicate removed content.
    
- Lines highlighted in green indicate added content.
    
- Unchanged lines may be displayed to provide context.
    

A modified line may appear as a removed line followed by an added line.

Compare your two versions.

Can you identify how the research focus evolved? Which elements were introduced? Which parts of the original description were reformulated?

### Step 4 — Recover an earlier version

Imagine that, several weeks later, you decide that your original research description contained an important idea that you would like to reconsider.

Return to the document history and locate your first commit. Use the available file-view controls to inspect the README as it existed at that stage.

The earlier content remains accessible even though your current README has changed.

You can consult or copy a passage from that earlier version without modifying the current document.

This is one of the fundamental advantages of version control: modifying a document does not necessarily mean losing its previous recorded states. This is also one reason why labelling each commit in as much detail as possible is important so you can easily keep track of the changes you made throughout the different versions.

## Version control beyond individual documents

So far, we have examined the history of a single document. However, Git records the development of an entire repository.

As your research progresses, your repository might contain:

```
README.md
research/
    proposal.md
    manifesto.md
    resources.md
```

Later, you might introduce research data, analytical scripts, bibliographic references and results.

A single commit can record related changes across several files. For example, refining your research question might also require you to revise your research proposal and reconsider your selection of sources.

A commit can document these related modifications as part of the same stage of your investigation.

This becomes particularly important when computational research involves dependencies between data, methods and results.

Imagine that you modify an analytical procedure and subsequently obtain different results. Version control can help you identify which version of the procedure was associated with a particular stage of the project, provided that the relevant files and decisions have been recorded.

## Writing meaningful commit messages

Commit messages help you and other researchers understand the history of a project.

Compare the following messages:

|Less informative|More informative|
|---|---|
|Update|Refine preliminary research question|
|Changes|Add candidate primary sources|
|Fix|Correct transcription errors in sample text|
|New version|Revise criteria for corpus selection|
|More work|Document limitations of frequency analysis|

A useful commit message identifies the purpose of the recorded change.

You do not need to record a commit after every sentence you write. Instead, consider recording changes when you have completed a meaningful modification or reached a recognizable stage of your work.

## Experiment and reflect

Make another meaningful modification to your README and record it with an appropriate commit message.

Exchange repositories with a partner and examine your commit histories together.

Without reading only the current version of the document, try to reconstruct how each research project has developed.

Consider the following questions:

- What can the commit history tell us that the current document alone cannot?
    
- Can you distinguish the different stages of the project's development?
    
- How might version control contribute to collaboration, methodological transparency and reproducibility?
    

## A Word of Caution

Version control is a powerful research practice. Remember that previously committed content may remain accessible in the repository history even after you remove it from the current version. **Never commit passwords, confidential research materials or other information that should not be retained or shared.**

Throughout this semester, we will use version control to document the progressive development of our research projects.

For now, everything can be accomplished through the GitHub web interface. In Session 3, we will begin exploring how to perform these operations directly through Git in our computational environment.