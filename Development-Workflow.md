## Set up dev environment

Install `git` for source code management: https://git-scm.com/downloads

Configure your name and email in `git`. Run the following commands in the shell or gitbash (replacing with your name):
```
$ git config --global user.name "<name>"
$ git config --global user.email "<email>"
```

## Forking and cloning

The GEMP application git repository is located at https://github.com/PlayersCommittee/gemp-swccg-public/

Please [fork the repository](https://help.github.com/articles/fork-a-repo/) (Click the "Fork" button in the top-right corner of the gemp-swccg-public page) and do all your work in your fork instead of directly in the central repository. This makes it easy to separate the work of each developer so we don't step on each other's toes.

After forking, grab your personal fork of GEMP using the following command (shell or gitbash):
```
git clone https://github.com/YOUR-USERNAME/gemp-swccg-public
```

This will download your copy of the `gemp-swccg-public` app. Follow the README to get it running locally. You can use an IDE like IntelliJ to make dev easier. See this article for some more details: [Development-using-IntelliJ](https://github.com/PlayersCommittee/gemp-swccg-public/wiki/Using-IntelliJ)


## Configure your local repository

In order to update your local code when other developers make changes, you'll need to set the PlayersCommittee repository as a remote. It's conventional to call the source repository `upstream`. Run the following command from your repo root directory:
```
git remote add upstream https://github.com/PlayersCommittee/gemp-swccg-public.git
```

## Pulling updates from the team

With the `upstream` remote configured, you can update your local code with the following command:
```
git pull --rebase upstream master
```

And update your fork on GitHub:
```
git push
```


## Submitting changes via Pull Request

It generally works best to create feature branches for each task you're working on. When your work is complete, create a [pull request](https://help.github.com/articles/about-pull-requests/) for review by the rest of the team.

Once the work is approved, click the green "Merge pull request" button at the bottom of the PR to merge the work into the central `PlayersCommitte/gemp-swccg-public` repository.
