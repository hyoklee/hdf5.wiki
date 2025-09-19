# Dashboard

* [ptests/benchmark_hdf5](https://hyoklee.github.io/CGNS/dev/bench/)

# Parallel

* Build fails. Other CIs (mac, CodeQL) will fail when you enforce parallel.

```
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_mpi_comm’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:414:13: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  414 |     ctx_cgio.pcg_mpi_initialized = 0;
      |             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:415:30: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  415 |     MPI_Initialized(&ctx_cgio.pcg_mpi_initialized);
      |                              ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:417:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  417 |     if (ctx_cgio.pcg_mpi_initialized) {
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:423:15: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  423 |       ctx_cgio.pcg_mpi_comm=comm;
      |               ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:424:29: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  424 |       MPI_Comm_rank(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_rank);
      |                             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:424:53: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm_rank’
  424 |       MPI_Comm_rank(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_rank);
      |                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:425:29: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  425 |       MPI_Comm_size(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_size);
      |                             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:425:53: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm_size’
  425 |       MPI_Comm_size(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_size);
      |                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:428:20: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  428 |     return ctx_cgio.pcg_mpi_initialized ? CG_OK : CG_ERROR;
      |                    ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_mpi_info’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:442:13: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_info’
  442 |     ctx_cgio.pcg_mpi_info = info;
      |             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_pio_mode’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:462:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  462 |         ctx_cgio.default_pio_mode = H5FD_MPIO_INDEPENDENT;
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:464:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  464 |         ctx_cgio.default_pio_mode = H5FD_MPIO_COLLECTIVE;
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_open’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:514:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  514 |     if (ctx_cgio.pcg_mpi_comm == MPI_COMM_NULL) {
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_parent_data_write’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:1424:69: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
 1424 |     MPI_Allreduce(MPI_IN_PLACE, &num, 1, mpi_type, MPI_SUM, ctx_cgio.pcg_mpi_comm);
      |                                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_parentelements_write_data’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:1610:69: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
 1610 |     MPI_Allreduce(MPI_IN_PLACE, &num, 1, mpi_type, MPI_SUM, ctx_cgio.pcg_mpi_comm);
      |                                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘readwrite_multi_data_parallel’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:3116:47: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
 3116 |     herr = H5Pset_dxpl_mpio(plist_id, ctx_cgio.default_pio_mode);
      |                                               ^
make[2]: *** [src/CMakeFiles/cgns_shared.dir/build.make:191: src/CMakeFiles/cgns_shared.dir/pcgnslib.c.o] Error 1
make[2]: *** Waiting for unfinished jobs....
[  7%] Building C object src/CMakeFiles/cgns_static.dir/adf/ADF_interface.c.o
/home/runner/work/CGNS/CGNS/src/adf/ADF_interface.c:100: warning: "_POSIX_C_SOURCE" redefined
  100 |   #define _POSIX_C_SOURCE 200112L
      | 
<command-line>: note: this is the location of the previous definition
[  7%] Building C object src/CMakeFiles/cgns_static.dir/adf/ADF_internals.c.o
/home/runner/work/CGNS/CGNS/src/adf/ADF_internals.c:170: warning: "_POSIX_C_SOURCE" redefined
  170 |   #define _POSIX_C_SOURCE 200112L
      | 
<command-line>: note: this is the location of the previous definition
[  8%] Building C object src/CMakeFiles/cgns_static.dir/adfh/ADFH.c.o
/home/runner/work/CGNS/CGNS/src/adfh/ADFH.c:25: warning: "_POSIX_C_SOURCE" redefined
   25 |   #define _POSIX_C_SOURCE 200112L
      | 
<command-line>: note: this is the location of the previous definition
make[1]: *** [CMakeFiles/Makefile2:546: src/CMakeFiles/cgns_shared.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
[  8%] Building C object src/CMakeFiles/cgns_static.dir/pcgnslib.c.o
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘readwrite_data_parallel’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:195:45: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  195 |   herr = H5Pset_dxpl_mpio(plist_id, ctx_cgio.default_pio_mode);
      |                                             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘readwrite_shaped_data_parallel’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:354:47: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  354 |     herr = H5Pset_dxpl_mpio(plist_id, ctx_cgio.default_pio_mode);
      |                                               ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_mpi_comm’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:414:13: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  414 |     ctx_cgio.pcg_mpi_initialized = 0;
      |             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:415:30: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  415 |     MPI_Initialized(&ctx_cgio.pcg_mpi_initialized);
      |                              ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:417:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  417 |     if (ctx_cgio.pcg_mpi_initialized) {
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:423:15: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  423 |       ctx_cgio.pcg_mpi_comm=comm;
      |               ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:424:29: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  424 |       MPI_Comm_rank(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_rank);
      |                             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:424:53: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm_rank’
  424 |       MPI_Comm_rank(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_rank);
      |                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:425:29: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  425 |       MPI_Comm_size(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_size);
      |                             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:425:53: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm_size’
  425 |       MPI_Comm_size(ctx_cgio.pcg_mpi_comm, &ctx_cgio.pcg_mpi_comm_size);
      |                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:428:20: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_initialized’
  428 |     return ctx_cgio.pcg_mpi_initialized ? CG_OK : CG_ERROR;
      |                    ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_mpi_info’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:442:13: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_info’
  442 |     ctx_cgio.pcg_mpi_info = info;
      |             ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_pio_mode’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:462:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  462 |         ctx_cgio.default_pio_mode = H5FD_MPIO_INDEPENDENT;
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:464:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
  464 |         ctx_cgio.default_pio_mode = H5FD_MPIO_COLLECTIVE;
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_open’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:514:17: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
  514 |     if (ctx_cgio.pcg_mpi_comm == MPI_COMM_NULL) {
      |                 ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_parent_data_write’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:1424:69: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
 1424 |     MPI_Allreduce(MPI_IN_PLACE, &num, 1, mpi_type, MPI_SUM, ctx_cgio.pcg_mpi_comm);
      |                                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘cgp_parentelements_write_data’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:1610:69: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘pcg_mpi_comm’
 1610 |     MPI_Allreduce(MPI_IN_PLACE, &num, 1, mpi_type, MPI_SUM, ctx_cgio.pcg_mpi_comm);
      |                                                                     ^
/home/runner/work/CGNS/CGNS/src/pcgnslib.c: In function ‘readwrite_multi_data_parallel’:
/home/runner/work/CGNS/CGNS/src/pcgnslib.c:3116:47: error: ‘cgns_io_ctx_t’ {aka ‘struct _cgns_io_ctx_t’} has no member named ‘default_pio_mode’
 3116 |     herr = H5Pset_dxpl_mpio(plist_id, ctx_cgio.default_pio_mode);
      |                                               ^
make[2]: *** [src/CMakeFiles/cgns_static.dir/build.make:191: src/CMakeFiles/cgns_static.dir/pcgnslib.c.o] Error 1
make[2]: *** Waiting for unfinished jobs....
make[1]: *** [CMakeFiles/Makefile2:514: src/CMakeFiles/cgns_static.dir/all] Error 2
make: *** [Makefile:166: all] Error 2
Error: Process completed with exit code 2.
```
