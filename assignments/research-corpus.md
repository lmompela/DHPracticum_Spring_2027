---
layout: page
title: Exercise 2 — Constructing and Documenting a Research Corpus
permalink: /assignments/research-corpus/
---
---

[← Session 4]({{ '/sessions/04-digital-materials/' | relative_url }})

**Complete before Session 5.**

This exercise builds on our investigation of digital documents, file formats, computational representations and research provenance.

Its objective is to establish a preliminary collection of research materials that will allow you to investigate the feasibility of your proposed research project.

Build on the activities completed during Session 4 and the materials identified in your research proposal.

## 1. Complete the guided investigation

Complete the guided investigation of digital texts introduced during Session 4.

Your exercise directory should contain the source and derived materials used during the investigation, where their storage and redistribution are permitted.

```
exercises/02/
├── README.md
├── raw/
└── derived/
```

In `exercises/02/README.md`, document your observations concerning:

- The format, contents and provenance of the digital edition.
    
- The presence of information that may not belong to the literary text itself.
    
- Differences between the available digital representations.
    
- The implications of these differences for computational research.
    
- The operations used to create a derived representation.
    

Record relevant commands and explain what they allowed you to observe or accomplish.

You do not need to reproduce every command demonstrated during class.

If you encountered difficulties or used AI assistance, explain how you investigated the problem or verified the proposed solution.

## 2. Establish a preliminary research corpus

Return to the candidate materials identified in `research/resources.md` and your preliminary research proposal.

Select a small sample of materials relevant to your investigation.

For textual research, this might consist of two to five documents. For other research projects, select an equivalent sample appropriate to the nature of your materials.

The objective is not to assemble your complete corpus yet, but to examine the feasibility of its construction and subsequent analysis.

Establish the following organization where appropriate:

```
research/corpus/
├── README.md
├── metadata.tsv
├── raw/
└── derived/
```

Use the `raw` directory to preserve permitted source files as obtained.

Use the `derived` directory for any working representations produced through extraction, cleaning or other transformations.

You do not need to create derived files if no transformation is currently necessary.

If your materials cannot appropriately be stored in GitHub or Codespaces, document their location, properties and access constraints instead. Discuss alternative arrangements with the instructor.

## 3. Document the composition of your corpus

In `research/corpus/README.md`, introduce your preliminary collection.

Explain:

- The relationship between the materials and your research question.
    
- What constitutes an individual document or research unit.
    
- Your preliminary inclusion and exclusion criteria.
    
- Relevant limitations, potential biases and access constraints.
    
- Transformations that may be necessary before computational analysis.
    

Distinguish decisions you have already made from questions that remain unresolved.

Your corpus documentation will evolve as your research project develops.

## 4. Document individual research materials

Create a preliminary metadata file named:

`research/corpus/metadata.tsv`

A TSV file organizes information into rows and columns separated by tab characters.

Each row will describe one document or research unit.

Begin with the following fields, adapting them where necessary to the nature of your investigation.

|Field|Description|
|---|---|
|`document_id`|A unique identifier for the document.|
|`title`|Title or identifying description.|
|`creator`|Author, creator or responsible institution.|
|`language`|Language or languages represented.|
|`date`|Relevant creation or publication date.|
|`version`|Edition, translation or digital version.|
|`source_url`|Location from which the material was obtained.|
|`retrieval_date`|Date of acquisition.|
|`format`|Digital file format.|
|`rights`|Known conditions of access and reuse.|
|`filename`|Associated source filename, where applicable.|
|`notes`|Relevant observations or uncertainties.|

The following fictional example illustrates the organization of a TSV file:

```
document_id	title	creator	language	date	version	source_url	retrieval_date	format	rights	filename	notes
DOC001	Migration Narrative A	Unknown	Spanish	1902	Digital transcription	Unknown	2027-02-04	TXT	Unknown		Edition requires verification
```

This example does not describe an actual research document.

Create your own records using the information associated with your materials.

Do not invent missing metadata. Use an explicit convention such as `Unknown` or `Not applicable` where appropriate.

We will examine the structure, consistency and methodological implications of these records in Session 5.

## 5. Inspect your research materials

Use the Codespaces Explorer, editor and relevant Bash commands to examine your sample materials.

Consult [Working with Files in Codespaces: An Introduction to Bash]({{ '/tutorials/environment/bash/' | relative_url }}) as necessary.

Depending on the nature of your materials, investigate:

- Their apparent format and character encoding.
    
- Their internal organization and structure.
    
- Information that may need to be retained or excluded.
    
- Potential digitization, transcription or extraction errors.
    
- Their suitability for your proposed computational investigation.
    

Document your observations in your corpus README.

You do not need to perform extensive cleaning, preprocessing or computational analysis at this stage.

If you create a derived representation, preserve the source file and document the operation used to produce it.

## 6. Reconsider your research design

Return to your preliminary research proposal.

Has your examination of the materials affected the feasibility or formulation of your research question?

Consider whether you need to reconsider:

- The scope of your investigation.
    
- Your selection of materials.
    
- The definition of a research document or unit.
    
- The computational approaches you initially considered.
    
- The kinds of evidence your materials might support.
    

Revise your proposal if appropriate.

Add relevant publications documenting your research materials or methodological decisions to your Zotero collection.

Revisit your personal research manifesto if these experiences provide a meaningful reason to reconsider one of your principles.

No revision is required simply to demonstrate progress.

## 7. Submit your work

Your private research repository serves as the submission environment for this exercise.

Before committing your work, verify that:

- Your documentation identifies the materials and explains their relevance.
    
- Your source files have been preserved where appropriate.
    
- Any derived representations are distinguishable from their sources.
    
- Your preliminary metadata records correspond to the actual materials.
    
- The files you intend to submit are permitted to be stored in the repository.
    

Return to the root of your research repository:

```
cd "$(git rev-parse --show-toplevel)"
```

Inspect the state of your repository:

```
git status
```

Stage the intended documentation and permitted research files.

Review the staged changes:

```
git diff --staged
```

Create a descriptive commit and push your work to GitHub.

For example:

```
git commit -m "Establish and document preliminary research corpus"
git push origin main
```

Verify that the intended files are accessible in your private repository on GitHub.

Retrieve instructor feedback before continuing your investigation.

Consult [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) if you encounter synchronization problems.

## Looking ahead

In Session 5, we will investigate classification, metadata and structured representation.

Your preliminary corpus and its accompanying documentation will provide the materials through which we examine these concepts.

The quality of your work at this stage is demonstrated by the relevance and feasibility of your material selection, your understanding of its digital representations and the transparency of your research documentation.

A large corpus or completed computational analysis is not expected.