---
layout: page
title: "Jupyter notebooks for computational research"
permalink: /tutorials/python/jupyter/
---
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Beginner · GitHub Codespaces**

Jupyter notebooks support the development, execution, documentation and evaluation of computational procedures.

This tutorial introduces the notebook interface and the fundamental operations required to work with computational notebooks in Codespaces.

Before beginning, complete the [Python environments and packages tutorial]({{ '/tutorials/python/environments/' | relative_url }}).

## 1. What is a computational notebook?

A Jupyter notebook is an interactive document that combines executable code, written explanations and computational outputs.

Unlike a conventional Python script, which generally contains instructions to be executed, a notebook allows researchers to organize computational procedures alongside their methodological explanations, observations and interpretations.

A notebook can contain:

- Research questions and analytical objectives.
    
- Descriptions of research materials.
    
- Computational procedures.
    
- Tables, visualizations and other outputs.
    
- Methodological observations.
    
- Preliminary interpretations and limitations.
    

Notebooks therefore provide a useful environment for exploratory research and methodological documentation.

Jupyter notebook files use the `.ipynb` extension.

Although we will primarily work with Python notebooks, Jupyter also supports other programming languages.

## 2. Open a notebook in Codespaces

Open the Codespace associated with your private research repository.

To open an existing notebook, locate its `.ipynb` file in the Explorer and click on it. If the file is elsewhere, download it first (for example, use the download or Raw option in its source repository), then upload it into the desired Codespaces directory using the Explorer. Check that the filename ends in `.ipynb`, not `.html` or `.txt`.

To create a new notebook, open the Command Palette (`Ctrl+Shift+P`) and select **Jupyter: Create New Jupyter Notebook**. Save the notebook with an `.ipynb` filename in your project. If the command is unavailable, enable the Jupyter extension as described below.

Codespaces should open the file using its notebook interface rather than displaying the underlying file contents.

If the notebook interface is unavailable, open the Extensions panel and verify that the following Microsoft extensions are installed and enabled:

- Python
    
- Jupyter
    

Install them in your Codespace if necessary.

You do not need to install a separate Jupyter application on your personal computer or start a Jupyter server manually.

## 3. Understanding the notebook interface

The notebook interface differs from the conventional text editor we have used in previous sessions.

Its principal components include:

|Component|Function|
|---|---|
|Notebook toolbar|Provides operations such as adding cells, running the notebook and managing the kernel.|
|Kernel selector|Determines the computational environment used to execute code.|
|Code cell|Contains executable instructions.|
|Markdown cell|Contains formatted explanations and research documentation.|
|Run button|Executes an individual code cell.|
|Execution indicator|Displays information about the execution of a cell.|
|Output area|Displays results, visualizations or error messages.|

A notebook is organized as a sequence of cells.

You can add, remove, modify, reorder and execute individual cells.

The notebook interface allows you to move between written documentation and computational experimentation without leaving the document.

## 4. Select your Python environment

A notebook requires a kernel to execute its code.

The kernel is the computational process responsible for executing instructions and maintaining information generated during the current session.

For this course, we will use the Python virtual environment established in your research repository.

In the upper-right corner of the notebook interface, locate the kernel selector.

1. Click **Select Kernel** or the name of the currently selected kernel.
    
2. Select **Python Environments**, if prompted.
    
3. Locate the Python interpreter associated with your project's `.venv` directory.
    
4. Select that environment.
    

The interpreter path should correspond to:

```
.venv/bin/python
```

Activating your virtual environment in the terminal does not necessarily select it as your notebook's kernel.

These are related but distinct operations.

### Verify the selected environment

If you are uncertain which Python interpreter your notebook is using, execute the following instructions in a code cell:

```
import sys
print(sys.executable)
```

The displayed path should point to the Python interpreter inside your research repository's `.venv` directory.

If it points to a different Python installation, reconsider your kernel selection.

## 5. Working with notebook cells

### Markdown cells

Markdown cells contain written information rather than executable Python instructions.

You have already encountered Markdown in previous sessions.

The same formatting conventions can be used in notebooks:

```
## Research objective

This analysis investigates recurring expressions in a
collection of literary texts.

### Methodological decisions

- Preserve capitalization.
- Compare individual documents.
- Examine surrounding contexts.
```

