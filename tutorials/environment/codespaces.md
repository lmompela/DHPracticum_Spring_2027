---
layout: page
title: "Opening your research workspace in Codespaces"
permalink: /tutorials/environment/codespaces/
---
[← Tutorials]({{ '/tutorials/' | relative_url }})

**Session 3 · Beginner · Browser only**

GitHub Codespaces provides a cloud-based development environment in which you can work with your research files, write and execute code, install software and use Git.

Rather than installing and configuring these tools on your personal computer, you will access a remote Linux environment through your browser. The interface we will use is Visual Studio Code (VS Code), a widely used editor for programming and computational research.

## 1. Create your Codespace

Sign in to GitHub and open the private research repository you created in Session 1.

Make sure you are working in your research repository, not your public portfolio repository.

1. Select the green **Code** button.
    
2. Open the **Cloud** tab.
    
3. Under **Codespaces**, select **Create codespace on main**.


![Creating a Codespace from a GitHub repository]({{ '/public/images/tutorials/session-03/codespaces-create.png' | relative_url }})

GitHub will prepare your development environment and open VS Code in a new browser tab. This may take a few minutes when creating a Codespace for the first time.

We will initially use the default configuration. You do not need to configure a prebuild, create a custom development container or install additional software.

## 2. Authorize your workspace

When opening your workspace or accessing the terminal for the first time, VS Code may ask whether you trust the authors of the files in the repository.

![VS Code workspace trust notification]({{ '/public/images/tutorials/session-03/codespaces-trust.png' | relative_url }})

Since you are working in your own research repository, and provided you recognize and trust its contents, select **Trust Folder & Continue**.

This allows VS Code to execute code and enable development features within your workspace.

Be more cautious when opening repositories containing files or code from unfamiliar sources.

## 3. Discover the VS Code interface

Your Codespace should now display an interface similar to the one below. The files and folders will differ depending on the contents of your research repository.

![Overview of the VS Code interface in GitHub Codespaces]({{ '/public/images/tutorials/session-03/codespaces-interface.png' | relative_url }})

The interface consists of several components that we will progressively use throughout the semester.

|Component|Location|Purpose|
|---|---|---|
|**Activity Bar**|Far left|Provides access to different tools, including file navigation, search, source control and extensions.|
|**Explorer**|Left panel|Displays the files and folders in your research repository. Allows you to open, create, rename and organize files.|
|**Editor**|Central area|Allows you to view and modify documents, data files and code. Multiple files can be opened in separate tabs.|
|**Terminal**|Bottom panel|Allows you to interact with the remote Linux computer through written commands. We will use it to manage files, execute programs and work with Git.|
|**Chat**|Right panel, when visible|Provides access to integrated AI assistance through GitHub Copilot. Its use is optional.|
|**Status Bar**|Bottom edge|Displays information about your current workspace, Git branch, active file and editor configuration.|

Some panels may be hidden or arranged differently in your workspace. VS Code allows you to customize the interface according to your needs.

### Tools accessible through the Activity Bar

The vertical bar on the far left provides access to several important tools:

- **Explorer:** navigate and organize your research files.
    
- **Search:** search for text across the files in your workspace.
    
- **Source Control:** inspect modifications, create commits and synchronize your work with GitHub.
    
- **Run and Debug:** execute and investigate the behavior of programs.
    
- **Extensions:** install additional tools and functionality within VS Code.
    

You do not need to familiarize yourself with all these tools immediately. We will explore them as they become relevant to our research activities.

## 4. Stop and resume your Codespace

Unlike a conventional editor installed on your computer, a Codespace uses remote computing resources.

When you have finished working, visit [github.com/codespaces](https://github.com/codespaces), locate your Codespace and use its options menu to select **Stop codespace**.

Closing your browser tab does not necessarily stop the remote environment immediately.

When you return, reopen your existing Codespace rather than creating a new one. Your files and workspace configuration will normally be preserved.

### Managing computing resources

Personal GitHub accounts include a monthly allowance of Codespaces computing time and storage.

For this course:

- Use the default 2-core machine.
    
- Maintain one Codespace for your research repository initially.
    
- Stop your Codespace when you finish working.
    
- Monitor your computing and storage usage.
    
- Do not delete a Codespace containing work that has not been pushed to GitHub.
    

A stopped Codespace no longer consumes computing time, but its files and environment continue to consume storage.

## Before our next session

Make sure that you have successfully created a Codespace associated with your private research repository and that you can recognize the main components of the VS Code interface.

You do not need to modify files, execute commands or install software at this stage. We will explore these operations together during our next session.

Once your environment is ready, stop your Codespace.