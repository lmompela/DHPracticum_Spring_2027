---
layout: session
title: Session 5 — Classification, Metadata and Structured Representation
permalink: /sessions/05-classification/
central_question: "How do the categories and structures we impose on research materials shape what we can discover and communicate about them?"
prep_id: read-and-discuss
section_level: 3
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

- [HTML and CSS for structured research documents]({{ '/tutorials/web/html-css/' | relative_url }}) — practical reference for today's activities.
    
- Turkel, William J., and Adam Crymble. “[Understanding Web Pages and HTML](https://programminghistorian.org/en/lessons/viewing-html-files).” _Programming Historian_, 2012.
    
- [Zotero]({{ '/tutorials/writing/zotero/' | relative_url }}) — reference management.
    
- [Portfolio examples and design guidance]({{ '/tutorials/web/portfolio-design/' | relative_url }}) — scholarly communication and website organization.
    
- [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) — collaborative research procedures.
    

## 1. Classification as scholarly inquiry

In Session 3, we encountered classification as one of Burdick et al.'s five building blocks of digital scholarship.

In Session 4, we examined how digitization produces representations of research objects. We began constructing preliminary research corpora by selecting, acquiring, inspecting and organizing digital materials.

Classification now allows us to distinguish and relate those objects according to properties relevant to an investigation.

Sperberg-McQueen (2016) discusses classification in terms of grouping objects by shared properties and distinguishing them by relevant differences.

The choice of properties depends on the purpose of the classification.

A collection of novels can be organized by publication date, language, genre, author or narrative perspective. Each arrangement supports different questions; none exhausts the collection's possible meanings.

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
    

Consider a corpus of newspaper articles about migration.

Classifying entire articles by topic is different from classifying individual passages according to their representations of migrants.

The distinction concerns not only the categories we use but also the units to which those categories apply.

### Structures of classification

Sperberg-McQueen examines different ways of organizing categories and determining membership.

|Structure|Illustrative application|
|---|---|
|Nominal|Language: Spanish, German, English, French|
|Ordinal|Explicitly defined levels of institutional formality|
|Hierarchical|Literary works → drama → comedy|
|Multidimensional|Genre, period and narrative perspective recorded independently|
|Prototype-based|Membership assessed through resemblance to typical examples|

An ordinal classification establishes an order, but not necessarily equal distances between categories.

A hierarchy expresses relationships between broader and narrower categories.

Independent dimensions allow the same object to be described according to several properties.

A classification scheme may also require exclusive membership or permit multiple labels. These are methodological decisions, not universal properties of classification.

### Activity: Classifying an ambiguous research object

**Research material**

Consider the following fictional document:

A newspaper published in 1895 contains a satirical dialogue between two fictional characters discussing emigration. One character presents departure as an opportunity, while the other questions whether leaving one's homeland can ever lead to a better life.

The dialogue appears in the newspaper's political commentary section.

**Step 1 — Establish an initial classification**

Consider the following possible categories:

- Journalism
    
- Fiction
    
- Satire
    
- Political discourse
    
- Migration narrative
    

If you were required to select only one category, which would you choose?

Explain the criteria underlying your decision.

**Step 2 — Reconsider the structure of the classification**

Do these categories describe the same properties of the document?

Consider whether some refer to its publication context, others to its literary form, its communicative purpose or its thematic content.

Propose a classification that distinguishes these dimensions.

|Dimension|Possible value or values|Assignment criteria|
|---|---|---|
|Publication context|||
|Literary or discursive form|||
|Communicative purpose|||
|Thematic content|||

**Step 3 — Connect classification to research objectives**

Imagine that three researchers investigate this document:

- A literary scholar studying representations of exile.
    
- A historian examining political debates about emigration.
    
- A cultural studies researcher investigating satire in the press.
    

Would they necessarily require the same classification scheme?

What comparisons would each scheme make possible?

### Discussion

Does introducing additional dimensions necessarily improve a classification?

When might a simpler classification be preferable?

How should we document a case for which the available evidence does not support a clear decision?

## 3. Classification and the production of knowledge

Classification schemes are historically and culturally situated.

Categories inherited from archives, institutions or scholarly traditions may reflect assumptions that a researcher wishes to examine rather than reproduce.

The optional readings by Borges and Foucault offer complementary perspectives on the contingency of systems of ordering. An unfamiliar system of categories can make familiar classifications appear less self-evident.

Consider a collection of multilingual literary works.

Classifying each work according to a single language facilitates comparisons between linguistic traditions. However, it may obscure multilingual passages, translation practices or interactions between languages.

An alternative scheme could record the primary language of a work while identifying additional languages at the passage level.

This is not simply a more detailed version of the first scheme. It changes the units and questions available to the researcher.

### Explore your research materials

Return to one of the digital collections or DH projects you examined in previous sessions.

Investigate its existing categories, filters or organizational structures.

- Who appears to have established these categories?
    
- Are they categories used by the people represented, by the institution responsible for the collection, or by researchers?
    
- What distinctions do they make visible?
    
- What distinctions might they obscure?
    

Consider whether your own research would reproduce these categories or introduce alternative ones.

### Connection to AI and NLP

Automated classification does not eliminate these methodological decisions.

A system that classifies documents by topic, sentiment or genre assigns labels from a particular inventory.

Before interpreting its output, we must understand what those labels represent, whether they are appropriate for the research question and how ambiguous cases are handled.

The ability of a system to assign a label does not establish the scholarly validity of that label.

We will return to these questions when examining computational classification and evaluating NLP outputs.

## 4. Metadata: describing research objects

Classification assigns objects to categories. Metadata describes objects through explicitly selected properties.

These activities overlap: a genre field both describes and classifies a document.

Drucker's discussion of metadata, markup and data description provides a framework for examining how these representational decisions shape digital scholarship.

A metadata model specifies the fields used to describe objects, the meanings of those fields, the values they may contain and the relationships between records.

For example, the following dates may all be associated with a literary work:

- Date of composition.
    
- Date of original publication.
    
- Date of a particular edition.
    
- Date of digitization.
    
- Date of acquisition by the researcher.
    

Recording all these properties under a single field named `date` may introduce ambiguity.

Conflating them could produce misleading historical comparisons.

### From research objects to structured records

Return to our fictional newspaper document.

A preliminary description might include the following fields:

|Field|Value|
|---|---|
|`document_id`|DOC001|
|`publication_year`|1895|
|`publication_medium`|Newspaper|
|`literary_form`|Fictional dialogue|
|`communicative_purpose`|Political satire|
|`theme`|Migration|
|`creator`|Unknown|
|`rights`|Unknown|

This record makes certain properties explicit while leaving others unrepresented.

Notice that `Unknown` does not mean that the document has no creator. It means that the creator has not been identified.

Similarly, unknown rights information does not establish permission to reuse a document.

### Read and discuss

Return to Drucker's Chapter 4.

- How do metadata and markup contribute to the description of research materials?
    
- Identify an example from the reading and explain the assumptions behind its representation.
    
- What information might become difficult to recover if a metadata model does not provide an appropriate field for it?
    

### Activity: Examining your preliminary corpus metadata

Open the `research/corpus/metadata.tsv` file you created following Session 4.

Examine the fields and values associated with your preliminary research materials.

Identify:

- A field that describes a property of the original material.
    
- A field that describes its digital representation.
    
- A field that documents provenance or acquisition.
    
- A field that could support comparisons between documents.
    
- A property that your current metadata does not adequately represent.
    

Consider whether some fields need more precise names or definitions.

For example, should `date` become `publication_year`, `creation_date` or `edition_date`?

Document meaningful changes to your metadata model in `research/corpus/README.md`.

Your metadata structure is provisional and may evolve as your investigation develops.

## 5. Bibliographic metadata as structured data

Your Zotero collection is itself a structured dataset.

Although we initially encountered Zotero as a tool for collecting references and generating bibliographies, we can now examine it as a practical implementation of classification and metadata.

|Zotero component|Function|
|---|---|
|Item type|Classifies a bibliographic resource.|
|Metadata fields|Describe properties such as authorship, title and publication date.|
|Collections|Organize resources into groups.|
|Tags|Associate resources with potentially overlapping categories.|
|Related items|Establish relationships between records.|
|Citation styles|Determine how selected metadata are presented to readers.|

Different item types require different descriptive structures.

A book may have a publisher and an edition. A journal article may have a volume, issue and page range. A book chapter may require information about both its author and the editors of the containing volume.

### Activity: From bibliographic record to formatted reference

Open your Zotero research collection on your personal computer.

Select two references of different item types, such as a book and a journal article.

**Step 1 — Examine the underlying metadata**

Compare the fields associated with the two records.

Which fields do they share? Which are specific to their item types?

Verify the information against the original publications and correct any inaccuracies.

**Step 2 — Compare different representations**

Select one reference and use Zotero's **Create Bibliography from Item** function.

Generate a formatted reference using two different citation styles, such as APA and MLA or Chicago.

Select **Copy to Clipboard** and paste the two versions into a temporary document for comparison.

What changes between the two representations?

Consider author names, publication dates, punctuation, ordering and the information selected for display.

**Step 3 — Organize your scholarly resources**

Consider how collections and tags could help you navigate your developing bibliography.

For example, a publication might simultaneously be relevant to:

- Your disciplinary research question.
    
- Corpus construction.
    
- Computational methodology.
    
- Research ethics.
    

Unlike an exclusive classification, Zotero tags allow a reference to be associated with several categories.

Experiment with a small number of meaningful tags if they support your research practices.

### Discussion

Does changing the citation style change the underlying bibliographic record?

What happens when a reference is assigned the wrong item type?

Why is correcting the underlying metadata preferable to manually correcting each formatted citation?

The distinction between stored information and its presentation will become particularly important when we examine HTML and CSS.

## Break

## 6. From classification to markup

Markup makes selected structures and relationships within a document explicit.

In Session 4, we encountered a simplified example of structured dramatic dialogue. By explicitly identifying speakers, markup made certain relationships available for computational investigation.

Today, we will examine HTML as a language for representing the structure of web documents.

HTML describes elements and their relationships. CSS determines how those elements are presented.

A heading, paragraph or quotation is not merely a visual arrangement. Its markup can communicate its role to browsers, assistive technologies and computational tools.

### Inspect an existing web document

Open a DH project or digital collection that you have previously examined.

Use your browser's **View Page Source** or **Inspect** function.

Locate examples of:

- A heading.
    
- A paragraph.
    
- A link.
    
- An element with a class or ID.
    
- An element contained within another element.
    

The original page source and the live Document Object Model (DOM) may differ, particularly when a website uses scripts to modify its contents.

For now, focus on identifying how the information displayed to readers is represented structurally.

### Understanding HTML elements

Consider the following simplified representation of our fictional newspaper document:

```
<article id="doc-01" class="document" lang="en">
  <h2>A satirical dialogue on migration</h2>
  <p class="metadata">1895 · Newspaper</p>
  <blockquote>
    Is departure the only promise of a better life?
  </blockquote>
</article>
```

The `article` element groups related information.

The `h2` element identifies a heading, while `blockquote` identifies an extended quotation.

The `id` attribute identifies a particular element within the page. The `class` attribute allows multiple elements to share a common grouping.

The `lang` attribute identifies the language of the content.

Elements contained within other elements form a hierarchical structure. This structure allows computational tools to identify and retrieve particular kinds of information.

HTML is not a complete scholarly encoding system. Other markup languages, such as TEI, support more specialized distinctions relevant to textual scholarship.

## 7. Guided activity: Representing research materials in HTML

Open the Codespace associated with your private research repository.

Check the state of your repository and retrieve instructor contributions using our established [research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}).

