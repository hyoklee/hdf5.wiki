# CTest

## Undefined Symbol

```
h5dump: symbol lookup error: build/bin/libhdf5_tools.so.1000: undefined symbol: H5FD_STDIO_id_g
```

If tool test fails, check `LD_LIBRARY_PATH`. It should point to `build/bin`.


## UCX ERROR 

```
 sys.c:618  UCX  ERROR shmget(size=2097152 flags=0xfb0) for mm_recv_desc failed: Operation not permitted, please check shared memory limits by 'ipcs -l'
****REFER: and </vds_dset> has rank 3, dimensions [6x8x14], max dimensions [18446744073709551615x8x14]
```

If UCX ERROR occurs during `ph5diff` test, try `export UCX_TLS=^shm`.

