---
layout: page
title: "Python environments and packages"
permalink: /tutorials/python/environments/
---
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 6 · Beginner · GitHub Codespaces**

Throughout the remainder of the semester, we will use Python to develop computational procedures for investigating our research materials.

Before we can begin, we need to configure a Python environment containing the libraries required for our computational work.

We will establish this environment within the Codespace associated with your private research repository and progressively extend it as we encounter new computational methods.

You do not need to install Python on your personal computer or create a new Codespace.

## 1. Understanding the Python environment

Python is a programming language. A Python interpreter reads and executes instructions written in that language.

Much of Python's functionality comes from libraries and packages that provide reusable computational procedures.

For example, rather than independently developing a procedure for identifying words in a text, we can use an existing language-processing library.

|Component|Function|
|---|---|
|Python|Programming language used to define computational procedures.|
|Python interpreter|Executes instructions written in Python.|
|Library|Provides reusable computational functionality.|
|Package|A distributable collection of Python code and associated resources.|
|pip|Installs and manages Python packages.|
|Virtual environment|Provides an isolated environment for a project's Python packages.|
|Dependencies|Packages required for particular computational procedures to function.|

A virtual environment allows us to manage the packages associated with a research project without modifying the general Python environment of the operating system.

This is particularly useful when different projects require different packages or package versions.

## 2. Locate your computational workspace

Open the Codespace associated with your private research repository.

Open the terminal using **Terminal → New Terminal** if it is not already visible.

Check your current working directory:

```
pwd
```

You should be located at the root of your research repository.

If necessary, return to the repository root:

```
cd "$(git rev-parse --show-toplevel)"
```

Check which version of Python is available:

```
python3 --version
```

Codespaces generally provides Python as part of its default computational environment.

The precise version may vary depending on the configuration of your Codespace.

If Python is unavailable or the installed version is incompatible with the required packages, consult the instructor.

## 3. Create a virtual environment

From the root of your research repository, execute:

```
python3 -m venv .venv
```

This command creates a virtual environment in a directory named `.venv`.

|Component|Meaning|
|---|---|
|`python3`|Executes the available Python 3 interpreter.|
|`-m venv`|Runs Python's built-in virtual environment module.|
|`.venv`|Specifies the directory in which the environment will be created.|

The directory contains a Python executable, package installation locations and configuration files associated with the environment.

The initial period in `.venv` is a conventional way of naming hidden directories in Linux.

You can verify its existence using:

```
ls -la
```

You only need to create this environment once, unless it is subsequently deleted or needs to be reconstructed.

Do not manually modify the files contained in `.venv`.

## 4. Activate your virtual environment

Creating an environment does not automatically activate it in your terminal.

Execute:

```
source .venv/bin/activate
```

Your terminal prompt should now generally begin with:

```
(.venv)
```

This indicates that the virtual environment is active in the current terminal.

Verify which Python interpreter is being used:

```
which python
```

The resulting path should point to the Python executable inside your repository's `.venv/bin/` directory.

You can also verify the interpreter using Python itself:

```
python -c "import sys; print(sys.executable)"
```

Both commands help establish which computational environment is currently being used.

This distinction will become important when we begin working with Jupyter notebooks.

## 5. Install the required packages

For Session 6, we will use three Python packages.

|Package|Purpose|
|---|---|
|`nltk`|Natural language processing and corpus-analysis procedures.|
|`spacy`|Language-specific tokenization and linguistic processing.|
|`ipykernel`|Allows our Python environment to execute Jupyter notebook code.|

With your virtual environment active, execute:

```
python -m pip install nltk spacy ipykernel
```

The installation may take several minutes.

During installation, pip may download additional packages required by these three packages. These are their dependencies.

You do not need to install each dependency individually.

### Understanding package installation

We use:

```
python -m pip install
```

rather than simply:

```
pip install
```

Both forms can install packages, but the first explicitly invokes pip through the currently selected Python interpreter.

This helps ensure that packages are installed into the intended environment.

Do not use `sudo pip install` or install packages globally for this course.

### Verify the installation

Execute:

```
python -c "import nltk, spacy, ipykernel; print('Installation successful')"
```

If all three packages can be imported, the terminal should display:

```
Installation successful
```

This verifies that the packages are available to the Python interpreter currently being used.

You will learn more about imports and the functionality of these packages during Session 6.

## 6. Python environments and Git

Your virtual environment may contain hundreds or thousands of files.

These files do not need to be included in your Git repository.

Instead, we will record the information necessary to reconstruct the environment.

|File or directory|Include in Git?|
|---|---|
|Python scripts (`.py`)|Yes|
|Jupyter notebooks (`.ipynb`)|Yes, where appropriate|
|`requirements.txt`|Yes|
|`.gitignore`|Yes|
|`.venv/`|No|
|`__pycache__/`|No|
|`.ipynb_checkpoints/`|No|

### Configure your `.gitignore` file

At the root of your research repository, locate or create a file named:

```
.gitignore
```

