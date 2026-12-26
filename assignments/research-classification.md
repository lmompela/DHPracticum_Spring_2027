---
layout: page
title: Exercise 3 — Classifying and Structuring Research Materials
permalink: /assignments/research-classification/
---
---

[← Session 5]({{ '/sessions/05-classification/' | relative_url }})

**Complete before Session 6.**

This exercise builds on our investigation of classification, metadata, markup and scholarly communication.

Its objective is to develop structures through which your research materials can be described, compared, investigated and presented.

Build on the activities completed during Session 5 and the preliminary corpus established following Session 4.

## 1. Complete the guided investigation

Complete the HTML and CSS activity introduced during Session 5.

Your exercise directory should contain the following files:

```
exercises/03/
├── README.md
├── index.html
└── style.css
```

Your HTML document should contain at least three research records, with meaningful headings, unique identifiers, descriptive information and appropriately structured content.

Include a meaningful link and a list describing the collection.

Use an external stylesheet to control the presentation of the document.

In `exercises/03/README.md`, document your observations concerning:

- The structure of an existing DH website examined during class.
    
- The relationships between HTML elements and attributes.
    
- The effects of different CSS selectors.
    
- The distinction between document structure and visual presentation.
    

Explain at least one way in which the organization or presentation of information could influence a reader's interpretation.

You may retain the fictional materials introduced during class.

## 2. Develop a preliminary classification scheme

Create the following document in your private research repository:

`research/classification.md`

Identify a unit relevant to your investigation.

Depending on your research question, this might be a document, passage, character, word occurrence, image or another research object.

Propose at least two descriptive or analytical dimensions that would allow you to investigate meaningful similarities and differences between these units.

For each dimension, establish:

- Its purpose in relation to your research question.
    
- The possible categories or values.
    
- The criteria used to assign those values.
    
- Whether multiple values are permitted.
    
- How missing, uncertain or ambiguous cases will be handled.
    

Distinguish categories inherited from your source materials from categories introduced through your own research methodology.

### Example

A researcher investigating representations of migration in literary works might establish the following dimensions:

|Dimension|Possible values|Purpose|
|---|---|---|
|Narrative perspective|First person, third person, other|Compare how experiences are narrated.|
|Type of movement represented|Departure, arrival, return, imagined movement|Identify different representations of mobility.|

These categories are illustrative rather than a complete classification scheme.

A researcher would still need to define the criteria for assigning them and determine whether multiple values could apply to a single research unit.

### Test your classification

Apply your preliminary scheme to at least three sample units.

Document your decisions in a table or another appropriate structured representation.

Identify a difficult or ambiguous case, if one arises, and explain how you handled it.

If no ambiguous cases arise, identify a plausible limitation of the scheme or a situation in which its criteria might require clarification.

Your objective is not to produce a definitive classification but to examine whether your categories are sufficiently meaningful and operationalizable for your investigation.

## 3. Refine your corpus metadata

Return to the files established following Session 4:

```
research/corpus/README.md
research/corpus/metadata.tsv
```

Examine whether your existing metadata adequately describes your research materials.

Consider:

- Whether field names are sufficiently precise.
    
- Whether values are recorded consistently.
    
- Whether identifiers distinguish individual research units.
    
- Whether relevant properties are missing.
    
- Whether existing categories require clarification.
    
- Whether information supplied by the source can be distinguished from your own analytical descriptions.
    

Make meaningful revisions where necessary.

Document changes to field definitions, classification criteria or missing-value conventions in your corpus README.

If your analytical units differ from your corpus documents, do not force passage-level or word-level classifications into document-level metadata.

Instead, explain the relationship between these units in `research/classification.md`.

We will develop more complex structured datasets as our research progresses.

## 4. Represent your research materials

Adapt the HTML document created during class to represent a small selection of materials relevant to your own investigation.

Where possible, use three permitted research samples.

If copyright, confidentiality or access restrictions prevent you from reproducing the materials, use clearly identified fictional substitutes or permitted descriptive records.

Your document should demonstrate how the properties of research objects can be represented through:

- Meaningful document structure.
    
- Headings and descriptive information.
    
- Unique identifiers.
    
- Shared classes where appropriate.
    
- Links or references to source materials.
    
- A consistent visual presentation.
    

Distinguish information supplied by the original source from analytical categories introduced through your research.

Preview the document privately in Codespaces and verify that its contents and stylesheet are displayed correctly.

Your objective is to experiment with structured representation, not to create a finished digital publication.

## 5. Continue developing your research bibliography

Return to your Zotero research collection.

Examine references associated with different item types and verify their bibliographic metadata.

Correct inaccuracies and add relevant publications that support your classification decisions, corpus construction or methodological development.

Experiment with collections, tags or related items where these functionalities support your research practices.

Continue developing the bibliography associated with your research proposal as appropriate.

You do not need to export your Zotero database, submit a BibTeX file or produce an annotated bibliography.

## 6. Plan your research portfolio

Create the following document:

`research/portfolio-plan.md`

Outline a preliminary organization for your public research portfolio.

Consider the research question, materials, methodology, evidence and scholarly interpretation that your website will eventually communicate.

Identify the sections or pages that would support this communication.

For each proposed section, briefly explain its purpose and the type of content it might contain.

Your plan should include:

- A design or organizational decision that would help readers understand your research.
    
- An accessibility consideration.
    
- A distinction between materials appropriate for public dissemination and materials that should remain private.
    

Your final portfolio will also include your research manifesto and a bibliography presenting the scholarly references collected throughout the semester.

You are not expected to select a final website theme or publish these materials yet.

## 7. Reconsider your research design

Consider whether the classification and metadata activities have revealed limitations or opportunities that were not apparent when you formulated your preliminary research question.

Revise your research proposal if appropriate.

Revisit your research manifesto if these experiences provide a meaningful reason to introduce, revise or qualify a principle.

No revision is required merely to demonstrate progress.

## 8. Submit your work

Your private research repository serves as the submission environment for this exercise.

The principal documents associated with your submission are:

|File|Expected content|
|---|---|
|`exercises/03/index.html`|Structured representation of research materials|
|`exercises/03/style.css`|External stylesheet|
|`exercises/03/README.md`|Observations about structure and presentation|
|`research/classification.md`|Preliminary classification scheme and sample application|
|`research/corpus/metadata.tsv`|Reviewed and, where appropriate, revised metadata|
|`research/corpus/README.md`|Documentation of corpus and metadata decisions|
|`research/portfolio-plan.md`|Preliminary organization of the research portfolio|

Before submitting, inspect your files and verify that the HTML document can be previewed correctly.

Return to the root of your repository:

```
cd "$(git rev-parse --show-toplevel)"
```

Review the repository state:

```
git status
git diff
```

Stage the intended exercise and research documents.

Review your staged changes:

```
git diff --staged
```

Create a descriptive commit and push your work:

```
git commit -m "Develop research classification and structured representations"
git push origin main
```

Verify that the intended files are available in your private research repository on GitHub.

Retrieve instructor feedback before continuing your investigation.

Consult [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) if necessary.

If you used AI assistance, document its contribution and explain how you verified the resulting classifications, markup or methodological suggestions.

## Looking ahead

In Session 6, we will begin investigating our materials through computational text analysis.

The decisions you have made about research units, classification, metadata and digital representation will influence which comparisons are possible and how their results can be interpreted.

The quality of your work is demonstrated by the relevance of your classification criteria, the consistency of your representations and your ability to explain the methodological consequences of your decisions.

A finished classification system, completed corpus or fully developed website is not expected.