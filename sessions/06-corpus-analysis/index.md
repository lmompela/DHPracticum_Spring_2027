---
layout: session
title: "Session 6 — Data Modeling and Corpus Analysis"
permalink: /sessions/06-corpus-analysis/
central_question: "How do corpus design and data modeling constrain scholarly observations?"
prep_id: read-and-discuss
section_level: 3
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

- Follow [Python environments and packages]({{ '/tutorials/python/environments/' | relative_url }}) to prepare your existing research Codespace.
    
- Download and install [AntConc](https://www.laurenceanthony.net/software/antconc/) on your personal computer.
    

You do not need to install Python locally or create a new Codespace.

### Accompanying resources

- [Jupyter notebooks for computational research]({{ '/tutorials/python/jupyter/' | relative_url }}).
    
- [Guided corpus analysis notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}).
    
- [Corpus exploration with AntConc]({{ '/tutorials/nlp/antconc/' | relative_url }}).
    
- Froehlich, Heather. “[Corpus Analysis with AntConc](https://programminghistorian.org/en/lessons/corpus-analysis-with-antconc).” _The Programming Historian_, 2015. Interface details may differ in newer releases.
    

## 1. Corpus design as research design

In Session 3, we began formulating research questions and identifying potential research materials.

In Session 4, we examined the digital representations of those materials and established preliminary research corpora.

In Session 5, we introduced classification and metadata as means of describing research objects and making relationships between them explicit.

Today, we examine how these decisions influence the observations we can produce through computational analysis.

A corpus is not simply a collection of texts. It is a selection of materials whose composition determines what comparisons and claims are possible.

A collection of novels may support an investigation of literary representations of migration without being representative of an entire language or cultural community.

Representativeness is always relative to a defined population or research objective.

### Read and discuss

Return to Weisser's discussion of corpus design.

- How does Weisser relate the composition of a corpus to its analytical objectives?
    
- What is the relationship between sampling and representativeness?
    
- How might the design of a corpus differ according to the phenomenon under investigation?
    

Identify a decision discussed in the reading that applies to your own research project.

### Activity: Evaluating a corpus comparison

**Research situation**

A researcher wishes to investigate differences in representations of migration across languages.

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

A balanced corpus does not necessarily reproduce the proportions of a broader population.

A deliberately balanced selection of materials may support a particular comparison, while a representative sample may serve a different analytical objective.

Corpus design must therefore be evaluated in relation to the research question rather than according to a universal model of an ideal corpus.

## 2. Modeling texts as data

Recall Drucker's discussion of data modeling and our previous investigations of digitization, classification and metadata.

Modeling makes selected properties of research materials explicit.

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

These units are not interchangeable.

A research question about narrative perspective might require identifying pronouns, speakers or passages. A question about historical spelling might require preserving distinctions between character sequences that another investigation would normalize.

### Read and discuss

Return to Drucker's Chapter 2.

- What role does modeling play in the construction of research data?
    
- How do the properties represented in a data model influence subsequent uses of those data?
    
- Which aspects of your own research materials would be difficult to investigate if they were not explicitly represented?
    

### Reflection

What information disappears when a novel is represented as a frequency table?

Why might we want to retain document identifiers even when we combine observations across an entire corpus?

## 3. Introducing Python and Jupyter notebooks

Until now, we have interacted with our computational environment primarily through the Codespaces editor, Git and Bash.

We will now use Python to define and execute analytical procedures.

Python is a programming language that allows us to represent information, perform operations and combine those operations into reusable procedures.

Jupyter notebooks provide an environment in which we can combine executable code, computational outputs and written explanations.

A research notebook can therefore document both what we did and why we did it.

### Fundamental concepts

|Concept|Function|
|---|---|
|Variable|Associates a name with a value.|
|String|Represents textual information.|
|List|Stores an ordered collection of values.|
|Dictionary|Associates keys with values.|
|Function|Performs an operation, potentially using supplied arguments.|
|Library|Provides reusable computational functionality.|
|Kernel|Executes notebook code and maintains its computational state.|

You are not expected to memorize Python syntax or independently implement all the procedures introduced today.

Our objective is to understand what the procedures do, identify the decisions they implement and learn how to modify their parameters.

### Establish the notebook workspace

Open the Codespace associated with your private research repository.

Check the state of your repository and retrieve instructor contributions using our established [research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}).

From the repository root, create a directory for today's exercise:

```
mkdir -p exercises/04
```

Download the [guided corpus analysis notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}) and upload it into `exercises/04/` using the Codespaces Explorer.

Open the notebook.

