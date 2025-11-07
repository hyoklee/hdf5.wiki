# Dashboard

* [chunking](https://hyoklee.github.io/netcdf-c/benchmarks/)

# Serial

* mid size test hangs.

# Parallel

Build fails. This is same for IOR.

```
In file included from /home/runner/work/netcdf-c/netcdf-c/hdf5-install/include/H5public.h:51,
                 from /home/runner/work/netcdf-c/netcdf-c/hdf5-install/include/hdf5.h:21,
                 from /home/runner/work/netcdf-c/netcdf-c/netcdf-c/libdispatch/dvarinq.c:14:
/usr/lib/x86_64-linux-gnu/openmpi/include/mpi.h:423:37: error: conflicting types for ‘MPI_Comm’; have ‘struct ompi_communicator_t *’
  423 | typedef struct ompi_communicator_t *MPI_Comm;
      |                                     ^~~~~~~~
In file included from /home/runner/work/netcdf-c/netcdf-c/netcdf-c/libdispatch/dvarinq.c:11:
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/include/ncdispatch.h:84:13: note: previous declaration of ‘MPI_Comm’ with type ‘MPI_Comm’ {aka ‘int’}
   84 | typedef int MPI_Comm;
      |             ^~~~~~~~
/usr/lib/x86_64-linux-gnu/openmpi/include/mpi.h:428:29: error: conflicting types for ‘MPI_Info’; have ‘struct ompi_info_t *’
  428 | typedef struct ompi_info_t *MPI_Info;
      |                             ^~~~~~~~
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/include/ncdispatch.h:85:13: note: previous declaration of ‘MPI_Info’ with type ‘MPI_Info’ {aka ‘int’}
   85 | typedef int MPI_Info;
      |             ^~~~~~~~
make[2]: *** [libdispatch/CMakeFiles/dispatch.dir/build.make:233: libdispatch/CMakeFiles/dispatch.dir/dvarinq.c.o] Error 1
make[2]: *** Waiting for unfinished jobs....
[  6%] Building C object libsrc/CMakeFiles/netcdf3.dir/var.c.o
[  6%] Building C object libsrc/CMakeFiles/netcdf3.dir/dim.c.o
[  6%] Building C object libsrc/CMakeFiles/netcdf3.dir/ncx.c.o
make[1]: *** [CMakeFiles/Makefile2:2168: libdispatch/CMakeFiles/dispatch.dir/all] Error 2
[  6%] Building C object libsrc/CMakeFiles/netcdf3.dir/lookup3.c.o
[  7%] Building C object libsrc/CMakeFiles/netcdf3.dir/ncio.c.o
[  7%] Building C object libsrc/CMakeFiles/netcdf3.dir/memio.c.o
[  7%] Building C object libsrc/CMakeFiles/netcdf3.dir/mmapio.c.o
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/libsrc/mmapio.c: In function ‘mmapio_create’:
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/libsrc/mmapio.c:252:13: warning: ignoring return value of ‘write’ declared with attribute ‘warn_unused_result’ [-Wunused-result]
  252 |             write(fd,"",1);
      |             ^~~~~~~~~~~~~~
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/libsrc/mmapio.c: In function ‘mmapio_pad_length’:
/home/runner/work/netcdf-c/netcdf-c/netcdf-c/libsrc/mmapio.c:439:9: warning: ignoring return value of ‘write’ declared with attribute ‘warn_unused_result’ [-Wunused-result]
  439 |         write(mmapio->mapfd,"",mmapio->alloc);
      |         ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
[  7%] Building C object libsrc/CMakeFiles/netcdf3.dir/posixio.c.o
[  7%] Built target netcdf3
make: *** [Makefile:166: all] Error 2
Error: Process completed with exit code 2.
```