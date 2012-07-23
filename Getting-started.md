Get the initial set of files

1. `git clone git@github.com:salilab/imp.git`

1. `git checkout -b master`

1. `git pull origin master`

Setup git flow by doing `git flow init` hit return a bunch of times

Setup standards checks and file exclusions

1. `cp tools/git/hooks/pre-commit .git/hooks`

1. `cp tools/git/info/exclude .git/info/`

Now start using git. Make a feature branch for your work with `git flow feature start mybranch`. When you are read to share it with other people, do `git flow feature publish origin mybranch` which will push it to github.