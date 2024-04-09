# GitHub-generated Source Code Packages

They include hidden files.
Please use our tarballs, not the auto-generated ones.

https://github.com/orgs/community/discussions/6003


# Oracle Linux 9.1 RPM Installation

Install gfortran first.

```dnf install gfortran```

Otherwise, you get an error message

```
# rpm -i HDF5-1.14.4.2-1.x86_64.rpm
error: Failed dependencies:
        libgfortran.so.5()(64bit) is needed by HDF5-1.14.4.2-1.x86_64
        libgfortran.so.5(GFORTRAN_8)(64bit) is needed by HDF5-1.14.4.2-1.x86_64
```

# WSL v1

Both Debian and Kali fail `dt_arith` test.
OpenSuse 15.2 hangs during configuration for both CMake & Autotools.

# Solaris 11.4

## tar

Use gtar.

```tar: pax_global_header: typeflag 'g' not recognized, converting to regular file```

## autoconf

Default is 2.69. HDF5 requires 2.71.

Latest package can't be installed.

```
 pkg install: No matching version of developer/build/automake can be installed:
1176
    Reject:  pkg://solaris/developer/build/automake@1.16.3-11.4.42.0.0.111.0
1177
    Reason:  This version is excluded by installed incorporation consolidation/userland/userland-incorporation@11.4-11.4.0.0.1.14.0
```

Use snapshot, which doesn't require `autogen.sh`.

## cmake

CMake version is too old.

```CMake 3.18 or higher is required.  You are running version 3.9.1```


# Windows H5DUMP-tfloatsattrs

Win19 MSVC Debug mode test fails. 
Release mode is fine.

Win22 MSVC is fine for Debug mode.

Win22 Intel oneAPI Release mode fails.

# CDash Continuous

If there are many timeout errors, they affect the next cron job.
CDash Continuous group will look abnormal.

# Doxygen and clang-formatter

  The `\image` doesn't allow long caption (>110) that will be split by clang-formatter.
# vcpkg

Ubuntu Preview / WSL doesn't work for hdf5:mingw64 package.

# OpenMPI

Version 4.1.5 or above is necessary to pass all tests.

| OS | Version |
|----|---------|
| Oracle Linux 9 | 4.1.1 |
| OpenBSD | 4.1.4 |
| Debian | 4.1.4 |
| Ubuntu Preview | 4.1.6 |

# MPICH

| OS | Version |
|----| --------|
| Oracle 9.1 | 4.1.1 |


# Compression

Never assume zlib output is the same. 
zlib works differently on different CPU architectures. 
Fedora now uses zlib-ng.

# s390x riscv64 Autotools

 g++ is required. 
 libcpp is required. Install it via cmake package.

# NFS Doesn't Work

`use_append_mchunks` test will fail.

# Windows Intel oneAPI HPC Toolkit

Intel oneAPI MPI is mostly 3.x and supports some 4.0.

```
	106 - MPI_TEST_testphdf5 (Failed)
	125 - MPI_TEST_t_pflush1 (Timeout)
	131 - MPI_TEST_t_pmulti_dset (Failed)
	132 - MPI_TEST_t_select_io_dset (Failed)
	134 - MPI_TEST_t_filters_parallel (Timeout)
	2532 - H5_ph5_filtered_writes (Failed)
	2534 - H5_ph5_filtered_writes_no_sel (Failed)
```
# Arm64 Hangs

## OpenBSD
```
The following tests FAILED:
	  5 - H5TEST-testhdf5-select (Timeout)
	 47 - H5TEST-set_extent (Timeout)
	105 - H5SHELL-test_swmr (Timeout)
```

## FreeBSD
```
The following tests FAILED:
	105 - H5SHELL-test_swmr (Timeout)
```

# CTEST_TEST_TIMEOUT

Some tests (e.g., swmr) do not have TIMEOUT property.

# NVHPC 24.3

`dt_arith` (debug & release) and `dtransform` (release) tests fail.

# Flang and LFortran

They are not supported yet.

## LFortran on FreeBSD

```
checking if Fortran compiler version compatible with Fortran 2003... no
configure: error: Fortran compiler lacks required Fortran 2003 features; unsupported Fortran 2003 compiler, remove --enable-fortran
```

# Flang-new Latest

Configuration fails:

```
CMake Error at config/cmake/HDF5UseFortran.cmake:171 (list):
  list index: 2 out of range (-2, 1)
```
