# Copyright (C) 2026 COIN-OR Foundation and others.
# All Rights Reserved.
# This file is distributed under the Eclipse Public License 2.0.
#
# Builds the PaPILO presolve library (https://github.com/scipopt/papilo) for
# use by COIN-OR projects. PaPILO itself is distributed under the Apache
# License 2.0; see papilo/LICENSE after running get.Papilo.

#############################################################################
#                       Names and other basic things                        #
#############################################################################

AC_INIT([ThirdPartyPapilo],[devel],[https://github.com/coin-or-tools/ThirdParty-Papilo/issues/new],[],[https://github.com/coin-or-tools/ThirdParty-Papilo])

AC_COPYRIGHT([
Copyright 2026 COIN-OR Foundation and others.
All Rights Reserved.
This file is part of the open source package Coin which is distributed
under the Eclipse Public License.])

# List one file in the package so that the configure script can test
# whether the package is actually there
AC_CONFIG_SRCDIR(papilo/src/papilo/core/Presolve.cpp)

AC_COIN_INITIALIZE

#############################################################################
#                         Standard build tool stuff                         #
#############################################################################

# PaPILO is C++ only
AC_COIN_PROG_CXX

# Initialize libtool
AC_COIN_PROG_LIBTOOL

AC_LANG_PUSH(C++)

# PaPILO needs C++14
AC_MSG_CHECKING([whether $CXX supports C++14])
AC_COMPILE_IFELSE([AC_LANG_PROGRAM([
  #if __cplusplus < 201402L
  #error C++14 not enabled
  #endif
  ],[])],
  [AC_MSG_RESULT([yes])],
  [orig_CXXFLAGS="$CXXFLAGS"
   CXXFLAGS="$CXXFLAGS -std=c++14"
   AC_COMPILE_IFELSE([AC_LANG_PROGRAM([
     #if __cplusplus < 201402L
     #error C++14 not enabled
     #endif
     ],[])],
     [AC_MSG_RESULT([with -std=c++14])],
     [AC_MSG_RESULT([no])
      AC_MSG_ERROR([PaPILO requires a C++14 compiler.])])])

#############################################################################
#                            PaPILO version                                 #
#############################################################################

AC_MSG_CHECKING([PaPILO version])
papilo_cmake="$srcdir/papilo/CMakeLists.txt"
papilo_ver_major=`sed -n -e 's/^set(PAPILO_VERSION_MAJOR \([[0-9]]*\)).*/\1/p' $papilo_cmake`
papilo_ver_minor=`sed -n -e 's/^set(PAPILO_VERSION_MINOR \([[0-9]]*\)).*/\1/p' $papilo_cmake`
papilo_ver_patch=`sed -n -e 's/^set(PAPILO_VERSION_PATCH \([[0-9]]*\)).*/\1/p' $papilo_cmake`
papilo_api_ver=`sed -n -e 's/^set(PAPILO_API_VERSION \([[0-9]]*\)).*/\1/p' $papilo_cmake`
if test -z "$papilo_ver_major" || test -z "$papilo_ver_minor" || test -z "$papilo_ver_patch" || test -z "$papilo_api_ver" ; then
  AC_MSG_ERROR([cannot determine the PaPILO version from $papilo_cmake])
fi
PAPILO_VERSION="$papilo_ver_major.$papilo_ver_minor.$papilo_ver_patch"
AC_MSG_RESULT([$PAPILO_VERSION (API $papilo_api_ver)])
AC_SUBST(PAPILO_VERSION)
AC_DEFINE_UNQUOTED([PAPILO_VERSION_MAJOR],[$papilo_ver_major],[PaPILO major version])
AC_DEFINE_UNQUOTED([PAPILO_VERSION_MINOR],[$papilo_ver_minor],[PaPILO minor version])
AC_DEFINE_UNQUOTED([PAPILO_VERSION_PATCH],[$papilo_ver_patch],[PaPILO patch version])
AC_DEFINE_UNQUOTED([PAPILO_VERSION_TWEAK],[0],[PaPILO tweak version])
AC_DEFINE_UNQUOTED([PAPILO_API_VERSION],[$papilo_api_ver],[PaPILO API version])

#############################################################################
#                              Dependencies                                 #
#############################################################################

# PaPILO's headers need header-only parts of Boost (multiprecision, dynamic_bitset,
# heap, ...), both for building the library and for every user of it.
AC_COIN_CHK_LIBHDR(Boost,[PAPILO],[],[],[],[],
  [#include <boost/version.hpp>
   #include <boost/multiprecision/cpp_bin_float.hpp>
   #include <boost/dynamic_bitset.hpp>
   #if BOOST_VERSION < 106500
   #error PaPILO needs Boost 1.65 or later
   #endif
  ])
if test "$coin_has_boost" != yes ; then
  AC_MSG_ERROR([PaPILO needs the Boost headers. Use --with-boost-cflags=-I<dir> to say where they are.])
fi
# the Boost flags have to be in the Cflags of coinpapilo.pc, as PaPILO's headers include Boost
BOOST_CFLAGS="$boost_cflags"
AC_SUBST(BOOST_CFLAGS)

# TBB lets PaPILO run presolvers in parallel; without it PaPILO is sequential.
AC_COIN_CHK_LIBHDR(TBB,[PAPILO],[-ltbb],[],[],
  [tbb::task_arena arena(1); (void)arena;],
  [#include <tbb/task_arena.h>],
  [default_skip])
# The headers use TBB when PAPILO_TBB is set, so users need its flags too.
TBB_CFLAGS=
TBB_LFLAGS=
if test "$coin_has_tbb" = yes ; then
  AC_DEFINE([PAPILO_TBB],[1],[Define if PaPILO uses TBB])
  TBB_CFLAGS="$tbb_cflags"
  TBB_LFLAGS="$tbb_lflags"
fi
AC_SUBST(TBB_CFLAGS)
AC_SUBST(TBB_LFLAGS)

# std::atomic may need -latomic
AC_MSG_CHECKING([whether std::atomic needs -latomic])
AC_LINK_IFELSE([AC_LANG_PROGRAM([#include <atomic>],
  [std::atomic<long long> x(0); return (int)x.load();])],
  [AC_MSG_RESULT([no])],
  [orig_LIBS="$LIBS"
   LIBS="$LIBS -latomic"
   AC_LINK_IFELSE([AC_LANG_PROGRAM([#include <atomic>],
     [std::atomic<long long> x(0); return (int)x.load();])],
     [AC_MSG_RESULT([yes])
      PAPILO_LFLAGS="$PAPILO_LFLAGS -latomic"],
     [AC_MSG_RESULT([unknown])])
   LIBS="$orig_LIBS"])

# PaPILO uses ska::bytell_hash_map if it compiles, else std::unordered_map
AC_MSG_CHECKING([whether ska::bytell_hash_map compiles])
orig_CPPFLAGS="$CPPFLAGS"
CPPFLAGS="$CPPFLAGS -I$srcdir/papilo/src/papilo/external"
AC_COMPILE_IFELSE([AC_LANG_PROGRAM([#include "ska/bytell_hash_map.hpp"],
  [ska::bytell_hash_map<int,int> hashmap; (void)hashmap;])],
  [AC_MSG_RESULT([yes])],
  [AC_MSG_RESULT([no])
   AC_DEFINE([PAPILO_USE_STANDARD_HASHMAP],[1],[Define if PaPILO uses std::unordered_map])])
CPPFLAGS="$orig_CPPFLAGS"

AC_LANG_POP(C++)

# PaPILO has no dependencies with .pc files, so nothing else substitutes this
AC_SUBST(PAPILO_PCFILES)

AC_COIN_FINALIZE_FLAGS([PAPILO])

AC_CONFIG_FILES([Makefile coinpapilo.pc])
AC_CONFIG_HEADERS([config.h papilo/CMakeConfig.hpp:CMakeConfig.hpp.in])

AC_COIN_FINALIZE
