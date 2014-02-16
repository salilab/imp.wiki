There a several pathways by which lists of spatially close pairs of particles are generated. In all cases, the lists are of close balls, that is pairs where the distance between the balls (defined by the coordinates and radius) is smaller than a threshold.

The three most common points of usage are
- IMP::container::ClosePairContainer
- IMP::core::ExcludedVolumeRestraint
- IMP::container::CloseBipartitePairContainer

They, all use slightly different code paths but have an overall similar structure:
- 