# Git related questions

[Wiki](Home) > [[FAQ for developers]]

## What are the key git commands to use?

Add color to git on your local machine:
`git config --global color.ui auto`

Show the branches in the log
`git log --oneline --decorate`

Show which words change in the diff
`git diff --word-diff`

Clean out unknown files from repository
`git clean -f -d -x`

Use a nice interface when there are merge conflicts
`git mergetool`

## How does one safetly connect git and svn?

Connecting git to SVN can be tricky. Here is a a method that works, assuming that all changes are done in feature branches.

We have a git repository that has a branch "develop" that is hooked up to the github repo and a branch "svn" that is hooked up to svn with git-svn. To commit a feature branch, do

Prepare to commit:

1. `git checkout svn; git svn rebase`

1. `git checkout develop; git flow feature pull origin myfeature`

1. `git rebase svn`

One might encounter conflicts with changes that went to svn independently. Resolve those. And then we are ready to commit.

1. `git checkout svn; git merge feature/myfeature`

1. `git svn dcommit`

Now we move the commits into the git server repo.

1. `git checkout develop`

1. `git merge svn`

1. `git push origin develop`

And finally we clean up our branch.

1. `git branch -D feature/myfeature`

1. `git push origin :feature/myfeature`

The point of going through this convoluted approach is to avoid having two copies of the commits floating around. The changes are kept in a feature branch until they can be cleanly sent to svn without risk of conflicts. And then, only once that happens do they get to develop. If they are merged into develop and then changes are needed to commit them to svn (due to a conflict, for example), one will end up with two versions of the commit in develop, which is kind of annoying.


## Why are we switching to git?

IMP should switch over to git as soon as possible. In fact, anyone who wants to can do so now as we have a fully functional (but still experimental) setup. Transitioning to using git as the main repository simply requires disallowing checkins to svn to the main IMP trunk.

### It is decentralized

Any person's copy of the repository is as good as any others. So someone can clone the repository and start doing work that they want to keep private. If they want to share with another person, they can share their cloned repository. The repository contains all of IMP, so there is no need to figure out what version the person is using when using their module.

### It decouples committing to the repository and sharing your code
When you want to make some change, you create a new feature branch with `git flow start feature my_feature`. You can make all the changes you want there with multiple commits. If you want to share your feature with others before you are happy enough to put it into the main IMP repository, you can simply do `git flow feature publish my_feature` to start sharing and `git flow feature push my_feature` to update the state of what is shared.

Since your feature is in its own branch, when you are working on it, you are insulated from changes to IMP itself. If you want to update your feature to the latest IMP, you can do `git rebase develop` which will pull all the latest changes in IMP into your feature branch. You can then update your feature to support them and push it to github.

### Branches work properly
That means we can do things like have a "nightly" branch that always corresponds to what was run in the tests last night and is updated in a natural way.

This also avoid issues that we run into with non-mainstream modules depending on specific versions of IMP- with git, the module and the IMP version it is being developed with are automatically coupled in a branch.

It also supports rebasing development work back to the main repository multiple times during the course of development. That is, I can start some work in a separate branch and every time I feel comfortable, push it back into the main repository (and pull changes from the main repository whenever I want).

It also means that someone can create a branch for biological system. The version of IMP that it was updated to work with is automatically bundled with it. If someone wants to update it to a new version of up, they can rebase against a newer version of IMP and, possibly, update the scripts. And, if desired, push the result back to a central repository.

## Why are we using github?
IMP should be hosted on github rather than rolling our own infrastructure.

### Fast servers
OK, it is hard to tell from the fact that git is a bazillion times faster than SVN, but all operations feel way faster.

### Wiki
GitHub provides a wiki that uses a nice markup language (same as what doxygen now supports), offline access via git etc. And it is managed by a single github account.

### Bug tracker
And it is managed by a single github account, so people might actually use it.

### Good web interface
* browse source
* manage access
* cool logging and statistics
* nice, simple web hosting