A `.gitignore` file specifies files and directories that Git should generally exclude from tracking.

Open the file in the Codespaces editor and add the following entries:

```
# Python virtual environment
.venv/

# Python-generated files
__pycache__/
*.pyc

# Jupyter-generated checkpoints
.ipynb_checkpoints/
```

If your repository already contains a `.gitignore` file, preserve its existing contents and add the missing entries.

Save the file.

Check the state of your repository:

```
git status
```

Your `.venv` directory should not appear among the untracked files.

If it has already been committed to Git, consult the instructor. Adding an entry to `.gitignore` does not automatically remove previously tracked files.

## 7. Document your computational environment

Computational reproducibility requires more than preserving the code used to perform an analysis.

Different versions of Python packages may implement different procedures or produce different results.

We therefore need to document the environment in which our computational work takes place.

### Examine installed packages

With your virtual environment active, execute:

```
python -m pip list
```

This displays the installed packages and their versions.

You may notice considerably more packages than the three you explicitly installed.

These additional packages are dependencies or supporting components of the environment.

### Create a requirements file

If your research repository does not already contain a `requirements.txt` file, execute:

```
python -m pip freeze > requirements.txt
```

Recall from our introduction to Bash that `>` redirects the output of a command into a file.

Here, we are saving a list of installed Python packages and their versions.

Open `requirements.txt` in the Codespaces editor.

You will see entries following a structure similar to:

```
package-name==version
```

The actual package names and version numbers will depend on your installation.

The requirements file provides a record of the installed package versions that can help reconstruct a compatible environment.

If a requirements file already exists, inspect it before replacing it. It may contain dependencies associated with other research procedures.

### Document the Python version

Execute:

```
python --version
```

Record the Python version in your research repository's README.

You can also record information about the computational platform:

```
python -c "import platform; print(platform.platform())"
```

For example, your README could contain a section entitled:

```
## Computational environment

- Environment: GitHub Codespaces (Linux)
- Python version: [installed version]
- Python dependencies: requirements.txt
```

Replace the placeholder with your actual Python version.

A requirements file does not capture every property of a computational environment, but it provides an important foundation for reproducibility.


## 8. Working with your environment throughout the semester

### When you reopen Codespaces

Your virtual environment normally remains available when you stop and resume the same Codespace.

You do not need to recreate it or reinstall its packages.

However, a new terminal may not automatically activate the environment.

From the repository root, execute:

```
source .venv/bin/activate
```

Verify that the environment is active before installing additional packages or executing Python scripts.

### When you install additional packages

As we encounter new computational methods, you may need to extend your environment.

The general procedure is:

```
python -m pip install PACKAGE_NAME
```

Replace `PACKAGE_NAME` with the name of the required package.

Verify that the installation was successful.

Review and update your requirements file when you intentionally modify the project's dependencies.

Record meaningful changes through Git.

### When you finish working

You can leave the active virtual environment by executing:

```
deactivate
```

This does not delete the environment or uninstall its packages.

You can activate it again whenever necessary.

Remember to stop your Codespace when you have finished working.

## 9. Reconstructing your computational environment

If you create a new Codespace, lose your existing environment or need to reproduce your computational procedures elsewhere, your requirements file can help you reconstruct the environment.

From the root of your research repository, using a compatible Python version, execute:

```
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

The `-r` option instructs pip to read the package requirements from the specified file.

This procedure illustrates why we preserve the dependency specifications rather than the installed virtual environment itself.

You should not perform these steps again if your existing environment is functioning correctly.


## 12. Record your configuration through Git

Before Session 6, preserve your environment configuration in your private research repository.

From the repository root, inspect your changes:

```
git status
```

Stage the configuration and documentation files:

```
git add .gitignore requirements.txt README.md
```

Review the staged changes:

```
git diff --staged
```

Commit and push your work:

```
git commit -m "Configure Python research environment"
git push origin main
```

Verify that the configuration files are available in your private repository on GitHub.

The `.venv` directory should remain in your Codespace and should not appear in your GitHub repository.

## Before Session 6 — Checkpoint

- I have created a Python virtual environment in my existing research Codespace.
    
- I know how to activate the environment.
    
- I have installed and verified NLTK, spaCy and ipykernel.
    
- I have configured my `.gitignore` file.
    
- I have recorded my package versions in `requirements.txt`.
    
- I have documented my Python version.
    
- I have committed and pushed the configuration files.
    
- I have stopped my Codespace.
    

You do not need to begin writing Python programs or experimenting with language-processing procedures before class.

We will begin using this environment during Session 6.

## Further resources

- [Python — Virtual environments](https://docs.python.org/3/library/venv.html)
    
- [pip — User guide](https://pip.pypa.io/en/stable/user_guide/)
    
- [spaCy — Documentation](https://spacy.io/usage)
    
- [NLTK — Documentation](https://www.nltk.org/)
    
- [Jupyter notebooks for computational research]({{ '/tutorials/python/jupyter/' | relative_url }})