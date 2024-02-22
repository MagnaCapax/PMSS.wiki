# Setting up Development Environment with GitHub

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Prerequisites](#2-prerequisites)
  - [2.1 Setting up PMSS](#21-setting-up-pmss)
  - [2.2 Setting up GitHub](#22-setting-up-github)
    - [2.2.1 Forking](#221-forking)
    - [2.2.2 Getting the SSH link](#222-getting-the-ssh-link)
- [3. Setting up Development Environment](#3-setting-up-development-environment)

### 1. Introduction

This is a complete step-by-step guide on how to set up Git to start contributing to the PMSS.

### 2. Prerequisites

In order to start contributing to the PMSS, you need to have the PMSS installed on your machine and a GitHub account set up.

- #### 2.1 Setting up PMSS

  You can visit our wiki for instructions on how to install PMSS:

  [Installing PM Software Stack](https://wiki.pulsedmedia.com/index.php/Installing_PM_Software_Stack)

- #### 2.2 Setting up GitHub

  - #### 2.2.1 Forking

    Go over to [https://github.com/MagnaCapax/PMSS](https://github.com/MagnaCapax/PMSS)
    Click on the 'Fork' button at the top of the repository page to create a new fork:

    ![creating_fork](imgs/creating_fork.png)

  - #### 2.2.2 Getting the SSH Link

    Head over to your newly made forked repository and copy the ssh link:

    ![cloning_with_ssh](imgs/copy_ssh.png)

### 3. Setting up Development Enviroment

- #### 3.1 Initializing Git

  Go to root of your PMSS installation and initialize Git:

  ```
  git init
  ```

  If you don't have SSH public keys in your github account, you can follow these instructions:

  [https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account?platform=linux)

  <br>
  Adding the forked repo as remote origin:

  ```
  git remote add origin [your-ssh-link]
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