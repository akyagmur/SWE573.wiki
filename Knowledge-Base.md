# Knowledge Base

## Git Research

### What is git?

Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people. It is primarily used for source code management in software development, but it can be used to keep track of changes in any set of files. As a distributed revision control system it is aimed at speed, data integrity, and support for distributed, non-linear workflows.

#### Branching and Merging

Git allows and encourages you to have multiple local branches that can be entirely independent of each other. The creation, merging, and deletion of those lines of development takes seconds. Git's branch model is very different from Subversion's or CVS's. Branches are effectively a pointer to a snapshot of your changes. When you want to add a new feature or fix a bug—no matter how big or how small—you spawn a new branch to encapsulate your changes. This makes sure that unstable code is never committed to the main codebase, and it gives you the chance to clean up your future's history before merging it into the main branch.

### Some useful introductory git commands

- `git init` - Create a new local repository
- `git clone <repo>` - Clone a repository that already exists on GitHub, including all the files, branches, and commits.
- `git add <file>` - Add a file as it looks now to your next commit (stage)
- `git commit -m "<message>"` - Commit your staged content as a new commit snapshot
- `git push` - Push the changes in your local repository up to the remote repository you specified as the origin

### Some useful git commands for collaboration

- `git pull` - Fetch and merge any commits from the tracking remote branch
- `git branch <branch>` - Create a new branch at the current commit
- `git checkout <branch>` - Switch to a different branch and check it out into your working directory
- `git merge <branch>` - Merge the specified branch’s history into the current one