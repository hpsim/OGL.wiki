Welcome to the OGL wiki!

# High Level Overview

OGL provides a set of solver classes for example `GKOCG`, `GKOBiCGStab`, etc, which are derived from `GKOlduBase`. Here in a CRTP fashion the solver class, eg `GKOCG`, passes a GKO solver factory class, eg `GKOCGFactory`, to the `lduLduBase` class. The responsibility of the solver factory class is to provide a concrete implementation of the virtual `create_solver` function for each solver. The `lduLduBase` uses mixins to add core functionalities separating responsibilties. These core functionalities are
1. An interface to the host (ldu) matrix
2. The Ginkgo solver factory
3. The Ginkgo matrix handler
4. The Preconditioner

 
 
