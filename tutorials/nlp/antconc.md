---
layout: page
title: "Corpus exploration with AntConc"
permalink: /tutorials/nlp/antconc/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**First introduced:** Session 6

## Use the same corpus across tools
Install [AntConc](https://www.laurenceanthony.net/software/antconc/) on your personal computer. Consult Heather Froehlich's [Corpus Analysis with AntConc](https://programminghistorian.org/en/lessons/corpus-analysis-with-antconc); interface names may differ in newer releases. Export or download the permitted UTF-8 sample texts from the Session 6 notebook and load them as separate documents.

| Operation | Research purpose |
|---|---|
| Word List | Inspect token frequencies |
| KWIC / Concordance | Read occurrences in context |
| Plot | Examine distribution within documents |
| N-Grams | Retrieve recurring sequences |
| Collocates | Explore neighboring words and association measures |
| Keyword List | Compare against a suitable reference corpus (later) |

Record software version, token definition, case sensitivity, search term, context window, frequency thresholds and any association statistic. Compare a word count and several concordance lines with Jupyter. Differences may reflect punctuation, normalization, boundaries or search settings rather than an error. Raw co-occurrence is not statistical association; frequency is not interpretive significance.

Save permitted evidence and methodological notes in the paths specified by the session activity. Do not upload restricted corpora to external services. Use contextual reading to evaluate patterns.
