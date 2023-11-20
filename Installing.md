**You must have [compiled](https://github.com/redds-be/reddlibc/wiki/Compiling) the code into a static library before continuing further.**

### Makefile

*You must have `make` installed to follow this step.*

Run `make install` as `root`.

```console
root@host:reddlibc# make install
```

### Manually

1. Copy all the header files into `/usr/include` or another directory fitting for header files.
2. Copy `bin/reddlibc.a` into `/usr/lib` or another directory fitting for a library.