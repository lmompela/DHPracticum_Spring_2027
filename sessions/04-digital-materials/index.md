---
layout: session
title: Session 4 — From Digital Materials to Research Data
permalink: /sessions/04-digital-materials/
central_question: "How do the decisions we make when transforming cultural materials into digital research data influence what we can observe, analyze and ultimately claim about them?"
prep_id: read-and-discuss
section_level: 2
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

- [Managing your research repository]({{ '/tutorials/git/research-workflow/' | relative_url }}) — synchronization and collaborative research procedures.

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

Consider the digital representations of Tacitus’s *Agricola* examined in Session 1.

The manuscript images, edited Latin text and English translation make different features of the work accessible.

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

<section class="activity" aria-labelledby="activity-attributed-speech" markdown="1">

### Example: representing an attributed speech {#activity-attributed-speech}

<div class="activity-materials" markdown="1">

Return to [Tacitus, *Agricola*, chapter 30](https://dcc.dickinson.edu/tacitus-agricola/30). The Latin edition presents a speech attributed to Calgacus, not an authenticated transcript. A plain-text excerpt could contain:

```
Calgacus: Auferre trucīdāre rapere falsīs nōminibus imperium.
```

</div>

<div class="activity-task" markdown="1">

A structured representation could explicitly identify the attributed speaker and distinguish the added label from the source text:

```
<sp who="#calgacus" xml:lang="la"><p>Auferre trucīdāre rapere falsīs nōminibus imperium.</p></sp>
```

This is simplified TEI-style markup, not a complete TEI document. The quotation follows Dickinson's edition; the speaker label is an analytical addition.

Compare the [manuscript images](https://viewer.lib.harvard.edu/viewer/URN-3:FHCL:29001770?n=123) and [English translation](https://moderntranslationproject.com/tacitus/agricola/church-brodribb/agricola/). Consider what each representation preserves or makes accessible.

However, the markup also reflects decisions about what constitutes a speech and how speakers are identified.

</div>

</section>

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

## 6. Working with your research materials in Codespaces

We will now acquire, inspect, organize and, where appropriate, transform materials associated with your own research project. Follow the demonstration using an actual source identified in Session 3.

Open the Codespace associated with your private research repository. In the terminal, check your repository:

```bash
git status
```

If you are on `main` and your working tree is clean, retrieve any instructor contributions:

```bash
git pull --ff-only origin main
```

Consult [Managing your research repository]({{ '/tutorials/git/research-workflow/' | relative_url }}) if necessary.

The Explorer and terminal provide two ways of interacting with the same files. We will use Bash, the command-line shell in our Linux environment. Consult the [Bash and research file management tutorial]({{ '/tutorials/environment/bash/' | relative_url }}) for technical procedures.

<section class="activity" aria-labelledby="activity-research-files" markdown="1">

### Guided investigation: From a digital source to a research file {#activity-research-files}

#### Stage 1 — Organize your workspace

From the root of your private research repository, create the directories for your research materials:

```bash
mkdir -p research/corpus/raw research/corpus/derived
cd research/corpus
```

Compare the result in the Explorer and terminal. Why distinguish source files from files produced through transformations?

#### Stage 2 — Acquire a digital representation

Examine the source record for one of your own research materials. Identify its creator, title, language, edition or version, available formats and conditions of access and reuse.

Download a permitted representation and upload it to `raw/` using the Explorer. Preserve the file as obtained. If your own materials are unavailable or unsuitable for a plain-text demonstration, choose a relevant work from [Project Gutenberg](https://www.gutenberg.org/) or another permitted collection. Such a practice file need not become part of your corpus; keep it separately and label it as practice material.

Do not upload restricted or sensitive materials merely because your repository is private. Document their location and access constraints and discuss alternatives with the instructor.

#### Stage 3 — Inspect the document

Use `ls` to identify the filename. For a plain-text file, adapt the following commands by replacing `YOUR_FILE.txt` with its actual filename:

```bash
file "raw/YOUR_FILE.txt"
head -n 20 "raw/YOUR_FILE.txt"
tail -n 20 "raw/YOUR_FILE.txt"
wc -l -w -c "raw/YOUR_FILE.txt"
```

For images, audio, PDF or other non-plain-text formats, use `file` and an appropriate viewer instead of applying text commands indiscriminately.

Compare the terminal observations with the document in the editor or viewer. What does the representation contain? Are there editorial materials, licensing notices, layout features or possible extraction errors? What would the reported counts actually measure? Which features matter for your research question?

#### Stage 4 — Experiment with a derived representation

For a plain-text source, create a working copy and extract a small inspection sample:

```bash
cp "raw/YOUR_FILE.txt" derived/working.txt
head -n 20 derived/working.txt > derived/sample.txt
tail -n 20 derived/working.txt >> derived/sample.txt
cat derived/sample.txt
```

Use distinct output filenames if these already exist. The sample is a demonstration of extraction, not a representative literary sample. For other formats, discuss an appropriate transformation with the instructor. Do not transform files unnecessarily.

What has been retained or excluded? Would this representation support your investigation? Which decisions require disciplinary expertise?

#### Stage 5 — Compare representations and document observations

If another representation of your source is available, compare it with the one acquired. Record relevant differences, limitations, source locations and any transformations in `research/corpus/README.md`. If no alternative exists, record that limitation. Keep practice-file observations distinct from claims about your own corpus.

</section>

## 7. Constructing and documenting your research corpus

A digital collection becomes a research corpus through selection and organization for a particular investigation. Extend the work begun above to a small sample of your own materials (for textual research, approximately two to five documents, or an equivalent sample appropriate to your project).

```text
research/corpus/
├── README.md
├── metadata.tsv
├── raw/
└── derived/
```

| Component | Function |
| --- | --- |
| `README.md` | Purpose, composition, selection criteria, observations, transformations and limitations. |
| `metadata.tsv` | Structured information about individual research units. |
| `raw/` | Permitted source files as obtained. |
| `derived/` | Working representations, when necessary. |

The term *raw* does not imply an unmediated original. Preserve the source representation as obtained while documenting subsequent transformations.

### Documenting composition

In your corpus README, explain the relationship between the materials and your research question, what constitutes a research unit, your inclusion and exclusion criteria, limitations and possible transformations. Distinguish decisions from unresolved questions. Incorporate the observations from the guided investigation rather than creating a second report.

### Documenting provenance

Create `research/corpus/metadata.tsv`. A TSV file uses actual tab characters to separate fields. Each row describes one research unit. Begin with the following fields, adapting them to your project.

| Field | Purpose |
| --- | --- |
| `document_id` | Unique identifier. |
| `title` | Title or identifying description. |
| `creator` | Author, creator or institution. |
| `language` | Language or languages. |
| `date` | Relevant creation or publication date. |
| `version` | Edition, translation or digital version. |
| `source_url` | Source location. |
| `retrieval_date` | Actual acquisition date. |
| `format` | Digital format. |
| `rights` | Known access and reuse conditions. |
| `filename` | Associated source filename, where applicable. |
| `notes` | Observations and uncertainties. |

Use your own source record to create the first metadata row during the demonstration. Record `Unknown` or `Not applicable` as appropriate rather than inventing information. We will refine these records in Session 5.

### Reconsidering your research design

Has inspecting your materials changed your understanding of the feasibility, scope or methodology of your investigation? Revise your proposal or manifesto only when warranted, and add relevant scholarship to Zotero.

## 8. Before Session 5 — Exercise 2

Complete [Exercise 2 — Constructing and Documenting a Research Corpus]({{ '/assignments/research-corpus/' | relative_url }}), building on today's work. Commit and push the intended permitted files and verify their availability on GitHub. Stop your Codespace when finished.

In Session 5, we will examine classification, metadata and structured representation using your preliminary corpus.
