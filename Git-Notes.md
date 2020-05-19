# Git Notes
## Background
Git becomes more popular recently. However, there are always environments where you can not use git. For example, a historical project uses SVN and not easy to change to Git. But I still want to use Git. So I am going to write down how I use Git locally as a Code Version control and trace tool without pushing your code to a remote server.

## Prerequisite
Go to [the Git website](https://git-scm.com/downloads) to download and install it.

## Overview
I am going to talk about how to create your own git repository on your local directories, such as your local machine or your USB driver. Then I will describe how to use it by two scenarios, new project and existed project. In the end, I will mention how to write a note when you commit and [common usage of git commands](#git-common-usage).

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

Go to another computer folder where you want to continue the project.
```sh
git clone <~/server_repo/demo.git>
cd demo
git status
```
Now you can work on the computer for the project.

In USB/Local computers, on a single computer, nothing special is needed. Run `git init` in your desired directory and work with Git as you normally would.
1. Create a 'remote' repository:
```sh
$ git init --bare /mnt/Stick/Repositories/git_demo.git
```
2. In computer 1, push everything to it:
```sh
$ cd ~/git_demo
$ git remote add usb /mnt/Stick/Repositories/git_demo.git
$ git push usb master
```
3. In computer 2, well, same as always.
```sh
$ git remote add usb /mnt/Stick/Repositories/git_demo.git
$ git pull usb
```
Ref: https://superuser.com/questions/1367571/using-git-across-multiple-systems-without-network-access
Internal server with SSH, go to the link to see.

## How to Write a Git Commit Message

There are no actual rules for writing a Git commit message. But for easy reading afterwards, keep the commit messages within a concise and consistent form will make your life easier.

[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

## Git common usage
When I use git for my projects, the following actions will usually occur.
```sh
# start using git in the project
git init     # initialise git
git add .    # add the files that you want to track
git commit -m "init <project name>"  # first commit
git push     # this is an option. 
```
Note: git push action, it depends on if you want to share the project or just develop the project on the machine. If you would share the project, you can use public git repository like github, or you want to bring the project to your other machines and continues to work on it, you can check above out.
If you won't share the project, you don't need to do git push and git pull actions. So your project will remind in the folder on your machine.

After change or develop code, I will do the following git actions.
```sh
git status    # just check how many files I have changed
git add .     # add all changed files
git commit    
# note: I did not use the -m, because I will write a long git commit 
# message to describe what I have changed in this git commit. 
# Check out the last section, How to Write a Git Commit Message.

# option 1
# share or backup your code on a public repository.
# use github

# option 2
# share or backup your code on local storage.
# check out the previous sections

# Again, git push and git pull actions are for sharing or backup your code,
# if you don't need it, you don't have to do it.
```

### Git Jump around your commits
It will happen that you develop a project after a while, you might mess up some code. So you would like to jump back to a specific commit.
Use `git log`.
```sh
git log
# you will see below.
commit f85a5ecc2b50013b85f6aabc3a136941d6374add (HEAD -> master, origin/master, origin/HEAD)
Author: hugh <hcsgzh@gmail.com>
Date:   Thu Sep 5 18:11:29 2019 +1200

    existed_code day hi back

commit 97fdb7e586c3b80e0c6e5a932881e8ba273fb59c
Author: hcsgzh <hcsgzh@gmail.com>
Date:   Thu Sep 5 18:09:46 2019 +1200

    tnt new say hi

commit ceea981492aab3e1160bb025630b56a01067b052
Author: hugh <hcsgzh@gmail.com>
Date:   Thu Sep 5 18:04:16 2019 +1200

    init git
```

Use `git checkout <commit-sha>`.
```sh
git checkout 97fdb7e586c3b80e0c6e5a932881e8ba273fb59c

# result will be
Note: checking out '97fdb7e586c3b80e0c6e5a932881e8ba273fb59c'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by performing another checkout.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the checkout command again. Example:

  git checkout -b <new-branch-name>

HEAD is now at 97fdb7e tnt new say hi
```

Then you can work on from there.
Or you want to jump back to the latest commit.
```sh
git checkout master
# result will be below.
Previous HEAD position was 97fdb7e tnt new say hi
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
```
--------

You can `stash` (save the changes in temporary box) then, back to `master` branch HEAD.
```sh
$ git add .
$ git stash
$ git checkout master
```
-------
Jump Over Commits Back and Forth:

 - Go to a specific `commit-sha`.
```sh
$ git checkout <commit-sha>
```
 - If you have uncommitted changes here then, you can checkout a new branch, Add, Commit, Push the current branch to the remote.
```sh
# checkout a new branch, add, commit, push
$ git checkout -b <branch-name>
$ git add .
$ git commit -m 'Changes in the commit'
$ git push origin HEAD        # push the current branch to remote 

$ git checkout master         # back to master branch now
```
 - If you have changed in the specific commit and don't want to keep the changes, you can do `stash` or `reset` then checkout to `master` (or, any other branch).
```sh
# stash
$ git add -A
$ git stash
$ git checkout master

# reset
$ git reset --hard HEAD
$ git checkout master
```
 - After checking out a specific commit if you have no uncommitted change then, just back to `master` or `other` branch.
```sh
$ git status          # see the changes
$ git checkout master

# or, shortcut
$ git checkout -      # back to the previous state
```
## Reference
[Git checkout](https://stackoverflow.com/questions/42082338/git-checkout-switching-back-to-head/42082377)