Consult the [HTML and CSS tutorial]({{ '/tutorials/web/html-css/' | relative_url }}) throughout this activity.

### Stage 1 — Establish the workspace

From the root of your repository, create the directory for today's exercise.

```
mkdir -p exercises/03
cd exercises/03
touch index.html style.css README.md
```

Locate the three files in the Explorer.

We will use `index.html` to represent our research materials, `style.css` to control their presentation and `README.md` to document our observations.

### Stage 2 — Create a structured document

Open `index.html` and enter the following content.

The documents and quotations in this example are fictional.

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Representations of migration</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main>
    <h1>Representations of migration</h1>

    <p>A collection of fictional research examples.</p>

    <article id="doc-01" class="document satire">
      <h2>A satirical dialogue</h2>

      <p class="metadata">
        1895 · Newspaper · Political satire
      </p>

      <blockquote>
        Is departure the only promise of a better life?
      </blockquote>
    </article>

    <article id="doc-02" class="document correspondence">
      <h2>A letter from exile</h2>

      <p class="metadata">
        1902 · Personal correspondence
      </p>

      <blockquote lang="es">
        Volver a casa parecía imposible.
      </blockquote>
    </article>
  </main>
</body>
</html>
```

Examine the relationships between the elements.

Which properties of the research documents are represented through their textual contents? Which are represented through HTML attributes?

Why do both records share the class `document` but have different IDs?

What additional distinctions could be represented through classes or other attributes?

### Stage 3 — Preview the document

Save the file.

From the terminal, while located inside `exercises/03`, start a simple web server:

```
python3 -m http.server 8000 --bind 127.0.0.1
```

This uses Python's built-in HTTP server to make the files in the current directory available for browser preview.

Open the **Ports** panel in Codespaces.

Locate port `8000`, ensure that its visibility is **Private**, and open its forwarded address in your browser.

If the preview does not load, consult the instructor before changing the server configuration or port visibility.

Compare the HTML source in the editor with the rendered page in the browser.

What information is visible to readers? What information remains part of the underlying document structure?

Do not make the forwarded port public.

When you have finished previewing the page, stop the server using `Ctrl+C` in the terminal.

### Stage 4 — Extend the representation

Add a third fictional research document.

Use a unique ID, an appropriate heading, descriptive metadata and a quotation or excerpt.

Include a list describing the collection and a meaningful link to a relevant digital resource.

Consider how the classification decisions we discussed earlier could influence the organization of these records.

## 8. Structure, presentation and interpretation

HTML provides the structure of a web document. CSS allows us to determine how that structure is presented.

Consider the difference between the following operations:

- Identifying a passage as a heading.
    
- Making a passage appear larger than the surrounding text.
    

The first establishes a structural relationship. The second establishes a visual property.

Although the results may appear similar to a reader, they are not necessarily equivalent to a computational tool or an assistive technology.

### Stage 5 — Create a stylesheet

Open `style.css` and add the following rules:

```
body {
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  max-width: 50rem;
  margin: 2rem auto;
  padding: 0 1rem;
  color: #222;
  background: #fff;
}

