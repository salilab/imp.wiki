Using git gives us a bit more flexibility in our commit model than svn since it is easy to share patches and use other people's patches. As a result, I suggest we move to a slightly more controlled commit model.

Let's divide commits into two types:

1. ones that patch a single module

1. ones that change an API or fix a repeated bug across all of IMP

In both cases, changes should be made in a feature branch (`git flow start feature my_change`) and the feature branch pushed to some shared location (such as the IMP git repository) with `git flow feature publish my_change`.

For type 1 changes, the author should then contact one of the owners of the module (see the module doc page), giving them the name of the branch and a short description. The owner will then look over the branch and send any comments back to the author. If it is OK, the owner can then commit the branch to the develop branch, or OK the author to do so themselves. And the the commiter should delete the feature branch from the shared repository. Since, once in the repository, the change is available to everyone, one can take one's time to clean up the changes before committing to develop.

For type 2 changes, these can touch a lot of modules. If it is anything significant (eg not something like updating the copyright date something similar that can't break anything), the author should post to the imp-dev list the name of the branch and a short description. After a short period (a day or so) to solicit comments and all comments are addressed, the author should either get Daniel or Ben to commit the changes or get their OK to commit it him or herself.