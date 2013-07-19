# Git related questions

[Wiki](Home) > [[FAQ for developers]]

## What are some resources for getting started with GIT?
One of its strong suites is that there are excellent references, and google will find you good answers to almost any question you have (most only [Stack Overflow](http://www.stackoverflow.com). Some good overviews that IMP users have liked can be found at:
* [An introduction to GitHub](http://kbroman.github.io/github_tutorial)
* [The official Git tutorial](http://git-scm.com/book/en/Getting-Started)
* [A light-weight explanation of most commands and workflows](http://www.atlassian.com/git/)
* a [git-flow teaser](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/)
* the full [git-flow description](http://nvie.com/posts/a-successful-git-branching-model/) with its graphical scheme
* a [video introducing git](http://www.youtube.com/watch?v=7N6VBtkCHSQ)
* [10 Things I Hate About Git](http://steveko.wordpress.com/2012/02/24/10-things-i-hate-about-git/).

In addition, help for any git command can be found by doing `git help <command>`.

## What are the key git commands to use?

Show the branches in the log
`git log --graph --all --decorate`

Show which words change in the diff
`git diff --word-diff`  

Clean out unknown files from repository
`git clean -f -d -x`

Use a nice interface when there are merge conflicts
`git mergetool`
