This page details tools that can help you nicely format your source code.

## C++
As of llvm 3.4, [clang-format](http://clang.llvm.org/docs/ClangFormat.html) can nicely clean up all IMP code. It can be used from within [various editors](http://clang.llvm.org/docs/ClangFormat.html). 

#### Vim
Download [clang-format.py](https://llvm.org/svn/llvm-project/cfe/trunk/tools/clang-format/clang-format.py)
and put
```
map <C-K> :pyf <path-to-this-file>/clang-format.py<CR>
imap <C-K> <ESC>:pyf <path-to-this-file>/clang-format.py<CR>i
```
in your `.vimrc` (see also [this link](http://clang.llvm.org/docs/ClangFormat.html))

#### Emacs
To enable use of clang format indentation when you press tab in C++ mode emacs, add the following to your emacs config

    (load "~/src/dotfiles/lib/clang-format.el")
    (global-set-key [C-M-tab] 'clang-format-region)
    (add-hook 'c++-mode-hook 'my-c++-bindings)
    (defun my-c++-bindings ()
      (define-key c++-mode-map [tab] 'clang-format-region))

#### Command line
You can also run _clang-format_ from the command line to fix files in place: `clang-format -i --style=Google filename.cpp`.

#### Installation
LLVM 3.4 can be installed in homebrew by doing `brew tap homebrew/versions` then `brew install --HEAD llvm34 --with-clang`.

## Python
_autopep8_ does a pretty good job cleaning up Python code when passed the `--aggressive` flag (it doesn't fix long lines otherwise). 

#### Emacs
You can make it so that emacs runs python files through _autopep8_ on save with [py-autopep8.el](https://github.com/paetzke/py-autopep8.el). Be sure to modify it to use the `--aggressive` flag by changing the appropriate line to `   (if (zerop (call-process "autopep8" nil errbuf nil "--in-place" "--aggressive" "--aggressive" tmpfile))`.

#### Command line
You can run _autopep8_ from the command line: `autopep8 -i --aggressive --aggressive filename.py`.

#### Installation
To install it run
`pip install --upgrade autopep8`. You may have to use _easyinstall_ to install _pip_ first: `easy_install pip`.