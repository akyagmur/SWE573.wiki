# Knowledge Base
## Git Research

### What is git?

Git is a version control system for tracking changes in computer files and coordinating work on those files among multiple people. It is primarily used for source code management in software development, but it can be used to keep track of changes in any set of files. As a distributed revision control system it is aimed at speed, data integrity, and support for distributed, non-linear workflows.

### Some useful introductory git commands

- `git init` - Create a new local repository
- `git clone <repo>` - Clone a repository that already exists on GitHub, including all of the files, branches, and commits.
- `git add <file>` - Add a file as it looks now to your next commit (stage)
- `git commit -m "<message>"` - Commit your staged content as a new commit snapshot
- `git push` - Push the changes in your local repository up to the remote repository you specified as the origin

### Some useful git commands for collaboration

- `git pull` - Fetch and merge any commits from the tracking remote branch
- `git branch <branch>` - Create a new branch at the current commit
- `git checkout <branch>` - Switch to a different branch and check it out into your working directory
- `git merge <branch>` - Merge the specified branch’s history into the current one
