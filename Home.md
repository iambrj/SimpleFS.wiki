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

## Filesystem layout
| Superblock | i-node blocks | Data blocks |
| ---------- | ------------- | ----------- |
|  16 bytes  | 32 bytes each |   4KB each  |

## Superblock layout
| Magic number (0xf0f03410) | Number of blocks | Number of i-node blocks | Number of inodes |
| ------------------------- | ---------------- | ----------------------- | ---------------- |
|         4 bytes           |     4 bytes      |        4  bytes         |      4 bytes     |

## i-node layout
|    Valid    |    Size    | Direct[0] | Direct[1] | Direct[2] | Direct[3] | Direct[4] | Indirect |
|    -----    |    ----    | --------- | --------- | --------- | --------- | --------- | -------- |
|    4 bytes  |   4 bytes  |  4 bytes  |  4 bytes  |  4 bytes  |  4 bytes  |  4 bytes  |  4 bytes |