Connecting git to SVN can be tricky. Here is a a method that works, assuming that all changes are done in feature branches.

We have a git repository that has a branch "develop" that is hooked up to the github repo and a branch "svn" that is hooked up to svn with git-svn. To commit a feature branch, do

`git checkout svn; git svn rebase`

`git checkout develop; git flow feature pull origin myfeature`

`git rebase svn`

`git checkout svn; git merge feature/myfeature`

`git checkout develop`

`git rebase svn`

`git push origin develop`

`git branch -D feature/myfeature`

`git push origin :feature/myfeature`