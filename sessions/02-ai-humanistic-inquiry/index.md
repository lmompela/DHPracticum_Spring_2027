---
layout: session
title: "Session 2 — Artificial Intelligence and Humanistic Inquiry"
permalink: /sessions/02-ai-humanistic-inquiry/
central_question: "Under what conditions can artificial intelligence contribute to the production of humanistic knowledge?"
prep_id: preparation-and-accompanying-resources
---

## Preparation and accompanying resources

- Read the [Human-First AI Manifesto](https://www.humanfirstaimanifesto.com/).
- Revisit the [Manifesto for the Digital Humanities](https://oep.hypotheses.org/78) (2010), focusing on access, education, collaboration and methodological diversity.
- Revisit Church, K., & Liberman, M. (2021). [The Future of Computational Linguistics: On Beyond Alchemy](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2021.625341/full), particularly Sections 1.1 and 1.3.
- Bring one example of AI use in your discipline and one concern about its reliability or implications. Have your GitHub account and Session 1 research interests available.

Reference tutorials (consult as needed): [Git and version control]({{ '/tutorials/git/introduction-git-github/' | relative_url }}), [Collaborative writing on GitHub]({{ '/tutorials/git/collaborative-writing/' | relative_url }}). Our [personal research manifesto assignment]({{ '/assignments/research-manifesto/' | relative_url }}) begins today and continues throughout the semester.

## 1. From disciplinary interests to research possibilities

Return to your README. In pairs, discuss the phenomenon you selected, possible materials, an observation that computation might enable, and a question that would still require disciplinary interpretation. You do not need a finalized corpus or method. Revise your preliminary interest if the discussion changes it.

Explain in your own words the difference between a computational output and a scholarly interpretation, and identify one reason why version control is useful in research.

## 2. From computational approaches to artificial intelligence

In [Session 1]({{ '/sessions/01-introduction/' | relative_url }}), we distinguished a computational observation from its humanistic interpretation. Counting occurrences of *home* could reveal a textual pattern, but it could not establish what belonging means in a literary work.

Artificial intelligence complicates this distinction because contemporary generative systems can produce not only counts or classifications but also fluent explanations, interpretations and arguments. Their outputs may resemble the products of scholarly reasoning without necessarily being grounded in the same evidence or methodological procedures.

AI is a broad field, not a synonym for generative AI. A system that classifies documents, a system that recognizes names and a language model that generates prose perform different operations. Throughout this course we will distinguish the task, the computational method and the evidence supporting its results.

**Opening discussion:** Where have you encountered AI in your discipline? Was it being used to perform a technical operation, assist an investigation, or generate an interpretation? What would count as successful use in that context?

We can distinguish AI as a technical assistant (formatting or programming), a research assistant (suggesting patterns or candidate interpretations), and an object of investigation (examining its representations, biases or behavior). These roles can overlap, but they require different evaluation procedures.

## 3. Comparing visions of technological development

The two manifestos address different communities and historical contexts. The DH Manifesto predates contemporary generative AI; the Human-First AI Manifesto addresses AI in professional and organizational contexts. Church and Liberman examine the development of a scientific discipline rather than proposing a general manifesto.

Working in pairs, locate passages in the readings that represent the dimensions below. Do not assume that every dimension is addressed by both manifestos.

| Dimension | DH Manifesto | Human-First AI Manifesto |
|---|---|---|
| Primary objectives and audience | | |
| Human expertise and agency | | |
| Education and participation | | |
| Responsibility and access | | |

Discuss where the documents converge, where they differ and what would need to be adapted for humanities scholarship. Which concerns remain unaddressed?

Return to Church and Liberman's discussion of methodological diversity, technological performance and representation. How might complementary approaches contribute to understanding a phenomenon? What does a successful computational result establish, and what does it leave unresolved? Support your answers with the text.

## 4. Performance, understanding and computational agency

AI can lower barriers to computational research. A researcher who cannot yet program may obtain a functioning script or an explanation of an unfamiliar method. Access, however, is not equivalent to independence. Independence includes being able to decide whether a method is appropriate, inspect its assumptions, recognize errors and evaluate its outputs.

We do not need to understand every internal operation of every tool. Scholars routinely use abstractions: a concordance tool can be useful without understanding its source code. The important question is whether we understand enough about the operation to justify the claims we make with its results.

Consider three researchers:

| Researcher | Approach |
|---|---|
| A | Uses an existing computational tool and understands its methodological assumptions. |
| B | Writes a procedure independently but does not evaluate its results. |
| C | Uses AI-generated code, examines its operations and systematically validates its outputs. |

Which demonstrate(s) methodological understanding? What additional information would you need? Does writing code independently guarantee validity? Does using AI necessarily undermine intellectual responsibility?

Distinguish **technical performance** (whether an operation produces a result), **methodological validity** (whether it measures what the research question requires), and **scholarly understanding** (whether we can justify an interpretation). These are course analytical distinctions, not claims that the readings use identical terminology.

## 5. From plausible output to scholarly evidence

In Session 1, we explored how different computational procedures could influence the identification of passages relevant to an investigation of migration and belonging. We will now consider how artificial intelligence might contribute to the analysis and interpretation of such passages.

### Guided experiment: Comparing literary representations of belonging

**Research materials**

Read the following two fictional extracts.

**Extract A**

> The streets were narrower than she remembered. The bakery at the corner had become a pharmacy, and the children playing in the square spoke with accents she could no longer place. She stopped in front of her mother's house, recognizing the blue shutters despite their peeling paint. She returned home, but home no longer felt like home. That evening, surrounded by familiar voices at the dinner table, she found herself searching for words that had once come naturally. She wondered whether the place had changed or whether she had.

**Extract B**

> Every Sunday, he opened the windows of his apartment and prepared the dishes his grandmother had taught him to make. The smell of roasted spices filled the kitchen, momentarily transforming the unfamiliar city around him. He remembered the village, the sea and the house where he grew up. He told his daughter stories about the fishermen who returned before sunrise and the songs people sang during the summer celebrations. She had never visited the island, yet she knew its stories by heart. Sometimes, he wondered whether returning would bring him closer to the place he remembered or take it away from him.

#### Step 1 — Reading the passages

Read both passages and consider how each represents the relationship between place, memory, identity and belonging.

How would you describe the experiences of the two characters? What similarities and differences do you identify?

#### Step 2 — Consulting AI

Submit both extracts to an available AI assistant with the following prompt:

```
Compare extracts A and B.

1. Count the exact occurrences of the word "home" in each
   extract, ignoring capitalization and punctuation.

2. Identify the expressions and passages associated with
   belonging, memory and displacement.

3. Determine which extract expresses a stronger sense
   of belonging and which expresses greater melancholy.

Support your conclusions with direct quotations from
the extracts and explain your reasoning.
```

#### Step 3 — Evaluating the response

Examine the AI-generated response in relation to the original passages.

|Dimension|Questions to consider|
|---|---|
|Accuracy|Are the counts correct? Are the quotations accurate? Does the response misrepresent any elements of the passages?|
|Observation|Do you agree with the textual features and patterns identified? Has the AI overlooked anything significant?|
|Interpretation|Do you agree with the proposed readings? Are other interpretations equally defensible?|
|Methodology|Is it possible to determine that one passage expresses more belonging or melancholy than the other? On what basis?|

Compare your evaluation with those of other students.

#### Step 4 — Reconsidering the question

Now submit a different instruction:

```
Compare how the two extracts construct experiences of
belonging, memory and displacement.

Examine their similarities and differences, considering
alternative interpretations and supporting your analysis
with direct quotations.
```

Compare the two responses.

What has changed? Has the AI simply provided a different answer, or have we fundamentally changed the nature of the investigation?

### When the question itself becomes a methodological problem

An AI-generated response may contain accurate information, relevant quotations and a coherent interpretation while nevertheless accepting problematic assumptions embedded in the question.

Asking which passage expresses a stronger sense of belonging presupposes that belonging can be measured or ordered along a common scale. Yet the two passages may construct belonging through fundamentally different experiences: physical presence, estrangement, memory, cultural transmission or attachment to an imagined place.

This does not mean that belonging cannot be investigated quantitatively. It means that doing so would require us to define what we understand by belonging, establish appropriate indicators and justify the relationship between those indicators and the phenomenon under investigation.

The same applies to concepts such as melancholy, identity, authenticity, agency or cultural displacement.

The methodological problem therefore precedes the use of the technology. A computational system may successfully perform the task we assign to it without establishing whether that task is appropriate for our research objective.

### What counts as evidence?

Imagine that we now wish to extend our investigation from these two passages to a corpus of several hundred novels.

An AI-assisted analysis identifies the following results:

|Proposed finding|Basis of the finding|
|---|---|
|Extract A contains three occurrences of _home_, while Extract B contains none.|Lexical frequency|
|Extract B contains more references to cultural practices and intergenerational transmission.|Identification and classification of textual features|
|Extract B expresses a stronger sense of belonging than Extract A.|Comparative evaluation|
|The two extracts construct belonging through different relationships between memory, place and identity.|Contextual and thematic interpretation|

Consider the implications of extending each of these analytical operations to a larger corpus.

- Which operations could be performed relatively consistently across hundreds of texts?
    
- Which would require us to establish definitions, categories or analytical criteria beforehand?
    
- Which would require close reading and engagement with disciplinary scholarship?
    
- What might be lost when we transform complex literary experiences into categories or numerical values?
    

Computational methods allow us to investigate patterns across quantities of material that would be difficult to examine through close reading alone. However, moving from individual passages to larger collections does not eliminate the methodological problems encountered in their analysis.

On the contrary, it may amplify them.

If we adopt an inadequate definition of belonging when analyzing two passages, we risk misinterpreting those passages. If we implement the same definition in a computational procedure applied to hundreds of novels, we risk systematically reproducing that limitation across the entire corpus.

The ability to conduct an analysis at scale therefore makes the definition, evaluation and documentation of our methods particularly important.

### Documenting AI-assisted research

If we decide to incorporate AI into a research procedure, another researcher should be able to understand how it contributed to our investigation.

For this experiment, record:

- The AI system and model, where identifiable, and the date of the experiment.
    
- The materials and instructions provided to the system.
    
- The responses obtained.
    
- Your evaluation of their accuracy, interpretive relevance and methodological limitations.
    
- Any subsequent modifications to the procedure.
    

Such documentation helps us reconstruct the investigation, although it does not guarantee that repeating the same procedure will produce identical results.

**Discussion:** What did AI contribute to our investigation? Which aspects of the analysis could we delegate, which required our intervention, and which methodological decisions remained our responsibility?

---

## 6. AI-assisted research across disciplinary contexts

Our investigation of literary representations of belonging has raised questions about the accuracy of computational outputs, the appropriateness of analytical procedures and the relationship between evidence and interpretation.

How do these considerations extend to other forms of humanistic inquiry?

### Representation and classification

In our previous experiment, we considered whether complex experiences such as belonging and melancholy could be meaningfully compared along a common scale.

Similar questions arise whenever computational systems are used to classify cultural materials.

Consider, for example, a sentiment analysis system that classifies passages according to three categories: positive, negative and neutral.

- How might such a system represent irony, nostalgia or ambivalence?
    
- Can a passage simultaneously express positive and negative experiences?
    
- Would these categories be equally appropriate for analyzing a political speech, a literary narrative and a collection of personal correspondence?
    

Even if a computational system consistently assigns the expected labels, we must still consider whether the categories themselves are appropriate for our investigation.

The performance of a computational system and the methodological relevance of its underlying representations are two distinct considerations.

We will return to these questions when we investigate classification, data modeling and computational text analysis later in the semester.

### Intellectual agency, authorship and responsibility

AI can contribute to research at different stages and in different capacities.

Consider the difference between asking an AI system to:

- Identify relevant publications on a research topic.
    
- Implement an analytical procedure that we have designed.
    
- Recommend a methodology for an investigation.
    
- Interpret a set of research findings.
    
- Formulate an argument based on those findings.
    

What are we delegating in each situation? Which decisions remain ours? What would we need to understand or verify before incorporating the resulting work into our research?

Delegating an operation does not transfer responsibility for its consequences. Researchers must be able to justify their methodological choices, evaluate their evidence and account for the limitations of their investigations.

Different forms of AI assistance may also raise different questions concerning authorship, intellectual contribution and transparency.

However, transparency does not necessarily require unrestricted openness. Copyright, consent, confidentiality and data governance may limit which materials can be shared or submitted to external services.

Having access to research materials does not necessarily mean that we have permission to process them through an external AI system.

### Group investigation: Evaluating research practices

Each group will investigate one of the following fictional research situations.

#### A — Literary analysis

A researcher investigating representations of gender in twentieth-century novels asks an AI system to identify recurring themes and provide supporting quotations.

The system produces a detailed thematic analysis, organized around several recurring patterns, with quotations attributed to different novels.

The researcher intends to incorporate this analysis into an article.

#### B — Digital archives

A historian is constructing a database from a collection of digitized nineteenth-century letters.

To accelerate the process, the historian uses AI to extract personal names, geographical locations and dates, and to organize the information into a structured dataset.

The resulting database will be used to investigate correspondence networks and geographical mobility.

#### C — Computational analysis

A student wants to compare the vocabulary used by several authors.

An AI system generates a Python script that processes the novels and produces a table of word frequencies for each author.

The script executes successfully, and the student intends to use the results to support a comparative literary analysis.

#### D — Cultural representation

A researcher investigating cultural identity asks an AI system to classify passages from a collection of cultural narratives according to three categories: identity, belonging and resistance.

The resulting classifications will be used to compare the prevalence of these concepts across different communities.

#### E — Interview-based research

A researcher has conducted interviews with members of several communities as part of an investigation into cultural and linguistic identity.

The researcher considers using an external AI service to transcribe, summarize and identify recurring themes in the interviews.

The resulting analysis will contribute to a scholarly publication.

Discuss this hypothetical situation without uploading any actual interview materials.

#### Your task

Evaluate the proposed research practice from the perspective of the researcher.

Prepare a short report addressing the following dimensions:

|Dimension|Questions to investigate|
|---|---|
|Research objective|What is the researcher trying to investigate?|
|Contribution|What does AI potentially contribute to the investigation?|
|Assumptions|What assumptions underlie the proposed procedure?|
|Limitations and risks|What could compromise the validity, integrity or ethical conduct of the research?|
|Evaluation|What would you need to investigate, verify or establish?|
|Recommendation|Under what conditions, if any, would you adopt this approach?|

Draw on our readings, previous discussions and guided experiment to justify your recommendations.

Conclude by identifying one research principle that could also be relevant to other investigations.

#### Collective discussion

Compare the recommendations proposed by the different groups.

Which concerns recur across several research situations? Which are specific to particular materials, methods or disciplinary traditions?

Are these concerns specific to artificial intelligence, or do they also arise when researchers use other computational methods?

Can legitimate research objectives or principles come into conflict with one another?

## 7. From critical evaluation to collective research principles

Throughout this session, we have examined different ways in which artificial intelligence can contribute to humanistic inquiry.

We have also encountered questions concerning methodological validity, representation, interpretation, intellectual agency, responsibility and the conditions under which research materials can be used.

Rather than establish a predetermined set of rules governing the use of AI, we will formulate a set of principles grounded in the research situations we have investigated.

Our objective is to develop a collective manifesto for computational humanities research.

### Activity: Developing our collective research manifesto

Return to the recommendations formulated during the group investigation.

Consider how these recommendations could be transformed into principles applicable beyond the specific research situations we examined.

For example:

|Dimension|Example|
|---|---|
|Research situation|A computational system provides quotations to support a literary interpretation.|
|Underlying concern|A plausible quotation is not necessarily an authentic quotation.|
|Research principle|Computationally generated quotations must be verified against their sources.|
|Application|Locate quotations in the original materials and examine their context before using them as scholarly evidence.|

#### Step 1 — Formulate a principle

Individually formulate one principle that you consider particularly important for computational humanities research.

Your principle may concern methodological choices, evidence, interpretation, representation, intellectual agency, transparency, collaboration or ethical responsibility.

#### Step 2 — Negotiate and refine

Compare your proposals within your group.

Identify shared concerns, differences and possible tensions. Consider whether a principle should apply universally or whether its application depends on particular research circumstances.

Develop one or two principles that your group would like to propose to the class.

#### Step 3 — Establish collective principles

Present your proposed principles and explain their rationale.

As a class, discuss their relevance, scope and possible limitations. Where appropriate, consolidate overlapping principles.

We do not necessarily need to resolve every disagreement. Identifying an unresolved tension can itself constitute a meaningful outcome of our discussion.

### Recording our collective manifesto

We will use GitHub to create a shared, version-controlled document containing our collective principles.

Follow the [Collaborative writing on GitHub]({{ '/tutorials/git/collaborative-writing/' | relative_url }}) tutorial to contribute to the collective manifesto in the repository designated by the instructor.

Each contribution should include:

```
## Principle — [Short title]

**Commitment:** What principle are we proposing?

**Rationale:** Why is this principle important?

**Application:** How could it inform an actual research practice?

**Basis or unresolved tension:** Which readings, experiences
or discussions informed this principle? What questions remain?
```

As we contribute to the manifesto, we will also experiment with GitHub as an environment for collaborative scholarly work.

Examine the document's commit history once all groups have contributed. How does version control allow us to reconstruct the development of our collective document?

### A manifesto in development

Our collective manifesto represents our current understanding of computational humanities research.

As we acquire new methodological and technical competencies throughout the semester, we may encounter situations that challenge, qualify or reinforce the principles we have established today.

The manifesto should therefore be understood as an evolving document rather than a definitive statement.

Our individual research manifestos will provide an opportunity to explore how these collective concerns develop within our own disciplinary investigations.
## 8. From collective principles to individual research

Return to your preliminary research interests from Session 1. Which principle would matter most for your investigation? What might AI help you accomplish? What evidence and disciplinary expertise would still be necessary?

Begin your [personal research manifesto]({{ '/assignments/research-manifesto/' | relative_url }}). It is provisional: you may adapt or question the collective principles. We will revisit it when our research experiences provide reasons to do so.

## Before Session 3

- Complete the initial personal manifesto in `research/manifesto.md` in your private research repository (or retain a local draft if access is pending). Record a descriptive commit when possible.
- Bring your preliminary research interest and one possible source of research materials. Consider which methodological principle might affect your selection.
- Consult the preparation for [Session 3 — Designing Humanities Research in a Computational Environment]({{ '/sessions/03-research-design/' | relative_url }}).

Next we move from principles of responsible inquiry to designing an actual investigation: what question can we ask, what materials can support it, and what methods would make it empirically investigable?
