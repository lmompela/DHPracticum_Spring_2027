---
layout: page
title: "Research submission and feedback"
permalink: /tutorials/git/research-workflow/
---
[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner**

Throughout the semester, you will use GitHub not only to preserve versions of your research but also to collaborate, receive feedback, maintain your own learning materials and publish your scholarly work.

This tutorial introduces the organization of our digital research environment and the workflows that will accompany our investigations.

## 1. Your three repositories

By the end of Session 3, your GitHub account will contain three repositories associated with this course.

### Your private research repository

`LASTNAME-dh-practicum-spring-2027`

This repository constitutes your research workspace.

It will contain your research proposal, manifesto, exercises, research materials, methodological documentation, computational analyses and other working documents.

The instructor will have access to this repository and will be able to contribute feedback, corrections and additional materials.

You will develop your investigation through successive versions of its contents.

### Your public research portfolio

`LASTNAME-research-portfolio`

This repository contains the files used to generate your personal research website through GitHub Pages.

It will allow you to communicate your research to a wider audience, publish your research manifesto and present selected findings and digital resources.

Not everything contained in your research repository belongs in your public portfolio. Publication involves selecting, organizing and contextualizing materials for an audience.

### Your personal fork of the course repository

Your third repository will be a personal copy of the repository containing our course materials.

You will be able to modify this copy, annotate lessons, add notes, develop supplementary materials and retrieve new content published by the instructor.

Unlike your private research repository, your course fork is primarily a learning resource.

## 2. Establish collaboration with the instructor

Open your private research repository on GitHub.

Navigate to **Settings** and locate the repository's collaborator or access management settings.

Invite the instructor using the GitHub username provided in class.

Once the invitation has been accepted, both you and the instructor will be able to contribute to your research repository.

Your repository remains private. Granting access to a collaborator does not make its contents publicly accessible.

Throughout the semester, the instructor may add feedback documents, annotate existing materials or contribute changes directly to your repository.

## 3. Create your personal fork of the course

Open the original course repository using the repository link provided on our course website.

Select **Fork** near the top of the repository page.

Choose your personal GitHub account as the destination and retain the original repository name.

Create the fork.

GitHub will generate a copy of the course repository within your own account.

Notice that GitHub identifies your repository as a fork of the original course repository.

### What is a fork?

A fork is a repository derived from another repository.

It preserves the existing materials and their version history while allowing you to develop your own version of the project.

You can modify files in your fork without modifying the original repository.

For example, you might:

- Annotate a theoretical discussion with additional explanations.
    
- Add questions or observations to a lesson.
    
- Develop your own examples of a computational procedure.
    
- Create supplementary notes connecting course concepts to your disciplinary interests.
    
- Add references or resources that help you understand a particular topic.
    

Your modifications can be committed and pushed to your fork in the same way that you record changes in your other repositories.

Your course fork is public. Do not include confidential information, private research materials or individual instructor feedback.

### Organizing your personal contributions

You are free to modify the existing course files directly. This allows you to integrate your annotations and explanations into the relevant sections of a lesson.

Alternatively, you may prefer to maintain separate documents containing your notes, questions and additional resources.

For example, you could create a directory named `my-notes` within your fork:

```
my-notes/
├── 01-digital-humanities.md
├── 02-ai-and-research.md
├── 03-research-design.md
└── additional-resources.md
```

Maintaining separate notes files reduces the likelihood of conflicts when the instructor updates existing course materials.

This organization is optional. Choose an approach that supports your own learning practices.

## 4. Retrieve new course materials

Our course materials will continue to develop throughout the semester.

The instructor may publish new lessons, revise existing explanations, introduce additional examples or correct errors.

These changes are recorded in the original course repository. They do not automatically appear in your personal fork.

### Synchronize your fork

To retrieve new course materials:

1. Open your course fork on GitHub.
    
2. Locate the **Sync fork** option.
    
3. Examine whether updates are available from the original repository.
    
4. Select **Update branch** when GitHub indicates that the changes can be integrated.
    

Your fork will now incorporate the new course materials.

Git can generally integrate changes automatically when the instructor and the student have modified different files or different parts of a file.

However, when two contributors modify the same content in incompatible ways, Git may require assistance in determining how those changes should be combined.

This situation is called a **merge conflict**.

### Working with your fork

You can edit files directly through GitHub, using the operations introduced in Session 1.

You may also open a Codespace associated with your fork if you need a computational environment for exploring course materials.

If you already have a Codespace associated with your fork, remember that synchronizing the repository on GitHub does not automatically update the files in that workspace.

You must retrieve the changes using Git.

```
git status
git pull --ff-only origin main
```

Run the pull command when your working tree is clean and you are on the `main` branch.

You do not need to maintain a second Codespace permanently. Many annotations and modifications to course materials can be made directly through GitHub.

### Understanding merge conflicts

Imagine that the original course document contains the following explanation:

```
Classification involves organizing research
materials according to defined categories.
```

You modify the explanation in your personal fork:

```
Classification involves organizing research
materials according to defined categories,
which may reflect the researcher's theoretical
assumptions.
```

The instructor subsequently revises the original explanation:

```
Classification involves organizing research
materials according to categories established
through explicit criteria.
```

Both modifications are meaningful. However, Git cannot necessarily determine how the two explanations should be combined.

One possible resolution would be:

```
Classification involves organizing research
materials according to categories established
through explicit criteria.

These criteria may reflect the researcher's
theoretical assumptions.
```

Resolving a conflict does not necessarily mean choosing one version over another. It may involve constructing a new version that integrates both contributions.

### Resolving a conflict in your course fork

Follow this procedure if GitHub cannot synchronize your fork automatically.

You do not need to perform these operations unless a synchronization problem occurs.

#### Step 1 — Open the appropriate workspace

Open or create a Codespace associated with your **course fork**, not your private research repository.

Save and commit any unfinished changes before attempting to integrate new course materials.

Check your repository:

```
git status
git remote -v
```

Make sure that you are on the `main` branch, that your working tree is clean and that `origin` refers to your personal course fork.

Retrieve any changes already recorded in your fork on GitHub:

```
git pull --ff-only origin main
```

If this operation fails, stop and ask for assistance before continuing.

#### Step 2 — Identify the original course repository

Git uses the term _remote_ to refer to a repository hosted elsewhere.

In this workspace, we will distinguish two remotes:

|Remote|Repository|
|---|---|
|`origin`|Your personal fork of the course repository|
|`upstream`|The instructor's original course repository|

Examine the output of:

```
git remote -v
```

If `upstream` is already listed and points to the original course repository, proceed to the next step.

Otherwise, open the instructor's original course repository on GitHub, select **Code**, and copy its HTTPS repository URL.

Register that repository as an additional remote:

```
git remote add upstream ORIGINAL_REPOSITORY_URL
```

Replace `ORIGINAL_REPOSITORY_URL` with the URL you copied.

You only need to configure this remote once in a given workspace.

#### Step 3 — Retrieve and integrate the course updates

Retrieve the latest changes from the original course repository:

```
git fetch upstream
```

This retrieves information about the new versions without immediately modifying your working files.

Then attempt to integrate the instructor's changes:

```
git merge upstream/main
```

If Git can integrate the changes automatically, proceed to Step 5.

Otherwise, Git will identify the files containing conflicts.

#### Step 4 — Examine and resolve conflicting changes

Open the Source Control panel in Codespaces.

Files containing unresolved conflicts should appear under **Merge Changes** or be identified as conflicting files.

Open one of these files.

Git and VS Code provide ways of identifying the competing versions:

|Version|Meaning|
|---|---|
|Current change|The content in your personal course fork|
|Incoming change|The content retrieved from the original course repository|

Depending on the editor view, you may encounter options such as:

- **Accept Current Change:** retain your version of the conflicting section.
    
- **Accept Incoming Change:** retain the instructor's version of the conflicting section.
    
- **Accept Both Changes:** retain both versions for further editing.
    
- **Compare Changes:** examine the differences before deciding.
    

You may also edit the content manually to construct a version that integrates the relevant contributions.

Do not automatically accept both changes. This may produce duplicated paragraphs, inconsistent explanations or invalid formatting.

Read the resulting document and determine whether it remains coherent.

Save each resolved file and stage it using the Source Control panel or the following command:

```
git add PATH_TO_RESOLVED_FILE
```

Replace `PATH_TO_RESOLVED_FILE` with the actual path of the file you resolved.

Repeat this operation for every conflicting file.

Check the repository state:

```
git status
git diff --staged
```

Once all conflicts have been resolved and staged, record the merge:

```
git commit -m "Merge course updates and preserve personal annotations"
```

#### Step 5 — Update your fork on GitHub

Push the integrated version to your personal course fork:

```
git push origin main
```

Open your fork on GitHub and inspect the updated documents.

Verify that the instructor's new materials are present and that your personal contributions have been retained where appropriate.

Your fork now contains an integrated version of both contributions.

### What if you cannot resolve a conflict?

If you are uncertain about how two versions should be combined, you can cancel an unfinished merge:

```
git merge --abort
```

This returns your workspace to its pre-merge state, provided you have followed the preceding instructions and started with a clean working tree.

This command applies to a merge that is still in progress, not one that has already been committed.

Ask the instructor for assistance before attempting the merge again.

Do not use options that discard your commits or force changes onto your repository simply to complete synchronization.

### Why does this matter?

Merge conflicts illustrate an important property of collaborative research: different contributors may develop different versions of the same material.

Git can identify where those versions differ, but it cannot always determine which formulation is intellectually or methodologically preferable.

That decision remains the responsibility of the contributors.

## 5. Develop your research and exchange feedback

Your private research repository will be our principal environment for research activities and individual feedback.

Because both you and the instructor can contribute to this repository, your Codespace may not always contain the most recent version of its contents.

### Before beginning your work

Open the Codespace associated with your private research repository.

Check the state of your repository:

```
git status
```

If you are on the `main` branch and your working tree is clean, retrieve any new changes:

```
git pull --ff-only origin main
```

Examine any new files, modifications or feedback contributed by the instructor.

### While developing your research

Create or modify the files relevant to your investigation.

As you complete meaningful stages of your work, save your files and record your changes through Git.

Use the operations introduced in the [Git in the terminal tutorial]({{ '/tutorials/git/git-terminal/' | relative_url }}).

For example, after revising your research proposal:

```
git status
git add research/proposal.md
git diff --staged
git commit -m "Refine research question and corpus selection"
git push origin main
```

Verify that your changes are visible in your repository on GitHub.

Your instructor can now access the updated version of your work.

### Receiving and responding to feedback

The instructor may review your work and contribute feedback directly to your repository.

Feedback may take the form of a separate document, annotations, corrections or suggested modifications to your existing files.

The next time you open your research Codespace, retrieve the instructor's contributions before continuing your work.

Consider the following example.

You have proposed investigating representations of migration across a collection of novels. The instructor asks you to clarify how you intend to select your corpus and what limitations those selection criteria might introduce.

You retrieve the feedback, reconsider your research design and revise your proposal accordingly.

You then record a new commit:

```
git add research/proposal.md
git commit -m "Clarify corpus selection criteria"
git push origin main
```

The repository now preserves the initial proposal, the instructor's contribution and your subsequent revision.

This allows us to reconstruct the development of your investigation as a collaborative and iterative research process.

### When you and the instructor have made independent changes

It is possible that the instructor contributes to your repository while you are developing your own work in Codespaces.

If both contributions have been committed independently, Git may reject your push or report that your branches have diverged when you attempt a fast-forward pull.

This does not necessarily mean that there is a merge conflict. It means that Git must integrate two independently developed histories.

First, ensure that your own work has been saved and committed.

Then retrieve and integrate the changes recorded on GitHub:

```
git fetch origin
git merge origin/main
```

If Git identifies conflicts, use the conflict-resolution procedure described in Section 4.

In this case, the current changes represent your Codespace's committed version, while the incoming changes represent the version retrieved from your private research repository on GitHub.

Once the changes have been integrated, push the resulting version:

```
git push origin main
```

Unlike your course fork, your private research repository does not require an `upstream` remote for this workflow. You and the instructor are contributing to the same repository.

## 6. Understand synchronization

Throughout the semester, you will regularly encounter the following Git operations.

|Operation|Purpose|
|---|---|
|Save|Record your modifications within your current workspace.|
|Stage|Select modifications to include in the next commit.|
|Commit|Record a version of your work in Git.|
|Push|Send your recorded commits to the repository on GitHub.|
|Pull|Retrieve and integrate changes from a remote repository.|
|Fetch|Retrieve changes and version information without integrating them into your current branch.|
|Merge|Integrate changes from another branch or development history.|
|Sync fork|Retrieve and integrate changes from the original repository into your fork on GitHub.|

Notice that these operations serve different purposes.

A file saved in your Codespace is not necessarily available on GitHub. Similarly, a new contribution recorded on GitHub is not necessarily present in your Codespace.

Version control allows us to manage these different states of our research materials.

## 7. Publish selected research materials

Your public portfolio repository serves a different function from your private research repository.

As your investigation develops, you will identify materials that can contribute to the public presentation of your research.

These may include your final manifesto, descriptions of your methodology, visualizations, selected analytical findings and digital resources.

Publication is not an automatic transfer of everything contained in your research repository.

Consider the relevance of each resource, its intended audience and whether it can be shared publicly.

Copyright, confidentiality, consent and research ethics may restrict the dissemination of particular materials.

## 8. Our semester-long workflow

Throughout the semester:

- Retrieve new course materials by synchronizing your course fork.
    
- Develop and annotate your own copy of the course materials as needed.
    
- Retrieve instructor contributions before continuing work in your private research repository.
    
- Record and push meaningful stages of your research.
    
- Integrate independently developed changes when necessary.
    
- Develop your public portfolio through the selective publication of research materials.
    

Before finishing a work session, verify that your intended changes are recorded on GitHub and stop any active Codespaces.

Our objective is not simply to maintain three repositories. It is to develop an environment in which learning, research, collaboration and scholarly communication can take place through distinct but complementary workflows.