---
layout: session
title: "Session 1 — Digital Humanities, Language and Computation"
permalink: /sessions/01-introduction/
central_question: "How can computational approaches contribute to humanistic knowledge?"
prep_id: preparation-and-accompanying-resources
---

## Preparation and accompanying resources

Before class:

- Read the [Manifesto for the Digital Humanities](https://oep.hypotheses.org/78) ([English PDF](https://tcp.hypotheses.org/files/2010/07/Pages-de-Aff_Dh40x60-EN2BIS.pdf)), focusing on Principles 1–3 and 9–14.
- Read Church and Liberman (2021), [The Future of Computational Linguistics: On Beyond Alchemy](https://doi.org/10.3389/frai.2021.625341): abstract, introduction and selected passages in Sections 1.1 and 1.3. Note one argument you understand and one question. Technical mastery is not expected.
- Create a free [GitHub](https://github.com/) account if you do not have one. Follow the tutorials below to do so.
- Complete the entry survey.
- Bring a preliminary disciplinary interest. No programming prior knowledge is required.

Reference tutorials (consult as needed during class):

- [Creating your first GitHub repository]({{ '/tutorials/git/creating-a-repository/' | relative_url }})
- [Understanding Git and version control]({{ '/tutorials/git/introduction-git-github/' | relative_url }})
- [Creating your first GitHub Pages website]({{ '/tutorials/git/github-pages/' | relative_url }})

## Opening: What do we investigate as humanities researchers?

Introduce yourself, your disciplinary field, the materials you typically study and one question that interests you. What counts as evidence in your field? How do you move from evidence to a scholarly claim? Which parts of your existing research practice already involve digital technologies?

This semester we will develop an original investigation pertaining to your own research interests. The research paper develops the argument; the research repository records the materials, methods and decisions that support it; the digital portfolio communicates selected evidence and findings. These are complementary outputs and will represent parts of your final evaluation. We will develop them progressively throughout the semester.

## 1. Digital Humanities as a mode of knowledge production

The humanities investigate human experiences, practices, representations and cultural production. Digital Humanities (DH) encompasses both computational approaches to these investigations and critical inquiry into how digital technologies transform the production, organization and circulation of knowledge.

### Read and discuss

Return to the DH Manifesto, particularly Principles 1–3 and 9–14.

**Comprehension**

- Why do the authors characterize DH as a transdiscipline? What do they mean by rejecting a *tabula rasa*?
- What commitments do they establish concerning access, education, methodological diversity and infrastructure?

**Critical reflection**

- Does using a digital tool necessarily change how knowledge is produced?
- Why might digital research require collaboration between different forms of expertise?

### Activity: What makes research digital?

| Research activity | Question |
|---|---|
| Writing a literary analysis using a word processor | Has the methodology changed? |
| Publishing an archival collection online | What new research possibilities emerge? |
| Examining recurring patterns across 500 novels | What becomes observable at this scale? |
| Investigating recommendation algorithms and cultural consumption | Can technology itself become an object of humanistic inquiry? |

Which activities would you characterize as DH? Justify your answer using the manifesto.

## 2. Language as an object and a medium of inquiry

Language can be the object of research or the medium through which other cultural phenomena are investigated. Consider this fictional passage:

> They called it progress, but for those who had lost their homes, it was another form of exile.

| Perspective                 | Possible research question                                                                                                  |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Linguistics                 | How does the use of personal pronouns establish an us vs. them perspective? How does *but* further establish that contrast? |
| Literary studies            | How does the narrative voice construct competing understandings of progress?                                                |
| Cultural studies            | What ideological assumptions underlie the concept of progress?                                                              |
| History                     | How does the passage relate to historical experiences of displacement?                                                      |
| Computational text analysis | Do associations between progress and displacement recur across a larger collection?                                         |

### Related fields

| Field | Primary orientation |
|---|---|
| Linguistics | Systematic study of language, its structures, meanings, uses and variation |
| Corpus linguistics | Empirical investigation of language through systematically collected instances of language use |
| Computational linguistics | Computational modeling and investigation of linguistic phenomena |
| Natural language processing (NLP) | Computational methods for processing, analyzing and generating human language |
| Digital Humanities | Digital and computational approaches to humanistic inquiry |

These fields overlap; their boundaries are not absolute.

### Read and discuss

Return to Church and Liberman, Section 1, *Better Together*.

**Comprehension:** How has computational linguistics developed in relation to linguistics and computer science? Why do the authors advocate combining different forms of expertise?

**Critical reflection:** Can computational expertise alone provide sufficient grounds for interpreting cultural materials? What expertise would your own discipline contribute?

## 3. From research questions to computational methods

A corpus is a systematically assembled body of language data intended to support particular investigations. Its composition, selection criteria and organization determine what claims it can support.

Corpus linguistics makes recurring patterns observable across texts. NLP provides methods for processing language, which presents challenges because of ambiguity, variation and context.

### Example: Representations of home

A researcher investigating migration literature might examine the frequency of *home*, the words appearing near it, differences across authors and the passages in which it occurs. These observations can inform interpretation but do not independently establish what *home* means in the literature.

| Analytical question                                  | Method                             |
| ---------------------------------------------------- | ---------------------------------- |
| What counts as a word or textual unit?               | Tokenization                       |
| Should *home*, *Home* and *homes* be grouped?        | Lemmatization                      |
| How often does an expression occur?                  | Frequency analysis                 |
| In what contexts does it occur?                      | Concordance analysis               |
| Which words tend to occur together?                  | Collocation and co-occurrence      |
| Which people, places and institutions are mentioned? | Named entity recognition           |
| How similar are texts, or what themes recur?         | Text similarity and topic modeling |

We will investigate these methods progressively; no implementation knowledge is expected today.

### Read and discuss

Connect Church and Liberman's discussion of empirical approaches with the DH Manifesto's commitments concerning research materials and methods (Principles 9–10).

**Comprehension:** What distinguishes a research corpus from an arbitrary collection? What kinds of evidence can corpus methods produce?

**Critical reflection:** Does frequency establish thematic importance? Can a corpus support claims about materials it does not represent?

**Application:** What texts would you include in a corpus investigating migration? How might language, genre, publication date or authorship affect your findings?

## 4. How computational approaches have developed

Computational language research builds on older traditions of concordances, dictionaries, indexes and philological investigation. Roberto Busa's *Index Thomisticus*, initiated in 1949, and the Brown Corpus, developed in the 1960s, illustrate early computer-assisted textual and linguistic research.

Church and Liberman describe changing intellectual orientations rather than a simple progression toward increasingly advanced technologies.

| Orientation | General principle |
|---|---|
| Empirical | Investigate patterns through observation |
| Rationalist and symbolic | Represent knowledge through explicit structures and rules |
| Statistical | Estimate patterns and probabilities from data |
| Connectionist | Learn representations through interconnected computational units |

These orientations overlap: statistical and connectionist methods can also be empirical.

### Read and discuss

Return to the abstract, introduction and Section 1.1 of Church and Liberman.

**Comprehension**

- What intellectual shifts do the authors identify?
- Why do they question the alternation between competing approaches, and what does *Better Together* suggest instead?

**Critical reflection:** Does a new technology make earlier methods obsolete? What should determine the choice of method?

**Optional application:** Compare a geographical dictionary, named entity recognition and generative AI as approaches to identifying places in travel narratives. What would each reveal or miss?

## 5. Computational representation, evidence and interpretation

A computational representation makes selected aspects of a cultural artifact available for analysis. It also transforms or excludes other aspects.

Consider this fictional sentence:

> She returned home, but home no longer felt like home.

| Representation | What it makes observable |
|---|---|
| Ordered sequence of words | Position and repetition |
| Word frequencies | *Home* occurs three times |
| Grammatical categories | The first *home* expresses direction; the second is the subject of *felt*; the third follows *like*. The same spelling can serve different grammatical functions. |
| Close reading | The tension between physical return and emotional belonging |

Frequency alone cannot establish the significance of repetition. Computational exploration and close reading can complement one another: broader patterns direct attention to passages, while contextual interpretation helps evaluate and refine computational findings. Moretti's concept of *distant reading* offers a useful perspective on analytical scale.

### Read and discuss

Return to Church and Liberman, Section 1.3, and Principle 13 of the DH Manifesto.

**Comprehension:** Why does representation matter? How do explicitly designed representations differ from automatically learned ones?

**Critical reflection:** What is lost when a text becomes a frequency table? How might a representation influence the conclusions we draw?

<section class="activity" aria-labelledby="activity-from-output-to-scholarly-claim" markdown="1">

### Activity: From output to scholarly claim {#activity-from-output-to-scholarly-claim}

<div class="activity-task" markdown="1">

#### Your task

Imagine that you are investigating representations of migration and belonging in a collection of novels. You provide an AI system with your corpus and ask it to identify potentially interesting patterns. It returns the statements below.

What would you need to know, investigate or verify before incorporating each of these statements into a scholarly publication?

Consider the following dimensions:

- The composition and representativeness of the corpus.
- The procedures used to identify and count linguistic expressions.
- The meaning of frequency in relation to the size and distribution of the materials.
- The contextual evidence supporting the observations.
- The relationship between the observations and the proposed interpretation.
- The possibility of alternative interpretations.

</div>

<div class="activity-materials" markdown="1">

#### AI-generated statements

1. The word _home_ occurs 450 times.
2. References to _home_ frequently occur alongside expressions of memory.
3. The novels use home to express cultural displacement.

</div>

<div class="activity-record" markdown="1">

#### Record your verification plan

Use the statement numbers above. Leave a cell blank if you have not yet determined what evidence or procedure is needed.

| Statement | Evidence needed | How would you verify it? |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |

</div>

<div class="activity-discussion" markdown="1">

#### Discussion and checkpoint

Would the same verification procedure be appropriate for all three statements? What kinds of disciplinary and methodological expertise would you need to substantiate them?

</div>

</section>

<section class="activity" aria-labelledby="guided-experiment-from-a-research-question-to-a-computational-procedure" markdown="1">

### Guided experiment: From a research question to a computational procedure {#guided-experiment-from-a-research-question-to-a-computational-procedure}

Suppose that we want to investigate how experiences of belonging and displacement are represented in literary texts.

One possible starting point would be to identify occurrences of the word _home_ and examine the contexts in which it appears.

<div class="activity-materials" markdown="1">

#### Fictional extracts

- **A:** She returned home, but home no longer felt like home.
- **B:** He remembered the village, the sea and the house where he grew up.
- **C:** They had left their homes behind. Years later, they still spoke of returning.
- **D:** The letter arrived from her homeland, carrying news of a place she barely remembered.

</div>

<div class="activity-stage" markdown="1">

#### Stage 1 — Establish an initial procedure

Imagine that you are developing a computational procedure to identify passages relevant to your investigation.

Begin by searching for the exact word _home_.

Which passages would your procedure retrieve? Which would it exclude?

</div>

<div class="activity-stage" markdown="1">

#### Stage 2 — Reconsider methodological choices

Now reconsider your search in relation to your research objective.

- Should your procedure also identify _homes_?
- Should it include related expressions such as _homeland_ or _hometown_?
- What about expressions such as _the house where he grew up_?
- Would every occurrence of _home_ necessarily be relevant to an investigation of belonging?
- How could you distinguish relevant occurrences from irrelevant ones?

</div>

<div class="activity-stage" markdown="1">

#### Stage 3 — Refine the procedure

State a revised procedure in your own words. Specify what it would include and exclude, and identify one uncertainty or limitation you would need to investigate.

<div class="activity-checkpoint" markdown="1">

**Checkpoint:** What would you need to inspect before applying your revised procedure to a larger corpus?

</div>

</div>

</section>

Each of these decisions changes what your procedure identifies and, consequently, the evidence available for your investigation.

A simple search for a sequence of characters may be sufficient for certain research objectives. Other objectives require us to account for morphological variation, relationships between words, contextual meaning or broader semantic associations.

Corpus linguistics and computational linguistics provide methods for addressing these different needs. Natural language processing, for example, allows us to move beyond exact character matching and develop procedures that account for different linguistic properties of texts.

However, increasing the flexibility of a computational procedure does not necessarily make it more appropriate. A broader search may identify additional relevant passages, but it may also retrieve passages that have little to do with the phenomenon we are investigating.

The appropriate procedure depends on the research question.

### Extending the problem beyond textual analysis

These methodological considerations are not limited to counting or searching for words within an existing corpus.

Similar decisions arise throughout the research process.

|Research operation|Methodological consideration|
|---|---|
|Searching a digital archive|Which keywords, spelling variants, languages and search criteria should we use?|
|Constructing a corpus|Which materials should we include or exclude, and why?|
|Preparing textual materials|Which features should we preserve, normalize or remove?|
|Formulating an AI prompt|How precisely have we defined the task, its scope and the expected evidence?|
|Analyzing a corpus|Which computational procedures are appropriate for the phenomenon under investigation?|
|Interpreting results|What can the observations substantiate, and what remains uncertain?|

In each case, the computational operation depends on decisions that precede its execution. These decisions draw on our knowledge of the materials, the phenomenon under investigation, the available technologies and the disciplinary traditions within which we work.

We will progressively explore methods and technologies that allow us to exercise greater control over these operations throughout the semester.

For now, the important point is that computational research rarely consists of defining a procedure once and applying it without modification.

As we examine our materials, experiment with different approaches and evaluate our observations, we may discover that our initial assumptions, research questions or methodological choices need to be reconsidered.

## 6. Research as an evolving, inspectable process

Research is rarely a linear process.

We begin with preliminary interests, questions and assumptions. As we engage with existing scholarship, discover new materials and experiment with different methods, our investigation develops.

Consider the experiment we have just conducted. We initially approached representations of belonging through occurrences of the word _home_. As we examined the extracts, we identified limitations in this approach and considered alternative ways of identifying relevant passages.

Such adjustments are a normal part of research. We may revise a research question, expand or restrict a corpus, reconsider a classification, modify an analytical procedure or reinterpret an earlier observation.

However, these modifications also raise important questions:

- How can we reconstruct the different stages of an investigation?
    
- How can we identify the methodological decisions that produced a particular result?
    
- How can we recover an earlier version of a document or analytical procedure?
    
- How can several researchers contribute to the same project without losing track of its development?
    

**Version control** provides a way of documenting and managing this evolving research process.

Rather than maintaining numerous disconnected copies of our documents, we can record meaningful stages of our work, inspect the differences between them and consult earlier versions when necessary.

Version control does not automatically make our research decisions valid. It does, however, provide a means of making the development of our research more inspectable.

Throughout this semester, we will use three related technologies:

|Technology|Function|
|---|---|
|Git|Records and manages the history of changes to a project.|
|GitHub|Hosts Git repositories and provides an environment for sharing and collaborating on projects.|
|GitHub Pages|Publishes websites from repository files.|

We will use these technologies both to develop our individual research projects and to communicate their outcomes.

## 7. Establishing our digital research spaces

Throughout the semester, we will use GitHub as an environment for learning, research, collaboration and scholarly communication.

Each of you will progressively develop three complementary digital spaces. Although all three will be hosted on GitHub, they will serve different purposes.

|Digital space|Visibility|Purpose|
|---|---|---|
|Individual research repository|Private|Develop your investigation, organize research materials, document methodological decisions, conduct analyses and exchange feedback with the instructor.|
|Digital research portfolio|Public|Present your research, publish your manifesto and communicate selected materials, visualizations and scholarly findings.|
|Personal copy of the course repository|Public|Maintain your own version of the course materials, annotate lessons, develop supplementary resources and retrieve new course content.|

These three repositories will evolve throughout the semester. Together, they will allow us to distinguish the process of learning, the process of conducting research and the process of communicating scholarly knowledge.

Today, we will establish your individual research repository and digital research portfolio using the GitHub web interface. No programming or software installation is required.

In Session 3, we will create your personal copy of the course repository and establish the computational environment in which you will develop your research.

### Activity 1: Creating your research repository

Follow the [Creating your first GitHub repository]({{ '/tutorials/git/creating-a-repository/' | relative_url }}) tutorial.

Create your individual **private research repository** using the following naming convention:

`LASTNAME-dh-practicum-spring-2027`

Begin documenting your preliminary research interests in your README. At this stage, these interests do not need to constitute a fully developed research project.

Your repository will become the principal working environment for your investigation. Throughout the semester, you will progressively organize your research materials, develop analytical procedures, document your decisions and record meaningful stages of your work.

#### Establishing collaboration with the instructor

Your research repository will also serve as an environment for submitting research activities, receiving feedback and developing revisions.

To establish this collaborative environment:

1. Open your private research repository on GitHub.
    
2. Select **Settings**.
    
3. Locate **Collaborators** in the access management section.
    
4. Select **Add people**.
    
5. Search for the instructor's GitHub username provided in class and send an invitation.
    

Once the invitation has been accepted, both you and the instructor will be able to contribute to your repository.

Your repository remains private. You are granting access to a specific collaborator, not making your research publicly accessible.

Throughout the semester, the instructor may contribute feedback, annotations, corrections or additional resources directly to your repository. We will learn how to retrieve these contributions and integrate them into your ongoing research in Session 3.

### Activity 2: Understanding version control

Follow the [Understanding Git and version control]({{ '/tutorials/git/introduction-git-github/' | relative_url }}) tutorial.

Return to the README of your research repository and reconsider your preliminary research description.

Can you formulate your interests more precisely? Can you identify a possible research question, a type of material you might investigate or a methodological challenge?

Record a revised version of your description using GitHub.

Examine the history of your document, compare successive versions and identify the modifications you have made.

Consider how these operations could support the iterative research process we discussed earlier:

- How could you reconstruct the development of a research question?
    
- How could you identify when and why a methodological decision changed?
    
- How could you distinguish your own contributions from those of a collaborator?
    

Throughout the semester, version control will allow us to document not only the outcomes of our research but also the process through which those outcomes were produced.

### Activity 3: Creating your digital research portfolio

Follow the [Creating your first GitHub Pages website]({{ '/tutorials/git/github-pages/' | relative_url }}) tutorial.

Create a separate **public repository** using the following naming convention:

`LASTNAME-research-portfolio`

Publish your first webpage and experiment with modifying its contents.

Your portfolio will progressively develop into a scholarly website through which you will present your research interests, personal research manifesto, methodological approaches and selected research findings.

Unlike your private research repository, your portfolio is intended for a public audience. Its development will therefore involve decisions about which materials to present, how to organize them and how to contextualize them for readers.

At this stage, we are primarily interested in understanding the relationship between a repository, its source files and the resulting website. We will investigate the structure, presentation and organization of websites in greater detail later in the semester.

Only include information that is appropriate for public dissemination.

### Checkpoint

By the end of today's session, you should have:

- A private research repository containing an initial description of your research interests.
    
- An invitation sent to the instructor to collaborate on your research repository.
    
- A version history documenting successive modifications to your README.
    
- A separate public portfolio repository and an accessible GitHub Pages website.
    

These are the foundations of our digital research environment.

In Session 2, you will begin developing your personal research manifesto within your private repository. In Session 3, we will extend this environment by creating your personal copy of the course repository, introducing GitHub Codespaces and establishing our collaborative research workflows.
## Before Session 2

- Retain your README and commit history (or local draft if access is pending).
- Read the [Human-First AI Manifesto](https://www.humanfirstaimanifesto.com/) and revisit the DH Manifesto and Church and Liberman. Bring one example of AI use in your discipline and one concern about its reliability or implications.
- We will use these examples to develop our collective research manifesto in [Session 2]({{ '/sessions/02-ai-humanistic-inquiry/' | relative_url }}).

## Further reading (optional)

- Burdick, A., Drucker, J., Lunenfeld, P., Presner, T., & Schnapp, J. (2012). *Digital_Humanities*. MIT Press.
- Drucker, J. (2011). [Humanities Approaches to Graphical Display](https://www.digitalhumanities.org/dhq/vol/5/1/000091/000091.html). *Digital Humanities Quarterly*, 5(1).
- Moretti, F. (2013). *Distant Reading*. Verso.
- McEnery, T., & Hardie, A. (2012). *Corpus Linguistics: Method, Theory and Practice*. Cambridge University Press.
- Jurafsky, D., & Martin, J. H. [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/). Online manuscript.
- [The Programming Historian](https://programminghistorian.org/).
