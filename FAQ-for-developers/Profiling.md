# Profiling your code

## Linux

On linux you can use [gperftools](http://code.google.com/p/gperftools/?redir=1) for code profiling. The key bits are:
- install `gperftools` (available as a pre-built package on most platforms)
- make sure debugging symbols are being included in your build by, with `g++` or `clang++` adding `-g` to your `CMAKE_CXX_FLAGS`.
- use environment variables to control profiling.

## Mac

On a Mac, you can use the `Instruments` program that is part of the developer tools. It is pretty straight forwards to use.
