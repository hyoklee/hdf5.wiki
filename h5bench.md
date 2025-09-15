# Dashboard

* [Duration](https://hyoklee.github.io/h5bench/)

# WSL/ubu-24

It needs pytest.
Use `spack load py-pytest`.

* spack/ompi-5.0.8

| HDF5  | Time |
|-------|------|
| 2.0.0 |7m18s |
| 1.14.6|6m17s |

# Jelly

Use older version of generic cmake after HDF5 installation.
Or use `pip3 install cmake`.

* spack/ompi-5.0.5

| HDF5  | Time  |
|-------|-------|
| 2.0.0 |17m07s |
| 1.14.6|18m36s |

# MPI

MPI should be enabled for HDF5.