.document {
  border: 1px solid #777;
  padding: 1rem;
  margin-bottom: 1rem;
}

.metadata {
  color: #555;
}

#doc-01 {
  border-left: 4px solid #345b78;
}
```

Save the stylesheet and refresh the browser preview.

If you stopped the web server, restart it using the command introduced earlier.

Observe how the appearance of the page changes while its textual contents remain the same.

### Understanding selectors

CSS selectors identify the elements to which particular rules apply.

|Selector|Elements selected|
|---|---|
|`article`|All article elements|
|`.document`|All elements belonging to the document class|
|`.satire`|All elements belonging to the satire class|
|`.metadata`|All elements belonging to the metadata class|
|`#doc-01`|The element with the ID doc-01|

Notice how some of our earlier classification decisions can now be used to select particular elements for presentation.

However, an HTML class is a technical grouping mechanism. Its presence does not establish that the corresponding scholarly classification is valid.

### Stage 6 — Experiment with presentation

Modify the stylesheet to change:

- A property shared by all article elements.
    
- A property associated with a particular class.
    
- A property associated with one individual document.
    

Before refreshing the page, predict the effect of each modification.

Temporarily disable the stylesheet by commenting out its link in the HTML document:

```
<!-- <link rel="stylesheet" href="style.css"> -->
```

