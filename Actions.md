# Images

Check [images](https://github.com/actions/runner-images?tab=readme-ov-file#available-images) first.

# Naming Convention

arch-os-build-compiler-option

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
* lin: Linux (Ubuntu latest)
* mac(1(3|4)): mac12 is default.
* msys2
* nbsd: NetBSD
* obsd
* win(10|11|2019): [windows server 2022](https://github.com/actions/runner-images?tab=readme-ov-file#available-images) is default.
* wsl:
  * ubu: Ubuntu / WSL
  * deb: Debian / WSL
  * kali: Kali / WSL
  * suse: OpenSuse TumbleWeed / WSL
  * ora: Oracle 9 / WSL

# build

CMake is default.

* auto
* cmake
* ninja
* spack
* xcode

# compiler

gcc/gfortran or clang(13) or MSVC is default.

* aocc
* fl: flang
* gcc_arm64|min: cross-compiler
* clang(1(5|6|7))
* icc
* icx
* lf: lfortran
* ndk
* nvhpc

# option

## compiler

* o4 = -O4 for clang

## configuration

* d = debug (release is default)
* r = release (default)
* -sh = build shared off
* st = build static

## languages

* h = high level
* cpp = C++
* f = Fortran
* h5py
* j = Java
* jl = Julia

## compression

* sz: Szip
* zl: zlib

## parallel

* mpich = MPICH
* ompi = Open MPI
* p = parallel for HPC toolkits such as NVHPC / oneAPI

## file locking

 * (-)lk = file locking (off)

## thread-safety

* ts = thread-safe

## vfd

* dr = direct vfd
* mr = mirror vfd
* s3 = read-only s3 vfd
* sf = sub-filing
* tv = test vfd

## vol

* mp = map api

## dimension map

* nr = new reference

## packaging

* pmf = pack macos framework

## reporting
* cd = CDash (continue on error and submit result)
