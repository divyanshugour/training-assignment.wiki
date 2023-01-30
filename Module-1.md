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

**Note: SVN(Apache Sub Version) is also a version control system like git but SVN is centralised and git is decentralised.**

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

**_11. Merge Conflict_**: Sometimes multiple developers may try to edit the same content. If Developer A tries to edit code that Developer B is editing a conflict may occur. Types of merge conflicts:

1. Git fails to start the merge
2. Git fails during the merge

**_12. Stashing_**: The git stash command takes your uncommitted changes (both staged and unstaged), saves them away for later use, and then reverts them from your working copy. Some major commands:

`git stash` `git stash apply` `git stash apply <index>` `git stash list` `git stash push -m 'message'` `git stash drop <index>` `git stash clear`


**_13. Remote_**: The git remote command lets you create, view, and delete connections to other repositories.

`git remote` `git remote -v` `git remote add <name> <url>` `git remote rm <name>` `git remote rename <old-name> <new-name>`

**_14. Pull & Push_**: The git pull command first runs git fetch which downloads content from the specified remote repository. Then a git merge is executed to merge the remote content refs and heads into a new local merge commit. The git push command is used to upload local repository content to a remote repository.

`git pull <remote>` `git pull --no-commit <remote>` `git pull --verbose` `git push <remote> <branch>` `git push <remote> --all`

**_15. GitHub & GitLab_**: 
GitLab: GitLab is a repository hosting manager tool that is developed by GitLab Inc and is used for the software development process. It provides a variety of management by which we can streamline our collaborative workflow for completing the software development lifecycle. It also allows us to import the repository from Google Code, Bitbucket, etc. 
Following are some features of GitLab: 

Open-source community edition repository management platform.

Easy Maintaining of a repository on a server.

Offers tools like Group Milestones, Time Tracking and Issue Tracker, etc. for effective development.

More Spontaneous User interface and authentication features.

User Permission and Branch protection are enhanced.


GitHub: GitHub is a repository hosting service tool that features collaboration and access control. It is a platform for programmers to fix bugs together and host open-source projects. GitHub is designed for the developers and to help them track their changes into a project through the repository. 
Following are some features of GitHub: 

Specifies milestones and labels to the projects.

Comparison view between branches is allowed.

GitHub Pages allows us to publish and host websites within GitHub.

Syntax highlight feature.

It allows third-party API integrations for bug tracking and cloud hosting.

**_16. Merge Request_**: GitLab uses the Git merge request. It is a request that we send to the author of the repository to add our code to the master branch that we updated or added to the forked repository.

**_17. Pull Request_**: GitHub uses the Git pull request. It is a request that we send to the author of the repository to add our code to the master branch that we updated or added to the forked repository.

**_18. Forking_**: The Forking Workflow is fundamentally different than other popular Git workflows. Instead of using a single server-side repository to act as the “central” codebase, it gives every developer their own server-side repository. This means that each contributor has not one, but two Git repositories: a private local one and a public server-side one. The Forking Workflow is most often seen in public open-source projects.

# Data Structures


_**1. Linked list:**_ LinkedList is implemented by creating a Node class and creating a new node every time and appending it at the end of the LinkedList. I used a bubble sorting algorithm for sorting the LinkedList. deletion and updating can be done by easily traversing in the LinkedList.

**Note: Better algorithms can be used for sorting the LinkedList like merge Sort and Quick Sort.**

_**2. Stack:**_ Stack is implemented by LinkedList by keeping a top pointer at the start of the LinkedList. inserting an element adds an element at the start of the LinkedList. Pop operation removes an element from the start of LinkedList. Updation is done by easily traversing through the LinkedList.

_**3. Queue:**_  Queue is implemented by LinkedList by keeping two Pointers front and rear at the start and the end of the LinkedList. Adding enqueue operation adds one element at the end of the LinkedList and the dequeue operation removes one element from the start of LinkedList.

_**4. Tree:**_ Tree is implemented by creating a Node class with three variables data, left and right. Adding and removing of Node is done by traversing through the tree and finding the position for adding a new element. It is a BST so it is already sorted. 

**Note: for sorting first we need to convert this Tree into an AVL tree and then we can perform rotation operations for sorting the tree.**

5. Graph: 

6. Hash Map: 

# Hashing

Hashing in Java is the technique that enables us to store the data in the form of key-value pairs, by modifying the original key using the hash function so that we can use these modified keys as the index of an array and store the associated data at that index location in the Hash table for each key.

_**Chaining:**_ Although the hash function should minimize the collision, if it still happens then we can use an array of LinkedList as a hash table to store data, the fundamental idea is for each hash table slot to point to a linked list of records with the same hash value. This technique is called the chaining type of hashing in java.

![image](https://user-images.githubusercontent.com/78845422/213627394-82e383df-6480-4a98-a05d-75a736697785.png)

_**Double hashing**_ is a technique that reduces clustering in an optimized way. In this technique, the increments for the probing sequence are computed by using another hash function. We use another hash function hash2(x) and look for the i*hash2(x) slot in the ith rotation. 

let hash(x) be the slot index computed using a hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*hash2(x)) % S

If (hash(x) + 1*hash2(x)) % S is also full, then we try (hash(x) + 2*hash2(x)) % S

If (hash(x) + 2*hash2(x)) % S is also full, then we try (hash(x) + 3*hash2(x)) % S

…………………………………………..

…………………………………………..

![image](https://user-images.githubusercontent.com/78845422/213627469-dc0f4d8d-06eb-4741-93e7-9ea89445176f.png)

_**In linear probing,**_ the hash table is searched sequentially that starts from the original location of the hash. If in case the location that we get is already occupied, then we check for the next location.

Let hash(x) be the slot index computed using a hash function and S be the table size 

If slot hash(x) % S is full, then we try (hash(x) + 1) % S

If (hash(x) + 1) % S is also full, then we try (hash(x) + 2) % S

If (hash(x) + 2) % S is also full, then we try (hash(x) + 3) % S 

…………………………………………..

…………………………………………..

_**Quadratic probing**_ is a method with the help of which we can solve the problem of clustering that was discussed above.  This method is also known as the mid-square method. In this method, we look for the i2‘th slot in the ith iteration. We always start from the original hash location. If only the location is occupied then we check the other slots.

let hash(x) be the slot index computed using hash function.  

If slot hash(x) % S is full, then we try (hash(x) + 1*1) % S

If (hash(x) + 1*1) % S is also full, then we try (hash(x) + 2*2) % S

If (hash(x) + 2*2) % S is also full, then we try (hash(x) + 3*3) % S

…………………………………………..

…………………………………………..

_**Random Probing**_
Suppose that the hash table has b buckets. In linear open addressing the buckets are examined in the order (f(k)+i) % b, 0 <= i < b, where k is the key of the element being searched for. In random probing a pseudo-random number generator is used to obtain a random sequence R(i), 1 <= i < b where R(1), R(2), ... R(b-1) is a permutation of [1, 2, ..., b-1]. The buckets are examined in the order f(k), (f(k)+R(i)) % b, 1 <= i < b.