If you want to use your own github repository, fork the salilab repository and then replace `salilab` by your github username below.

Now create a local clone of the git repository:

1. `git clone ssh://git@github.com/salilab/imp.git` to clone the shared hierarchy locally (or on baton2, might also try `git clone https://<username>@github.com/salilab/imp`)

1. run `tools/git/developer_scripts/init_git` to configure format checks and `git flow`

Now start using git. 

1. Switch to the 'develop' branch by `git checkout develop`. To switch between branches also use `git checkout feature/\<feature_name\>`.

1. Make a feature branch for your work with `git flow feature start <feature_name>`. The feature will be stored as a git branch named 'feature/\<feature_name\>'.

1. Alternatively, switch to an existing feature with `git flow feature pull origin <feature_name>` or without git flow `git pull origin feature/<feature_name>`. Use `git branch -r` or look up https://github.com/salilab/imp/branches/ to see a list of all branches, features are listed as 'feature/\<feature_name\>'.

1. At the moment, all feature branches must contain a file called `README.md` in the main directory (next to the main IMP `README`. This is shown on the `github` page and should describe the purpose of the branch and the general idea of the changes you made. If you really want to avoid this (eg you are making a trivial change and pushing it to develop immediately), you can avoid this by committing with `-n`.

1. Do `git commit [files]` to commit your files. An editor will open up for your commit message. Your message should be a short, one line description, a blank line and then a longer description including why the changes were made. You can do this as many times as you want (and should do it frequently).

1. When you are read to share it with other people, commit it, and then do `git flow feature publish <feature_name>` which will push it to github or without git flow `git push origin feature/<feature_name>`.

1. You can now share your changes with anyone by pointing them at the appropriate branch from https://github.com/salilab/imp/branches/.