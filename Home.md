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

## Filesystem functions summary
|            Function                |       Description      |
|            --------                |       -----------      |
|  `static void debug(Disk *disk)`  | Prints debugging information for given disk |
| `static bool format(Disk *disk) | Clears current data and initializes filesystem for given disk |
| `bool mount(Disk *disk)` | Loads filesystem into main memory |
| `bool umount(Disk *disk)` | Writes everything to disk and clears main memory |
| `bool    remove(size_t inumber)` | Deletes an i-node |
| `ssize_t stat(size_t inumber)` | Prints i-node information |
| `ssize_t read(size_t inumber, char *data, size_t length, size_t offset)` | Reads data from disk |
| `ssize_t write(size_t inumber, char *data, size_t length, size_t offset)` | Writes data to disk |

## Disk emulator functions summary
|                    Function                   |                Description             |
|                    -----------                |                  --------              |
| `void open(const char *path, size_t nblocks)` | Open and initialize a new disk image |
| `void mount()` | Increment mounts |
| `void unmount()` | Decrement mounts |
| `void read(int blocknum, void *data)` | Read data at block `blocknum` into `*data` |
| `void write(int blocknum, void *data)` | Write data at block `blocknum` from `*data` |