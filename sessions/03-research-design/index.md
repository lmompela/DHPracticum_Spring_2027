---
layout: session
title: "Session 3 — Designing Humanities Research in a Computational Environment"
permalink: /sessions/03-research-design/
central_question: "How do we transform a humanistic research interest into an empirically investigable computational research project?"
prep_id: before-class
---

## Before class

Bring your preliminary research interest, one possible source of materials and your [personal manifesto from Session 2]({{ '/assignments/research-manifesto/' | relative_url }}). Confirm access to your Codespaces via your private GitHub repository using the [Codespaces tutorial]({{ '/tutorials/environment/codespaces/' | relative_url }}).  Install Zotero and its browser Connector on your own computer using the [Zotero tutorial]({{ '/tutorials/writing/zotero/' | relative_url }}).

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
    
- [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) — collaboration, course synchronization and research workflows throughout the semester.

## 1. From principles to research decisions

In Session 1 we distinguished representation, observation and interpretation. In Session 2 we asked how to retain methodological control when using computational tools. Today we put these principles into practice.

Consider your preliminary research interest. What evidence would you need to investigate it? Which principle from your manifesto might affect your selection of materials? For instance, a commitment to traceability might require recording the edition of a novel rather than merely saving its text.

## 2. Building as a form of inquiry

Burdick et al. identify five building blocks of digital humanities work. These are not merely technical operations: each entails decisions about what a researcher considers meaningful.

| Building block | Example | Scholarly decision |
|---|---|---|
| Digitization | Transcribe a printed novel | Preserve spelling, layout or both? |
| Classification | Group texts by genre | How are ambiguous genres treated? |
| Description and metadata | Record author, date and edition | How do we represent uncertainty? |
| Organization | Arrange files or database records | What counts as one document? |
| Navigation | Search, filter or browse | Which relationships can a reader discover? |

Imagine a digital exhibition of migration narratives. If its interface allows visitors to browse by country of publication but not by narrator's place of origin, it privileges one geographical relationship over another. Neither is inherently wrong, but each supports different questions. The design itself has interpretive consequences.

**Read and discuss:** Use Warwick's chapter to examine the relationship between building and theorizing. What tension does the author identify? What passage helps you decide whether construction can contribute to scholarship? Use Montfort's chapter to discuss exploratory programming: how might writing or modifying a procedure help generate questions rather than simply answer a predetermined one? Compare your passages. A failed experiment may reveal that a category or representation is inadequate; it does not automatically invalidate the research question.

## 3. Reverse-engineering a digital humanities project

Explore [DH Awards 2025](https://dhawards.org/dhawards2025/results/) for projects, [Reviews in Digital Humanities](https://reviewsindh.pubpub.org/) for scholarly evaluations, and [RIDE](https://ride.i-d-e.de/) for reviews of digital editions and resources. A review is not the project itself: follow the project link and inspect its actual materials or interface.

### Worked example: a fictional digital exhibition

Suppose an exhibition presents twenty migration narratives, with a map, searchable transcriptions and filters for publication date. Its stated aim is to examine changing representations of belonging.

| Aspect | What we can identify |
|---|---|
| Objective | Explore representations of belonging over time |
| Materials | Twenty selected narratives; selection criteria still need checking |
| Representation | Transcriptions, dates and geographic metadata |
| Method | Search, filtering and mapping |
| Evidence | Passages and documented relationships between texts |
| Limitation | A map of publication locations does not establish characters' origins or migration routes |

Notice the distinction between an interface feature and a research method. A map is not itself an argument. We must identify what its points represent, how they were selected and what relationship they make visible.

**Guided investigation:** In pairs, select one actual project. Find its stated objective, inspect one material or result, identify a representation decision, and propose one limitation. Record the project URL and distinguish what you observed from what you inferred. Compare your findings with the fictional example. Complete a second project comparison independently, choosing a method or discipline unfamiliar to you.

## 4. From a topic to an investigable question

A topic identifies an area of interest. A research question specifies what we want to understand. An empirical question identifies something observable that might contribute to an answer. A computational task specifies an operation on a representation of the materials. These are related but not interchangeable.

Return to our fictional extracts:

> She returned home, but home no longer felt like home.

> He remembered the village, the sea and the house where he grew up.

| Level | Example |
|---|---|
| Topic | Migration and belonging in literature |
| Humanistic question | How do selected novels construct belonging and estrangement? |
| Empirical question | In which narrative contexts do expressions associated with home occur? |
| Materials | A documented selection of novels |
| Computational task | Retrieve occurrences and surrounding passages |
| Observation | The first extract contains three exact occurrences of home; the second contains none |
| Interpretation | Repetition may signal estrangement in the first; remembered places may evoke belonging in the second |

The observation does not establish that the first extract expresses belonging more strongly. Close reading and contextual knowledge remain necessary. Nor does the proposed task exhaust the humanistic question. It offers one possible route to evidence.

A historian might instead investigate changing descriptions of migration in newspapers; a cultural studies researcher might examine how exhibitions categorize cultural identities. Each requires different units, materials and contextual knowledge.

**Try it:** Write your topic, one humanistic question, one possible empirical question, a source of evidence and a limitation. Discuss with a partner whether the proposed observation would actually help answer the question. Revise the question or materials as necessary. You do not need to select a specific computational tool yet.

## 5. Finding materials that can support the investigation

A searchable archive is not necessarily a downloadable corpus. A corpus is a selected, documented collection assembled for a research purpose. Its composition affects the claims we can make.

Open the [corpus resource guide]({{ '/sessions/03-research-design/corpus-resources/' | relative_url }}). Consider Project Gutenberg and a hypothetical archive of digitized newspaper images. The following is a worked feasibility comparison, not a verified assessment of a particular edition or archive.

| Question | Candidate A: Gutenberg novel | Candidate B: newspaper archive |
|---|---|---|
| Available representation | Plain text may be available | Page images; OCR may or may not exist |
| Unit | Book, potentially chapters | Issue, page or article; boundaries need checking |
| Access | Inspect an individual ebook's download options | Inspect actual archive access and export options |
| Rights | Check the specific ebook and applicable jurisdiction | Check archive terms and item rights |
| Potential bias | Digitized, often older works | Surviving issues and digitization choices |
| Feasibility | Text analysis possible if permitted and suitable | May require transcription or OCR before analysis |

Open one actual candidate resource. Inspect an item, not just the landing page. Record its title, source URL, language, period, representation, access and known or unknown rights. If no sample is accessible, record that limitation. Compare it with a second candidate independently. Do not download a large corpus yet.

**Discuss:** Does the availability of digital material influence the questions we ask? What might be excluded by selecting only readily downloadable texts? If the most appropriate material is unavailable, would you narrow your question, change your source or reconsider your method?

## Break

## 6. Establishing our research environment

Throughout the semester, we will develop our research within a digital environment that allows us to organize materials, experiment with computational methods, document our decisions and collaborate.

We will use three GitHub repositories, each serving a different purpose.

|Repository|Purpose|
|---|---|
|Private research repository|Develop your investigation, complete research activities, document methodological decisions and exchange feedback with the instructor.|
|Public portfolio repository|Present your research, publish your manifesto and communicate selected findings.|
|Personal fork of the course repository|Maintain your own copy of the course materials, annotate lessons, develop notes and retrieve new course content.|

These repositories will develop alongside one another throughout the semester.

### Maintain your own copy of the course

Until now, you have accessed our course materials through the course website.

GitHub also allows you to create your own copy of the repository from which the website is generated. This operation is called **forking**.

A fork allows you to modify course materials within your own repository without modifying the instructor's original materials. You can annotate lessons, add explanations, record questions or develop additional resources.

You can also synchronize your fork with the original repository when new course materials become available.

Follow the [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}) tutorial to create your personal fork.

