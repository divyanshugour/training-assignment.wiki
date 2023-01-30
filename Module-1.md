# GitHub
**_1. Configuration - Git config_**: The git config command is a convenience function that is used to set Git configuration values on a global or local project level. Git config helps us to create a powerful, customized Git workflow. The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:
1. Local
2. Global
3. System

Some basic commands used with git config:

The most basic use case for git config is to invoke it with a configuration name, which will display the set value at that name. Configuration names are dot delimited strings composed of a 'section' and a 'key' based on their hierarchy. For example: user.email
 
     git config user.email

The git config command can accept arguments to specify which configuration level to operate on. The following configuration levels are available:

     git config --local

By default, git config will write to a local level if no configuration option is passed. Local level configuration is applied to the context repository git config gets invoked in. Local configuration values are stored in a file that can be found in the repo's .git directory: .git/config 

     git config --global

Global level configuration is user-specific, meaning it is applied to an operating system user. Global configuration values are stored in a file that is located in a user's home directory. ~ /.gitconfig on unix systems and C:\Users\\.gitconfig on windows
 
     git config --system

System-level configuration is applied across an entire machine. This covers all users on an operating system and all repos.


Git aliases are stored in Git configuration files. This means you can use the git config command to configure aliases.

     git config --global alias.ci commit

This example creates a ci alias for the git commit command. You can then invoke git commit by executing git ci. Aliases can also reference other aliases to create powerful combos.

color.ui is the master variable for Git colors. Setting it to false will disable all Git's colored terminal output.
 
     $ git config --global color.ui false

**_2. Repository_**: Repositories in git contain a collection of files of various different versions of a Project.

Command to initialize a new repository is 

     git init

Command to clone a repository on local device is 

     git clone https://github.com/libgit2/libgit2

Command to add files in the repository is 

     git add 

**Note: SVN(Apache Sub Version) is also a version control system like git but SVN is centralised and git is decentralised.**

**_3. Commit_**: The git commit command captures a snapshot of the project's currently staged changes. Git commit is different from SVN commit. SVN Commit make changes in the central repo whereas git commit captures a snapshot of current changes that are made in the files that are staged. Some basic command that we use with git commit are:

     git commit
Commit the staged snapshot. This will launch a text editor prompting you for a commit message. After you’ve entered a message, save the file and close the editor to create the actual commit.

     git commit -a
Commit a snapshot of all changes in the working directory. This only includes modifications to tracked files (those that have been added with git add at some point in their history).

     git commit -m "commit message"
A shortcut command that immediately creates a commit with a passed commit message. By default, git commit will open up the locally configured text editor, and prompt for a commit message to be entered. Passing the -m option will forgo the text editor prompt in-favor of an inline message.

     git commit -am "commit message"
A power user shortcut command that combines the -a and -m options. This combination immediately creates a commit of all the staged changes and takes an inline commit message.

     git commit --amend
This option adds another level of functionality to the commit command. Passing this option will modify the last commit. Instead of creating a new commit, staged changes will be added to the previous commit. This command will open up the system's configured text editor and prompt to change the previously specified commit message.

**_4. Stages of a file_**: In git we have different stages of a file like untraced, unmodified, modified, and staged. These stages are basically record of the file changes.

