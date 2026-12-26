---
layout: page
title: Exercise 4 — From corpus design to textual observations
permalink: /assignments/research-corpus-analysis/
---
---

[← Session 6]({{ '/sessions/06-corpus-analysis/' | relative_url }})

**Complete before Session 7.**

This exercise builds on our investigation of corpus design, data modeling, tokenization, frequencies and contextual patterns.

Its objective is to produce and evaluate preliminary computational observations that could contribute to a humanistic research question.

Build on the guided notebook introduced during Session 6 and the research materials you have progressively collected, organized and documented.

## 1. Complete the guided computational investigation

Complete the [corpus analysis notebook]({{ '/sessions/06-corpus-analysis/notebooks/corpus-analysis.ipynb' | relative_url }}) introduced during class.

Your notebook should be located at:

`exercises/04/corpus-analysis.ipynb`

Use one of the fictional sample corpora provided in the notebook.

Complete the core sections concerning:

- Corpus selection.
    
- Tokenization and normalization.
    
- Absolute and normalized frequencies.
    
- Concordances and KWIC.
    
- Bigrams and trigrams.
    

Experiment with the analytical parameters introduced during class.

For example, investigate how changing capitalization settings, the search term, the context window or the length of an n-gram influences the resulting observations.

Use Markdown cells to explain meaningful observations and methodological decisions.

You are not expected to independently implement all the computational procedures.

However, you should be able to explain what the principal operations accomplish and how your decisions influence their results.

The sections concerning exploratory co-occurrence and trained linguistic annotation models are optional extensions.

## 2. Compare computational tools

Use the notebook's export section to generate the fictional sample files.

Download the files associated with your selected language from Codespaces to your personal computer.

Open these files in AntConc.

Consult [Corpus exploration with AntConc]({{ '/tutorials/nlp/antconc/' | relative_url }}) as necessary.

Compare observations produced through the notebook and AntConc.

At a minimum, examine:

- The frequency of a selected word.
    
- Several concordance lines associated with that word.
    
- A recurrent bigram or trigram.
    

Record the relevant settings used in each environment.

Consider the following dimensions:

|Analytical dimension|Notebook|AntConc|
|---|---|---|
|Input documents|||
|Language|||
|Search term|||
|Case sensitivity|||
|Token definition|||
|Context window|||
|N-gram length|||

Where a setting cannot be established or directly reproduced, document that limitation.

If the tools produce different results, investigate possible explanations.

You are not expected to force the results into agreement. The objective is to understand how analytical procedures and their underlying conventions influence computational observations.

Record your comparison in:

`exercises/04/observations.md`

## 3. Apply the procedures to your research materials

Create a copy of your completed notebook named:

`exercises/04/research-analysis.ipynb`

Preserve the original classroom notebook.

In the research notebook, select a small sample of materials relevant to your individual investigation.

Where appropriate, use the textual representations stored in:

`research/corpus/derived/`

You may use the source files in `research/corpus/raw/` if they are already appropriate for analysis and your procedures do not modify them.

Select an appropriate tokenizer and configure the notebook's input directory.

Verify that the files loaded by the notebook correspond to the materials you intend to investigate.

If your research materials are not yet available in an appropriate textual representation, use a permitted alternative sample and explain its relationship to your intended research project.

Do not upload restricted or sensitive materials to GitHub or Codespaces.

### Establish an analytical objective

Identify a preliminary question that can be investigated through the available procedures.

For example:

- How does a particular word occur across selected literary works?
    
- In what contexts do references to a cultural phenomenon appear?
    
- Which expressions recur across documents?
    
- How might lexical patterns differ between selected groups of materials?
    

These questions do not need to correspond directly to your final research question.

The objective is to investigate whether computational observations might contribute to your broader research interests.

### Document your analytical decisions

Use Markdown cells to explain:

- The materials selected for analysis.
    
- The relationship between those materials and your analytical objective.
    
- The language and tokenization conventions.
    
- The normalization and filtering decisions.
    
- The search terms and analytical parameters.
    

Consider whether these decisions preserve the properties relevant to your investigation.

