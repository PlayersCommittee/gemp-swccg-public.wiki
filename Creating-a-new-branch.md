To start work on a new feature/bug/etc. without combining it with your current work, follow these steps using the git command line and/or IntelliJ. Feel free to run "git status" on the command line at any time during the process for some confirmation on how it's going.

1. Commit or stash your work on your current branch
2. Command Line: git checkout master
   a) This checks out your master branch
3. Command Line: git pull --rebase upstream master
   a) This compares and syncs your master branch to the upstream swccg master branch
4. Command Line: git checkout -b new-branch-name
   a) This takes a copy of your master branch and makes a new branch called new-branch-name that you can work on