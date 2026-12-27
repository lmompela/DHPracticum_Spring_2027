---
layout: session
title: "Session 2 — Artificial Intelligence and Humanistic Inquiry"
permalink: /sessions/02-ai-humanistic-inquiry/
central_question: "Under what conditions can artificial intelligence contribute to the production of humanistic knowledge?"
prep_id: preparation-and-accompanying-resources
section_level: 2
---

## Preparation and accompanying resources

- Read the [Human-First AI Manifesto](https://www.humanfirstaimanifesto.com/).
- Revisit the [Manifesto for the Digital Humanities](https://oep.hypotheses.org/78) (2010), focusing on access, education, collaboration and methodological diversity.
- Revisit Church, K., & Liberman, M. (2021). [The Future of Computational Linguistics: On Beyond Alchemy](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2021.625341/full), particularly Sections 1.1 and 1.3.
- Bring one example of AI use in your discipline and one concern about its reliability or implications.

Reference tutorials (consult as needed): [Git and version control]({{ '/tutorials/git/introduction-git-github/' | relative_url }}), [Collaborative writing on GitHub]({{ '/tutorials/git/collaborative-writing/' | relative_url }}). Our [personal research manifesto assignment]({{ '/assignments/research-manifesto/' | relative_url }}) begins today and continues throughout the semester.

## 1. Comparing visions of technological development

In Session 1, we examined how digital resources and computational methods can facilitate humanistic inquiry, and considered the complementary strengths of manual and automated investigation. Today we extend that discussion to artificial intelligence, particularly systems capable of generating interpretations and arguments.

Begin by sharing an example of AI use in your discipline and a concern about its reliability or implications.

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

## 2. Performance, understanding and computational agency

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

## 3. From AI-generated interpretations to AI-assisted inquiry

In Session 1, we investigated Edward Said's essay through reading, searching and examining textual evidence. We will now explore how generative AI might contribute to a related investigation, and how our own methodological decisions influence its contribution.

<section class="activity" aria-labelledby="activity-authenticity-and-interpretation" markdown="1">

### Guided experiment: From a questionable prompt to a scholarly investigation {#activity-authenticity-and-interpretation}

<div class="activity-materials" markdown="1">

#### Research materials

- Edward W. Said, ["Reflections on Exile"](https://granta.com/Reflections-on-Exile/), *Granta*, 13 (1984). Return to the essay we investigated in Session 1, particularly its opening discussion of exile.
- Rob Nixon, [*Slow Violence and the Environmentalism of the Poor*](https://cpb-us-e1.wpmucdn.com/sites.ucsc.edu/dist/0/196/files/2015/10/Nixon_Slow-Violence_intro.compressed.pdf) (Harvard University Press, 2011), introduction, printed pp. 18–19. Nixon examines forms of environmental destruction whose effects accumulate over time. In these pages, he considers how communities can experience displacement without physically relocating.

Use the linked sources or library copies to verify evidence. Share only links and materials you are permitted to submit to an external AI service. If the system cannot access a source, record that limitation rather than assuming it has read the text.

</div>

<div class="activity-stage" markdown="1">

#### Step 1 — Asking AI for an interpretation

Open a new conversation with an available AI assistant. Provide the two source links and the following instruction, without adding analytical criteria:

```text
Which of these two texts expresses a stronger sense of exile?
Explain your answer using evidence from both texts.
```

Record the response. Does the system select one author, qualify the comparison, question its premise or request further information? Do not assume that it will accept the question as formulated.

</div>

<div class="activity-stage" markdown="1">

#### Step 2 — Evaluating the answer and the question

Read Said's opening discussion and Nixon's discussion on pp. 18–19. Consult additional passages when necessary to evaluate the response.

| Dimension | Questions to consider |
|---|---|
| Accuracy | Do the cited passages exist? Are they accurately attributed and represented? |
| Observation | Are the textual features identified actually present? What has been overlooked? |
| Interpretation | Does the evidence support the proposed reading? Are alternatives defensible? |
| Methodology | What does a stronger sense of exile mean? Has the response established a defensible basis for comparing the texts? |

Compare your evaluations. Would an accurate quotation and a persuasive explanation be sufficient to establish the comparative judgment requested? If the AI challenged the question, was its objection justified?

</div>

<div class="activity-stage" markdown="1">

#### Step 3 — Developing our own research perspective

Set aside the AI response and return to the texts. Working in pairs, identify how each author conceptualizes the relationship between people, place and displacement.

What similarities and differences emerge? Does Nixon's discussion extend, challenge or address a different phenomenon from Said's account of exile? Which passages inform your reading? What remains uncertain?

Formulate a preliminary interpretation of your own and identify a specific aspect that you would like to investigate further. Your interpretation need not agree with the AI response.

</div>

<div class="activity-stage" markdown="1">

#### Step 4 — Using AI to assist our investigation

Develop a new prompt based on your own preliminary interpretation. The following is an example, not a conclusion that you must adopt. Adapt it to your reading.

```text
My preliminary reading suggests that Said and Nixon both investigate
how people's relationships with places of belonging are disrupted,
but approach this phenomenon differently.

Help me investigate this interpretation using the two linked sources.
Identify potentially relevant passages in which similar or different
images, metaphors, conceptual distinctions or rhetorical strategies
express these relationships.

Suggest keywords and expressions I could search for myself.
Distinguish expressions attested in the sources from proposed search terms.
Explain how the candidate passages might support, qualify or challenge
my interpretation, and provide identifiable source locations.
If you cannot access a source, state that limitation.
```

Use a new conversation with the same model where possible, so that the earlier response does not silently influence the second experiment. Provide the same source links.

</div>

<div class="activity-stage" markdown="1">

#### Step 5 — Independently investigating the suggestions

Return to the original texts. Use the proposed search terms and the manual reading strategies practiced in Session 1. Locate candidate passages, examine their context and assess their relevance to your interpretation. Identify at least one useful suggestion and any unsupported, irrelevant or unverifiable suggestion you encounter. If none is useful, explain why.

| AI suggestion | Evidence located in the source | Evaluation | Implication for our interpretation |
|---|---|---|---|
| | | | |
| | | | |

Compare the two experiments. Has the second prompt changed only the answer, or has it changed the nature of the investigation? Which decisions did we make ourselves? Which operations did AI facilitate? What still required our judgment?

</div>

<div class="activity-checkpoint" markdown="1">

Record the tool/model, date, prompts, outputs and verification results. Explain how your preliminary interpretation developed through the investigation. If AI is unavailable, compare peer responses to the two prompts and apply the same verification procedures; identify these as peer responses rather than AI outputs.

</div>

</section>

### When the question itself becomes a methodological problem

An AI-generated response may contain accurate information, relevant quotations and a coherent interpretation while nevertheless accepting problematic assumptions embedded in the question.

Asking which text expresses a stronger sense of exile presupposes that exile can be measured or ordered along a common scale. Yet Said's account of exile and Nixon's discussion of displacement without relocation may concern different relationships between people and place. The intensity of rhetorical expression is also not necessarily equivalent to the severity of the experience described.

This does not mean that exile or displacement cannot be investigated quantitatively. It means that doing so would require us to define the phenomenon, establish appropriate indicators and justify the relationship between those indicators and what we seek to investigate.

The same applies to concepts such as melancholy, identity, authenticity, agency or cultural displacement.

The methodological problem therefore precedes the use of the technology. A computational system may successfully perform the task we assign to it without establishing whether that task is appropriate for our research objective.

### Prompt engineering as a research practice

The second experiment begins with our own reading and a preliminary interpretation. We use AI to identify candidate evidence, suggest investigative strategies and test our reasoning rather than delegate the entire interpretation.

Effective prompt design in humanities research therefore involves more than technical instructions. It draws on disciplinary knowledge, conceptual understanding and the ability to translate a research question into a defensible analytical task.

A more carefully designed prompt does not guarantee accurate results. Its value is that it can make the requested operation, its assumptions and its expected evidence more explicit. We must still verify the response and remain willing to revise our own interpretation.

### What counts as evidence?

Imagine extending our investigation to a collection of several hundred essays, literary works or other texts concerned with exile and displacement. The following are possible types of finding, not reported empirical results.

| Proposed finding | Basis of the finding |
|---|---|
| A source contains a given number of occurrences of a specified term. | Lexical frequency; define the scope and verify the count. |
| A source distinguishes physical relocation from other forms of displacement. | Identification and classification of contextual evidence. |
| One source expresses a stronger sense of exile than another. | Comparative evaluation requiring a defensible common scale. |
| Sources conceptualize displacement through different relationships between people and place. | Contextual interpretation grounded in textual evidence. |

Consider the implications of extending each analytical operation to a larger corpus.

- Which operations could be performed relatively consistently across hundreds of texts?
- Which would require definitions, categories or analytical criteria beforehand?
- Which would require close reading and engagement with disciplinary scholarship?
- What might be lost when we transform complex experiences into categories or numerical values?

Computational methods allow us to investigate patterns across quantities of material that would be difficult to examine through close reading alone. However, moving from individual passages to larger collections does not eliminate the methodological problems encountered in their analysis.

On the contrary, it may amplify them.

If we adopt an inadequate definition of displacement when analyzing two texts, we risk misinterpreting those texts. If we implement the same definition in a computational procedure applied to hundreds of documents, we risk systematically reproducing that limitation across the entire corpus.

The ability to conduct an analysis at scale therefore makes the definition, evaluation and documentation of our methods particularly important.

## 4. AI-assisted research across disciplinary contexts

Our investigation of Said and Nixon has raised questions about the accuracy of computational outputs, the appropriateness of analytical procedures and the relationship between evidence and interpretation.

How do these considerations extend to other forms of humanistic inquiry?

### Representation and classification

In our previous experiment, we considered whether different experiences of exile and displacement could be meaningfully compared along a common scale.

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

Each group will investigate one of the following hypothetical research situations.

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

## 5. From critical evaluation to collective research principles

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

## 6. From collective principles to individual research

Return to your preliminary research interests from Session 1. Which principle would matter most for your investigation? What might AI help you accomplish? What evidence and disciplinary expertise would still be necessary?

Begin your [personal research manifesto]({{ '/assignments/research-manifesto/' | relative_url }}). It is provisional: you may adapt or question the collective principles. We will revisit it when our research experiences provide reasons to do so.

## Before Session 3

- Complete the initial personal manifesto in `research/manifesto.md` in your private research repository (or retain a local draft if access is pending). Record a descriptive commit when possible.
- Bring your preliminary research interest and one possible source of research materials. Consider which methodological principle might affect your selection.
- Consult the preparation for [Session 3 — Designing Humanities Research in a Computational Environment]({{ '/sessions/03-research-design/' | relative_url }}).

Next we move from principles of responsible inquiry to designing an actual investigation: what question can we ask, what materials can support it, and what methods would make it empirically investigable?
