### Tips:
1. Make all of your changes in a separate branch
2. Make all of your changes in a separate branch :)
3. Before you push your changes to your repo, it's a good idea to try to squash your commits into a single, consolidated commit instead of lots of little ones. That makes it easier for others to see exactly what your feature entails without too much digging
4. Pull down the latest-and-greatest into your master branch often. That will prevent merge errors later on.


### Start a new branch of your own (for a new card/feature/bug)
git checkout -b newBranchName


### Switch to a different branch
git checkout branchname


### Check out a PR
git fetch upstream pull/[PR id number]/head:newLocalBranchName
git checkout newLocalBranchName


### Check out code from someone else's repo:
git remote add theirusername https://github.com/theirusername/gemp-swccg.git
git fetch theirusername
git checkout -b mynamefortheirbranch theirusername/theirbranch


### Squash last 3 commits into a single commit: 
IMPORTANT: ONLY DO THIS IF YOU HAVEN"T PUSHED YOUR CHANGES TO A REPO!!! Otherwise it'll cause all sorts of problems
git rebase -i HEAD~3


### Recommended GIT GUI's
* For Mac:  Sourcetree
* For Windows: ???
* For Linux: ???
