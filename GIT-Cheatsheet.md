# Start a new branch of your own (for a new card/feature/bug)
git checkout -b newBranchName


# Switch to a different branch
git checkout branchname


# Check out a PR
git fetch upstream pull/[PR id number]/head:newLocalBranchName
git checkout newLocalBranchName


# Check out code from someone else's repo:
$ git remote add theirusername git@github.com:theirusername/reponame.git
$ git fetch theirusername
$ git checkout -b mynamefortheirbranch theirusername/theirbranch


# Squash last 3 commits into a single commit: IMPORTANT: ONLY DO THIS IF YOU HAVEN"T PUSHED YOUR CHANGES TO A REPO!!! Otherwise it'll cause all sorts of problems
git rebase -i HEAD~3

