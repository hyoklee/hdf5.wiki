# Naming Convention

arch-os-build-compiler-options

# arch

Follow OpenBSD convention.
amd64 is default.

* amd64
* arm64
* i386
* powerpc64(le)

# os

OpenBSD (obsd) is default.

* cyg: Cygwin
* fbsd: FreeBSD
* lin
* mac(1(3|4))
* msys2
* nbsd: NetBSD
* obsd
* win

# build

CMake is default.

* auto
* cmake
* ninja
* spack
* xcode

# compiler

gcc/gfortran is default.

* aocc
* fl: flang
* gcc_arm64: cross-compiler
* clang(1(5|6|7))
* icc
* icx
* lf: lfortran
* nvhpc

# option

* cd = CDash (continue on error and submit result)
* cpp = C++
* d = debug (release is default)
* f = Fortran
* h = high level
* h5py
* j = Java
* jl = Julia
* mpich = MPICH
* ompi = Open MPI
* p = parallel for HPC toolkits such as NVHPC / oneAPI
* r = release (default)
* s3 = read-only s3 vfd
* sh = build shared
* sf = sub-filing
* ts = thread-safe
