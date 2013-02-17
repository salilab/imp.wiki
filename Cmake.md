## Why use CMake
IMP now includes preliminary support for building using CMake. The key advantage of cmake over scons is that cmake separates the configure and build phases making edit, build, test loops much faster when you make small changes. When used with `ninja` compilation starts almost instantly.

## Differences from SCons

In CMake, configuration is only done when you run `cmake`. This needs to occur when
- your build environment changes (eg boost gets updated)
- new sources files/tests are added
- the set of enabled modules is changed
- your build configuration changes (e.g. from Debug to Release build)
In SCons, this expensive process (sort of) happens every time.

CMake can output XCode files, Ninja files, Makefiles etc, and so can be take advantage of each build platform.

## Building IMP with CMake
To use cmake, starting with a source dir `imp` and a build dir `debug`, your cwd, you can make a debug build like

``cmake ../imp -DCMAKE_BUILD_TYPE=Debug
make -j 8``

You can use `ninja` instead, if it is available. That is highly recommended when it is available.

Various aspects of IMP build behavior can be controlled via various variables. These can be set interactively using `ccmake` (eg `ccmake ../imp`). Key ones include:
- `IMP_DISABLED_MODULES`: A colon-separated list of disabled modules
- `IMP_MAX_CHECKS`: One of `NONE`, `USAGE`, `INTERNAL` to control what check levels will be supported.
- `IMP_MAX_LOG`: One of `SILENT`, `PROGRESS`, `TERSE`, `VERBOSE` to control what log levels are supported.
- `IMP_PER_CPP_COMPILATION`: A colon-separated list of modules to build one .cpp at a time.
- `CMAKE_BUILD_TYPE`: one of `Debug` or `Release`

An equivalent of the `scons build=fast` is
- `CMAKE_BUILD_TYPE=Release`
- `IMP_MAX_CHECKS=NONE`
- `IMP_MAX_LOG=SILENT`

## Testing IMP
Test are run using `ctest`. A good start is to run `ctest --output-on-failure`.

Note that things required by the tests are not built automatically, you have to build them first. We may change this, but we could never really get it right with `scons`.

## Broken bits
- installation doesn't work. Easy to fix.