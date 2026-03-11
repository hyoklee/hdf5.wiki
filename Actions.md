# Images

Check [images](https://github.com/actions/runner-images?tab=readme-ov-file#available-images) first.

# Naming Convention

arch-os-build-compiler-option

# arch

Follow OpenBSD [convention](https://www.openbsd.org/plat.html).
amd64 is default.

* amd64
* arm64
* i386
* powerpc64(le)

# os

OpenBSD (obsd) is default.

* alp: alpine
* cent: CentOS
* cyg: Cygwin
* deb: Debian
* fbsd: FreeBSD
* lin: Linux (Ubuntu latest)
* kali: Kali (/ WSL)
* mac: mac-14 is default. (-1(3|4|5))
* msys2
* nbsd: NetBSD
* obsd
* ohos: OpenHarmony OS
* ora: Oracle (9 / WSL)
* sol: Solaris
* suse: OpenSuse TumbleWeed / WSL
* win(10|11|19): windows server 2022 is default. win19 is windows server 2019.
* WSL(-1|2): Default is WSL-2. win19 uses WSL-1.
* ubu: Ubuntu (/ WSL)

# build

CMake is default.

* auto
* cmake
* ninja
* spack
* xcode


# mpi

* cmpi: Cray MPI
* impi: Intel oneAPI MPI
* ompi: OpenMPI
* mpich: MPICH
* nvhpc: NVHPC (OpenMPI)

# compiler

gcc/gfortran or clang (mac) or MSVC (win) is default.

* aocc
* dvc: DevEco Clang
* fl: flang
* gcc_arm64|min: cross-compiler
* cl: clang (-(1(5|6|7)|2(0|1))
* icc
* icx
* ifx
* jdk: Java Development Kit (2(1|2|3|4))
* lf: lfortran
* ndk: Android Development Kit
* nvc(c): NVHPC C
 *nvc++: NVHPC C++
* nvfortran: NVHPC Fortran

# option

## configuration

* d = debug (release is default)
* r = release (default)
* -sh = build shared off
* st = build static

## compiler

* as = asserts
* aw = all warnings
* dw = developer warnings
* gcf = guard:cf
* mc = memchecker
* o4 = -O4 for clang
* s_l = sanitizer leak
* s_a = sanitizer address
* s_m - sanitizer memory

## languages

* cpp = C++
* f = Fortran
* py = Python (h5py)
* j = Java
* jl = Julia

## compression

* ae: libaec
* sz: szip
* zl: zlib
* zln: zlib-ng

## data conversion

* wa: accuracy
* we: exception

## parallel

* cc = concurrency
* pt = parallel tools

## API

* -h = high level (default is ON)
* mp = map api (VOL)
* nr = new reference (dimension map)
* da = debug apis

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
* v2: adios2
* va: async
* vc: cache
* ve: external passthrough
* vl: log
* vr: rest

## testing

* api = api testing
* bt = build testing

## packaging

* pmf = pack macos framework

## reporting

* cd = CDash (continue on error and submit result)
