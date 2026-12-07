# ThirdParty-Papilo

This is an autotools-based build system for
[PaPILO](https://github.com/scipopt/papilo) (Parallel Presolve for Integer
and Linear Optimization), so that COIN-OR projects such as SYMPHONY and Cbc
can use it as a presolver. It builds PaPILO's `papilo-core` library as
`libcoinpapilo` and installs the headers and a `coinpapilo.pc` file for
pkg-config.

PaPILO is developed at Zuse Institute Berlin and distributed under the
Apache License 2.0. The build files in this project are distributed under
the Eclipse Public License 2.0.

## Dependencies

- A C++14 compiler.
- The [Boost](https://www.boost.org) headers (PaPILO's headers include them,
  so users of the library need them too). No compiled Boost library is
  needed.
- Optionally [oneTBB](https://github.com/uxlfoundation/oneTBB), which lets
  PaPILO run presolvers in parallel. Without it PaPILO is sequential. Enable
  it with `--with-tbb`.

GMP, quadmath, LUSOL and PaPILO's command line program and solver interfaces
are not built.

## Building

1. Get the PaPILO source:

       ./get.Papilo

2. Configure, build and install:

       ./configure --prefix=/your/install/dir --with-boost-cflags="-I/path/to/boost/include"
       make
       make install

   If the Boost headers are in a standard location, `--with-boost-cflags` is
   not needed.

## Using it

Headers are installed in `<prefix>/include/coin-or/papilo` and included as
`papilo/...`, for example `#include "papilo/core/Presolve.hpp"`. Use

    pkg-config --cflags --libs coinpapilo

to get the compiler and linker flags.
