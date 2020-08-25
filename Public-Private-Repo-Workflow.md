**# Accepting code from the Public Repo**

The `public` repo is not a fork of the private one, we cannot issue PRs between them. Thus, we need to pull down branches from the `public` repo in order to merge them into the private repo.

Add a remote to your local repo:
`git remote add PUBLIC https://github.com/PlayersCommittee/gemp-swccg-public.git`

To accept code from the `public` repo:
1) Review and merge the code in the `public` repo directly.
2) Fetch and checkout the public branch locally.
3) Cherry pick each commit to a **new branch built from private (`upstream`) repo**.
4) Push this branch to `upstream` and issue a PR there.

**# Updating the Public Repo from the private one**

TBD -- We probably only want to do this for specific branches at the right times (e.g. no Playtesting cards go public).