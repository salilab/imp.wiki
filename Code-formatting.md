This page details tools that can help you nicely format your source code.

## C++


## Python
`autopep8` does a pretty good job cleaning up Python code when passed the `--aggressive` flag (it doesn't fix long lines otherwise). To install it run
`pip install --upgrade autopep8`. 

You can make it so that emacs runs python files through `autopep8` on save with [py-autopep8.el](https://github.com/paetzke/py-autopep8.el). Be sure to modify it to use the `--aggressive` flag by changing the appropriate line to `   (if (zerop (call-process "autopep8" nil errbuf nil "--in-place" "--aggressive" "--aggressive" tmpfile))`.