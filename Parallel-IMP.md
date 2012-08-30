## OpenMP based parallelism

First, a quick down side, we loose clang++ support. On the up side, we may be able to do a great deal very quickly by adding directives to container restraints and BD update and using atomics for derivative accumulation.

## Task based parallelism

This thread for experiments with implementing parallel, shared memory version of IMP. The implementation will probably use C++11 atomics and intel TBB, but that remains to be figured out.

The remainder of this readme talks about various challenges.

### Evaluation
Evaluation has two parts, score state update and restraint evaluation. Each have their challenges. These can, mostly, be implemented using a custom ScoringFunction, although there is likely to be the need for lock support and stuff in the kernel.

### Score state update
We have the dependency graph and so can extract independent subsets of ScoreStates that can be evaluated in parallel. Further, various score states can probably be decomposed to make things more efficient. As a first pass, we can just force the score states to be updated in order, but ask each one of them if they can be decomposed, and if they can, use that. The easiest score states to decompose are the container based ones, for that (and below), we probably want a container that masks another container. Doing this efficiently could be tricky.

#### Restraint evaluation

The only intesting state here is the total score and the derivatives. Hopefully, these can be done through atomics and so achieved with little effort.


### Optimization

Certain optimizers (eg BD) can be parallelized quite easily. Simply chunking the particles with no locks will suffice.