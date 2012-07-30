Create a github account and fork the salilab/imp repository.

Now create a local clone of your git repository:

1. `git clone ssh://git@github.com:username/imp.git` to clone the shared hierarchy locally

1. `git checkout -b master remotes/origin/master` to create your own master branch (git flow wants this)

Setup git flow by doing `git flow init` hit return a bunch of times.

Setup standards checks and file exclusions

1. `cp tools/git/hooks/pre-commit .git/hooks`

1. `cp tools/git/info/exclude .git/info/`

Now start using git. 

1. Make a feature branch for your work with `git flow feature start what_i_am_doing`.

1. Do `git commit -m "a long message describing the change" [files]` to commit your files. You can do this as many times as you want (and should do it frequently).

1. When you are read to share it with other people, do `git flow feature publish what_i_am_doing` which will push it to github.

1. You can now share your changes with anyone by pointing them at https://github.com/username/imp/tree/feature/what_i_am_doing