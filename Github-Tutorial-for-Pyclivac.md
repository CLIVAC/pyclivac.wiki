# Introduction

## What is Git?

Git is a *version control system (VCS)* – a software utility that keeps
track of all the changes to your project files. It is designed for team
projects that often have multiple developers working on code in
parallel, but it can have benefits for sole-maintainer projects as well.
Git maintains a version history of the project files and keeps track of
every change by every contributor. Therefore, using a VCS makes it easy
to undo a change or revert to an earlier version of the project. It also
helps prevent concurrent work from conflicting so that multiple people
can safely edit the same files at the same time.

## What is GitHub?

GitHub is a web-based *repository hosting service* that provides remote
storage for your Git repositories. It is a third-party application that
"wraps and enhances" a VCS.

## What is a Git repository?

A repository (or *repo*) can be thought of as the storage container for
your project. A git repository contains a working copy of all the
project files (the *working directory*), as well as a complete copy of
the project’s version history and changes. The change history
(*repository*) files are stored in the hidden `.git` subdirectory, which
located in the root of the project directory.

# Getting Started

-   Install Git on your local machine. To check if Git is already
    installed, open a terminal and enter the command `git --version`. For example:

```bash
git --version 
git version 2.21.0
```

It’s recommended to use the latest version (currently 2.21.0), but
any version after 2.0 should work just fine. If Git is not installed
already, or if you want to upgrade to the latest version, then you
can follow the instructions to install Git
[here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

-   Create a GitHub account. Go to <https://github.com/> and create a
    free personal account. You can also sign up for GitHub’s Student
    Developer Pack [here](https://education.github.com/pack).

-   Configure your identity. Open a new terminal window and enter the
    following commands:
   

```bash
git config --global user.name "tessamontini" 
git config --global user.email "tmontini@ucsb.edu"
```

-   Create a parent directory on your local machine to store all of your git projects. For example: 

```bash
mkdir /home/<username>/repos
```

# Create a local git repository

-   In your folder, create a new project directory called **test-project**.


```bash
cd /home/<username>/repos 
mkdir test-project
```


-   Go into your project folder and add a local Git repository to the
    project by executing the following commands:


```bash
cd test-project 
git init
```

The `git init` command adds a new git repository to the current working
directory. Executing this command will create a new `.git` subdirectory in
**test-project**. It will also create a new master branch (more on branches later).
Generally, `git init` is a one-time command used during the initial set-up of a
new repository. However, if you happen to run `git init` in an existing git
repo, it will not override the existing `.git` configuration.

# Saving changes to the repository: the staging environment & the commit

-   Fundamental Git workflow: ***Edit → Stage → Commit***

## Edit your files in your current working directory

-   Here, we will add a new file to the **test-project** directory: 

``` bash
touch testfile.txt
```

At this point, files have been added and/or modified
inside a folder containing a git repo. Git will notice that changes
have been made, but it won’t officially track those changes unless
we explicitly put them into a commit.

-   Run the git status command to see modified files in the working
    directory. 

```bash
git status
``` 

`git status` shows you which changes have been staged,
which haven’t, and which files aren’t being tracked by Git.

## Stage your changes with `git add`

-   When you’re finished making changes to a file, or ready to save a
    copy of its current state, add the file to the staging environment
    using:

```bash
git add testfile.txt 
git status
```

-   The result of `git status` should now show that testfile.txt has been added to
    the staged environment. Any changes to files in the staged
    environment can be thought of as "pending changes", which have not
    been saved or *committed* yet.

-   You may continue making changes to other files and adding them to
    the staged environment until you’re ready to commit the staged
    changes to the project’s history.

## Commit staged content to the project history

-   Once you’re satisfied with the staged changes, you can commit the
    staged snapshot to project history using `git commit`. 

```bash
git commit -m "Message about this commit"
```

-   The `git commit` saves a snapshot or version of the project’s current state into
    the committed history. The committed history contains all of the
    project changes and historical versions. Commits can be thought of
    as project checkpoints that can be viewed or reverted to at any
    time.

-   To view your project’s committed history: 

```bash
git log
```

-   `git log` lists the project’s committed history, with options to filter it and
    search for specific changes. On the other hand, `git status` shows the current
    state of the working directory and staged area, but it does not show
    the committed history.

# Setting up the remote repository

## Create new repository on GitHub

-   GitHub will be used to host our remote repository. To set up a new
    repo on GitHub, log in and click the green ’+ New repository’ button
    on the GitHub home page.

-   Fill in the repository name (e.g., **test-repo**) and a brief description. Other set up options include changing the privacy settings, adding a license, and/or adding a `.gitignore` file (you can ignore these for now).

-   Once you click ’Create Repository’, GitHub will ask if you want to
    create a new repo from scratch or push an existing repo from the
    command line. Since we’ve already created a local repository, we’ll
    follow the second option to push our **test-project** repo onto GitHub.

-   At this point, GitHub will provide a Git URL that will be used to
    configure the connection between the local and remote repositories.

## Map the local repo to the remote repo

-   In your local repository, create a new connection to the remote repo
    you just created by using the `git remote` command:

```bash
cd  ~/repos/test-project 
git remote add <remote_name> <remote_repo_url>
```

-   The `<remote name>` is simply an alias that points to the `<remote_repo_url>`. Generally, `"origin"` is the alias used for the central, remote repository.

-   To view your remote connections to other repositories: 

```bash
git remote
```

## Push your commits to the remote repository

-   Use `git push` to upload the local repository content to the remote repository:

```bash
git push -u origin master
```

-  `origin` is the name of the remote repository and `master` is the local branch

-  `-u` sets `origin` as the upstream branch

# Cloning an existing repository

In the previous examples, we have been working in the locally-created **test-project**
repository. Now, we will begin working with an existing remote repository, **pyclivac**.

-   Clone an existing remote repository to your local machine using `git clone`

```bash
cd  ~/repos 
git clone <repository url>
```

-   The URL for the **pyclivac** GitHub repo is:
    <https://github.com/CLIVAC/pyclivac.git>

-   Executing the previous commands will create a new folder named **pyclivac** on your local machine that contains all of the contents of the central repository. The `git clone` command also automatically configures a remote connection with the alias that points back to the cloned repository (so you don’t need to run `git remote add`).

-   Like `git init`, `git clone`, is also a one-time command used when first creating the local repository.

# Syncing your local repo with the remote repo

## Upload content from local repo to remote repo

-   For this example, you may use the file **test.py** (located in your cloned
    pyclivac repository) to practice committing changes and uploading,
    or *pushing*, them to the central pyclivac repository on GitHub.

-  `cd` to the folder on your local machine and open the file named **test.py**:



```bash
cd  ~/repos/pyclivac 
emacs test.py
```


-   Add some lines of code and/or comments to **test.py**, then save your changes and exit.

-   Stage and commit your changes:

```bash
git status                                  # view current state of repo 
git add test.py                             # stage
changes git commit -m "Testing changes"     # commit changes 
git log                                     # view commit history
```

-   Push new commits to remote pyclivac repository using `git push`: 

```bash
git push origin master 
```

-   The *first* time you push to the remote repository, include the `-u` flag
    to set `origin/master` as the upstream branch:
    
```bash
git push -u origin master
```

-   Executing the previous command sets up a direct relationship between
    your local `master` branch and the remote `origin/master` branch (i.e., your local branch is now "tracking" the remote branch). Now on your local `master`, you can run `git push` and `git fetch` without any parameters and git will automatically know the upstream branch to push or fetch changes.

## Download content from remote repo to local repo

-   The `git fetch` and `git pull` commands are both used to download content from a remote repo into your local repository.

-  `git fetch` is considered the "safe version" – it downloads remote content to an isolated location and doesn’t force you to merge the changes into your local repo. Therefore, executing `git fetch` will have no effect on the work in your local repository. Fetched content is stored in a read-only branch (origin/master), which allows you to review commits before integrating them into your local repo.

-   `git pull` is considered the more aggressive way to download and sync content. The `git pull` command automatically executes a merge between the downloaded remote content and the active local repo, which can cause conflicts if you have pending changes. Basically, `git pull` combines the actions of `git fetch` and `git merge` into a single command.

-   The following commands walk through the typical workflow for
    synchronizing your local repository with the remote pyclivac
    repository using the preferred `git fetch` & `git merge` method:

```bash
git fetch origin            # fetches data from the remote origin/master 
git status                  # shows how many commits your local branch is behind, if any
git merge origin/master     # brings your local branch up-to-date (merge changes)  
```

-   To see what commits or changes have been added to origin/master
    BEFORE merging them into your local branch, use the following
    command: 
    
```bash
git log --oneline master..origin/master
```

The `<master>..<some-branch>` syntax is useful for comparing branches. Here, it will display all the commits on the remote `origin/master` that are not in our local `<master>`. The `--oneline` option condenses commits to a single line.

# Undoing changes

## Removing files from a git repository:  `git rm`

-   The `git rm` command is used to remove files or folders from a git
    repository. To remove a single file from the repository and delete
    it from the working directory: 
    
```bash
git rm <filename>
```

-   To remove a directory and all of its contents: 

```bash
git rm -r <directory>
```

-   To remove a file from your git repository *without* deleting the
    file from your local environment: 
```bash
git rm --cached <file>
```

-   The `git rm` command is not permanent. It only updates the staging
    environment and the working directory. The file removal is not
    enforced until a new commit is made and then `git push` is executed to remove the files from the remote repository.

-   The workflow for removing a file from a remote repository without
    deleting it from your local working directory is as follows:

```bash
git rm --cached testfile.txt 
git status 
git commit -m "removed testfile.txt"
git push origin
```

## Viewing old versions

-   To view an earlier state of the project:

```bash
git log --oneline       # list commit IDs and descriptions 
git checkout <ID>       # visit earlier state of the project 
git checkout master     # return to current state of the project
```

## Undoing commits:  `git reset` vs `git revert`

-   `git reset` is best used for undoing local private changes

-   `git revert` is best used for undoing shared public changes

## Setting up two-factor authentication for your repositories

-    Configure your github account for two-factor authentication using the instructions on [this page](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication).

-    Generate and add an ssh key to the ssh-agent on Great using the instructions on [this page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

-    Add the newly generated ssh-key to your github account using the instructions on [this page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account). 

-    If you cloned repos on Great previously using the HTTP method, you will need to change those repositories to ssh. Learn more about the difference between ssh and HTTP methods [here](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories). To do this, go into your repository on Great, and type:

```
git remote set-url origin git@github.com:<Username>/<Project>.git
```

# References and useful tutorials

1.  Git Reference Manual:  
    <https://git-scm.com/docs>

2.  Atlassian Git Tutorial:  
    <https://www.atlassian.com/git/tutorials>

3.  Sridhar, Aditya. "An introduction to Git: what it is, and how to use
    it":  
    <https://medium.freecodecamp.org/what-is-git-and-how-to-use-it-c341b049ae61>

4.  Interactive Git Cheatsheet:  
    <http://ndpsoftware.com/git-cheatsheet.html#loc=remote_repo;>

5.  GitHub Cheat Sheet
    ([pdf](https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf))

6.  Software Carpentry Version Control with Git Workshop
    <http://swcarpentry.github.io/git-novice/>