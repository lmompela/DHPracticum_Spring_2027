---
layout: session
title: Session 5 — Classification, Metadata and Structured Representation
permalink: /sessions/05-classification/
central_question: "How do the categories and structures we impose on research materials shape what we can discover and communicate about them?"
prep_id: read-and-discuss
section_level: 2
---
---

## Before class

Complete [Exercise 2 — Constructing and Documenting a Research Corpus]({{ '/assignments/research-corpus/' | relative_url }}).

### Read and discuss

- Sperberg-McQueen, C. M. “[Classification and its Structures](https://ebookcentral.proquest.com/lib/miami/reader.action?docID=4093339&ppg=447).” _A New Companion to Digital Humanities_, edited by Susan Schreibman, Ray Siemens and John Unsworth, Wiley, 2016, pp. 377–393.
    
- Drucker, Johanna. “Chapter 4: Metadata, Markup, and Data Description.” _The Digital Humanities Coursebook: An Introduction to Digital Methods for Research and Scholarship_. Routledge, 2021.
    

As you read, consider how the materials you have begun collecting are already classified and described. Which of these classifications are useful for your investigation? Which additional distinctions might you need to introduce?

### Optional readings

- Foucault, Michel. “Preface.” [_The Order of Things_](https://monoskop.org/images/a/a2/Foucault_Michel_The_Order_of_Things_1994.pdf), Vintage, 1994, pp. xv–xxiv.
    
- Borges, Jorge Luis. “The Analytical Language of John Wilkins.”
    

### Accompanying resources

- [Building and organizing a multipage website]({{ '/tutorials/web/website-navigation/' | relative_url }}) — step-by-step guidance for creating pages, connecting navigation and sharing a stylesheet.

- [HTML and CSS for structured research documents]({{ '/tutorials/web/html-css/' | relative_url }}) — practical reference for today's activities.
    
- Turkel, William J., and Adam Crymble. “[Understanding Web Pages and HTML](https://programminghistorian.org/en/lessons/viewing-html-files).” _Programming Historian_, 2012.
    
- [Zotero]({{ '/tutorials/writing/zotero/' | relative_url }}) — reference management.
    
- [Portfolio examples and design guidance]({{ '/tutorials/web/portfolio-design/' | relative_url }}) — scholarly communication and website organization.
    
- [Managing your research repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) — collaborative research procedures.
    

## 1. Classification as scholarly inquiry

In Session 3, we encountered classification as one of Burdick et al.'s five building blocks of digital scholarship. In Session 4, we examined how digitization produces representations of research objects. We began constructing preliminary research corpora by selecting, acquiring, inspecting and organizing digital materials. Classification now allows us to distinguish and relate those objects according to properties relevant to an investigation.

Sperberg-McQueen (2016) discusses classification in terms of grouping objects by shared properties and distinguishing them by relevant differences. The choice of properties depends on the purpose of the classification. A collection of novels can be organized by publication date, language, genre, author or narrative perspective. Each arrangement supports different questions; none exhausts the collection's possible meanings.

|Research area|Objects|Possible classification criteria|
|---|---|---|
|Literary studies|Novels|Genre, narrative perspective, period|
|Cultural studies|Newspaper articles|Topic, publication, geographical focus|
|Linguistics|Word occurrences|Grammatical category, morphological features|
|Historical studies|Letters|Sender, recipient, date, communicative purpose|
|Media studies|Advertisements|Intended audience, medium, persuasive strategy|

### Read and discuss

Return to Sperberg-McQueen.

**Comprehension**

- What functions does classification serve?
    
- Why does a classification scheme reveal a particular understanding of its objects?
    
- Why might an existing classification be unsuitable for a new investigation?
    

**Critical reflection**

Can two different, or even incompatible, classifications of the same collection both be useful?

What would make one more appropriate than another for a particular research question?

## 2. Categories, criteria and boundaries

A useful classification scheme requires more than a list of labels.

It must specify:

- The objects or units being classified.
    
- The properties considered relevant.
    
- The categories or possible values.
    
- The criteria used to assign objects to categories.
    
- The treatment of uncertainty and ambiguous cases.
    

Consider a corpus of newspaper articles about migration. Classifying entire articles by topic is different from classifying individual passages according to their representations of migrants. The distinction concerns not only the categories we use but also the units to which those categories apply.

### Structures of classification

Sperberg-McQueen examines different ways of organizing categories and determining membership.

|Structure|Illustrative application|
|---|---|
|Nominal|Language: Spanish, German, English, French|
|Ordinal|Explicitly defined levels of institutional formality|
|Hierarchical|Literary works → drama → comedy|
|Multidimensional|Genre, period and narrative perspective recorded independently|
|Prototype-based|Membership assessed through resemblance to typical examples|

**An ordinal classification** establishes an order, but not necessarily equal distances between categories. **A hierarchy** expresses relationships between broader and narrower categories. 

**Independent dimensions** allow the same object to be described according to several properties. **A classification scheme** may also require exclusive membership or permit multiple labels. These are methodological decisions, not universal properties of classification.

<section class="activity" aria-labelledby="activity-authentic-classification" markdown="1">

### Activity: From the work to its research affordances {#activity-authentic-classification}

#### Materials

Work in groups. Each group examines one of the following works, then shares its findings. Use the Tacitus resources as our common reference point from Sessions 1 and 4.

- Tacitus, *Agricola*, chapter 30: [manuscript facsimile](https://viewer.lib.harvard.edu/viewer/URN-3:FHCL:29001770?n=123&canvasId=https%3A%2F%2Fnrs.lib.harvard.edu%2FURN-3%3A29001770%3AMANIFEST%3A3%2Fcanvas%2Fcanvas-drs%3A425333433), [edited Latin with notes and vocabulary](https://dcc.dickinson.edu/tacitus-agricola/30), [English translation](https://moderntranslationproject.com/tacitus/agricola/church-brodribb/agricola/).
- Walter Benjamin, *On the Concept of History*, thesis IX: [English translation by Harry Zohn](https://www.columbia.edu/itc/film/gaines/historiography/Benjamin.pdf). Distinguish Benjamin's text from Klee's painting discussed in it.
- James Baldwin, interview with Kenneth Clark: [archival record](https://okra.stanford.edu/link/document630624-039) and [recording](https://www.youtube.com/watch?v=zhop-eFB0sI). Distinguish recording, broadcast, transcription and archival description; verify dates separately.
- Edward Said, [*Reflections on Exile*](https://granta.com/Reflections-on-Exile/).
- Rob Nixon, [*Slow Violence and the Environmentalism of the Poor*, introduction](https://cpb-us-e1.wpmucdn.com/sites.ucsc.edu/dist/0/196/files/2015/10/Nixon_Slow-Violence_intro.compressed.pdf), especially pp. 18–19.

#### Stage 1 — Read the work

Read the relevant passage or listen to a relevant segment. Identify the creator, title, form, original medium and central argument or concern. Locate evidence for your interpretation. Do not assume that every work addresses exile in the same sense.

#### Stage 2 — Read beyond the work

Investigate the historical and intellectual context, publication circumstances and related works. Distinguish information supplied by the resource from information obtained through additional scholarly research.

#### Stage 3 — Read the resource as a system of description

Examine how the platform describes, enriches and organizes the work. Tacitus's work, for instance, is distinct from a surviving manuscript, its scanned images, an edited Latin text and a translation. Notes and vocabulary are additional editorial contributions, not properties of the original work.

| Layer | What to investigate |
| --- | --- |
| Canonical description | Creator, title, work date, genre, original medium |
| Contextual description | Historical circumstances, intellectual context, related works |
| Representation | Edition, translator, transcription, digitization, language, format |
| Editorial enrichment | Notes, definitions, commentary, linked objects |
| Access and functionality | Search, navigation, download, structured data, access and reuse constraints |
| Analytical description | Researcher-defined themes, rhetorical features and evidence locations |

These layers are our working framework, not a taxonomy proposed by Sperberg-McQueen. Apply his discussion of classification structures to the properties within them: which values are nominal, ordered, hierarchical or overlapping? Which describe a work, a representation, a platform or a passage? Who assigned them?

#### Stage 4 — Compare resources

Record what is actually present, what is absent after inspection, what remains unknown and what is not applicable.

Our common angle is power, place and displacement. What does each work contribute? Which comparisons are supported by the evidence? Which are complicated by differences in genre, language, medium or historical context?

| Resource | Description and enrichment | Enabled operations | Missing or inaccessible information | Contribution to the common inquiry |
| --- | --- | --- | --- | --- |
| Tacitus | | | | |
| Benjamin | | | | |
| Baldwin | | | | |
| Said | | | | |
| Nixon | | | | |

What could a researcher do with one resource that is difficult with another? Would adding a transcript, aligned translation, searchable text, annotations or downloadable metadata enable new questions? What expertise and editorial decisions would those additions require?

</section>

## 3. Metadata and the production of knowledge

Classification schemes are historically and culturally situated. Categories inherited from archives, institutions or scholarly traditions may reflect assumptions that a researcher wishes to examine rather than reproduce. Borges and Foucault offer complementary perspectives on the contingency of systems of ordering.

Return to our comparison: which distinctions were supplied by the platform, which did we introduce, and which were unavailable? A metadata model makes selected properties explicit through fields, values and relationships. It can enable comparisons while obscuring properties it does not represent.

For example, the following dates may all be associated with a literary work:

- Date of composition.
    
- Date of original publication.
    
- Date of a particular edition.
    
- Date of digitization.
    
- Date of acquisition by the researcher.
    

Recording all these properties under a single field named `date` may introduce ambiguity.
Conflating them could produce misleading historical comparisons.

### Read and discuss

Return to Drucker's Chapter 4. How do metadata and markup make relationships explicit? Which assumptions underpin the representations we examined? What becomes difficult to retrieve when a field or relationship is absent?

Automated classification inherits these problems. A system may assign a label consistently without establishing that the category is appropriate for the research question.

## 4. Bibliographic metadata as structured data

Your Zotero collection is itself a structured dataset. Although we initially encountered Zotero as a tool for collecting references and generating bibliographies, we can now examine it as a practical implementation of classification and metadata.

|Zotero component|Function|
|---|---|
|Item type|Classifies a bibliographic resource.|
|Metadata fields|Describe properties such as authorship, title and publication date.|
|Collections|Organize resources into groups.|
|Tags|Associate resources with potentially overlapping categories.|
|Related items|Establish relationships between records.|
|Citation styles|Determine how selected metadata are presented to readers.|

Different item types require different descriptive structures. A book may have a publisher and an edition. A journal article may have a volume, issue and page range. A book chapter may require information about both its author and the editors of the containing volume.

### Activity: From source to bibliographic record

Open Zotero. Import Said's [essay](https://granta.com/Reflections-on-Exile/) using the Connector, and locate Nixon's book through the [publisher's record](https://www.hup.harvard.edu/books/9780674072343) or your library catalogue. Verify the edition against the introduction we examined. If automatic import fails, create the appropriate item manually. Consult the [Zotero tutorial]({{ '/tutorials/writing/zotero/' | relative_url }}).

Compare the item types and fields. Which describe the work and which describe the version accessed? Correct imported metadata using the source records. Generate two citation styles for one item and compare the displayed information. Does the underlying record change? Why is correcting metadata preferable to correcting each formatted reference?

## Break

## 5. Apply classification and markup to your research corpus

Open your private research Codespace. Follow our established [research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}) before editing.

Review `research/corpus/metadata.tsv` and `research/corpus/README.md`. Identify one missing property relevant to your question and one field whose definition could be more precise. Distinguish source descriptions from your analytical labels.

Choose two meaningful classification dimensions and define their units, values, assignment criteria, multiple-label policy and treatment of uncertainty in `research/classification.md`. Test them on up to three available units. Document any revisions to metadata in the corpus README.

### Quick activity: Structure and presentation

HTML makes document structure explicit; CSS controls presentation. Consult the [HTML and CSS reference]({{ '/tutorials/web/html-css/' | relative_url }}) for syntax and examples. Inspect the [Dickinson edition](https://dcc.dickinson.edu/tacitus-agricola/30) using browser developer tools to identify a heading, link, nested element and class.

In your private repository, create a small HTML representation of one or two of your own corpus records in `research/corpus/derived/web/index.html`, with `style.css` beside it. Use the reference's HTML skeleton and replace its illustrative content with your actual title, metadata, source link and, if permitted, an excerpt. Preserve `raw/` unchanged. Use a heading, an article with a unique ID, a shared class and a linked stylesheet. Modify a CSS rule and observe the difference between changing structure and changing presentation.

Preview only the web directory, not the repository root:

```bash
cd research/corpus/derived/web
python3 -m http.server 8000 --bind 127.0.0.1
```

When you are done, stop the server with Ctrl+C. Document the transformation and any relevant observations in the corpus README.

## 6. Develop your public research portfolio

Open your **public portfolio repository**, not the private research repository. Consult the [portfolio design guide]({{ '/tutorials/web/portfolio-design/' | relative_url }}) and [GitHub Pages tutorial]({{ '/tutorials/git/github-pages/' | relative_url }}).

### Establish two pages

Follow the [Building and organizing a multipage website]({{ '/tutorials/web/website-navigation/' | relative_url }}) tutorial to create and connect the pages in your existing website. Use the plain HTML instructions if you followed our Session 1 setup; use the Jekyll alternative only if your website already uses Jekyll.

Develop the existing homepage with a research title, disciplinary context, research question and a concise explanation of the project's purpose. Create a separate Manifesto page containing a public-facing version of your current principles and relevant references. It is provisional and will evolve. Do not publish private commentary, feedback or restricted materials.

Keep the site's existing publishing configuration. If it uses plain HTML, create `manifesto.html` alongside `index.html` and link both pages through a shared navigation menu. If it uses Jekyll, create a Markdown page using the existing layout and navigation conventions; use relative links appropriate to the site's base URL. Do not replace a working theme merely to complete this activity.

### Design and publish

Choose consistent typography, spacing, colors and navigation. Use the HTML/CSS reference to understand or modify the presentation where appropriate. Preview the pages, test links and narrow-screen readability, commit and publish using your existing Pages configuration. Verify the live website. Ask a peer whether they can locate the research question and manifesto.

A future Materials or Evidence page could present selected metadata, annotations and research findings. Discuss what it might contain, but defer building it until we have developed the analytical structures and skills needed to make it useful.

## 7. Before Session 6 — Exercise 3

Complete [Exercise 3 — Classifying and Structuring Research Materials]({{ '/assignments/research-classification/' | relative_url }}). Finish any incomplete work from today's activities. Keep private research documentation and public portfolio content separate. Stop your Codespace when finished.

In Session 6, we will investigate computational patterns in the materials we have selected, described and represented.