![](https://git-scm.com/book/en/v2/images/lifecycle.png)

**_5. gitignore_**: Git can specify which files or parts of your project should be ignored by Git using a .gitignore file. Git will not track files and folders specified in .gitignore.

**_6. Diffing_**: Diffing is a function that takes two input data sets and outputs the changes between them. git diff is a multi-use Git command that when executed runs a diff function on Git data sources. Basically it gives us the details of updations in new file in compare with last staged file.
     git diff

**_7. Branching_**: Braching is a concept that is used to keep the main code unquestionable. for doing branching in git we use below commands.

![image](https://user-images.githubusercontent.com/78845422/215453436-74cac908-8347-4721-aba9-44bde3e087f0.png)

    git branch
List all of the branches in your repository. This is synonymous with git branch --list.

     git branch <branch>
Create a new branch called ＜branch＞. This does not check out the new branch.

     git branch -d <branch>
Delete the specified branch. This is a “safe” operation in that Git prevents you from deleting the branch if it has unmerged changes.

     git branch -D <branch>
Force delete the specified branch, even if it has unmerged changes. This is the command to use if you want to permanently throw away all of the commits associated with a particular line of development.

     git branch -m <branch>
Rename the current branch to ＜branch＞.

     git branch -a
List all remote branches. 

Note: Git has been using SHA-1 to calculate a hash for each commit.

**_8. Log command_**: The git log command displays all of the commits in a repository’s history. There are multiple flags available to use with the `git log` command. Some commands that we use frequently. 

`git log --oneline` `git log --stat` `git log --patch` `git log --graph`

**_9. Checkout, Reset and Revert_**:

Switching branches is a straightforward operation. Executing the following will point HEAD to the tip of ＜branchname＞.

    git checkout ＜branchname＞

We reset our repository back to the specific commit using git reset commithash (commithash being the first 7 characters of the commit hash we found in the log):

     git reset 9a9add8

The git revert command can be considered an 'undo' type command, however, it is not a traditional undo operation. Instead of removing the commit from the project history, it figures out how to invert the changes introduced by the commit and appends a new commit with the resulting inverse content. This prevents Git from losing history, which is important for the integrity of your revision history and for reliable collaboration.

     git revert HEAD

**_10. Cherry Pick_**: git cherry-pick is a powerful command that enables arbitrary Git commits to be picked by reference and appended to the current working HEAD. Cherry picking is the act of picking a commit from a branch and applying it to another.

To demonstrate how to use git cherry-pick let us assume we have a repository with the following branch state:

    a - b - c - d   Main
         \
           e - f - g Feature
git cherry-pick usage is straight forward and can be executed like:

     git cherry-pick commitSha
In this example commitSha is a commit reference. You can find a commit reference by using git log. In this example we have constructed lets say we wanted to use commit `f` in main. First we ensure that we are working on the main branch.

     git checkout main
Then we execute the cherry-pick with the following command:

     git cherry-pick f
Once executed our Git history will look like:

    a - b - c - d - f   Main
         \
           e - f - g Feature
The f commit has been successfully picked into the main branch

**_11. Merge Conflict_**: Sometimes multiple developers may try to edit the same content. If Developer A tries to edit code that Developer B is editing a conflict may occur. Types of merge conflicts:

1. Git fails to start the merge
2. Git fails during the merge

**_12. Stashing_**: The git stash command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy. Some major commands:

To save it temporarily, we can use the git stash command. The git stash command is used as:

     git stash

In Git, the changes can be stashed with a message. To stash a change with a message, run the below command:

     git stash save "<Stashing Message>"    

To check the stored stashes, run the below command:

      git stash list  

You can re-apply the changes that you just stashed by using the git stash command. To apply the commit, use the git stash command, followed by the apply option. It is used as:

      git stash apply  

In case of more than one stash, you can use "git stash apply" command followed by stash index id to apply the particular commit. It is used as:

      git stash apply <stash id>  

We can track the stashes and their changes. To see the changes in the file before stash and after stash operation, run the below command:

      git stash show  

We can exactly track what changes are made on the file. To display the changed content of the file, perform the below command:

      git stash show -p  

The git stash pop command is quite similar to git stash apply. The main difference between both of these commands is stash pop command that deletes the stash from the stack after it is applied.

      git stash pop  

The git stash clear command allows deleting all the available stashes at once. To delete all the available stashes, operate below command:

      git stash clear  

**_13. Remote_**: The git remote command lets you create, view, and delete connections to other repositories.

     git remote
List the remote connections you have to other repositories.

     git remote -v
Same as the above command, but include the URL of each connection.

     git remote add <name> <url>
Create a new connection to a remote repository. After adding a remote, you’ll be able to use ＜name＞ as a convenient shortcut for ＜url＞ in other Git commands.

     git remote rm <name>
Remove the connection to the remote repository called ＜name＞.

     git remote rename <old-name> <new-name>
Rename a remote connection from ＜old-name＞ to ＜new-name＞.



**_14. Pull & Push_**: The git pull command first runs git fetch which downloads content from the specified remote repository. Then a git merge is executed to merge the remote content refs and heads into a new local merge commit. The git push command is used to upload local repository content to a remote repository.

     git pull <remote>
Fetch the specified remote’s copy of the current branch and immediately merge it into the local copy. This is the same as git fetch ＜remote＞ followed by git merge origin/＜current-branch＞.

     git pull --no-commit <remote>
Similar to the default invocation, fetches the remote content but does not create a new merge commit.

     git pull --rebase <remote>
Same as the previous pull Instead of using git merge to integrate the remote branch with the local one, use git rebase.

     git pull --verbose
Gives verbose output during a pull which displays the content being downloaded and the merge details.

     git push <remote> <branch>
Push the specified branch to , along with all of the necessary commits and internal objects. This creates a local branch in the destination repository. To prevent you from overwriting commits, Git won’t let you push when it results in a non-fast-forward merge in the destination repository.

     git push <remote> --force
Same as the above command, but force the push even if it results in a non-fast-forward merge. Do not use the --force flag unless you’re absolutely sure you know what you’re doing.

     git push <remote> --all
Push all of your local branches to the specified remote.

     git push <remote> --tags
Tags are not automatically pushed when you push a branch or use the --all option. The --tags flag sends all of your local tags to the remote repository.

**_15. GitHub & GitLab_**: 

GitLab: GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. It also allows us to import the repository from Google Code, Bitbucket, etc. 
Following are some features of GitLab: 

* Open-source community edition repository management platform.

* Easy Maintaining of a repository on a server.

* Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.

* More Spontaneous User interface and authentication features.

* User Permission and Branch protection are enhanced.


GitHub: GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. 
Following are some features of GitHub: 

* Specifies milestones and labels to the projects.

* Comparison view between branches is allowed.

* GitHub Pages allows us to publish and host websites within GitHub.

* Syntax highlight feature.

* It allows third-party API integrations for bug tracking and cloud hosting.

**_16. Merge Request_**: GitLab uses the Git merge request. It is a request that we send to the author of the repository to add our code to the master branch that we updated or added to the forked repository.

**_17. Pull Request_**: GitHub uses the Git pull request. It is a request that we send to the author of the repository to add our code to the master branch that we updated or added to the forked repository.

**_18. Forking_**: The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. This means that each contributor has not one, but two Git repositories: a private local one and a public server-side one. The Forking Workflow is most often seen in public open-source projects.

# Hashing

Hashing in Java is the technique that enables us to store the data in the form of key-value pairs, by modifying the original key using the hash function so that we can use these modified keys as the index of an array and store the associated data at that index location in the Hash table for each key.


***


_**Chaining:**_ Although the hash function should minimize the collision, if it still happens then we can use an array of LinkedList as a hash table to store data, the fundamental idea is for each hash table slot to point to a linked list of records with the same hash value. This technique is called the chaining type of hashing in java.

![image](https://user-images.githubusercontent.com/78845422/213627394-82e383df-6480-4a98-a05d-75a736697785.png)


***


_**Double hashing**_ is a technique that reduces clustering in an optimized way. In this technique, the increments for the probing sequence are computed by using another hash function. We use another hash function hash2(x) and look for the i*hash2(x) slot in the ith rotation. 

let hash(x) be the slot index computed using a hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*hash2(x)) % S

If (hash(x) + 1*hash2(x)) % S is also full, then we try (hash(x) + 2*hash2(x)) % S

If (hash(x) + 2*hash2(x)) % S is also full, then we try (hash(x) + 3*hash2(x)) % S

…………………………………………..

…………………………………………..

![image](https://user-images.githubusercontent.com/78845422/213627469-dc0f4d8d-06eb-4741-93e7-9ea89445176f.png)


***


_**In linear probing,**_ the hash table is searched sequentially that starts from the original location of the hash. If in case the location that we get is already occupied, then we check for the next location.

Let hash(x) be the slot index computed using a hash function and S be the table size 

If slot hash(x) % S is full, then we try (hash(x) + 1) % S

If (hash(x) + 1) % S is also full, then we try (hash(x) + 2) % S

If (hash(x) + 2) % S is also full, then we try (hash(x) + 3) % S 

…………………………………………..

…………………………………………..


***


_**Quadratic probing**_ is a method with the help of which we can solve the problem of clustering that was discussed above.  This method is also known as the mid-square method. In this method, we look for the i2‘th slot in the ith iteration. We always start from the original hash location. If only the location is occupied then we check the other slots.

let hash(x) be the slot index computed using hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*1) % S

If (hash(x) + 1*1) % S is also full, then we try (hash(x) + 2*2) % S

If (hash(x) + 2*2) % S is also full, then we try (hash(x) + 3*3) % S

…………………………………………..

…………………………………………..


***


_**Random Probing**_
Suppose that the hash table has b buckets. In linear open addressing the buckets are examined in the order (f(k)+i) % b, 0 <= i < b, where k is the key of the element being searched for. In random probing a pseudo-random number generator is used to obtain a random sequence R(i), 1 <= i < b where R(1), R(2), ... R(b-1) is a permutation of [1, 2, ..., b-1]. The buckets are examined in the order f(k), (f(k)+R(i)) % b, 1 <= i < b.