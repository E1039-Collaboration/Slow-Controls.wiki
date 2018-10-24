## Git tutorial

Git is a distributed version control system for source code and package management. I will go thorough setting up a new repository from a local working directory. This tutorial is written with the idea that you have already created an account and repository on github. For more information check out:

<a title="GitHub" href="http://https://github.com/">GitHub</a>

### Pushing to a newly created repository

On a local machine change into the working directory of your software, which I have named octocat:

`cd octocat/`

In order to initialize the working directory as a git repository,

`git init `

and then add all the code we want tracked (in this case everything in the directory)

`git add * `

This could be changed to

`git add <file1 .... file n>`

if you wanted to track only a few files in a directory. You can determine what is being tracked using the command `git status`.

When setting up a new git repository it is good (but optional) to adds some user information:

`git config --global user.name "octocat"`

`git config --global user.email octocat@email.com`

Next we need to add an alias to a remote repository we would like to sync with. This connects a remote repository like the one you just created to your local code base.

`git remote add octocat https://github.com/octocat/octocat.git`

You can also set this up through ssh to a host, details can be found here:

<a href="http://https://help.github.com/articles/using-ssh-agent-forwarding">git-hub help</a>

After making revisions to your code you can commit changes using:

`git commit -am "Commit message"`

Here <em>-a</em> tells git to include all changes to the code at once and the <em>-m</em> option allows you to post a commit message. Using this command will prepare to commit all local changes in your working directory. Once you are ready to add the changes to your remote repository you can use:

`git push octocat master`

The syntax here is <em> git push [alias] [branch] </em>. 

### Updating a local repository copy

In the case that you have already gotten a copy of the slow controls repository, you can update your local version to be inline with the most current repository using the pull command.

`git pull origin master`

Note that if you do this with uncommitted changes to your local copy, those changes will be overridden. 

### Pulling a fresh copy of a repository

To pull a fresh copy of a repository you can use the clone command. This will make a local clone of the most recent version of the repository on you local machine.

`git clone <url-to-git-repository.git>`

For example to clone the slow controls repository you would got to your favorite linux terminal, navigate to the local directory where you would like to the repository to live and use

`git clone https://github.com/E1039-Collaboration/Slow-Controls.git`.

If the clone was successful, a new sub-directory appears on your local drive. This directory has the same name as the repository that you cloned. The clone contains the files and metadata that git requires to maintain the changes you make to the source files.
