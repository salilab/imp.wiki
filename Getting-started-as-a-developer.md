## Cloning the repository
Create a local clone of the git repository:

1.  Use `git clone ssh://git@github.com/salilab/imp.git` to clone the shared hierarchy locally. This might not work if you're behind a firewall or on a private network - but many such setups allow web traffic, so you can try `git clone https://<username>@github.com/salilab/imp` instead.

1. run `./setup_git.py` to configure format checks and `git flow`

1. checkout either the master (release) or develop branch (see below): `git checkout master` or `git checkout develop`

###  IMP develop vs. IMP master branch
- `master`: The master branch is the latest IMP release. It is updated with bug fixes when needed and a new release is made every 6 months. Use this branch if you want a stable IMP version to use and are not frequently contributing code back to IMP.

- `develop`: The develop branch is where we work on developing the next release. As it is where people commit new features and functionality, it is more up to date than release, but also less stable (functionality can change and break). If you are using the develop branch, you should update relatively frequently as old versions are not supported.

To switch branches do `git checkout develop` or `git checkout master`.

## If you are using IMP and writing code for your own use (not committing to IMP in the near future)

* Clone IMP.
* You can put your code into the `scratch` module (or anywhere else, but the `scratch` module is an empty module created for this purpose).
* Commit changes frequently: `git add <list_of_new_files>` and `git commit -a -m "<description of my recent changes>"`
* When you want to update IMP do
    1. `git fetch` to get any changes to IMP
    1. `git rebase master origin/master` to update your checkout out copy
* And remember, always, commit changes frequently.... git makes it easy to undo, but only if you commit things to git.
* If you have a small change you want to make make the change, generate a patch and then email the patch to an appropriate IMP developer (or, better yet, open up an [issue](https://github.com/salilab/imp/issues?state=open) with the commit). Use variants on `git diff HEAD > patch` to generate a patch.
* Consult with Daniel or Ben if you ever want to contribute large blocks of code back to IMP.

## If you want to use the develop branch and to commit to IMP

First, clone the IMP repository and checkout the develop branch (see above)

You should probably familiarize yourself with `git`. One of its strong suites is that there are excellent references, and google will find you good answers to almost any question you have (most only [Stack Overflow](http://www.stackoverflow.com). Some good overviews that IMP users have liked can be found at:
* [The official Git tutorial](http://git-scm.com/book/en/Getting-Started)
* [A light-weight explanation of most commands and workflows](http://www.atlassian.com/git/)
* a [git-flow teaser](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/)
* the full [git-flow description](http://nvie.com/posts/a-successful-git-branching-model/) with its graphical scheme
* a [video introducing git](http://www.youtube.com/watch?v=7N6VBtkCHSQ)
* [10 Things I Hate About Git](http://steveko.wordpress.com/2012/02/24/10-things-i-hate-about-git/).

In addition, help for any git command can be found by doing `git help <command>`.

Then, there are a number of different patterns of writing, committing and contributing back code, depending on the type of changes you want to make. See [Commit flow chart](Commit-flow) for a flow chart of the various commit processes.

### The can't be bothered model
If you have a small change you want to make and can't be bothered dealing with `git`, make the change, generate a patch and then email the patch to an appropriate IMP developer (or, better yet, open up an [issue](https://github.com/salilab/imp/issues?state=open) with the commit).

`git diff HEAD > patch`

### Small self contained changes to code you know well
If you are making a small change that you can finish quickly and it is to code you own (and hence aren't interested in having anyone else look at the patch), you should just make the change in the `develop` branch and then push it to the repository.

1. To make the change do
```
git commit changed_files -m "title of commit

Description of the commit and possible a reference to the related issue like #123"
```
1. `git push origin develop`

### Large changes that take a long time or you want to share prior to committing to develop
If you are making a large change that, for example, touches a bunch of files or will not necessarily be finished before you would like to work on something else IMP related, use a `git flow` `feature` branch.

Doing this also allows you to share the change with other people to, before it is committed into develop (eg to get them to check it doesn't break anything, or to test it as you are developing it), use an imp-flow feature branch.

1. `git flow feature start feature_name` to start a new feature branch
1. Create a README.md describing the branch and do `git add README.md; git commit README.md -m "add README.md"`
1. `git commit changed_files -m "short commit message"`
1. `git flow feature publish feature_name` to publish the branch to `github`
1. `git flow feature track feature_name` initially get the feature branch
1. `git flow feature pull origin` to get any changes
1. `git push origin feature/feature_name` to push any new changes to the branch

If you want someone to inspect your changes, you can create a github pull request (see button on top of the github page). Doing this creates a nice environment for people to comment on the code.

When you are done and want to merge into develop do

1. `git rebase develop` to rebase the commits in the branch against the current develop branch. This creates a new IMP version (adding your changes to the current develop branch) so you should probably run tests.
1. `git rebase -i HEAD~20` to clean up the commit history (eg, remove your `README.md`) and merge commits that aren't by themselves interesting. You may want to simply merge all commits into one, it the branch is not large. **WARNING: never rebase something you have already pushed to a shared branch!**
1. `git flow feature finish -rF feature_name` to merge into develop. If this results in a last commit that is a merge commit (a message like "Merge..."), then you probably didn't rebase before merging. Use `git reflog` to find the hash of the repository before the merge, and `git reset --hard <hash>` to undo the merge, clean up your branch and try again.  **WARNING: never reset something you have already pushed to a shared branch!**
1. `git push origin :feature/<feature_name>` to remove the branch from the github repository if you shared it

### Developing a new module
If you are developing a new module or other large body of related code, create a new module in another repository and develop it against the release version of IMP.

Use `path/to/imp/setup_git.py --module` to setup git hooks for a module clone.

Note, it may well make sense for the module to be developed against the release (`master`) branch, in some cases. If so, please clearly state that in the info section of the module `README.md`.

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

### Bug fixes to releases
If you are making a bug fix that will go into develop as well as patch the last release, use one of the other mechanisms and then open an issue assigned to `drussel` or `benmwebb` and connected to the milestone for the next point release (eg a milestone with a name like `IMP 2.0.1 point release`).