Using the [Jupyter notebooks for computational research tutorial]({{ '/tutorials/python/jupyter/' | relative_url }}), we will familiarize ourselves with the notebook interface, select our Python environment and examine the relationship between code, documentation, execution and computational outputs.

Run the introductory cells of the corpus analysis notebook.

Observe how Python represents textual information and how the notebook allows us to execute individual operations and examine their results.

We will progressively develop our understanding of Python through the analytical procedures introduced in the following sections.

### Introducing our computational tools

We will use two Python libraries throughout today's investigation:

- **NLTK:** provides reusable operations for corpus analysis, including frequency distributions and n-grams.
    
- **spaCy:** provides language-specific tokenization and, with appropriate trained pipelines, additional linguistic annotations.
    

Today we will primarily use spaCy's tokenizers. Trained linguistic annotation models are not required.

## Break

## 4. From text to tokens

A computational procedure initially encounters textual information as a sequence of characters.

Tokenization identifies units within that sequence.

Consider the following sentence:

```
She returned home, but home no longer felt like home.
```

A simple procedure might divide the sentence at spaces.

However, this would associate punctuation with some words but not others.

For example, `home,` and `home.` would differ from `home`.

A language-specific tokenizer may separate punctuation from surrounding words, producing a different representation.

### Activity: Predicting tokenization

Before executing the tokenization section of the notebook, consider the following examples.

|Language|Expression|
|---|---|
|English|Don't return.|
|Spanish|¡Dímelo!|
|German|E-Mail|
|French|L'histoire|

How would a procedure based on whitespace divide these expressions?

How might a language-specific tokenizer represent them differently?

Which units would be appropriate for an investigation of vocabulary, grammatical structure or stylistic variation?

Run the corresponding notebook cells and compare your predictions with the results.

A tokenizer implements particular conventions. Its outputs are not automatically the only linguistically meaningful representation of a text.

For example, a tokenizer does not necessarily decompose German compounds into their constituent words or separate all grammatical elements attached to a Spanish verb.

## 5. Normalization and preprocessing

After identifying tokens, researchers may transform their representations.

Possible operations include:

|Operation|Potential purpose|Possible consequence|
|---|---|---|
|Lowercasing|Combine forms differing in capitalization|May obscure meaningful capitalization distinctions.|
|Unicode normalization|Standardize equivalent character representations|Facilitates consistent computational comparison.|
|Punctuation filtering|Focus on selected lexical units|May remove stylistic or structural information.|
|Stopword removal|Exclude selected frequent words|May obscure pronouns, negation or grammatical patterns.|
|Lemmatization|Group inflected forms under a common lemma|May eliminate variation relevant to the investigation.|

These operations address different problems.

Unicode normalization is not equivalent to removing accents. Lowercasing is not equivalent to lemmatization.

There is no universally appropriate preprocessing pipeline.

### Guided investigation

Return to the notebook and examine the normalization settings.

Compare the representations obtained with and without lowercasing.

Identify which tokens are retained for frequency analysis and which are excluded.

Consider whether these decisions would be appropriate for an investigation of:

- Narrative voice.
    
- Historical spelling.
    
- Representations of identity.
    
- Grammatical variation.
    

Our analytical procedures must respond to the research question, rather than determine the question simply because particular operations are available.

## 6. Frequencies and comparisons

A token is an individual occurrence. A type is a distinct token form within a particular representation.

Consider:

```
home city home
```

This representation contains three tokens and two types.

The frequency of `home` is two.

### Absolute and normalized frequencies

Absolute frequency counts occurrences.

However, comparing absolute frequencies across collections of different sizes may produce misleading observations.

Consider two corpora:

|Corpus|Occurrences of home|Eligible tokens|Occurrences per 1,000 tokens|
|---|---|---|---|
|A|30|10,000|3|
|B|40|20,000|2|

Corpus B contains more occurrences of the word, but Corpus A has a higher normalized frequency.

We calculate the normalized frequency as:

```
Occurrences / Total eligible tokens × 1,000
```

The denominator must be calculated using consistent tokenization and filtering conventions.

Normalization facilitates comparison across different corpus sizes. It does not resolve differences in genre, sampling, historical period or digitization quality.

### Guided investigation

Run the frequency analysis section of the notebook.

Examine:

- The total number of eligible tokens.
    
- The number of distinct types.
    
- The most frequent forms.
    
- The absolute frequency of the selected search term.
    
- Its normalized frequency in each document.
    

Change the search term and repeat the analysis.

Can you identify a case in which two documents contain the same absolute frequency but different normalized frequencies?

