# Git Notes
## Background
Git becomes more popular recently. However, there are always environments where you can not use git. For example, a historical project uses SVN and not easy to change to Git. But I still want to use Git. So I am going to write down how I use Git locally as a Code Version control and trace tool without pushing your code to a remote server.

## Prerequisite
Go to [the Git website](https://git-scm.com/downloads) to download and install it.

## Overview
I am going to talk about how to create your own git repository on your local directories, such as your local machine or your USB driver. Then I will describe how to use it by two scenarios, new project and existed project. In the end, I will mention how to write a note when you commit.

## Create a git repo

I am going to create a git repo using `git init --bare` in a directory in my machine. FYI: [What is a bare repository](http://www.saintsjd.com/2011/01/what-is-a-bare-git-repository/)

I can create a folder named `server_repo` and then open a terminal in this folder.
```sh
# note: this will make the folder as a repo
git init --bare  

# I would go with this
git init demo.git --bare

# this will create a folder name demo.git inside the folder 'server_repo'
# this way will allow me to create more git repositories in the folder 'server_repo'
# I will use demo.git afterwards
```

Now I create a git repo in ~/server_repo/demo.git

## Use the git repo
### New project
Go to my workspace, and use `git clone ~/server_repo/demo.git` to get the repo.
Then I can use the following git commands.

 - `git status`
 - `git add .`
 - `git commit`
 - `git push <~/server_repo/demo.git>`
 - `git pull <~/server_repo/demo.git>`

### Existed project
But I already have an existed project. I go to my project folder.

```sh
git init
git status
git add .
git commit -m "init git"
git push <~/server_repo/demo.git> master
```

Then I can use the git commands.

## How to Write a Git Commit Message

There are no actual rules for writing a Git commit message. But for easy reading afterwards, keep the commit messages within a concise and consistent form will make your life easier.

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)