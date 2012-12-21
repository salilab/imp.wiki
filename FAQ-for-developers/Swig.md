# Swig

[Wiki](Home) > [[FAQ for developers]]

## What files do I have to edit to connect C++ to Python]]

The `swig.i-in file` that you will find under `mymoduel/pyext`.

## Why is Swing telling me that a class is not defined?

The order of the includes in the swig.i-in matters. If a class uses code that is in another file, then you should put the later first. For example, if your class EnergyTermsRestraint requires EnergyTerms these lines in the swig.i-in must appear in this order:

`%include "IMP/mymodule/EnergyTerms.h"`

`%include "IMP/mymodule/EnergyTermsRestraint.h"`
