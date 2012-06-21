Get the initial set of files
`git clone git@github.com:salilab/imp.git`
`git checkout -b master`
`git pull origin master`

Setup git flow
`git flow init` hit return a bunch of times

Setup standards checks and file exclusions
`git flow feature track git_tools`
`cp tools/git/hooks/pre-commit .git/hooks`
`cp tools/git/info/exclude .git/info/`