# C++

[Wiki](Home) > [[FAQ for developers]]

## What is the difference between the two functions for adding Particle attributes?

Restraints are not allowed to add/remove/change attributes during restraint evaluation. The reason for this is that the order of evaluation of restraints is not defined and if restraints could change attributes, the score could depend on what order they were evaluated in. However, in certain cases it makes sense to cache computations in the particle so as to avoid having to recompute it next time (or in a different restraint). The (undocumented) method add_cache_attribute() provides a means to do that. The assumptions made are that
- any restraint that writes it should write an equivalent value
- it should get cleared if anything "significant" (a still vague concept) in the particle changes.

One usage of it currently is for the collision detection hierarchies used with rigid bodies. This hierarchy is computed on demand (for example when trying to evaluate a distance pair score on a pair of rigid bodies). Any time the rigid body is changed (eg the internal coordinates of a member are changed), the hierarchy gets cleared out and must be recomputed the next time.

## What is this XXXEXPORT stuff?
In IMP we only export selected functions and classes from the dynamic linked libraries. This is required for things to work on Windows; while it is not strictly necessary on other platforms it gives slightly faster code. As a result, each class/function that is used outside of the library needs to be marked with IMPMODULENAMEEXPORT. The rules for doing this are as follows:

* Any class which has any methods which are implemented in a .cpp file must be declared as
   `class IMPMODULENAMEEXPORT ClassName: public BaseClass{};`
* Any function whose implementation is in a .cpp file must be declared as
   `IMPMODULENAMEEXPORT ReturnType function_name(ArgumentType arg_name);`
* Non-template functions defined entirely in a header must be declared inline and **NOT** have an `IMPMODULENAMEEXPORT`
* Template functions or classes must **NOT** have `IMPMODULENAMEEXPORT` tags

Note that the pickiest compiler about this is the Visual Studio compiler, so the fact that your code works with gcc does not guarantee it is correct.

## How do I use CPPCheck with IMP

`cppcheck --enable=all . -I../debug/build/include --template="{file}:{line}:{severity},{id},{message}"`

## What does this mean? IMP.InternalException: Internal check failure: Particle BLAH missing required attributes for decorator MyDecorator

You are trying to decorate a particle before setting it up as an instance of the decorator. Use MyDecorator.setup_particle(blah)
and now you can decorate:
MyDecorator(blah)
