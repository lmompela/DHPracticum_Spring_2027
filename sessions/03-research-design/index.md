---
layout: session
title: "Session 3 — Designing Humanities Research in a Computational Environment"
permalink: /sessions/03-research-design/
central_question: "How can computational methods contribute to an existing humanistic research project?"
prep_id: before-class
section_level: 2
---

## Before class

Bring an existing research question or project from your graduate work, relevant scholarly references, an example of your primary materials and your [personal manifesto from Session 2]({{ '/assignments/research-manifesto/' | relative_url }}). Confirm access to your Codespaces via your private GitHub repository using the [Codespaces tutorial]({{ '/tutorials/environment/codespaces/' | relative_url }}).  Install Zotero and its browser Connector on your own computer using the [Zotero tutorial]({{ '/tutorials/writing/zotero/' | relative_url }}).

### Read and discuss

- Burdick, Anne, et al. [Humanities to Digital Humanities](https://direct.mit.edu/books/book/5346/chapter/3837845/HUMANITIES-TO-DIGITAL-HUMANITIES). *Digital_Humanities* (2012), especially pp. 17–18 on the five building blocks.
- Warwick, Claire. “Building Theories or Theories of Building? A Tension at the Heart of Digital Humanities.” *A New Companion to Digital Humanities* (2016).
- Montfort, Nick. “Exploratory Programming in Digital Humanities Pedagogy and Research.” *A New Companion to Digital Humanities* (2016).

[University library access to the Companion](http://ebookcentral.proquest.com/lib/miami/detail.action?docID=4093339).

As you read, identify one passage about construction or experimentation as inquiry. Bring the passage and a question. We will distinguish what the authors argue from our own applications of their ideas.

### Accompanying resources

- [Finding corpora, datasets and digital collections]({{ '/sessions/03-research-design/corpus-resources/' | relative_url }}) — discovery guide.
    
- [Codespaces]({{ '/tutorials/environment/codespaces/' | relative_url }}), [Markdown]({{ '/tutorials/writing/markdown/' | relative_url }}) and [Git in the terminal]({{ '/tutorials/git/git-terminal/' | relative_url }}) — consult during the guided activity.
    
- [Zotero]({{ '/tutorials/writing/zotero/' | relative_url }}) — reference management and bibliography creation.
    
- [Managing your research repository]({{ '/tutorials/git/research-workflow/' | relative_url }}) — collaboration, feedback and research workflows throughout the semester.

## 1. From principles to research decisions

Consider your existing research project and the questions you are already investigating. What evidence would you need to investigate it? Which principle from your manifesto might affect your selection of materials? For instance, a commitment to traceability might require recording the edition of a novel rather than merely saving its text.

## 2. Building as a form of inquiry

Burdick et al. identify five building blocks of digital humanities work. These are not merely technical operations: each entails decisions about what a researcher considers meaningful.

| Building block | Example | Scholarly decision |
|---|---|---|
| Digitization | Transcribe a printed novel | Preserve spelling, layout or both? |
| Classification | Group texts by genre | How are ambiguous genres treated? |
| Description and metadata | Record author, date and edition | How do we represent uncertainty? |
| Organization | Arrange files or database records | What counts as one document? |
| Navigation | Search, filter or browse | Which relationships can a reader discover? |

Return to [Dickinson College Commentaries — Tacitus, *Agricola*, Chapter 30](https://dcc.dickinson.edu/tacitus-agricola/30), which we examined in Session 1. Its separation of the Latin text, notes, vocabulary and media provides different ways of engaging with the work. Identify how the five building blocks are reflected in this resource. Which decisions about organization and navigation facilitate particular scholarly activities? How might you organize your own research materials differently to support your research objectives?

**Read and discuss:** Use Warwick's chapter to examine the relationship between building and theorizing. What tension does the author identify? What passage helps you decide whether construction can contribute to scholarship? Use Montfort's chapter to discuss exploratory programming: how might writing or modifying a procedure help generate questions rather than simply answer a predetermined one? Compare your passages. A failed experiment may reveal that a category or representation is inadequate; it does not automatically invalidate the research question.

## 3. Reverse-engineering a digital humanities project

Explore [DH Awards 2025](https://dhawards.org/dhawards2025/results/) for projects, [Reviews in Digital Humanities](https://reviewsindh.pubpub.org/) for scholarly evaluations, and [RIDE](https://ride.i-d-e.de/) for reviews of digital editions and resources. A review is not the project itself: follow the project link and inspect its actual materials or interface.

<section class="activity" aria-labelledby="activity-project-investigation" markdown="1">

### Activity: Investigating existing digital humanities projects {#activity-project-investigation}

Select two actual projects: one relevant to your disciplinary research and another that uses a method or form of representation unfamiliar to you. Examine their materials, research objectives, scholarly documentation and interfaces. Identify which of Burdick et al.'s building blocks are visible, and consider what methodological decisions underpin each project.

Discuss which approaches might contribute to your own research and which would require adaptation.

</section>

## 4. Integrating computational methods into your research

A humanistic question specifies what we want to understand. An empirical question identifies something observable that might contribute to an answer. A computational task specifies an operation on a representation of the materials. 
<section class="activity" aria-labelledby="activity-research-design" markdown="1">

### Activity: Developing a computational dimension of your project {#activity-research-design}

<div class="activity-task" markdown="1">

Work with your own research question, primary sources and relevant scholarly publications. Use the following framework to identify a manageable investigation that could contribute to your broader project.

| Level | Questions to consider | Your project |
|---|---|---|
| Topic | What phenomenon are you already investigating? | |
| Humanistic question | What do you seek to understand, and how does this relate to existing scholarship? | |
| Empirical question | What observable properties or relationships could contribute to an answer? | |
| Materials | Which actual sources, editions or collections could provide relevant evidence? | |
| Computational task | What operation might facilitate the investigation? | |
| Observation | What evidence would the operation produce, and how could you evaluate it? | |
| Interpretation | How would you relate that evidence to your disciplinary question and scholarship? | |

</div>

<div class="activity-discussion" markdown="1">

Discuss your proposed investigation with a partner. Would the anticipated observations help answer your research question? What would still require close reading, historical contextualization or theoretical interpretation? Identify a relevant publication that informs your approach. You do not need to select a specific computational tool yet.

</div>

</section>

### Research materials and feasibility

Examine an actual item from your proposed research materials. Consider its representation, access conditions, reuse permissions and suitability for the proposed investigation. If you need additional sources, consult the [corpus resource guide]({{ '/sessions/03-research-design/corpus-resources/' | relative_url }}).

Record any limitations or unresolved questions. A searchable archive is not necessarily a downloadable corpus, and readily accessible materials are not necessarily the most appropriate evidence for your research question. Further source discovery and comparison can be completed as part of Exercise 1.

Use your observations to develop the research proposal below.

## Break

## 5. Establishing our research environment

Throughout the semester, we will develop our research within a digital environment that allows us to organize materials, experiment with computational methods, document our decisions and collaborate.

We will use the two GitHub repositories established in Session 1, each serving a different purpose.

| Repository | Purpose |
|---|---|
| Private research repository | Develop your investigation, complete research activities, document methodological decisions and exchange feedback with the instructor. |
| Public portfolio repository | Present your research, publish your manifesto and communicate selected findings. |

These repositories will develop alongside one another throughout the semester. Access course materials directly through the course website and download individual resources as needed.

### Open your research workspace

Open the Codespace associated with your private research repository.

GitHub Codespaces provides a computational environment that is independent of the operating system installed on your personal computer. Each student works within their own remote Linux environment through the VS Code interface.

The [Codespaces tutorial]({{ '/tutorials/environment/codespaces/' | relative_url }}) introduces the main components of this interface.

Locate the Explorer, Editor, Terminal and Source Control tools.

Open a terminal if one is not already visible. Enter the following commands separately:

```
pwd
git status
```

The first command identifies your current working directory. The second reports the state of your Git repository.

Because both you and the instructor may contribute to your research repository, you should retrieve any new changes before beginning your work.

If you are on the `main` branch and your working tree is clean, enter:

```
git pull --ff-only origin main
```

This retrieves changes from your research repository on GitHub and integrates them into your current workspace.

If Git reports a problem, do not discard your work. We will progressively learn how to manage these situations.

### Document the computational dimension of your research

In the Explorer, locate your `research` folder and the manifesto you created following Session 2.

Within this folder, create a new file named `proposal.md`.

This proposal documents the investigation you will develop within the practicum, building on your existing research. Incorporate the questions, sources and methodological considerations identified earlier today.

Begin with the following structure, adapting it to your investigation:

```
# Preliminary research proposal

## Topic and disciplinary motivation

## Research question and empirical question

## Primary materials and source feasibility

## Possible methodological approaches

## Potential evidence and limitations

## Portfolio idea

## Preliminary bibliography
```

Use headings, paragraphs, lists and meaningful links to organize your proposal.

Consult the [Markdown tutorial]({{ '/tutorials/writing/markdown/' | relative_url }}) to discover how Markdown allows you to structure and format documents.

Open the Markdown preview alongside your document.

Compare the Markdown source with its rendered version. Consider how the organization and formatting of your proposal communicate the structure of your investigation.

### Record a version of your proposal

Save your document and examine the state of your repository:

```
git status
```

Select your proposal for inclusion in the next commit:

```
git add research/proposal.md
```

Inspect the changes you have selected:

```
git diff --staged
```

If the output opens in a separate terminal view, press `q` to return to the command prompt.

Once you have verified the changes, create a commit and push it to GitHub:

```
git commit -m "Draft preliminary research proposal"
git push origin main
```

Open your research repository on GitHub and verify that your proposal is present.

The [Git in the terminal tutorial]({{ '/tutorials/git/git-terminal/' | relative_url }}) explains these operations in greater detail.

Remember that saving a document, committing a version and pushing that version to GitHub are three distinct operations.

Throughout the semester, we will use these operations to document the development of our research and exchange feedback.

## 6. Organizing and mobilizing scholarly references

As we integrate computational methods into our existing research, our bibliography will progressively expand to encompass disciplinary scholarship, methodological publications, documentation of digital resources and research on the technologies we employ.

Managing these different forms of scholarship is an integral part of developing and documenting our investigation.

We will use [Zotero](https://www.zotero.org/) throughout the semester to collect, organize and retrieve scholarly references, associate them with research materials and generate bibliographies.

### Collecting and organizing references with Zotero

Open Zotero on your personal computer and follow the demonstration.

Select a publication from your existing research bibliography. Locate its publication page, library record or another reliable bibliographic source online.

During the demonstration, we will learn how to:

1. Create a collection dedicated to your research project.
    
2. Import a publication using the Zotero Connector.
    
3. Examine and correct the imported bibliographic information.
    
4. Associate available full texts with bibliographic records.
    
5. Organize references using collections, tags and notes.
    
6. Generate a formatted bibliography.
    

Consult the [Zotero tutorial]({{ '/tutorials/writing/zotero/' | relative_url }}) whenever you need to revisit these operations.

### Developing the bibliography of your computational investigation

<section class="activity" aria-labelledby="activity-research-bibliography" markdown="1">

#### Activity: Extending your existing research bibliography {#activity-research-bibliography}

Begin with the scholarship that already informs your research.

Select publications that are particularly relevant to the investigation you outlined earlier in this session. Then identify additional scholarship that could inform its computational or methodological dimension.

Consider publications addressing:

- The phenomenon and theoretical questions you are investigating.
    
- Relevant approaches to the analysis of your primary materials.
    
- Computational methods that could contribute to your investigation.
    
- Digital editions, corpora, archives or datasets relevant to your project.
    
- Methodological and ethical considerations raised by your proposed approach.
    

Add relevant publications to your Zotero collection.

Examine the bibliographic information associated with each reference. Consider whether the imported information adequately identifies the publication and its particular edition or version.

Generate a bibliography using a citation style appropriate to your discipline and incorporate it into the **Preliminary bibliography** section of `research/proposal.md`.

</section>

Your Zotero collection will continue to develop throughout the semester alongside your research.

As we encounter new methods, formulate methodological principles and interpret our findings, we will return to this collection and extend it accordingly.

In Session 5, we will also examine Zotero from a different perspective: as a system for classifying, describing and organizing scholarly information through structured metadata.

### Integrate your bibliography into your proposal

Select the relevant references in Zotero and generate a bibliography using a citation style appropriate to your discipline.

Copy the bibliography to your clipboard and paste it into the **Preliminary bibliography** section of `research/proposal.md`.

For each reference, briefly explain why you have selected it and how it might contribute to your investigation.

Distinguish publications you have already consulted from those you intend to examine.

Your bibliography will develop throughout the semester as your research progresses. It will also include publications that inform the development of your personal research manifesto.

We will return to the structure and organization of bibliographic information when we investigate classification and metadata in Session 5.

## 7. Before Session 4 — Exercise 1

Complete the [research workspace and preliminary proposal assignment]({{ '/assignments/research-workspace/' | relative_url }}).

This assignment brings together your identification of research materials, preliminary proposal and initial bibliography.

Revisit your research manifesto if today's discussions or research decisions provide a reason to reconsider or develop a principle.

Prepare a short presentation of approximately five minutes introducing:

- Your research topic and disciplinary motivation.
    
- Your research question and the empirical question you propose to investigate.
    
- Your candidate research materials, including an actual sample or source interface.
    
- The potential contribution of computational methods.
    
- Your initial portfolio idea.
    
- An unresolved methodological or research challenge.
    


Save, commit and push your completed work to your private research repository. Verify that your changes are accessible on GitHub.

Before leaving your workspace, stop your Codespace.

In our next session, we will investigate how digital materials become research data.
