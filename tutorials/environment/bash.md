---
layout: page
title: "Bash and research file management"
permalink: /tutorials/environment/bash/
---
---

[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 4 · Beginner · GitHub Codespaces**

In previous sessions, we used the Codespaces Explorer to create and organize research documents.

In this tutorial, we will learn how to interact with those same files and directories through the terminal.

These operations will provide the foundations for working with research corpora, computational tools and programming environments throughout the semester.

## 1. Understanding the terminal and Bash

Open the Codespace associated with your private research repository.

The Explorer provides a graphical interface through which you can navigate directories, open files and organize your materials.

The terminal provides a text-based interface through which you can perform operations by entering commands.

Bash is a command-line shell that interprets these commands and interacts with the Linux operating system running in your Codespace.

You do not need to install Bash on your personal computer.

Regardless of whether you use Windows or macOS, the commands in this tutorial are executed within your remote Linux environment.

Open the terminal using **Terminal → New Terminal** if it is not already visible.

## 2. Understanding the structure of a command

A command often consists of three components:

```
head -n 20 sample.txt
```

|Component|Function|
|---|---|
|`head`|The command or program to execute.|
|`-n 20`|An option specifying how the command should operate.|
|`sample.txt`|The file on which the command operates.|

In this example, the command displays the first twenty lines of a file.

Not every command requires options or arguments.

Commands and filenames are generally case-sensitive in Linux. A file named `Sample.txt` is not necessarily the same file as `sample.txt`.

## 3. Navigating your workspace

### Identify your current location

Enter:

```
pwd
```

The command stands for _print working directory_.

It displays the path of the directory in which you are currently working.

In Codespaces, your repository will normally be located within `/workspaces/`.

The exact path depends on the name of your repository.

### Examine the contents of a directory

Enter:

```
ls
```

This lists the files and directories in your current working directory.

Compare the output with the contents displayed in the Explorer.

You can request additional information:

```
ls -l
```

You can also include hidden files and directories:

```
ls -la
```

The `.git` directory, for example, contains information used by Git to manage the repository's version history.

You should not manually modify its contents.

### Move between directories

The `cd` command stands for _change directory_.

For example:

```
cd research
```

This moves your terminal into the `research` directory, provided that it exists within your current directory.

Enter `pwd` again to examine your new location.

To return to the parent directory:

```
cd ..
```

The two periods refer to the directory immediately above your current location.

To return to the root of your Git repository from any directory within it:

```
cd "$(git rev-parse --show-toplevel)"
```

We will use this command when we need to return to the repository root before recording changes through Git.

## 4. Understanding file paths

A file path identifies the location of a file or directory.

Consider the following repository structure:

```
research-repository/
├── README.md
├── exercises/
│   └── 02/
│       ├── raw/
│       │   └── tolstoy.txt
│       └── derived/
└── research/
    ├── manifesto.md
    └── proposal.md
```

If your terminal is located at the repository root, the relative path to your proposal is:

```
research/proposal.md
```

If your terminal is already located within the `research` directory, the relative path is simply:

```
proposal.md
```

Both paths can refer to the same file, depending on your current working directory.

### Absolute and relative paths

An absolute path identifies a location starting from the root of the filesystem.

For example:

```
/workspaces/research-repository/research/proposal.md
```

A relative path identifies a location in relation to your current working directory.

Relative paths are particularly useful in collaborative research because they allow documents and computational procedures to refer to files without depending on a particular user's complete filesystem path.

|Symbol|Meaning|
|---|---|
|`/`|Root of the filesystem when used at the beginning of a path; separates directory names within a path.|
|`.`|Current directory.|
|`..`|Parent directory.|
|`~`|Your home directory.|

Your home directory is not necessarily the root of your research repository.

### Paths containing spaces

If a filename or directory name contains spaces, enclose the path in quotation marks.

```
cd "Research Materials"
```

For research files, descriptive names without spaces are often easier to use in computational procedures.

For example:

```
migration-narrative-01.txt
```

## 5. Creating and organizing files

### Create a directory

The `mkdir` command creates a directory.

```
mkdir -p exercises/02
```

The `-p` option creates any necessary parent directories and avoids an error if the directory already exists.

You can create multiple directories with one command:

```
mkdir -p exercises/02/raw exercises/02/derived
```

Examine the resulting structure in the Explorer.

### Create a file

The `touch` command can create an empty file if it does not already exist.

```
touch exercises/02/README.md
```

You can then open the file in the Codespaces editor and add content.

If the file already exists, `touch` updates its timestamps rather than erasing its contents.

You can also create files directly through the Explorer.

### Copy a file

The `cp` command copies a file.

```
cp raw/tolstoy.txt derived/working.txt
```

The first path identifies the source file. The second identifies the destination.

This example assumes that your current working directory is `exercises/02`.

The source file remains in its original location.

Creating working copies allows us to experiment with transformations while preserving the materials as obtained.

### Move or rename a file

The `mv` command moves or renames a file.

```
mv derived/working.txt derived/tolstoy-working.txt
```

Unlike `cp`, this operation does not retain a separate copy under the previous filename.

Both `cp` and `mv` may overwrite existing destination files. Inspect your files before executing these commands.

Use the `-i` option if you want the command to ask before overwriting an existing file.

### Remove a file

The `rm` command removes files.

For example, create a disposable file:

```
touch disposable.txt
```

Then remove it:

```
rm -i disposable.txt
```

The `-i` option asks you to confirm the deletion.

Files removed through Bash do not normally pass through a recycle bin.

Git may allow you to recover previously committed files, but it cannot recover every file that has been deleted.

Never experiment with broad deletion commands on research materials.

## 6. Inspecting digital files

Before transforming or analyzing research materials, we need to understand their properties.

The following examples assume that you have obtained a text named `tolstoy.txt` and that your terminal is located in `exercises/02`.

### Identify the apparent file format

```
file raw/tolstoy.txt
```

The `file` command examines the contents of a file and attempts to identify its type.

It may also provide information about character encoding.

This is useful because a filename extension does not necessarily establish the actual format of a file.

However, the output is an estimate, not proof that every character or structural feature has been correctly encoded.

### Display the beginning of a file

```
head -n 20 raw/tolstoy.txt
```

This displays the first twenty lines.

It can help identify headers, bibliographic information, editorial introductions or licensing notices.

### Display the end of a file

```
tail -n 20 raw/tolstoy.txt
```

This displays the last twenty lines.

It can help identify closing sections, appendices or additional information that may not belong to the primary research material.

### Display the complete contents of a file

```
cat derived/sample.txt
```

The `cat` command displays the contents of a file.

It is useful for relatively short documents.

For longer files, use:

```
less raw/tolstoy.txt
```

The `less` command allows you to navigate through a document without displaying its entire contents at once.

Use the arrow keys or space bar to navigate and press `q` to exit.

### Examine basic textual properties

```
wc -l -w -c raw/tolstoy.txt
```

The `wc` command reports counts associated with a file.

|Option|What is counted|
|---|---|
|`-l`|Newline characters.|
|`-w`|Whitespace-delimited words.|
|`-c`|Bytes.|
|`-m`|Characters according to the current locale.|

These measurements describe properties of the digital representation.

They are not necessarily equivalent to linguistically or culturally meaningful analytical units.

For example, a file containing an entire electronic edition may include licensing notices, editorial introductions and other materials that should not necessarily contribute to a literary word count.

## 7. Creating new representations

Many commands display their results in the terminal.

We can also direct those results into new files.

### Redirect output

Consider:

```
head -n 20 raw/tolstoy.txt
```

This displays the first twenty lines of the document.

To save those lines in a separate file:

```
head -n 20 raw/tolstoy.txt > derived/sample.txt
```

The `>` symbol redirects the output into the specified file.

If that file already exists, its previous contents will be overwritten.

### Append output

To add the last twenty lines of the source document to the existing sample:

```
tail -n 20 raw/tolstoy.txt >> derived/sample.txt
```

The `>>` symbol appends the output rather than replacing the existing contents.

Inspect the result:

```
cat derived/sample.txt
```

These operations allow us to produce new research files through explicit, repeatable procedures.

Always direct transformed outputs to an appropriate working or derived location rather than overwrite your source files.

### Work with multiple files

The `*` symbol is a wildcard that can match multiple filenames.

For example:

```
ls derived/*.txt
```

This lists matching text files within the `derived` directory.

Wildcards become useful when working with larger collections of documents.

However, they may match more files than you intend. Inspect the matches before performing operations that modify or remove files.

## 8. Acquiring research materials

There are two principal ways of transferring permitted digital research materials into your Codespace.

### Method 1 — Download and upload

Locate the material through its original website or digital collection.

Download the appropriate file using your browser.

In the Codespaces Explorer, locate the directory in which the file should be stored.

Use the upload option or drag the downloaded file into the appropriate directory.

Verify that the file appears in the Explorer and can be accessed through the terminal.

This approach is particularly useful when a website provides an interactive download interface.

### Method 2 — Download directly through the terminal

When a resource provides a permitted direct download URL, you can use `curl`.

The general structure is:

```
curl -L --fail -o raw/document.txt 'DIRECT_DOWNLOAD_URL'
```

Replace `DIRECT_DOWNLOAD_URL` with the actual download URL.

|Component|Function|
|---|---|
|`curl`|Transfers data from a specified URL.|
|`-L`|Follows redirects.|
|`--fail`|Reports an error for unsuccessful HTTP responses.|
|`-o raw/document.txt`|Specifies the destination filename.|

The URL must identify an appropriate downloadable resource.

A website's landing page and the URL of a downloadable document are not necessarily the same.

After downloading a file, inspect it:

```
file raw/document.txt
head -n 10 raw/document.txt
```

A successful download does not guarantee that you have obtained the intended material. For example, a server may return an HTML page instead of the expected plain-text document.

Always respect the resource's access policies and conditions of use.

Do not automate large numbers of requests without verifying that such access is permitted.

## 9. Preserve and document your research materials

Throughout the semester, we will distinguish source files from derived research materials.

```
research/corpus/
├── README.md
├── metadata.tsv
├── raw/
└── derived/
```

The `raw` directory contains materials as obtained from their sources.

The `derived` directory contains materials produced through subsequent transformations.

The accompanying documentation explains where the materials came from, how they were selected and what operations were performed.

Before committing files to Git, verify that they are appropriate for storage in your research repository.

Restricted, confidential or sensitive materials may not be appropriate for GitHub or Codespaces, even when your repository is private.

Consult the instructor when alternative storage arrangements are necessary.

## 10. Command reference

|Command|Function|
|---|---|
|`pwd`|Display the current working directory.|
|`ls`|List files and directories.|
|`cd`|Change the working directory.|
|`mkdir`|Create directories.|
|`touch`|Create an empty file or update timestamps.|
|`cp`|Copy files.|
|`mv`|Move or rename files.|
|`rm`|Remove files.|
|`file`|Estimate a file's type.|
|`head`|Display the beginning of a file.|
|`tail`|Display the end of a file.|
|`cat`|Display or concatenate file contents.|
|`less`|Navigate through a text file.|
|`wc`|Count selected properties of a file.|
|`curl`|Transfer data from a URL.|

You do not need to memorize every command or option.

To obtain additional information about a command, you can often use:

```
ls --help
```

Replace `ls` with the command you wish to investigate.

For more extensive documentation, consult the relevant manual where available:

```
man ls
```

Press `q` to exit the manual.

## Further resources

Milligan, Ian, and James Baker. “[Introduction to the Bash Command Line](https://programminghistorian.org/en/lessons/intro-to-bash).” _The Programming Historian_, 2014.

This tutorial provides additional explanations and examples of command-line operations.

You do not need to configure a local Bash environment. All the operations required for this course can be performed within GitHub Codespaces.