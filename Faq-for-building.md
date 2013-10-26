## Building on Mac OS with homebrew python

CMake has trouble finding the required header and lib when building with `homebrew`. You need to add the following to your `cmake` call

     -DPYTHON_LIBRARY=/usr/local/Cellar/python/2.7.5/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib
     -DPYTHON_INCLUDE_DIR=/usr/local/Cellar/python/2.7.5/Frameworks/Python.framework/Versions/2.7/include/python2.7/


## Building on Mac OS 10.9

Boost hasn't caught up with the new compiler/libc++ yet. You need to patch `boost/config/compiler/clang.hpp`by commenting out the following lines:

    //#if !__has_feature(cxx_nullptr)
    //#  define BOOST_NO_CXX11_NULLPTR
    //#endif
