### Testing someone's PR locally:

1. Make sure all you pending local changes are committed first
2. Find the ID # of the pull request on github. 
3. From your local environment, type:

`git fetch upstream pull/[PR id number]/head:[name for new branch it will create locally]`

### Example:
1. A PR exists with ID #40
2. I want to pull down the change into a branch called "testingPR40"

`git fetch upstream pull/40/head:testingPR40`

This will create a new branch locally called "testingPR40" and will contain the changes from the PR.

### Switch to the new branch using:

`git checkout testingPR40`