# Copyright (C) 2026 COIN-OR Foundation and others.
# All Rights Reserved.
# This file is distributed under the Eclipse Public License 2.0.

lib_LTLIBRARIES = libcoinpapilo.la

# the sources of PaPILO's papilo-core library (see papilo/CMakeLists.txt)
libcoinpapilo_la_SOURCES = \
  papilo/src/papilo/core/VariableDomains.cpp \
  papilo/src/papilo/core/SparseStorage.cpp \
  papilo/src/papilo/core/ConstraintMatrix.cpp \
  papilo/src/papilo/core/ProblemUpdate.cpp \
  papilo/src/papilo/core/Presolve.cpp \
  papilo/src/papilo/core/postsolve/PostsolveStorage.cpp \
  papilo/src/papilo/core/postsolve/Postsolve.cpp \
  papilo/src/papilo/core/ProbingView.cpp \
  papilo/src/papilo/presolvers/CoefficientStrengthening.cpp \
  papilo/src/papilo/presolvers/ConstraintPropagation.cpp \
  papilo/src/papilo/presolvers/DominatedCols.cpp \
  papilo/src/papilo/presolvers/DualFix.cpp \
  papilo/src/papilo/presolvers/DualInfer.cpp \
  papilo/src/papilo/presolvers/FixContinuous.cpp \
  papilo/src/papilo/presolvers/FreeVarSubstitution.cpp \
  papilo/src/papilo/presolvers/ImplIntDetection.cpp \
  papilo/src/papilo/presolvers/ParallelColDetection.cpp \
  papilo/src/papilo/presolvers/ParallelRowDetection.cpp \
  papilo/src/papilo/presolvers/Probing.cpp \
  papilo/src/papilo/presolvers/SimpleProbing.cpp \
  papilo/src/papilo/presolvers/SimpleSubstitution.cpp \
  papilo/src/papilo/presolvers/SingletonCols.cpp \
  papilo/src/papilo/presolvers/SingletonStuffing.cpp \
  papilo/src/papilo/presolvers/Sparsify.cpp \
  papilo/src/papilo/presolvers/SimplifyInequalities.cpp \
  papilo/src/papilo/presolvers/CliqueMerging.cpp

libcoinpapilo_la_LIBADD = $(PAPILO_LFLAGS)

# papilo/CMakeConfig.hpp is created by configure in the build directory
AM_CPPFLAGS = -I$(srcdir)/papilo/src -I$(builddir) -DPAPILO_USE_EXTERN_TEMPLATES

AM_CXXFLAGS = $(PAPILO_CFLAGS)

AM_LDFLAGS = $(LT_LDFLAGS)

# PaPILO's headers include each other as "papilo/...", so they go to
# $(includedir)/coin-or/papilo/... and coinpapilo.pc gives -I$(includedir)/coin-or

papilotopdir = $(includedir)/coin-or/papilo
papilotop_HEADERS = \
  papilo/src/papilo/Config.hpp
nodist_papilotop_HEADERS = papilo/CMakeConfig.hpp

papilocoredir = $(includedir)/coin-or/papilo/core
papilocore_HEADERS = \
  papilo/src/papilo/core/Components.hpp \
  papilo/src/papilo/core/ConstraintMatrix.hpp \
  papilo/src/papilo/core/MatrixBuffer.hpp \
  papilo/src/papilo/core/Objective.hpp \
  papilo/src/papilo/core/Presolve.hpp \
  papilo/src/papilo/core/PresolveMethod.hpp \
  papilo/src/papilo/core/PresolveOptions.hpp \
  papilo/src/papilo/core/ProbingView.hpp \
  papilo/src/papilo/core/Problem.hpp \
  papilo/src/papilo/core/ProblemBuilder.hpp \
  papilo/src/papilo/core/ProblemFlag.hpp \
  papilo/src/papilo/core/ProblemUpdate.hpp \
  papilo/src/papilo/core/Reductions.hpp \
  papilo/src/papilo/core/RowFlags.hpp \
  papilo/src/papilo/core/SingleRow.hpp \
  papilo/src/papilo/core/Solution.hpp \
  papilo/src/papilo/core/SparseStorage.hpp \
  papilo/src/papilo/core/Statistics.hpp \
  papilo/src/papilo/core/SymmetryStorage.hpp \
  papilo/src/papilo/core/VariableDomains.hpp

papilocorepostsolvedir = $(includedir)/coin-or/papilo/core/postsolve
papilocorepostsolve_HEADERS = \
  papilo/src/papilo/core/postsolve/BoundStorage.hpp \
  papilo/src/papilo/core/postsolve/Postsolve.hpp \
  papilo/src/papilo/core/postsolve/PostsolveStatus.hpp \
  papilo/src/papilo/core/postsolve/PostsolveStorage.hpp \
  papilo/src/papilo/core/postsolve/PostsolveType.hpp \
  papilo/src/papilo/core/postsolve/ReductionType.hpp \
  papilo/src/papilo/core/postsolve/SavedRow.hpp

