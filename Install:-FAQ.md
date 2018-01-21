Prerequisites are not found:
============================

If not done by your bashrc or "module load", you need to export PKG_CONFIG_PATH and/or CMAKE_PREFIX_PATH and/or hints. 

Typically, to find PETSc and SLEPc, you need to export:
- `export PKG_CONFIG_PATH="/path/to/petsc/local/lib/pkgconfig:${PKG_CONFIG_PATH}"`
- `export PKG_CONFIG_PATH="/path/to/slepc/local/lib/pkgconfig:${PKG_CONFIG_PATH}"`
- `export CMAKE_PREFIX_PATH="/path/to/petsc/local:${CMAKE_PREFIX_PATH}"`
- `export CMAKE_PREFIX_PATH="/path/to/slepc/local:${CMAKE_PREFIX_PATH}"`

Typically, if you do not use the Metis library compiled by PETSc, to give a hint to find Metis you need to export:
- `export Metis_DIR="/path/to/metis/local"`
- `export CMAKE_PREFIX_PATH="/path/to/metis/local:${CMAKE_PREFIX_PATH}"`

What is the minimal configuration of PETSc and SLEPc I should use:
==================================================================

- ~/petsc> ./configure --with-mpi=1 --download-mumps --download-scalapack ...
- ~/slepc> ./configure --download-arpack ...

Headers are not found:
======================

- STL C++ header: did you install a recent C++ compiler (C++11) and libstdc++-dev ?
- dlfcn.h: did you install libc-dev ?

Symbols are not found when linking:
===================================

You need to check that all prerequisites are consistent (unless link may break). Typically, the MPI/Boost/Metis installs found by CMake must be the ones used by PETSc and SLEPc.

Remove CMakeCache.txt if any. Set environment variables (PKG_CONFIG_PATH, CMAKE_PREFIX_PATH) before running cmake. Check paths are correct in the cmake summary before the build.

Not working on Windows:
=======================

Use debian. Windows is not meant to be supported.