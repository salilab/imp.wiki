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