### Discussion

Does a higher normalized frequency establish greater thematic or cultural importance?

A frequent word may also be concentrated in a single document rather than distributed throughout a corpus.

What additional observations would help us evaluate these possibilities?

## 7. Context and recurrent textual patterns

Frequencies provide information about the distribution of textual units.

They do not necessarily explain how those units are used.

### Concordances and KWIC

A concordance retrieves occurrences of a search expression together with their surrounding contexts.

KWIC, or _key word in context_, aligns occurrences so that their surrounding contexts can be compared.

For example:

```
        She returned | home | after many years.
     She remembered | home | through familiar songs.
          He called | home | every Sunday.
```

Although the same word occurs in each example, its contextual functions differ.

A concordance facilitates comparison, but a short context window may omit information essential to interpretation, such as speaker identity, irony or narrative development.

### Guided investigation

Run the KWIC section of the notebook.

Examine the occurrences of your selected search term.

Change the size of the context window and compare the results.

Identify one contextual distinction that would not be apparent from frequency alone.

Return to the complete source passage when the concordance window does not provide sufficient evidence.

### N-grams

An n-gram is a contiguous sequence of n units.

For example:

```
the old city
```

contains the bigrams:

```
the old
old city
```

and the trigram:

```
the old city
```

N-grams allow us to investigate recurrent textual sequences.

However, preprocessing decisions can influence which sequences are identified.

Consider:

```
home. The city
```

Removing punctuation before generating n-grams could create the sequence `home the`, even though a sentence boundary separates the words.

Similarly, combining documents before generating sequences could create an artificial relationship between the final word of one document and the first word of another.

Run the n-gram section of the notebook.

Compare bigrams and trigrams.

What kinds of patterns become visible? Which relationships remain inaccessible through contiguous sequences alone?

### Further exploration: Co-occurrence and collocation

Words may recur together without appearing consecutively.

We can investigate their co-occurrence within a specified context window.

However, raw co-occurrence frequency is not equivalent to statistical association strength. Very frequent words may occur near many other words simply because they are frequent.

Likewise, a keyword in corpus linguistics is not simply a frequent word. Keyness generally involves comparison with a reference distribution.

The notebook contains an optional introduction to raw window-based co-occurrence. We will develop these concepts further in subsequent sessions.

## 8. Comparing computational tools: AntConc

We have used a notebook to make our analytical procedures explicit.

We will now examine how similar observations can be produced through a dedicated graphical corpus-analysis environment.

AntConc provides an interface for exploring word frequencies, concordances, n-grams and other textual patterns.

Unlike Python and Jupyter, AntConc will run on your personal computer rather than inside Codespaces.

### Guided comparison

Use the notebook's export section to generate the fictional sample texts.

Download the generated files from Codespaces to your personal computer.

Open the same sample files in AntConc.

Consult [Corpus exploration with AntConc]({{ '/tutorials/nlp/antconc/' | relative_url }}) as necessary.

Compare:

- A frequency observation.
    
- Several concordance lines.
    
- An n-gram observation, where time permits.
    

Record the relevant analytical settings, including the search term, case sensitivity, token definition and context window.

### Discussion

What should we investigate if the two tools produce different results?

Consider:

- Whether they are analyzing identical input files.
    
- Whether capitalization is treated consistently.
    
- How token boundaries are identified.
    
- Whether punctuation is included.
    
- Whether the search expression is interpreted literally.
    
- How document boundaries are handled.
    

Different results do not necessarily indicate that one tool is incorrect.

They may reflect different definitions of the units and operations involved.

A graphical interface does not eliminate methodological decisions. A notebook does not guarantee that those decisions are appropriate.

## 9. From computational observations to scholarly claims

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

## 10. Before Session 7 — Exercise 4

Complete [Exercise 4 — From Corpus Design to Textual Observations]({{ '/assignments/research-corpus-analysis/' | relative_url }}).

Preserve the notebook used during today's guided investigation.

Create a separate copy in which you apply the procedures to a small sample of your own research materials, or to an appropriate alternative sample if your materials are not yet available.

Document your analytical decisions, observations, contextual evidence and methodological limitations.

Revisit your corpus design, classification scheme, research proposal and manifesto where the results provide meaningful reasons to reconsider earlier decisions.

Record your work through Git, push the intended files to your private research repository and verify the submission on GitHub.

Stop your Codespace when you have finished working.

Your research paper will ultimately develop a scholarly argument. Your notebooks document the computational procedures through which evidence is produced. Your portfolio communicates selected observations and their significance.

The numerical output is not the argument itself.