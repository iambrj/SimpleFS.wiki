# SimpleFS wiki

SimpleFS is a journaling file system written in C++ for didactic purposes. It is roughly based on [this](https://www3.nd.edu/~pbui/teaching/cse.30341.fa17/project06.html) project from University of Notre Dame.

## Directory Layout
```
|--bin: contains generated binaries
|--data: contains disk emulator images for testing
|--include/sfs: contains all headers for SimpleFS
|--lib: contains generated libraries
|--src-|
       |
       |--library: contains implementation for headers in include/sfs
       |--shell: contains implementation for the shell
```