When rendered, the Markdown cell displays the formatted document rather than its underlying syntax.

Double-click a rendered Markdown cell to edit its contents.

Use `Shift+Enter` to render the cell and move to the next cell.

### Code cells

Code cells contain instructions that are executed by the selected kernel.

For example:

```
print("Digital Humanities Practicum")
```

Execute a code cell by clicking its Run button or pressing `Shift+Enter`.

The result appears beneath the cell.

You can modify the instruction and execute the cell again.

The new output replaces the previous output associated with that execution.

### Add a cell

Use the notebook toolbar or the controls between existing cells to add a new code or Markdown cell.

Select the appropriate cell type according to its purpose.

Use Markdown cells to explain why you are performing an operation. Use code cells to perform the operation itself.

## 6. Understanding computational state

One of the most important properties of a notebook is that its cells share a computational state.

When you execute a cell, the kernel remembers information created during that execution.

Consider two code cells.

**Cell 1**

```
number_of_documents = 5
```

**Cell 2**

```
print(number_of_documents)
```

If you execute Cell 1 followed by Cell 2, the second cell displays:

```
5
```

Now imagine that you change Cell 1 to:

```
number_of_documents = 10
```

Changing the code does not automatically execute it.

If you execute only Cell 2, the result may still be `5`, because the kernel remembers the value established during the previous execution.

You must execute Cell 1 again before Cell 2 can use the new value.

This distinction becomes particularly important when modifying analytical parameters such as search terms, tokenization settings or corpus selections.

### Execution order

Cells can be executed in an order that differs from their position in the notebook.

Execution indicators help you identify the order in which code cells have been executed during the current kernel session.

However, the visual order of the notebook does not necessarily correspond to its execution history.

A notebook may appear to contain a complete analytical procedure while actually depending on information generated through earlier, undocumented executions.

For this reason, we will regularly verify that our notebooks can be executed from beginning to end.

## 7. Working with research files

Notebooks can load research materials stored elsewhere in your repository.

As we learned in Session 4, a relative file path identifies a location in relation to the current working directory.

A notebook's working directory may differ from the working directory of your terminal.

To identify the notebook's current working directory, execute:

```
from pathlib import Path
print(Path.cwd())
```

Consider the following repository structure:

```
research-repository/
├── analysis/
│   └── notebooks/
│       └── research-analysis.ipynb
└── research/
    └── corpus/
        ├── raw/
        └── derived/
```

If the notebook's working directory is `analysis/notebooks/`, the relative path to the derived research materials is:

```
../../research/corpus/derived/
```

The first `..` refers to the parent directory, `analysis/`.

The second `..` refers to the repository root.

From there, the path continues into `research/corpus/derived/`.

Always verify the notebook's working directory before configuring input paths.

Prefer relative paths within your repository when possible. They make your computational procedures less dependent on the specific location of your Codespace.

## 8. Modify an existing computational procedure

Throughout the semester, you will receive notebooks containing reusable computational procedures.

You will not necessarily be expected to understand or independently reproduce every line of code when a procedure is first introduced.

However, you should understand:

- What information the procedure receives.
    
- What operation it performs.
    
- Which parameters influence its behavior.
    
- What outputs it produces.
    
- Which methodological assumptions it implements.
    

When experimenting with an existing notebook:

1. Identify the parameter you wish to modify.
    
2. Predict how the modification might affect the results.
    
3. Modify the relevant code cell.
    
4. Execute that cell and the subsequent cells that depend on it.
    
5. Compare the resulting observations.
    
6. Document meaningful differences.
    

Changing one parameter at a time can help you understand which decision produced a particular change in the results.

Use Markdown cells to explain your methodological reasoning and observations.

## 9. Understanding errors

A computational error does not necessarily indicate that the analytical procedure itself is incorrect.

It may result from an unavailable package, an incorrect file path, an undefined variable or a mistake in the instructions.

When a cell cannot be executed successfully, the notebook generally displays an error message.

Begin by reading the final lines of the message and identifying the type of error.

|Error|Possible explanation|
|---|---|
|`SyntaxError`|Python cannot interpret the structure of an instruction.|
|`NameError`|A variable or function has not been defined in the current kernel state.|
|`ModuleNotFoundError`|A required package is unavailable in the selected Python environment.|
|`FileNotFoundError`|The specified file cannot be found at the given location.|
|`TypeError`|An operation has received an incompatible type of information.|

