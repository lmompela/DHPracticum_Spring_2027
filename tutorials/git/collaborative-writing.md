---
layout: page
title: "Collaborative writing on GitHub"
permalink: /tutorials/git/collaborative-writing/
---
[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 2 · Beginner · Browser only**

In Session 1, you created your own research repository and explored how version control allows you to document the development of your work.

We will now apply these same operations to a collaborative research activity.

## 1. From individual to collaborative research

When working in your own repository, you are generally responsible for deciding what to modify and when to record your changes.

In a collaborative repository, several researchers may contribute to the same project. Their contributions need to be coordinated, integrated and documented without losing the work of other participants.

GitHub allows repository owners to grant other users permission to contribute to their repositories. You do not need to own a repository to participate in its development.

For this activity, we will collectively develop a research manifesto in a shared repository.

## 2. Access the shared repository

Accept the collaboration invitation sent by the instructor and open the shared repository.

Locate the following document:

`research-manifesto.md`

Notice that you are working in a repository owned by someone else, rather than in your individual research repository.

You have been granted permission to contribute to this project.

## 3. Contribute to a shared document

Imagine that two researchers open the same document, independently modify its contents and attempt to record their changes.

What might happen if their modifications concern the same passage? How should we determine which changes to retain?

Git provides mechanisms for integrating independently developed contributions. We will explore these mechanisms later in the semester.

For now, we will coordinate our contributions sequentially so that each group works with the most recent version of the document.

When it is your group's turn:

1. Open or refresh `research-manifesto.md` to ensure that you are working with the latest version.
    
2. Append the principle agreed upon by your group, following the structure provided in the Session 2 lesson.
    
3. Preview the document and ensure that previous contributions have been preserved.
    
4. Commit your contribution with a descriptive message.
    
5. Verify that your contribution appears in the shared document and inform the next group that it can proceed.
    

If you need a reminder about editing, previewing or committing a document, consult [Creating your first GitHub repository]({{ '/tutorials/git/creating-a-repository/' | relative_url }}).

## 4. Examine our collective contribution

Once all groups have contributed, examine the history of `research-manifesto.md`.

Compare the current document with its initial version. Explore the successive commits and identify how our collective manifesto developed.

Unlike the document you created in Session 1, this document brings together contributions from several participants.

The version history allows us to examine not only how the document evolved but also how individual contributions became part of a collective scholarly production.

## 5. Reflect on collaborative authorship

Consider the relationship between the recorded history of our document and the intellectual process that produced it.

- Does the person who commits a principle necessarily represent its sole author?
    
- Does the version history capture the discussions, negotiations and disagreements that preceded each contribution?
    
- How could we acknowledge intellectual contributions that are not directly visible in the commit history?
    
- How might we organize our work if several researchers needed to modify different parts of the document simultaneously?
    

Version control provides a record of the development of a shared project, but this record does not necessarily capture the entirety of the collaborative process.

Throughout the semester, we will explore additional ways of organizing, documenting and coordinating collaborative computational research.