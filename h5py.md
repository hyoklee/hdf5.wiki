# Dashboard

* [Time](https://hyoklee.github.io/h5py/benchmarks/time/)
* [Speed](https://hyoklee.github.io/h5py/benchmarks/speed/)

# Test

* h5 = develop
* GH = GitHub
* WSL = ubu-24 on Windows Subsystem for Linux
* ajelenak = AJ's h5py [fork](https://github.com/ajelenak/h5py/tree/fix-test-h5pl-remove)

|Site  | Python | h5py    | Errors |
|------|--------|---------|--------|
|GH    | 3.13.5 | master  |  [1](https://github.com/HDFGroup/hdf5/issues/5790) |
|WSL   | 3.13.5 | ajelenak|  0     |
|GH    | 3.13.5 | ajelenak|  2     |
|GH    | 3.12.3 | ajelenak|  2     |



```
=========================== short test summary info ============================
ERROR opt/spack/linux-zen2/py-h5py-master-i5rckmgqoesk65jc46xwx3rx3zg7xkfk/lib/python3.12/site-packages/h5py/tests/test_file.py - Failed: 'slow' not found in `markers` configuration option
ERROR opt/spack/linux-zen2/py-h5py-master-i5rckmgqoesk65jc46xwx3rx3zg7xkfk/lib/python3.12/site-packages/h5py/tests/test_ros3.py - Failed: 'network' not found in `markers` configuration option
!!!!!!!!!!!!!!!!!!! Interrupted: 2 errors during collection !!!!!!!!!!!!!!!!!!!!
============================== 2 errors in 3.43s ===============================
```

# Performance

Time in seconds.

| Task | develop | 1.14.6 |
|------|---------|--------|
| c    | 6.851   | 7.166  |
| r    | 4.480   | 4.499  |
| r+th | 4.315   | 4.328  |

```
INFO:__main__:Saving data in /tmp/tmpgqs8zos3/benchmark_slicing.h5
INFO:__main__:Total size: 1024^3 volume size: 4.295GB, Needed memory: 0.268GB
INFO:__main__:Compression: 1.000 time 6.851s uncompressed data saving speed 626.948 MB/s effective write speed  626.982 MB/s 
INFO:__main__:Time for reading 3x64 slices: 4.480s fps: 42.860 Uncompressed data read speed 11505.199 MB/s
INFO:__main__:Time for 4-threaded reading 3x64 slices: 4.315s fps: 44.491 Uncompressed data read speed 11942.980 MB/s
```