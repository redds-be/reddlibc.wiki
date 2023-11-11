Clone this git repository and `cd` inside it:

```console
user@host:tmp$ git clone https://github.com/redds-be/reddlibc.git
user@host:tmp$ cd reddlibc/
```

### Makefile

*You must have `make, gcc, binutils` installed to follow this step.*

Run `make` as any user (preferably **not** `root`).

```console
user@host:reddlibc$ make
```

### Manually

1. Compile the .c files into object files using your compiler of choice.
2. Use your tool of choice to compile the object files into a static library