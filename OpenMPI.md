![repology](https://repology.org/badge/vertical-allrepos/openmpi.svg?header=openmpi)

# macOS

CMake:

```
-- Found MPI_C: /opt/homebrew/Cellar/mpich/4.2.3/lib/libmpi.dylib (found version "4.1")
-- Found MPI: TRUE (found version "4.1")
```

# ubuntu

apt:

```
Get:23 http://azure.archive.ubuntu.com/ubuntu noble/universe amd64 openmpi-common all 4.1.6-7ubuntu2 [170 kB]
Get:24 http://azure.archive.ubuntu.com/ubuntu noble/universe amd64 openmpi-bin amd64 4.1.6-7ubuntu2 [114 kB]
```

CMake:

```
-- Found MPI_C: /usr/bin/mpicc (found version "3.1")
-- Found MPI: TRUE (found version "3.1")
```

# fedora:latest MPI Version

dnf:

```
[ 10/211] openmpi-0:5.0.5-2.fc41.x86_64 100% | 968.4 KiB/s |   2.0 MiB |  00m02s
[ 11/211] openmpi-devel-0:5.0.5-2.fc41. 100% | 838.0 KiB/s |   2.3 MiB |  00m03s
```

CMake:

```
-- Found MPI_C: /usr/lib64/openmpi/lib/libmpi.so (found version "3.1")
-- Found MPI: TRUE (found version "3.1")
```