# VDS test timing

Why `H5TEST-vds` hits the 1200 s ctest timeout on some CDash hosts, and what does and does not make it faster. Measured 2026-10-27 on a Windows 11 x64 workstation with Intel oneAPI icx 2026.1.

Related: [HDFGroup/hdf5#6808](https://github.com/HDFGroup/hdf5/issues/6808) (issue), [HDFGroup/hdf5#6809](https://github.com/HDFGroup/hdf5/pull/6809) (fix: scale the version-bound loop by the TestExpress level).

## Summary

- The serial `vds` test is bound by file create/open/flush/close latency on the host filesystem, not by CPU. A Release build is no faster than a Debug build.
- `HDF5_ENABLE_PARALLEL` adds about 10%. `HDF5_ENABLE_DEBUG_APIS` adds about 5%. Neither explains a timeout.
- Threads are not involved on Windows static builds: `H5pubconf.h` undefines `H5_HAVE_THREADS` for static Win32 builds, so no thread-pool configurations run.
- ctest adds nothing. The `runTest.cmake` wrapper gives the same per-pair time as running `vds.exe` by hand.
- Hosts that time out are simply slower per file operation: the raven (win-10) CDash run took 1504 s for 18 version-bound pairs, 83 s per pair, versus 24 to 27 s per pair here. The Cray Linux HPC host did not finish 8 pairs in 1200 s.

## Measurements

All trees: Ninja, static libraries, icx 2026.1, no Fortran, no tools, no HL, no zlib or szip, built from the `fix-6808-vds-testexpress` branch (6 version-bound pairs at the default smoke level, `HDF5TestExpress=3`). Each run was done alone on the machine.

| Tree | Configuration | Total | Per version-bound pair |
|------|---------------|-------|------------------------|
| pser | Debug, serial | 143 s | 23.8 s |
| ppar | Debug, parallel (Intel MPI) | 157 s | 26.2 s |
| prel | Release, serial | 152 s | 25.4 s |
| pda  | Release, serial, `HDF5_ENABLE_DEBUG_APIS=ON` (raven `f.r.bat`-like) | 160 s | 26.7 s |

Per pair, serial Debug vs parallel Debug:

| Pair | Serial | Parallel |
|------|--------|----------|
| (earliest, v200) | 26.5 s | 27.1 s |
| (v18, v200) | 24.6 s | 24.9 s |
| (v110, v200) | 23.2 s | 24.0 s |
| (v112, v200) | 21.2 s | 26.2 s |
| (v114, v200) | 23.1 s | 33.6 s |
| (v200, v200) | 24.5 s | 21.4 s |

For reference, the pre-fix 18-pair run recorded in an older local parallel Debug tree's ctest cost data was 483 s, i.e. 27 s per pair, consistent with the numbers above.

## Where the time goes inside a pair

From a Debug tree built with `-DVDS_TEST_VERBOSE` so the test prints one line per I/O configuration and sub-test (24 configurations per pair on Windows static builds, times 5 sub-tests). Per-line timing overhead of the logging loop (~30 ms) has been subtracted.

By source-file placement, averaged over 72 configurations each:

| Configuration | Average per configuration |
|---------------|---------------------------|
| different source file | 1.68 s |
| same source file | 0.70 s |

By sub-test, averaged over 144 runs each:

| Sub-test | Average |
|----------|---------|
| I/O with printf source | 0.46 s |
| I/O with unlimited selections | 0.24 s |
| basic I/O | 0.21 s |
| I/O with mixed selection types | 0.08 s |
| basic I/O via `H5Pset_vds_prefix()` | 0.01 s |

The API tests before the I/O loop take under a second per pair. The expensive parts are exactly the ones that create and close extra files: the different-source-file configurations, and the printf-source test, which probes source files by name until an open fails.

## Why parallel builds are not the cause

Nearly every `H5_HAVE_PARALLEL` block on the sec2 path is behind `using_mpi_vfd` or `H5F_HAS_FEATURE(f, H5FD_FEAT_HAS_MPI)`, so it costs a pointer test. The unconditional parts are:

- per `H5Dread`/`H5Dwrite`: one default-DXPL comparison, one transfer-mode fetch served from the H5CX default cache, and a call into `H5D__ioinfo_adjust` that returns immediately (`src/H5Dio.c`);
- per file open: two property reads of the collective-metadata flags (`src/H5Fint.c`);
- the zero-length early return in `H5FD_read`/`H5FD_write` is compiled out (`src/H5FDint.c`).

Measured cost: about 10%, within run-to-run noise except for one pair.

## What `HDF5_ENABLE_DEBUG_APIS` compiles in

```
-DH5AC_DEBUG -DH5CX_DEBUG -DH5D_CHUNK_DEBUG -DH5D_DEBUG -DH5F_DEBUG -DH5MM_DEBUG -DH5O_DEBUG -DH5T_DEBUG -DH5Z_DEBUG
```

Mostly print hooks that stay silent unless `HDF5_DEBUG` is set. `H5MM_DEBUG` swaps internal `memcpy` for a checked version and `H5O_DEBUG` enables object-header consistency walks. Measured cost: about 5%.

## What helps

1. Fewer version-bound pairs at the smoke level: done in [HDFGroup/hdf5#6809](https://github.com/HDFGroup/hdf5/pull/6809) (6 pairs instead of 18).
2. Fewer different-source-file configurations at the smoke level, which cost 2.4x the same-file ones.
3. On Windows hosts, excluding the build directory from real-time antivirus scanning; this usually recovers most of a 3x per-file-operation gap.
4. Library side, independent of the test: cache the opened source file across the mappings of one virtual dataset. `H5D__virtual_open_source_dset` goes through the external file cache, whose default size is zero, so each mapping in a different-source-file layout pays a full driver open and close.

## How the measurements were made

Configure one tree (vary `CMAKE_BUILD_TYPE`, `HDF5_ENABLE_PARALLEL`, `HDF5_ENABLE_DEBUG_APIS`; add `-DCMAKE_C_FLAGS=-DVDS_TEST_VERBOSE` for per-configuration output):

```bat
call "c:\Program Files (x86)\Intel\oneAPI\setvars.bat"
cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug ^
  -DCMAKE_C_COMPILER="C:/Program Files (x86)/Intel/oneAPI/compiler/latest/bin/icx.exe" ^
  -DBUILD_SHARED_LIBS=OFF -DHDF5_BUILD_FORTRAN=OFF -DHDF5_ENABLE_PARALLEL=OFF ^
  -DHDF5_ENABLE_ZLIB_SUPPORT=OFF -DHDF5_ENABLE_SZIP_SUPPORT=OFF ^
  -DHDF5_BUILD_TOOLS=OFF -DHDF5_BUILD_HL_LIB=OFF -DHDF5_BUILD_EXAMPLES=OFF -DHDF5_BUILD_CPP_LIB=OFF ..
cmake --build . --target vds
```

Run the test alone with a timestamp on every output line (Git Bash; the two oneAPI `bin` directories supply `libmmdd.dll` and `impi.dll`):

```bash
export PATH="/c/Program Files (x86)/Intel/oneAPI/compiler/latest/bin:/c/Program Files (x86)/Intel/oneAPI/mpi/latest/bin:$PATH"
export HDF5TestExpress=3
cd <tree>/test
../bin/vds.exe 2>&1 | while IFS= read -r line; do printf '%s %s\n' "$(date +%T.%N)" "$line"; done > vds_timing.log
```

Per-pair time is the gap between consecutive `Testing virtual dataset I/O with file version bounds:` lines. Note that `$(date)` forks once per line, about 30 ms on Windows, which is negligible for the normal 55-line output but must be subtracted for verbose runs.
