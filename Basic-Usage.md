### Compiling

How to compile your program with reddlibc :

```console
user@host:cproject$ gcc main.c -l:reddlibc.a
```

`main.c` : Your C program.

`-l:reddlibc.a` : Name of the reddlibc library.

> NOTE : If the library was installed in a directory were your compiler does not look for libraries by default, add `-L /path/to/lib/dir` before `-l:reddlibc.a`.

### Including

Simply add `#include <namefheader.h>` in your C program :

Example program using the `upperstr` defined in `rlibstr.h` :

```C
#include <rlibstr.h>
#include <stdio.h>

int main(void) {
    char *hello = ("hello world!");
    upperstr(hello);
    printf("%s\n", hello);
}
```

Said program will output :

```console
user@host:cproject$ ./hello
HELLO WORLD!
```