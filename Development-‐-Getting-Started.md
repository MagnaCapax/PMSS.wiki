# Setting up Development Environment with GitHub

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Prerequisites](#2-prerequisites)
  - [2.1 Setting up PMSS](#21-setting-up-pmss)
  - [2.2 Setting up GitHub](#22-setting-up-github)
    - [2.2.1 Forking](#221-forking)
    - [2.2.2 Getting the SSH link](#222-getting-the-ssh-link)
- [3. Setting up the Development Environment](#3-setting-up-the-development-environment)
  - [3.1 Initializing Git](#31-initializing-git)
- [4. Contributing](#4-contributing)
  - [4.1 Creating a new local branch](#41-creating-a-new-local-branch)
  - [4.2 Making your change](#42-making-your-change)
  - [4.3 Staging and committing your changes](#43-staging-and-committing-your-changes)
  - [4.4 Opening a Pull Request](#45-opening-a-pull-request)

### 1. Introduction

This guide provides a complete, step-by-step process for setting up Git to start contributing to the PMSS.

### 2. Prerequisites

In order to start contributing to the PMSS, you must have the PMSS installed on your machine and a GitHub account set up.

- #### 2.1 Setting up PMSS

  You can visit our wiki for instructions on how to install PMSS:

  [Installing PM Software Stack](https://wiki.pulsedmedia.com/index.php/Installing_PM_Software_Stack)

- #### 2.2 Setting up GitHub

  - #### 2.2.1 Forking

    Go over to [https://github.com/MagnaCapax/PMSS](https://github.com/MagnaCapax/PMSS)
    Click on the 'Fork' button at the top of the repository page to create a new fork:

    ![creating_fork](https://i.imgur.com/EL97JHx.png)

  - #### 2.2.2 Getting the SSH Link

    Navigate to your newly forked repository and copy the SSH link:

    ![cloning_with_ssh](https://i.imgur.com/a33O7xw.png)

### 3. Setting up the Development Environment

- #### 3.1 Initializing Git

  Go to the root of your PMSS installation and initialize Git:

  ```
  git init
  ```

  If you don't have SSH public keys in your GitHub account, you can follow these instructions:

  [https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux)

  <br>
  Adding the forked repo as remote origin:

  ```
  git remote add origin [your-SSH-link]
  ```

  Fetching the branches and their respective commits:

  ```
  git fetch origin
  ```

  Resetting the current branch's HEAD to the last commit of the 'origin/main' branch.

  Note: this will discard all of your local commits to match parent repository's HEAD

  ```
  git reset --hard origin/main
  ```

### 4. Contributing

Before contributing, make sure you check out our general guidelines:

[https://github.com/MagnaCapax/PMSS?tab=readme-ov-file#contributions](https://github.com/MagnaCapax/PMSS?tab=readme-ov-file#contributions)

- #### 4.1 Creating a new local branch

  After picking the right issue, create a new branch:

  ```
  git checkout -b [name_for_branch]
  ```

- #### 4.2 Making your change

  ![making_changes](https://i.imgur.com/IGiJ32j.png)

- #### 4.3 Staging, committing and pushing your changes

  ##### Using the Command Line Interface (CLI):

  Staging/adding files:

  ```
  git add [your_changed_file(s)]
  ```

  Writing a commit message:

  ```
  git commit -m "[your_message]"
  ```

  pushing your changes:

  ```
  git push origin [branch_name]
  ```

  ##### Using the VS Code Git Extension:

  Stage/add the changed files

  ![staging](https://i.imgur.com/HePtORj.png)

  Write a descriptive commit message

  ![commit_msg](https://i.imgur.com/PwG3DPy.png)

  <br>

  ##### Afterwards, click on the 'Publish Branch' button to push your local branch upstream.

- #### 4.4 Opening a Pull Request

  On the main page of your forked repository, you will see a prompt like this

  ![create_pr](https://i.imgur.com/mDhM6Oq.png)

  After you press the "Compare & pull request" -button you can provide more details about your changes.

  ![finalizing_pr](https://i.imgur.com/oUeFmGP.png)

  Finally press the "Create pull request" -button.

#### Congratulations! You made a contribution!

---
