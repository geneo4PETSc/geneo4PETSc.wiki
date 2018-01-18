
Symbols are not found when linking:
===================================

You need to check that all prerequisites are consistent (unless link may break). Typically, the MPI/Boost/Metis installs found by CMake must be the ones PETSc and SLEPc use.

Remove CMakeCache.txt if any. Set environment variables (PKG_CONFIG_PATH, CMAKE_PREFIX_PATH) before running cmake. Check paths are correct in the cmake summary.

