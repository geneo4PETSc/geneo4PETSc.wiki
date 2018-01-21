How to run the test suite:
==========================

- `make check` builds the test utilities and run the test suite.
- `make checkv` does the same as `make check` but with verbosity.
- `make test` runs the test suite but don't build the test utilities.

The test suite fails:
=====================

Did you configure PETSc and SLEPc with the minimal following options:
- ~/petsc> ./configure --with-mpi=1 --download-mumps --download-scalapack ...
- ~/slepc> ./configure --download-arpack ...

The solver diverges:
====================

- GenEO is dedicated to SPD matrices: adding `-geneo_chk` can help to check this.
- Adding `-geneo_dbg` can help to understand the problem (create debug files globally and/or per domain).

Testing with "too" small matrices and "lots" of domains may fail:
=================================================================

GenEO is based on local eigen value problems (one per domain). If the A matrix is "too small" and the number of domains is "too big", the local eigen value problems may not be relevant (no physical meaning): the solve may break. 

Use "big enough" or "real life" (physical) matrices.