papilomiscdir = $(includedir)/coin-or/papilo/misc
papilomisc_HEADERS = \
  papilo/src/papilo/misc/Alloc.hpp \
  papilo/src/papilo/misc/Array.hpp \
  papilo/src/papilo/misc/DependentRows.hpp \
  papilo/src/papilo/misc/Flags.hpp \
  papilo/src/papilo/misc/Hash.hpp \
  papilo/src/papilo/misc/MultiPrecision.hpp \
  papilo/src/papilo/misc/Num.hpp \
  papilo/src/papilo/misc/NumericalStatistics.hpp \
  papilo/src/papilo/misc/OptionsParser.hpp \
  papilo/src/papilo/misc/ParameterSet.hpp \
  papilo/src/papilo/misc/PrimalDualSolValidation.hpp \
  papilo/src/papilo/misc/Signature.hpp \
  papilo/src/papilo/misc/StableSum.hpp \
  papilo/src/papilo/misc/String.hpp \
  papilo/src/papilo/misc/Timer.hpp \
  papilo/src/papilo/misc/Validation.hpp \
  papilo/src/papilo/misc/Vec.hpp \
  papilo/src/papilo/misc/VectorUtils.hpp \
  papilo/src/papilo/misc/VersionLogger.hpp \
  papilo/src/papilo/misc/Wrappers.hpp \
  papilo/src/papilo/misc/compress_vector.hpp \
  papilo/src/papilo/misc/extended_euclidean.hpp \
  papilo/src/papilo/misc/fmt.hpp \
  papilo/src/papilo/misc/tbb.hpp

papiloiodir = $(includedir)/coin-or/papilo/io
papiloio_HEADERS = \
  papilo/src/papilo/io/BoundType.hpp \
  papilo/src/papilo/io/Message.hpp \
  papilo/src/papilo/io/MpsParser.hpp \
  papilo/src/papilo/io/MpsWriter.hpp \
  papilo/src/papilo/io/OpbParser.hpp \
  papilo/src/papilo/io/OpbWriter.hpp \
  papilo/src/papilo/io/ParseKey.hpp \
  papilo/src/papilo/io/Parser.hpp \
  papilo/src/papilo/io/SolParser.hpp \
  papilo/src/papilo/io/SolWriter.hpp

papilopresolversdir = $(includedir)/coin-or/papilo/presolvers
papilopresolvers_HEADERS = \
  papilo/src/papilo/presolvers/CliqueMerging.hpp \
  papilo/src/papilo/presolvers/CoefficientStrengthening.hpp \
  papilo/src/papilo/presolvers/ConstraintPropagation.hpp \
  papilo/src/papilo/presolvers/DominatedCols.hpp \
  papilo/src/papilo/presolvers/DualFix.hpp \
  papilo/src/papilo/presolvers/DualInfer.hpp \
  papilo/src/papilo/presolvers/FixContinuous.hpp \
  papilo/src/papilo/presolvers/FreeVarSubstitution.hpp \
  papilo/src/papilo/presolvers/ImplIntDetection.hpp \
  papilo/src/papilo/presolvers/ParallelColDetection.hpp \
  papilo/src/papilo/presolvers/ParallelRowDetection.hpp \
  papilo/src/papilo/presolvers/Probing.hpp \
  papilo/src/papilo/presolvers/SimpleProbing.hpp \
  papilo/src/papilo/presolvers/SimpleSubstitution.hpp \
  papilo/src/papilo/presolvers/SimplifyInequalities.hpp \
  papilo/src/papilo/presolvers/SingletonCols.hpp \
  papilo/src/papilo/presolvers/SingletonStuffing.hpp \
  papilo/src/papilo/presolvers/Sparsify.hpp

papilointerfacesdir = $(includedir)/coin-or/papilo/interfaces
papilointerfaces_HEADERS = \
  papilo/src/papilo/interfaces/GlopInterface.hpp \
  papilo/src/papilo/interfaces/GurobiInterface.hpp \
  papilo/src/papilo/interfaces/HighsInterface.hpp \
  papilo/src/papilo/interfaces/RoundingsatInterface.hpp \
  papilo/src/papilo/interfaces/ScipInterface.hpp \
  papilo/src/papilo/interfaces/SolverInterface.hpp \
  papilo/src/papilo/interfaces/SoplexInterface.hpp

papiloverificationdir = $(includedir)/coin-or/papilo/verification
papiloverification_HEADERS = \
  papilo/src/papilo/verification/ArgumentType.hpp \
  papilo/src/papilo/verification/CertificateInterface.hpp \
  papilo/src/papilo/verification/EmptyCertificate.hpp \
  papilo/src/papilo/verification/VeriPb.hpp

papiloexternalfmtdir = $(includedir)/coin-or/papilo/external/fmt
papiloexternalfmt_HEADERS = \
  papilo/src/papilo/external/fmt/chrono.h \
  papilo/src/papilo/external/fmt/color.h \
  papilo/src/papilo/external/fmt/compile.h \
  papilo/src/papilo/external/fmt/core.h \
  papilo/src/papilo/external/fmt/format-inl.h \
  papilo/src/papilo/external/fmt/format.h \
  papilo/src/papilo/external/fmt/locale.h \
  papilo/src/papilo/external/fmt/os.h \
  papilo/src/papilo/external/fmt/ostream.h \
  papilo/src/papilo/external/fmt/posix.h \
  papilo/src/papilo/external/fmt/printf.h \
  papilo/src/papilo/external/fmt/ranges.h

papiloexternalskadir = $(includedir)/coin-or/papilo/external/ska
papiloexternalska_HEADERS = \
  papilo/src/papilo/external/ska/bytell_hash_map.hpp \
  papilo/src/papilo/external/ska/flat_hash_map.hpp \
  papilo/src/papilo/external/ska/unordered_map.hpp

papiloexternalpdqsortdir = $(includedir)/coin-or/papilo/external/pdqsort
papiloexternalpdqsort_HEADERS = \
  papilo/src/papilo/external/pdqsort/pdqsort.h

papiloexternallusoldir = $(includedir)/coin-or/papilo/external/lusol
papiloexternallusol_HEADERS = \
  papilo/src/papilo/external/lusol/clusol.h

pkgconfiglibdir = $(libdir)/pkgconfig
pkgconfiglib_DATA = coinpapilo.pc

test:
	@echo "No test available for PaPILO."
