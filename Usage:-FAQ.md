How to run the test suite:
==========================

- `make check` builds the test utilities and run the test suite.
- `make checkv` does the same as `make check` but with verbosity.
- `make test` runs the test suite but don't build the test utilities.

The solver diverges:
====================

- GenEO is dedicated to SPD matrices: adding `-geneo_chk` can help to check this.
- Adding `-geneo_dbg` can help to understand the problem (create debug files globally and/or per domain).