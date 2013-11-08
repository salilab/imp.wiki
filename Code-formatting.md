This page details tools that can help you nicely format your source code.

## C++
As of llvm 3.4, [clang-format](http://clang.llvm.org/docs/ClangFormat.html) can nicely clean up all IMP code. It can be used from within [various editors](http://clang.llvm.org/docs/ClangFormat.html). To enable use of clang format indentation when you press tab in C++ mode emacs, add the following to your emacs config

    (load "~/src/dotfiles/lib/clang-format.el")
    (global-set-key [C-M-tab] 'clang-format-region)
    (add-hook 'c++-mode-hook 'my-c++-bindings)
    (defun my-c++-bindings ()
      (define-key c++-mode-map [tab] 'clang-format-region))

LLVM 3.4 can be installed in homebrew by doing `brew tab homebrew/versions` then `brew install llvm34 --with-clang`.

## Python
`autopep8` does a pretty good job cleaning up Python code when passed the `--aggressive` flag (it doesn't fix long lines otherwise). To install it run
`pip install --upgrade autopep8`. You may have to use `easy_install` to install `pip` first: `easy_install pip`.

You can make it so that emacs runs python files through `autopep8` on save with [py-autopep8.el](https://github.com/paetzke/py-autopep8.el). Be sure to modify it to use the `--aggressive` flag by changing the appropriate line to `   (if (zerop (call-process "autopep8" nil errbuf nil "--in-place" "--aggressive" "--aggressive" tmpfile))`.