Refresh the page.

What changes? What remains?

Restore the stylesheet link after completing the comparison.

Record your observations in `exercises/03/README.md`.

### Discussion: Design as a scholarly decision

Imagine that we visually emphasize all documents classified as political satire.

What relationships would this make more visible to readers?

What other properties of the collection might receive less attention?

Design decisions can foreground particular interpretations, relationships and comparisons without changing the underlying research materials.

Consider how this applies to digital archives, corpus browsers, scholarly editions and research portfolios.

## 9. Organizing your digital research portfolio

Your digital research portfolio will progressively develop into a scholarly publication.

Its organization should help readers understand your investigation rather than simply display the technologies you have used.

A portfolio organized chronologically might foreground the development of a phenomenon over time.

A portfolio organized thematically might foreground relationships between concepts, cultural practices or representations.

A portfolio organized around research questions might guide readers through different dimensions of an investigation.

### Explore and discuss

Return to a DH project examined in Session 3 or consult the [portfolio examples and design guidance]({{ '/tutorials/web/portfolio-design/' | relative_url }}).

Consider:

- How does the organization of the website guide its readers?
    
- What relationships does its navigation make visible?
    
- How does it connect research materials to scholarly interpretation?
    
- What comparisons are difficult to make?
    
- How could an alternative organization change the reader's experience?
    

Accessible headings, meaningful links, readable contrast and text alternatives for informative images are important components of scholarly communication.

### Apply these principles to your portfolio

Consider the sections that might eventually be necessary to communicate your research.

These could include:

- Research question and disciplinary context.
    
- Research materials and methodology.
    
- Analytical findings and supporting evidence.
    
- Research manifesto.
    
- Research bibliography.
    

Your bibliography will present the scholarly references collected throughout the semester. An annotated bibliography is not required.

Your portfolio does not need to follow a predetermined structure. Its organization should respond to the nature of your investigation and the needs of its readers.

At this stage, you do not need to rebuild your public website or select a final design.

## 10. Before Session 6 — Exercise 3

Complete [Exercise 3 — Classifying and Structuring Research Materials]({{ '/assignments/research-classification/' | relative_url }}).

Apply the principles of classification, metadata and structured representation to your preliminary research corpus.

Reconsider your research proposal and manifesto if these activities reveal methodological questions or limitations that warrant revision.

Record your work through Git, push the intended files to your private research repository and verify the submission on GitHub.

Stop any running preview servers and stop your Codespace when you have finished working.

In Session 6, we will investigate how computational procedures allow us to examine patterns across the research materials we have selected, organized and represented.