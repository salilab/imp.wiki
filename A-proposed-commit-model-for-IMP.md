Using git gives us a bit more flexibility in our commit model than svn since it is easy to share patches and use other people's patches. As a result, I suggest we move to a slightly more structured commit model.

Patches should be made in a feature branch (`git flow start feature my_change`) and the feature branch pushed to some shared location (such as the IMP git repository) with `git flow feature publish my_change` when it comes time to share the changes with others. This shared location doesn't have to be the salilab IMP repository, it could be a private repository.

When creating a branch, create a the README.md file to describe your branch. This is displayed in github when viewing the branch and provides a convenient place to put any branch-specific notes. One then has to be careful not commit this file to develop, but that is easy to clean up.

### Single module patches

For patches that only touch one module, the author should then contact one of the authors of the module (see the module doc page), giving them the address of the branch and a short description. The owner can then look over the branch and send any comments back to the author. One can either inspect the branch on [github](https://github.com/salilab/imp/branches), or, better yet, download the code with `git flow feature pull origin my_change` build it an experiment.

Once the module author oks the change, he/she can then commit the branch to the develop branch, or OK the change author to do so themselves (`git flow feature finish my_change`). The commiter should delete the feature branch from the shared repository (`git push origin :feature/my_change`). Since, once in the repository, the change is available to everyone, one can take one's time to clean up the changes before committing to develop.

### Cross module patches

For patches that touch many modules in IMP things need to be done a bit differently. If it is anything significant (eg not something like updating the copyright date something similar that can't break anything), the author should post to the imp-dev list the name of the branch and a short description. After a short period (a day or so) to solicit comments and all comments are addressed, the author should either get Daniel or Ben to commit the changes or get their OK to commit it him or herself.

### Large change sets in a single module

There are many cases where one wants to make large changes to a single module over a long period of time (eg rewrite the original domino). The best way to do this is to make the changes in a separate (shared) fork of the IMP repository. When changes are done or in a state where it makes sense to share them, the changes from the forked copy of IMP can be pulled into the main repository. Using this approach helps ensure that the main repository is in a mostly working state most of the time. It also means that the changes in the module can take advantage of all the branching and other tools to support their development.