Before modifying the code, investigate the circumstances in which the error occurred.

For example, a `NameError` may simply indicate that an earlier cell has not been executed.

A `ModuleNotFoundError` may indicate that the notebook is using a different Python environment from your terminal.

If a procedure appears to run indefinitely, use the notebook's **Interrupt** or stop control before deciding whether to restart the kernel.

If you use AI assistance to investigate an error, provide the relevant error message and explain the intended operation. Evaluate the proposed solution before incorporating it into your notebook.

Do not share restricted research materials or confidential information with external AI services.

## 10. Save and duplicate notebooks

Saving a notebook preserves its code, Markdown documentation and retained outputs.

It does not preserve the complete live computational state of its kernel.

When you reopen a notebook, previously saved outputs may still be visible even though the corresponding code has not been executed in the current kernel session.

Do not assume that a visible output necessarily corresponds to the current version of the code.

### Duplicate or version a notebook

When adapting an existing notebook, decide whether to preserve a separate copy or use Git history to retain the earlier version. Commit the original before modifying it.

You can duplicate a notebook using the Codespaces Explorer or the Bash `cp` command.

For example, from the root of your research repository:

```
cp analysis/notebooks/original.ipynb analysis/notebooks/revised.ipynb
```

Open the new notebook and make your modifications there.

This allows you to preserve the classroom investigation while developing a separate application to your own research materials.

You do not need a new file for every revision. Git preserves committed versions of the same notebook; use separate files when both analyses need to remain independently available.

## 11. Verify the reproducibility of your notebook

Before submitting a notebook or using its outputs as research evidence, verify that the computational procedure can be executed in a fresh kernel session.

### Restart the kernel

Use the **Restart** control in the notebook toolbar.

Restarting the kernel removes the variables and other computational state established through previous executions.

It does not delete your code, Markdown documentation or research files.

### Run all cells

Use the **Run All** control to execute the notebook from beginning to end.

Examine the resulting outputs.

Verify that:

- Required packages are available.
    
- Research materials can be located.
    
- Variables are defined before they are used.
    
- Analytical parameters correspond to the intended investigation.
    
- The notebook produces the expected observations.
    
- No unexpected errors occur.
    

Correct any problems and repeat the verification where necessary.

Save the executed notebook.

This procedure establishes that the notebook can be executed in your current computational environment. Reproducing the analysis elsewhere may also require access to the same research materials, package versions, linguistic resources and other dependencies.

## 12. Notebooks as research documentation

A computational notebook should allow you and other researchers to understand how an observation was produced.

Use Markdown cells to document relevant information, including:

- The analytical objective.
    
- The materials selected.
    
- The procedures and parameters used.
    
- The observations produced.
    
- Contextual evidence and methodological limitations.
    
- Relevant modifications and AI assistance.
    

Distinguish computational observations from scholarly interpretations.

A notebook containing executable code and numerical outputs does not automatically constitute a scholarly argument.

Your research documentation should explain how those outputs relate to the phenomenon under investigation.

## 13. Record your notebook through Git

Jupyter notebooks are files within your research repository and can be managed through our established Git workflow.

When you save a notebook, Git may detect changes to its code, Markdown cells, outputs or execution metadata.

Before committing:

- Verify that the notebook has been saved.
    
- Verify that the intended analytical procedures can be executed.
    
- Inspect the retained outputs.
    
- Remove sensitive or unnecessary outputs.
    
- Ensure that your virtual environment and temporary notebook checkpoints remain excluded from Git.
    

Only retain research materials and outputs that are appropriate for storage in your private repository.

Clearing an output does not remove sensitive information from earlier Git commits. Avoid committing such information in the first place.

Stage, commit and push the intended notebook files using the [established research workflow]({{ '/tutorials/git/research-workflow/' | relative_url }}).

## Further resources

- [Jupyter documentation](https://docs.jupyter.org/en/latest/)
    
- [Jupyter notebooks in Visual Studio Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)
    
- [Python environments and packages]({{ '/tutorials/python/environments/' | relative_url }})
    
- [Working with files in Codespaces]({{ '/tutorials/environment/bash/' | relative_url }})