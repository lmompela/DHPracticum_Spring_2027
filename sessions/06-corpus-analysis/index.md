---
layout: session
title: "Session 6 — Data Modeling and Corpus Analysis"
permalink: /sessions/06-corpus-analysis/
central_question: "How do corpus design and data modeling constrain scholarly observations?"
prep_id: read-and-discuss
section_level: 2
---
---

## Before class

Complete [Exercise 3 — Classifying and Structuring Research Materials]({{ '/assignments/research-classification/' | relative_url }}).

### Read and discuss

- Weisser, Martin. “Understanding Corpus Design.” _Practical Corpus Linguistics: An Introduction to Corpus-Based Language Analysis_. Wiley, 2016. [Book DOI](https://doi.org/10.1002/9781119180180).
    
- Drucker, Johanna. “Chapter 2: Data Modeling and Use.” _The Digital Humanities Coursebook_. Routledge, 2021.
    

As you read, consider the corpus you have begun constructing. What kinds of observations could its composition support? What kinds of claims would require additional or differently organized materials?

### Optional reading

Jannidis, Fotis, and Julia Flanders. “Data Modeling in a Digital Humanities Context: An Introduction.” _The Shape of Data in Digital Humanities_, 2018, pp. 3–25. [Book DOI](https://doi.org/10.4324/9781315552941).

### Prepare your computational environment

- Consult [Python environments and packages]({{ '/tutorials/python/environments/' | relative_url }}) to create and activate `.venv` at the root of your existing research repository.
- Install and verify `nltk`, `spacy` and `ipykernel` using `python -m pip install nltk spacy ipykernel` and `python -c "import nltk, spacy, ipykernel"`.
- Exclude `.venv/`, `__pycache__/`, `*.pyc` and `.ipynb_checkpoints/` through `.gitignore`; record Python and package versions in `README.md` and `requirements.txt` (review existing requirements before replacing them). Commit and push the configuration files, not the environment.
    
- Download and install [AntConc](https://www.laurenceanthony.net/software/antconc/) on your personal computer.
    
You do not need to install Python locally or create a new Codespace.

### Accompanying resources

- [Jupyter notebooks for computational research]({{ '/tutorials/python/jupyter/' | relative_url }}).
    
- [Guided corpus analysis notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}).

    
- [Corpus exploration with AntConc]({{ '/tutorials/nlp/antconc/' | relative_url }}).
    
- Froehlich, Heather. “[Corpus Analysis with AntConc](https://programminghistorian.org/en/lessons/corpus-analysis-with-antconc).” _The Programming Historian_, 2015. Interface details may differ in newer releases.
    

## 1. Corpus design as research design

In Session 3, we began formulating research questions and identifying potential research materials. In Session 4, we examined the digital representations of those materials and established preliminary research corpora. In Session 5, we introduced classification and metadata as means of describing research objects and making relationships between them explicit.

Today, we examine how these decisions influence the observations we can produce through computational analysis. A corpus is a selection of materials whose composition determines what comparisons and claims are possible. A collection of novels may support an investigation of literary representations of migration without being representative of an entire language or cultural community. Representativeness is always relative to a defined population or research objective.

### Read and discuss

Return to Weisser's discussion of corpus design.

- How does Weisser relate the composition of a corpus to its analytical objectives?
    
- What is the relationship between sampling and representativeness?
    
- How might the design of a corpus differ according to the phenomenon under investigation?
    

Identify a decision discussed in the reading that applies to your own research project.

### Activity: Evaluating a corpus comparison

**Research situation**

This is a hypothetical methodological scenario, not a report of empirical findings. A researcher wishes to investigate differences in representations of migration across languages.

The researcher constructs the following corpus:

|Subcorpus|Materials|Period|Language|
|---|---|---|---|
|A|Literary novels|Nineteenth century|German|
|B|Newspaper articles|Twenty-first century|Spanish|

A computational analysis reveals substantial differences in the vocabulary associated with migration.

**Investigation**

What could explain these differences?

Consider the relationship between language, historical period, genre, authorship, publication context and the composition of the corpus.

Can the differences be attributed specifically to language?

How might the researcher redesign the corpus to investigate linguistic differences more directly?

Alternatively, how might the researcher reformulate the research question to make the existing comparison meaningful?

### Discussion

A balanced corpus does not necessarily reproduce the proportions of a broader population. A deliberately balanced selection of materials may support a particular comparison, while a representative sample may serve a different analytical objective. Corpus design must therefore be evaluated in relation to the research question rather than according to a universal model of an ideal corpus.

## 2. Modeling texts as data

Recall Drucker's discussion of data modeling and our previous investigations of digitization, classification and metadata. Modeling makes selected properties of research materials explicit.
A literary work can be represented as a digital document, a sequence of characters, a collection of words, a set of passages or a structured record containing descriptive information.

Each representation makes particular operations possible.

|Analytical unit|Example|Possible observation|
|---|---|---|
|Document|Novel or newspaper article|Distribution across sources|
|Character|é, ß, ñ|Orthographic patterns|
|Token|Individual occurrence of a word or punctuation unit|Frequency|
|Type|Distinct token form|Vocabulary distribution|
|Lemma|Dictionary-like form|Patterns across inflected forms|
|Sequence|Consecutive tokens|Recurrent expressions|
|Context|Surrounding passage|Meaning and discourse function|
|Metadata record|Genre, date, author|Comparisons between groups of documents|

A research question about narrative perspective might require identifying pronouns, speakers or passages. A question about historical spelling might require preserving distinctions between character sequences that another investigation would normalize.

### Read and discuss

Return to Drucker's Chapter 2.

- What role does modeling play in the construction of research data?
    
- How do the properties represented in a data model influence subsequent uses of those data?
    
- Which aspects of your own research materials would be difficult to investigate if they were not explicitly represented?
    

### Reflection

What information disappears when a novel is represented as a frequency table?

Why might we want to retain document identifiers even when we combine observations across an entire corpus?

## 3. Establishing the notebook workspace

A notebook combines written explanations, executable procedures and their outputs. Today the notebook itself will serve as our lesson on computational corpus analysis.

### Acquire the classroom materials

Select one language. Download the Plain Text UTF-8 version of both works directly from Project Gutenberg. Save each with the filename indicated below. These are classroom comparison materials, not a representative corpus.

| Language | First work | Second work |
| --- | --- | --- |
| en | [Robinson Crusoe](https://www.gutenberg.org/ebooks/70841) (`pg70841.txt`) | [A Tale of Two Cities](https://www.gutenberg.org/ebooks/98) (`pg98.txt`) |
| es | [Doña Perfecta](https://www.gutenberg.org/ebooks/15725) (`pg15725.txt`) | [La barraca](https://www.gutenberg.org/ebooks/14944) (`pg14944.txt`) |
| de | [Hermann und Dorothea](https://www.gutenberg.org/ebooks/2312) (`pg2312.txt`) | [Deutschland. Ein Wintermärchen](https://www.gutenberg.org/ebooks/6079) (`pg6079.txt`) |
| fr | [Germinal](https://www.gutenberg.org/ebooks/5711) (`pg5711.txt`) | [Les Misérables, I: Fantine](https://www.gutenberg.org/ebooks/17489) (`pg17489.txt`) |

Open your existing research Codespace and retrieve instructor contributions using the [research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}). From the repository root, create the following directory (replace `en` with your selected language):

```bash
mkdir -p exercises/04/raw/en
```

Upload the two downloaded files to that language directory using the Explorer. Preserve their original contents. The notebook will prepare separate analytical derivatives. Check the edition and reuse conditions on the source pages.

Download the [classroom corpus analysis notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}) and upload it to `exercises/04/corpus-analysis.ipynb`. Open it in Codespaces and select the interpreter in `.venv`. Consult the [standalone Jupyter reference]({{ '/tutorials/python/jupyter/' | relative_url }}) for help opening notebooks, selecting kernels or executing cells.

Commit the initial notebook and permitted source files before modifying the notebook. Do not commit restricted materials.

## Break

## 4. Computational corpus analysis

Open the [classroom notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}). We will work through its explanations and executable cells together, from text preparation and tokenization to frequency, concordance and recurrent sequences. Change parameters, rerun dependent cells and record observations in Markdown cells. Co-occurrence is an extension if time permits.

## 5. Comparing computational tools

Continue with the notebook's AntConc section. Download the two prepared derivatives generated in `exercises/04/derived/<language>/` and open those same files in AntConc on your computer. Consult [Corpus exploration with AntConc]({{ '/tutorials/nlp/antconc/' | relative_url }}) as needed. Record the comparison directly in the notebook.

## 6. From computational observations to scholarly claims


Return to the research situation introduced at the beginning of the session.

Suppose we observe that one corpus contains a higher normalized frequency of a word associated with migration.

What have we established?

What have we not established?

A frequency difference is a computational observation.

An interpretation requires connecting that observation to the research question, contextual evidence and relevant disciplinary scholarship.

Consider the following distinctions:

|Component|Function|
|---|---|
|Research question|Identifies the phenomenon to investigate.|
|Corpus selection|Determines the materials from which evidence is produced.|
|Analytical procedure|Establishes how particular observations are generated.|
|Computational observation|Describes a measurable pattern.|
|Contextual evidence|Helps establish the significance or function of the pattern.|
|Scholarly interpretation|Relates the evidence to a broader disciplinary argument.|

These components must remain connected throughout the research process.

## 7. Before Session 7 — Exercise 4

Complete [Exercise 4 — From Corpus Design to Textual Observations]({{ '/assignments/research-corpus-analysis/' | relative_url }}). Commit the completed classroom notebook before adapting it to your own research materials. Git history preserves the earlier investigation. Save, inspect and push your work, then stop your Codespace.
