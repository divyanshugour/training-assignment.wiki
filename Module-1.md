# GitHub
**_1. Configuration - Git config_**: The git config command is a convenience function that is used to set Git configuration values on a global or local project level. Git config helps us to create a powerful, customized Git workflow. The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:
1. Local
2. Global
3. System

Some basic commands used with git config:

`git config --local`
`git config --global`
`git config --system`
`git config --local --edit`
`git config --global color.ui false`
`git config --global alias.last 'log -1 HEAD'`

**_2. Repository_**: Repositories in git contain a collection of files of various different versions of a Project. Command to initialize a new repository is `git init`. Command to clone a repository on local device is `git clone https://github.com/libgit2/libgit2`. Command to add files in the repository is `git add` 

Note: SVN(Apache Sub Version) is also a version control system like git but SVN is centralised and git is decentralised.

**_3. Commit_**: The git commit command captures a snapshot of the project's currently staged changes. Git commit is different from SVN commit. SVN Commit make changes in the central repo whereas git commit captures a snapshot of current changes that are made in the files that are staged. Some basic command that we use with git commit are:

`git commit -a`
`git commit -m 'message'`
`git commit --amend -m 'new message'`
`git status`
`git commit -am 'message'`

**_4. Stages of a file_**: In git we have different stages of a file like untraced, unmodified, modified, and staged. These stages are basically record of the file changes.

![](https://git-scm.com/book/en/v2/images/lifecycle.png)

**_5. gitignore_**: Git can specify which files or parts of your project should be ignored by Git using a .gitignore file. Git will not track files and folders specified in .gitignore.

**_6. Diffing_**: Diffing is a function that takes two input data sets and outputs the changes between them. git diff is a multi-use Git command that when executed runs a diff function on Git data sources. Basically it gives us the details of updations in new file in compare with last staged file.
`git diff`

**_7. Branching_**: Braching is a concept that is used to keep the main code unquestionable. for doing branching in git we use below commands.

`git branch` `git branch <branch_name>` `git branch -d <branch_name>` `git branch -D <branch_name>` `git brach -m <new_branch_name>` `git branch -a` `git push origin --delete crazy-experiment` `git push origin :crazy-experiment`

Note: Git has been using SHA-1 to calculate a hash for each commit.

**_8. Log command_**: The git log command displays all of the commits in a repository’s history. There are multiple flags available to use with the `git log` command. Some commands that we use frequently. 

`git log --oneline` `git log --stat` `git log --patch` `git log --graph`

**_9. Checkout, Reset and Revert_**:

**_10. Cherry Pick_**: git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working HEAD. Cherry picking is the act of picking a commit from a branch and applying it to another.

`git cherry-pick commitSha` `git cherry-pick commitSHA --no-commit` 
