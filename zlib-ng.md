# 2.3.3

It works as is with CMakeFilters.cmake [patch](https://github.com/hyoklee/hdf5/commit/bda6cb84c11f2445eca4149e695767b432daf856).

# 2.2.4

Patch is necessary so build from source.

```
 cmake -S /c/src/hdf5.HDFGroup -B /c/src/hdf5.HDFGroup/build \
     -DHDF5_ENABLE_ZLIB_SUPPORT=ON \
     -DHDF5_USE_ZLIB_NG=ON \
     -DHDF5_ALLOW_EXTERNAL_SUPPORT=TGZ \
     -DZLIB_USE_EXTERNAL=ON \
     -DZLIB_USE_LOCALCONTENT=OFF \
     -DZLIBNG_TGZ_NAME="2.2.4.tar.gz" \
     2>&1
```     