Your fork will serve as your own evolving version of the course. Remember that it is public: private research materials and individual instructor feedback belong in your private research repository.

If Git reports that your workspace and the repository on GitHub have developed independently, consult the synchronization and conflict-resolution procedures in [Managing your research and course repositories]({{ '/tutorials/git/research-workflow/' | relative_url }}).

We will encounter these situations naturally as our research and course materials develop. You do not need to experiment with conflict resolution unless a synchronization problem arises.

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

### Create your first research proposal

In the Explorer, locate your `research` folder and the manifesto you created following Session 2.

Within this folder, create a new file named `proposal.md`.

Your proposal will develop throughout the semester as your research question, materials and methodology become more clearly defined.

Begin with the following structure, adapting it to your investigation:

```
# Preliminary research proposal

## Topic and disciplinary motivation

## Research question

## Possible materials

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

## 7. Situating the investigation in existing scholarship

Our research questions do not exist in isolation.

Primary materials constitute the objects of our investigation, while secondary scholarship helps us formulate questions, develop methodologies and interpret evidence. A digital edition or corpus publication may contribute to both dimensions.

As your investigation develops, you will encounter publications concerning your research topic, computational methods and the broader theoretical or methodological questions raised by your work.

### Establish your research bibliography

Open Zotero on your personal computer and locate your research collection.

Follow the [Zotero tutorial]({{ '/tutorials/writing/zotero/' | relative_url }}) to collect and verify bibliographic references.

Begin by identifying at least two publications:

- A disciplinary publication relevant to your research topic or question.
    
- A methodological publication or a publication describing a relevant corpus, archive or digital resource.
    

Examine the bibliographic information associated with each publication. Automatically imported metadata may contain errors, and an AI-generated reference is not necessarily an authentic publication.

### Integrate your bibliography into your proposal

Select the relevant references in Zotero and generate a bibliography using a citation style appropriate to your discipline.

Copy the bibliography to your clipboard and paste it into the **Preliminary bibliography** section of `research/proposal.md`.

For each reference, briefly explain why you have selected it and how it might contribute to your investigation.

Distinguish publications you have already consulted from those you intend to examine.

Your bibliography will develop throughout the semester as your research progresses. It will also include publications that inform the development of your personal research manifesto.

We will return to the structure and organization of bibliographic information when we investigate classification and metadata in Session 5.

## 8. Before Session 4 — Exercise 1

Complete the [research workspace and preliminary proposal assignment]({{ '/assignments/research-workspace/' | relative_url }}).

This assignment brings together your exploration of digital humanities projects, identification of research materials, preliminary proposal and initial bibliography.

Revisit your research manifesto if today's discussions or research decisions provide a reason to reconsider or develop a principle.

Prepare a short presentation of approximately five minutes introducing:

- Your research topic and disciplinary motivation.
    
- Your preliminary research question.
    
- Your candidate research materials, including an actual sample or source interface.
    
- The potential contribution of computational methods.
    
- Your initial portfolio idea.
    
- An unresolved methodological or research challenge.
    


Save, commit and push your completed work to your private research repository. Verify that your changes are accessible on GitHub.

Before leaving your workspace, stop your Codespace.

In our next session, we will investigate how digital materials become research data.
