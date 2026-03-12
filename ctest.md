# ctest

If tool test fails, check `LD_LIBRARY_PATH`. It should point to `build/bin`.

```
h5dump: symbol lookup error: build/bin/libhdf5_tools.so.1000: undefined symbol: H5FD_STDIO_id_g
```