## 4. Produce and interpret computational observations

Develop a preliminary analysis using the procedures introduced during Session 6.

Document your findings in `exercises/04/observations.md`, referring to the outputs of your research notebook.

### Frequency observation

Produce at least one frequency comparison.

Report the absolute frequencies, relevant denominators and normalized frequencies where appropriate.

Explain what the comparison establishes and identify a limitation affecting its interpretation.

### Contextual observation

Examine concordances associated with a word relevant to your investigation.

Identify a contextual pattern, distinction or ambiguity that would not be apparent from frequency alone.

Return to the complete source passages when necessary.

### Recurrent textual sequences

Examine bigrams or trigrams in your selected materials.

Identify a potentially meaningful expression or explain why the resulting sequences provide limited evidence for your research objective.

Consider how tokenization, normalization and corpus composition influence the sequences retrieved.

### Preliminary interpretation

Bring these observations together.

Distinguish:

- What you have observed computationally.
    
- What contextual evidence supports your interpretation.
    
- What alternative explanations remain possible.
    
- What additional materials, procedures or disciplinary knowledge would be necessary to develop a stronger scholarly claim.
    

You are not expected to produce definitive findings.

An analysis that reveals limitations in your materials or methodological approach can be as informative as one that produces an interpretable pattern.

## 5. Reconsider your corpus design

Return to your existing research documentation:

```
research/corpus/README.md
research/corpus/metadata.tsv
research/classification.md
research/proposal.md
```

Consider whether your preliminary analysis has revealed issues concerning:

- Corpus composition and selection criteria.
    
- Document comparability.
    
- Analytical units.
    
- Digitization or transcription quality.
    
- Metadata and classification.
    
- Tokenization and normalization.
    

Revise the relevant documents where necessary.

Document meaningful methodological changes rather than creating new versions of the same documents.

Continue developing your Zotero collection with scholarship relevant to your analytical procedures and emerging research questions.

Revisit your research manifesto if these experiences provide a meaningful reason to introduce, revise or qualify a principle.

## 6. Verify your computational workflow

Before submitting your notebooks, verify that their outputs can be reproduced within your computational environment.

For each notebook:

1. Save your modifications.
    
2. Restart the kernel.
    
3. Run all cells in order.
    
4. Examine the outputs.
    
5. Correct any errors or inconsistencies.
    
6. Save the executed notebook.
    

Ensure that the notebooks do not depend on temporary variables created during an earlier execution.

Record the relevant package versions and analytical settings.

Inspect notebook outputs carefully. They may contain excerpts or other information from your research materials.

Only retain outputs that are appropriate for storage in your private research repository.

If you used AI assistance, explain its contribution and how you verified the proposed code, analytical procedures or interpretations.

## 7. Submit your work

Your private research repository serves as the submission environment for this exercise.

The principal files associated with your submission are:

|File|Expected content|
|---|---|
|`exercises/04/corpus-analysis.ipynb`|Completed guided investigation|
|`exercises/04/research-analysis.ipynb`|Application to individual research materials or an appropriate alternative|
|`exercises/04/observations.md`|Tool comparison, computational observations and preliminary interpretation|
|`research/corpus/README.md`|Reviewed corpus design and methodological documentation|
|Other research documents|Meaningful revisions where appropriate|

Do not commit your Python virtual environment, unnecessary generated files, restricted materials or sensitive notebook outputs.

Return to the root of your research repository.

Review the repository state using `git status`.

Stage the intended notebooks and research documents, inspect your staged changes and create a descriptive commit.

Push your work to GitHub and verify that the intended files are accessible in your private repository.

Retrieve instructor feedback through the established [research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}).

Stop your Codespace when you have finished working.

## Looking ahead

Throughout the remainder of the semester, we will progressively develop additional computational procedures for investigating textual and cultural materials.

The analytical decisions introduced in this exercise will remain relevant as we investigate more complex linguistic, thematic and structural patterns.

The quality of your work is demonstrated by the transparency of your analytical procedures, the relevance of your observations, your ability to evaluate computational outputs and the relationship you establish between evidence and scholarly interpretation.