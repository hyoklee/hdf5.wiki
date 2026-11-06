# t_bigio hang on macOS with OpenMPI ompio

Why `MPI_TEST_t_bigio` hit the 1200 s ctest timeout in the `mac hk ninja clang j ompi ts` workflow on `macos-latest`, how the cause was isolated, and what fixed it. Investigated 2026-11-06.

Related: failing run [hyoklee/actions#42244835568](https://github.com/hyoklee/actions/actions/runs/42244835568), diagnostic matrix [hyoklee/actions#42272173622](https://github.com/hyoklee/actions/actions/runs/42272173622), fix [hyoklee/actions@9ba142ae](https://github.com/hyoklee/actions/commit/9ba142ae), passing run with the fix [hyoklee/actions#42275594464](https://github.com/hyoklee/actions/actions/runs/42275594464).

## Summary

- The hang is inside OpenMPI's ompio, not in HDF5. During the collective write for "Dataset4 write point selection", ompio's posix backend fails with `aio_write(): Resource temporarily unavailable` (EAGAIN). One rank errors out of the `vulcan_write_all` collective, the remaining ranks never return, and ctest kills the test after 1200 s.
- It needs 3 ranks. With 2 ranks ompio passes, which is why upstream's `macOS-26 Matrix Testing` workflow (OpenMPI 5.0.11, `MPIEXEC_MAX_NUMPROCS=2`) runs t_bigio in 43 s every night.
- The HDF5 library version does not matter. The pre-split library (748365323, before `5479cd2426a` "Split large independent MPI-IO transfers on pre-MPI-4 libraries") hangs the same way, so that commit is not involved.
- `HDF5_ENABLE_THREADSAFE` does not matter.
- Linux is unaffected. Ubuntu 24.04 with OpenMPI 4.1.6 passes t_bigio with 3 ranks under both ompio (64 s) and ROMIO (15 s).
- Fix: run the test step with `OMPI_MCA_io: romio341`. With it, the full workflow passes: 3277 of 3277 tests in 608 s, with t_bigio taking 16 s at 3 ranks.

## Environment

| Item | Value |
|------|-------|
| Runner | `macos-latest` (macOS 15, arm64, `hw.ncpu: 3`, 7 GB) |
| OpenMPI | Homebrew 5.0.11 |
| HDF5 | hyoklee/hdf5 develop, shared, parallel, threadsafe, `HDF5_ALLOW_UNSUPPORTED=ON`, clang toolchain, Ninja |
| Ranks | `MPIEXEC_MAX_NUMPROCS=3` |

## What the test printed

ctest only reports the timeout. Running `mpirun -np 3 ./t_bigio` directly in a 12-minute step shows where it stops:

```
Testing Dataset1 write by ROW
Testing Dataset2 write by COL
Testing Dataset3 write select ALL proc 0, NONE others
Testing Dataset4 write point selection
mca_fbtl_posix_ipwritev: error in aio_write():  Resource temporarily unavailable
vulcan_write_all: fbtl_ipwritev failed
##[error]The action 'np3 ompio' has timed out after 12 minutes.
```

No `*** Parallel ERROR ***` line follows. `VRFY_IMPL` in `testpar/testpar.h` calls `MPI_Abort` on a failed check, so HDF5 never got control back: the ranks are stuck inside the MPI collective.

## Diagnostic matrix

A temporary dispatch-only workflow built only `t_bigio` on `macos-latest` for four library variants and ran it three ways with a 12-minute step timeout.

| Library | Threadsafe | 3 ranks ompio | 3 ranks romio341 | 2 ranks ompio |
|---------|------------|---------------|------------------|---------------|
| develop (with split commit) | ON | hang | pass | pass |
| develop (with split commit) | OFF | hang | pass | pass |
| 748365323 (pre-split) | ON | hang | pass | pass |
| 748365323 (pre-split) | OFF | hang | pass | pass |

The only variable that changes the outcome is 3 ranks under ompio.

## Why macOS

ompio's `fbtl/posix` component issues the data transfers for the default `fcoll/vulcan` collective algorithm through POSIX AIO (`aio_write`, `aio_read`) so that communication and I/O overlap. macOS limits POSIX AIO per process through `kern.aioprocmax` (default 16) and system-wide through `kern.aiomax` (default 90). Once three ranks queue more requests than that, `aio_write` returns EAGAIN. vulcan reports the failure on the rank that hit it, but the collective does not propagate the error to the other ranks, so they block forever.

Linux AIO limits are far higher, which is why the same OpenMPI code path passes in a container.

## Fix

In `.github/workflows/mac_ninja_clang_j_opmpi_ts.yml`:

```yaml
      - name: test
        env:
          OMPI_MCA_io: romio341
        run: |
```

Alternatives that also avoid the problem, not used here:

- `MPIEXEC_MAX_NUMPROCS=2`, as upstream's macOS CI does.
- Raising `kern.aioprocmax` and `kern.aiomax` with `sudo sysctl` on the runner. Not tested.
- ompio tuning such as a different `fcoll` component or an AIO request limit on `fbtl_posix`. Parameter names differ between OpenMPI 4.1 and 5.0 and were not verified.

## ompio versus ROMIO

Both are MPI-IO implementations, the layer under `MPI_File_*` that HDF5's MPI-IO VFD (`H5FDmpio.c`) calls. OpenMPI ships both and selects one with the `io` MCA framework (`--mca io romio341` or `OMPI_MCA_io=romio341`).

| | ROMIO | ompio |
|---|---|---|
| Origin | Argonne, 1990s; the MPI-IO reference implementation | University of Houston; OpenMPI's own, default since OpenMPI 2.x |
| Where used | All of MPICH and its derivatives (Intel MPI, Cray MPICH, MVAPICH); bundled in OpenMPI as `romio341` (ROMIO from MPICH 3.4.1) | OpenMPI only |
| Structure | One module with ADIO file-system drivers | Modular: `fs` (file ops), `fbtl` (byte transfers), `fcoll` (collective algorithms), `sharedfp` (shared file pointer) |
| Data transfer | Blocking `pread`/`pwrite`/`pwritev` | `fbtl/posix` can use POSIX AIO for asynchronous transfers |
| Collective I/O | Two-phase with data sieving; tuned by `romio_cb_*`, `romio_ds_*`, `cb_buffer_size` hints | `fcoll/vulcan` by default, also `dynamic_gen2`, `two_phase`, `individual` |
| HDF5 experience | Nearly all parallel HDF5 testing and hint tuning; the Windows data-sieving lock workaround in `H5FDmpio.c` targets ROMIO | Less exercised by HDF5 CI; upstream macOS CI runs it only at 2 ranks |
| Observed t_bigio time, Linux, 3 ranks | 15 s | 64 s |

ROMIO is the safer choice for CI and most HPC sites. ompio is where OpenMPI's newer optimizations land, but its asynchronous backend is sensitive to OS AIO limits, as seen here.
