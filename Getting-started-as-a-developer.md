## Cloning the repository
Create a local clone of the git repository:

1.  Use `git clone ssh://git@github.com/salilab/imp.git` to clone the shared hierarchy locally. This might not work if you're behind a firewall or on a private network - but many such setups allow web traffic, so you can try `git clone https://<username>@github.com/salilab/imp` instead.

1. run `./setup_git.py` to configure format checks and `git flow`

1. checkout either the master (release) or develop branch (see below): `git checkout master` or `git checkout release`

###  IMP develop vs. IMP master branch

The develop branch is where we work on developing the next release. In 6 months, this will be the next IMP. It is less stable (but should be much much more stable than it used to as the testing system improves more and more). It contains the newest IMP features and updates. Also, if you write your own code and contribute it back to IMP (see below) you enjoy the daily testing system, so you can be assured your code will be compatible with the next IMP release. It is recommended for advanced users.

The master branch is the release version - it means  you will have a relatively stable but frozen version of IMP, with minor bug updates from time to time, but will not get new features. If you add your own code, all your code changes will not be as easily shared with all other developers. Also, you will not enjoy the daily testing system (so your code might become incompatible or unstable with the next release of IMP, and require you to do considerable adjustments before contributing it back to IMP).

## If you are using IMP and writing code for your own use (not committing to IMP in the near future)

* Clone IMP and check out either the `master` or `develop` branchs (see above)
* Create your own branch to make it easy to keep track of your changes vs the ones from others. For instance, to create a branch named 'work': `git checkout master; git checkout -b work`
* Commit changes frequently to your branch: `git add <list_of_new_files>` and `git commit -a -m "<description of my recent changes>"`
* When you want to update IMP do
    1. `git checkout master; git pull origin master` to update master (or develop, if you branched from develop)
    1. `git checkout <mybranch>; git rebase master` to update your branch to the current master (or develop, if you branched from develop)
* And remember, always, commit changes frequently....
* If you ever mess thing up, you can restore all the changed files by doing `git checkout .` or `git reset HEAD --hard`. And if you commit a mistake, `git reflog`, `git rebase`, `git reset...`, `git commit --amend` are your friends.
* Consult with Daniel or Ben if you ever want to contribute your code back to IMP

## If you want to commit to IMP

If you want to commit to IMP, you should probably familiarize yourself with `git`. One of its strong suites is that there are excellent references, and google will find you good answers to almost any question you have (most only [Stack Overflow](http://www.stackoverflow.com). Some good overviews that IMP users have liked can be found at:
* [The official Git tutorial](http://git-scm.com/book/en/Getting-Started)
* [A light-weight explanation of most commands and workflows](http://www.atlassian.com/git/)
* a [git-flow teaser](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/)
* the full [git-flow description](http://nvie.com/posts/a-successful-git-branching-model/) with its graphical scheme
* a [video introducing git](http://www.youtube.com/watch?v=7N6VBtkCHSQ)
* [10 Things I Hate About Git](http://steveko.wordpress.com/2012/02/24/10-things-i-hate-about-git/).

In addition, help for any git command can be found by doing `git help <command>`.

### Developing based on the IMP master branch

If you choose to work through the master (release) branch, just work locally on your own branch (as described above) and consult Ben / Daniel before you want to contribute your code back to the joint repository.

### Developing based on the IMP develop branch

1. Clone the IMP repository and checkout the develop branch (see above)

1.  As explained in the following diagram, use git-flow to create new features, commit changes and check them back to the repository,. There are a number of different patterns, depending on the type of changes you want to make.

[[imp-flow.png]]

### The can't be bothered model
If you have a small change you want to make and can't be bothered dealing with `git`, make the change, generate a patch and then email the patch to an appropriate IMP developer (or, better yet, open up an [issue](https://github.com/salilab/imp/issues?state=open) with the commit).

`git diff HEAD > patch`

### Bug fixes to releases
If you are making a bug fix that will go into develop as well as patch the last release, use one of the other mechanisms and then open an issue assigned to `drussel` or `benmwebb` asking that it be merged into `master`.

### Small self contained changes to code you know well
If you are making a small change that you can finish quickly and it is to code you know well (and hence aren't interested in having anyone else look at the patch), you should just make the change in the `develop` branch and then push it to the repository.

1. To make the change do
```
git commit changed_files -m "title of commit

Description of the commit and possible a reference to the related issue like #123"
```
1. `git push origin develop`

### Large changes that take a long time or you want to share with just some people
If you are making a large change that, for example, touches a bunch of files or will not necessarily be finished before you would like to work on something else IMP related, use a `git flow` `feature` branch.

Doing this also allows you to share the change with other people to, before it is committed into develop (eg to get them to check it doesn't break anything, or to test it as you are developing it), use an imp-flow feature branch.

1. `git flow feature start feature_name` to start a new feature branch
1. Create a README.md describing the branch and do `git add README.md; git commit README.md -m "add README.md"`
1. `git commit changed_files -m "short commit message"`
1. `git flow feature publish feature_name` to publish the branch to `github`
1. `git flow feature track feature_name` initially get the feature branch
1. `git flow feature pull origin` to get any changes
1. `git push origin feature/feature_name` to push any new changes to the branch
1. When you are done and want to merge into develop, use something lijke `git rebase -i HEAD~20` to clean up the commit history (eg, remove your `README.md`), and then `git flow feature finish feature_name` to merge into develop.

### Developing a new module
If you are developing a new module or other large body of related code, create a new module in another repository and develop it against the release version of IMP.

Use `setup_git.py --module` to setup git hooks for a module clone.

Note, it may well make sense for the module to be developed against the release (`master`) branch. If so, please clearly state that in the info section of the module `README.md`.

### A major overhaul of a module

If you are doing a major rewrite of a module, or have made the module publish and then want to do further development in private, it may be best to

1. create a new, empty module in a new repository, name modulename2
1. run `path/to/imp/setup_git.py --module` to setup the repository (optional)
1. When you are interested in changing a particular class or function, copy the file into the new module and update
     - the macros (replace `MODULENAME` with `MODULENAME2`)
     - the include paths (so that it includes the new module config and the appropriate of the new or old files for the other headers)
     - add namespace scopes when needed to refer to classes in the old module
1. You then end up with a module with all the changed code. When you want to replace the old module you can merge on a file by file basis.

The other approach is to clone the old module, but that creates lots of duplicate code that has to be maintained in parallel, something that is always to be avoided if possible.