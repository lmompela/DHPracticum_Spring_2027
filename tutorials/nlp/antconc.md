---
layout: page
title: "Corpus exploration with AntConc"
permalink: /tutorials/nlp/antconc/
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**First introduced:** Session 6

AntConc is a desktop corpus exploration tool. Install it from the [official website](https://www.laurenceanthony.net/software/antconc/) on your personal computer. Heather Froehlich's [Corpus Analysis with AntConc](https://programminghistorian.org/en/lessons/corpus-analysis-with-antconc) provides an illustrated introduction; interface names may differ between releases.

## 1. Load a corpus

Use the corpus manager or file-opening controls appropriate to your version to load permitted plain-text files, preferably UTF-8. Keep documents separate if document-level distributions matter. Inspect the loaded corpus and check encoding and tokenization settings. Preserve original files separately from prepared analytical texts.

## 2. Select an analytical operation

| Operation | Research purpose |
|---|---|
| Word List | Inspect token frequencies |
| KWIC / Concordance | Read occurrences in context |
| Plot | Examine distribution within documents |
| N-Grams | Retrieve recurring sequences |
| Collocates | Explore neighboring words and association measures |
| Keyword List | Compare against a suitable reference corpus |

For a word list, select the target corpus and generate the list. Check case sensitivity and token definitions. For KWIC, enter a search term, run the search and inspect the surrounding context. Adjust the context window and sorting to investigate patterns. Plot views help locate occurrences within documents.

For n-grams, specify sequence length and minimum frequency. For collocates, specify the search term, left/right span, frequency threshold and association measure where available. Keyword analysis requires an appropriate reference corpus; differences depend on its composition.

## 3. Interpret and document results

Record software version, corpus composition, token definition, case sensitivity, search term, context window, frequency thresholds and any association statistic. When comparing tools, use the same prepared texts and comparable settings. Differences may reflect punctuation, normalization, boundaries or search settings rather than an error. Raw co-occurrence is not statistical association; frequency is not interpretive significance.

Use the available export controls to preserve permitted results, and document their settings alongside the output. Do not upload restricted corpora to external services. Use contextual reading to evaluate patterns.
