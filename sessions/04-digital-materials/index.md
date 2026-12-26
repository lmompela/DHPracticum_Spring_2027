---
layout: session
title: Session 4 — From Digital Materials to Research Data
permalink: /sessions/04-digital-materials/
central_question: "How do the decisions we make when transforming cultural materials into digital research data influence what we can observe, analyze and ultimately claim about them?"
prep_id: read-and-discuss
section_level: 3
---
---

## Before class

Complete [Exercise 1 — Research Design and Workspace]({{ '/assignments/research-workspace/' | relative_url }}) and prepare your preliminary research presentation.

### Read and discuss

Drucker, Johanna. “Chapter 3: Digitization.” _The Digital Humanities Coursebook: An Introduction to Digital Methods for Research and Scholarship_. Routledge, 2021.

- Section 3a — Digital documents: formats and protocols.
    
- Section 3b — Digitization and file formats.
    

As you read, consider the materials you intend to investigate. Which properties of these materials would need to be preserved in a digital representation? Which transformations might be necessary to make them available for computational analysis?

### Accompanying resources

- [Bash and research file management]({{ '/tutorials/environment/bash/' | relative_url }}) — practical reference for working with files in Codespaces.
    
- Milligan, Ian, and James Baker. “[Introduction to the Bash Command Line](https://programminghistorian.org/en/lessons/intro-to-bash).” _The Programming Historian_, 2014 — supplementary tutorial.
    
- [Finding corpora, datasets and digital collections]({{ '/sessions/03-research-design/corpus-resources/' | relative_url }}) — research resource guide.
    
- [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) — synchronization and collaborative research procedures.
    

## 1. Student research presentations

Present your preliminary research project, drawing on the work developed during Session 3.

Introduce:

- Your research topic and disciplinary motivation.
    
- Your preliminary research question.
    
- Your potential research materials, including an actual sample or source interface.
    
- The potential contribution of computational methods.
    
- Your preliminary portfolio idea.
    
- An unresolved methodological or practical challenge.
    

Where relevant, explain how the digital humanities projects you examined have informed your investigation.

Each presentation will provide an opportunity to discuss the relationship between research questions, available materials and possible methodological approaches.

As you listen to the other presentations, consider how the properties of different research materials might influence the computational methods available to researchers.

## 2. Digitization as a scholarly process

In Session 1, we distinguished computational representation, observation and interpretation. In Session 3, we considered digitization as one of Burdick et al.'s five building blocks of digital scholarship.

Today, we examine how these ideas apply to the materials we intend to investigate.

Digitization involves representing information from an analog source in digital form. A printed book may be photographed, scanned, transcribed manually or processed using optical character recognition (OCR). A recorded interview may be digitized as audio and subsequently transcribed.

Each operation produces a representation with particular properties.

Consider a historical newspaper. A scan preserves much of its visual organization, including typography, illustrations and the relative prominence of articles. A transcription makes its linguistic content accessible for searching and computational analysis, but may omit these visual relationships.

Neither representation is inherently preferable. Their suitability depends on the research question.

Born-digital materials, such as websites and electronic books, also require representational decisions. Although they are already digital, their content may need to be extracted, reorganized or transformed before analysis.

Extracting a newspaper article from a website is not the same operation as digitizing a printed newspaper.

### Read and discuss

Return to Drucker, Section 3b.

**Comprehension**

- What processes and technical considerations does Drucker identify in the digitization of analog materials?
    
- How do the properties of the source medium influence the resulting digital document?
    

**Critical reflection**

- Is making a document searchable equivalent to preserving it?
    
- Which features of your own research materials would be essential to retain?
    
- Which features could be omitted without compromising your investigation?
    

## 3. Digital documents, formats and protocols

A digital document consists of encoded information that software interprets according to particular conventions.

Several concepts are important to distinguish.

|Concept|Function|Example|
|---|---|---|
|File format|Specifies how information is structured in a file|PDF, CSV, HTML|
|Character encoding|Maps characters to digital byte sequences|UTF-8|
|Protocol|Specifies rules for communication or exchange|HTTPS|
|File extension|Indicates a conventional filename suffix|`.txt`, `.csv`, `.html`|
|Software|Reads, creates or transforms information|Browser, text editor, Python|

A browser can retrieve an HTML document through HTTPS and interpret its markup for display. A text editor can instead show the underlying markup.

The same document is encountered differently depending on the software and operation involved.

Character encoding is especially important in multilingual research.

Spanish _niño_, German _Straße_ and French _été_ contain characters that may be corrupted if bytes are decoded using the wrong encoding. Such corruption can affect searches, word counts and subsequent natural language processing procedures.

UTF-8 is a widely used encoding for Unicode text. It is not itself a file format.

### Read and discuss

Return to Drucker, Section 3a.

- How does Drucker distinguish formats and protocols?
    
- What role does HTML play in the representation of web documents?
    
- Why might a document that displays correctly in one application become unreadable in another?
    
- Does changing a filename extension actually convert its format?
    

## 4. One research object, multiple representations

Imagine that we obtain a nineteenth-century novel from a digital library.

It may be available as scanned page images, a PDF, plain text or a structured digital edition.

These representations support different investigations.

|Format|Typical research use|Considerations|
|---|---|---|
|TXT|Lexical analysis, concordances, NLP|Layout and explicit structure may be lost.|
|Markdown|Research documentation|Lightweight markup for organizing documents.|
|HTML|Web publications and digital collections|Content may be mixed with navigation and other page elements.|
|PDF|Page-oriented reading and preservation|May contain images, text or both; extraction order can differ from reading order.|
|XML/TEI|Structured scholarly editions|Can explicitly encode speakers, textual variants and document structure.|
|CSV/TSV|Tabular metadata and analytical results|Requires consistent fields, delimiters and missing-value conventions.|
|JSON|Structured records and data exchange|Supports nested information; field meanings must be understood.|
|TIFF/PNG/JPEG|Digitized images|Resolution and compression affect available detail.|
|WAV/MP3|Audio materials|Encoding and compression affect acoustic information. Text analysis requires transcription.|

These are examples of formats we may encounter throughout the course, rather than an exhaustive inventory of digital formats.

### Example: representing dramatic dialogue

A plain-text version of a play might contain:

```
ANA: No quiero volver.
LUIS: ¿Por qué?
```

A structured representation could explicitly identify the speakers:

```
<sp who="#ana"><p>No quiero volver.</p></sp>
<sp who="#luis"><p>¿Por qué?</p></sp>
```

The second example uses simplified TEI-style markup. It is not a complete TEI document.

It illustrates how explicitly encoding speaker identity could facilitate comparisons between characters.

However, the markup also reflects decisions about what constitutes a speech and how speakers are identified.

### Activity: Choosing a representation

Consider the following research objectives.

|Research objective|What information must be preserved?|Which representation might be appropriate?|
|---|---|---|
|Investigate the visual prominence of newspaper articles|||
|Compare vocabulary across literary works|||
|Examine interactions between characters in a play|||
|Investigate historical spelling variation|||
|Compare different editions of a novel|||

Discuss which representations might support each investigation and which information could be lost.

Can a single digital representation adequately support all these research objectives?

## 5. From digital documents to computational evidence

Digitization and extraction can introduce errors or systematic differences.

OCR may confuse characters, merge columns, split words or omit passages. Web extraction may retain menus and advertisements. Electronic books may contain introductions, licensing notices and editorial materials that do not belong to the text under investigation.

Consider a hypothetical investigation of two newspaper collections, each containing 100,000 words.

Suppose that both collections originally contain 100 occurrences of the word _migration_, but OCR fails to recognize some of these occurrences.

||Older newspapers|More recent newspapers|
|---|---|---|
|Actual occurrences|100|100|
|Occurrences not recognized by OCR|30|5|
|Occurrences retrieved by a literal search|70|95|

A researcher relying exclusively on the computational results might interpret this difference as evidence of increasing attention to migration.

However, in this example, the difference results from the digitization process rather than a historical change in language use.

This simplified example isolates one possible source of measurement error. Actual OCR may also introduce false matches and affect word counts.

Representation can influence results even without technical errors.

Normalizing historical spelling may improve retrieval while eliminating variation that a linguist wishes to investigate. Removing speaker labels may simplify text processing while making character-specific literary analysis more difficult.

### Read and discuss

Return to Drucker, Section 3b.

- Which digitization decisions affect the quality or usability of a digital representation?
    
- How might technical specifications constrain what can subsequently be examined?
    

### Critical reflection

A researcher observes fewer references to migration in older newspapers.

What would they need to investigate before interpreting this observation as a historical difference?

How could they distinguish a pattern in the source materials from a pattern introduced by digitization?

Consider the relevance of inspecting source images, comparing transcriptions against originals, examining error patterns across periods and evaluating alternative preprocessing decisions.

## Break

## 6. Working with digital materials in Codespaces

Until now, we have primarily used GitHub and Codespaces to create and revise research documents.

We will now use our computational environment to acquire, inspect, organize and transform digital research materials.

Open the Codespace associated with your private research repository.

Before beginning, check the state of your repository and retrieve any contributions from the instructor.

```
git status
git pull --ff-only origin main
```

Run the pull command only when you are on `main` and your working tree is clean.

Consult [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) if synchronization is necessary.

### Understanding our computational workspace

The Explorer in Codespaces provides a graphical representation of your files and directories.

The terminal provides another way of interacting with those same files and directories through commands.

We will use Bash, the command-line shell available in our Linux computational environment.

Consult the [Bash and research file management tutorial]({{ '/tutorials/environment/bash/' | relative_url }}) throughout the following activities.

### Guided investigation: From a digital edition to a research file

We will work with a digital edition of Leo Tolstoy's _War and Peace_, available through [Project Gutenberg](https://www.gutenberg.org/ebooks/2600).

Our objective is not to analyze the novel itself, but to investigate the properties of a digital document that might subsequently become part of a research corpus.

#### Stage 1 — Organize the workspace

From the root of your research repository, create a directory for today's exercise.

```
mkdir -p exercises/02/raw exercises/02/derived
cd exercises/02
```

Compare the result in the Explorer and the terminal.

Why might we want to distinguish source files from files produced through subsequent transformations?

#### Stage 2 — Acquire a digital representation

Open the Project Gutenberg record in your browser.

Before downloading the text, examine the information associated with the digital edition.

Identify, where available:

- Author and title.
    
- Language and translator.
    
- Edition or publication information.
    
- Available digital formats.
    
- Conditions of access and reuse.
    

Download the plain-text version and place it in your `raw/` directory using the Codespaces Explorer.

Name the file `tolstoy.txt`.

Alternatively, use the download procedure described in the Bash tutorial if a permitted direct download URL is available.

#### Stage 3 — Inspect the digital document

Use the following commands to examine the file:

```
file raw/tolstoy.txt
head -n 20 raw/tolstoy.txt
tail -n 20 raw/tolstoy.txt
wc -l -w -c raw/tolstoy.txt
```

Open the same file in the Codespaces editor.

Compare what you can observe through the editor and through the terminal.

Investigate the following questions:

- What format and character encoding does the file appear to use?
    
- Does the file contain only the literary text?
    
- Can you identify publication information, licensing notices or editorial materials?
    
- What does the reported word count include?
    
- Would that count necessarily be appropriate for an investigation of Tolstoy's vocabulary?
    

The computational observations describe the digital file. They do not necessarily describe the literary work in isolation.

#### Stage 4 — Create a derived representation

Create a working copy of the source file.

```
cp raw/tolstoy.txt derived/working.txt
```

Extract the first and last twenty lines into a separate file:

```
head -n 20 derived/working.txt > derived/sample.txt
tail -n 20 derived/working.txt >> derived/sample.txt
```

Inspect the resulting file:

```
cat derived/sample.txt
wc -l derived/sample.txt
```

Open both the source file and the derived sample in the editor.

What information has been retained? What information has been excluded?

Would this sample constitute an appropriate representation of the novel for literary analysis?

The objective of this operation is to demonstrate how computational procedures produce new representations of existing materials. It is not a procedure for constructing a representative literary sample.

#### Stage 5 — Compare representations

Return to the Project Gutenberg record and examine the HTML version of the same work.

Compare the rendered HTML document with the plain-text version.

Consider the representation of headings, paragraphs, emphasis, illustrations, navigation and editorial information.

Which features are present in both representations? Which are more accessible in one than in the other?

Record three observations in `exercises/02/README.md`.

### Discussion

We have acquired, inspected and transformed a digital document without yet conducting a substantive literary analysis.

Nevertheless, each of these operations has implications for the evidence that would become available through subsequent computational procedures.

Which operations could be automated? Which decisions would still require knowledge of the research materials and objectives?

## 7. Constructing a preliminary research corpus

A digital collection becomes a research corpus through selection and organization for a particular investigation.

Downloading a set of texts is therefore only the beginning.

We must establish what counts as a document, why particular materials are included, which versions we are using and how transformations are documented.

Throughout the semester, we will progressively develop a research corpus within our private research environment, where appropriate.

A preliminary organization might look like this:

```
research/corpus/
├── README.md
├── metadata.tsv
├── raw/
└── derived/
```

|Component|Function|
|---|---|
|`README.md`|Documents the purpose, composition, selection criteria and limitations of the corpus.|
|`metadata.tsv`|Records structured information about individual documents.|
|`raw/`|Preserves source files as obtained.|
|`derived/`|Contains representations produced through extraction, cleaning or other transformations.|

The term _raw_ does not imply that the files are unmediated originals. They may already be the products of digitization, transcription, editing or extraction.

The distinction allows us to preserve the materials as obtained while experimenting with alternative representations.

### Documenting provenance

For each document, we need to record information that will allow us to identify the material and understand how it became part of our corpus.

Consider the following preliminary metadata fields:

|Field|Purpose|
|---|---|
|Document ID|Identify an individual document consistently.|
|Title and creator|Identify the cultural or textual object.|
|Language|Document its linguistic properties.|
|Date|Situate the material historically.|
|Edition or version|Identify the particular representation obtained.|
|Source URL|Document where the material was obtained.|
|Retrieval date|Record when the material was acquired.|
|Format|Identify the type of digital representation.|
|Rights|Document known conditions of access and reuse.|

Not every field will be equally relevant to every research project.

Record uncertainty rather than inventing missing information.

We will investigate the structure of metadata and the implications of classification decisions in Session 5.

### Reflection and discussion

- What should count as a document in your research: a novel, chapter, speech, article or another unit?
    
- Why might two digital editions of the same work require different identifiers?
    
- What would another researcher need to reconstruct your corpus and understand your decisions?
    

## 8. Apply these principles to your research

Return to the potential materials identified in your research proposal.

Select one source and examine the digital representations available to you.

Identify:

- The features that must be preserved for your research question.
    
- A potential limitation or source of error.
    
- A way of investigating that limitation.
    
- Transformations that may be necessary before computational analysis.
    

Begin establishing the organization of your own research corpus.

Only acquire and upload materials that you are permitted to process and store in GitHub and Codespaces. A private repository is not necessarily an appropriate environment for restricted or sensitive research data.

If your materials cannot be stored in this environment, document their properties and access constraints, and discuss an appropriate alternative with the instructor.

## 9. Before Session 5 — Exercise 2

Complete [Exercise 2 — Constructing and Documenting a Research Corpus]({{ '/assignments/research-corpus/' | relative_url }}).

This exercise extends today's guided investigation to the materials associated with your own research project.

Revisit your research proposal and manifesto if your examination of the materials provides a meaningful reason to reconsider a question, methodological decision or principle.

Record the intended changes through Git, push your work to your private research repository and verify the submission on GitHub.

Stop your Codespace when you have finished working.

In Session 5, we will examine how classification and metadata allow us to organize research materials and make particular relationships between them observable.