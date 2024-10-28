Here are a few hacks for FreeBSD community.

For `libszip` package, run

```
$export LDFLAGS="-L/usr/local/lib -lszip"
```

For `libaec` package, run

```
$export LDFLAGS="-L/usr/local/lib -lsz"
$sudo ln -s /usr/local/cmake/libaec-config-version.cmake /usr/local/cmake/szip-config-version.cmake
$sudo ln -s /usr/local/cmake/libaec-config.cmake /usr/local/cmake/szip-config.cmake
```

Or

```
$export LDFLAGS="-L/usr/local/lib -lsz"
cmake -DLIBAEC_PACKAGE_NAME:STRING=libaec ..
```

Run the above before you run cmake.