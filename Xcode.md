# CMake

Pick either shared or static. You can't have [both](https://github.com/HDFGroup/hdf5/issues/2791) in Xcode.

``` console
# static
cmake -G Xcode  -DCMAKE_BUILD_TYPE:STRING=Debug -DBUILD_SHARED_LIBS:BOOL=OFF ..
# shared
cmake -G Xcode  -DCMAKE_BUILD_TYPE:STRING=Debug -DBUILD_SHARED_LIBS:BOOL=ON -DBUILD_STATIC_LIBS:BOOL=OFF .. 
```

# Parallel
You can't select [mpich mpirun](https://github.com/open-mpi/ompi/issues/8301#issuecomment-1518685239).

`testpar` directory has its own Xcodeproject. It is not visible from top level project.
