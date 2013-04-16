## Cloning the repository
Create a local clone of the git repository:

1.  If behind a firewall, (eg on baton2), use `git clone https://<username>@github.com/salilab/imp` to clone the shared hierarchy locally. If not behind a firewall, you can also use `git clone ssh://git@github.com/salilab/imp.git`.

1. run `./setup_git.sh` to configure format checks and `git flow`

## If you are using IMP and writing code for your own use

1. Create your own branch off of `master` to make it easy to keep track of your changes vs the ones from others: `git checkout master; git checkout -b work`

1. Commit changes frequently to your branch: `git add <list_of_new_files>` and `git commit -a -m "<description of my recent changes>`

1. When you want to update IMP do `git checkout master; git pull origin master; git rebase master`

1. And remember, always, commit changes frequently....

1. If you ever mess thing up, you can restore all the changed files by doing `git checkout .` or `git reset HEAD --hard`. And if you commit a mistake, `git reflog`, `git rebase` and `git commit --amend` are your friends.

## If you want to commit to IMP

1. Switch to the 'develop' branch by `git checkout develop`. To switch between branches also use `git checkout feature/<feature_name>`.

1. When you want to update your copy of IMP, checkout develop `git checkout develop` and then fetch the latest changes with `git pull origin develop`.

1. Make a feature branch for your work with `git flow feature start <feature_name>`. The feature will be stored as a git branch named `feature/<feature_name>`.

1. Alternatively, switch to an existing feature with `git flow feature pull origin <feature_name>` or without git flow `git pull origin feature/<feature_name>`. Use `git branch -r` or look up https://github.com/salilab/imp/branches/ to see a list of all branches, features are listed as `feature/<feature_name>`.

1. At the moment, all feature branches must contain a file called `README.md` in the main directory (next to the main IMP `README`. This is shown on the `github` page and should describe the purpose of the branch and the general idea of the changes you made. If you really want to avoid this (eg you are making a trivial change and pushing it to develop immediately), you can avoid this by committing with `-n`.

1. Do `git commit [files]` to commit your files. An editor will open up for your commit message. Your message should be a short, one line description, a blank line and then a longer description including why the changes were made. You can do this as many times as you want (and should do it frequently).

1. When you are read to share it with other people, commit it, and then do `git flow feature publish <feature_name>` which will push it to github or without git flow `git push origin feature/<feature_name>`.

1. You can now share your changes with anyone by pointing them at the appropriate branch from https://github.com/salilab/imp/branches/.

1. If you ever do something you regret to you copy of the repository, it is easy to undo. You can use `git reflog` to see a list of the recent states of the repository (eg before you made a commit, changed a branch, did a bad merge etc). Find the line from just before you made your mistake, (`27524ee HEAD@{1}: checkout: moving from svn to develop`) and then reset to that state: `git reset --hard 27524ee`.

## Sharing a long-lived branch

One of the nice things about git is that it is easy and fast to create and used branches. If those branches are shared with another person, you need to observe a bit of discipline. 

1. Update the branch by first updating your branches and then merging from develop: `git pull; git checkout feature/<feature_name>; git merge develop`

1. In general use the full repository push and pull operations `git pull` and `git push`. This makes sure everything is nicely in sync and makes it harder to accidentally pull into the wrong branch (eg doing `git pull origin develop` is fine in develop, but probably not what you want in your feature branch). 

1. Do not rebase your branch without discussing it with the other people using it. In fact, you are probably better of simply creating a new branch with the rebased changed and pushing that.

You might want to read [10 Things I Hate About Git](http://steveko.wordpress.com/2012/02/24/10-things-i-hate-about-git/).