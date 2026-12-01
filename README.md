# Operating Systems

Projects for the **Operating Systems (SO)** course at Instituto Superior Técnico, 2022/2023.

Both projects are written in **C** for Linux and build on **TecnicoFS**, a simplified in-memory file system provided by the course. They focus on concurrency, synchronisation and communication between processes.

## Course Objectives

- Program at the system level, using operating system features in both sequential and concurrent programs
- Learn the fundamental concepts behind operating systems, focusing on the mechanisms and algorithms they use
- Understand the internal structure of the most relevant operating systems

## Project 1: TecnicoFS

Extends TecnicoFS, a file system that lives in memory and is used through a small API (`tfs_open`, `tfs_read`, `tfs_write`, `tfs_close`, …).

**What we added:**
- **Hard links** (`tfs_link`): several names for the same inode, with a link count so data is only freed when the last name is removed
- **Symbolic links** (`tfs_sym_link`): files that point to a path, resolved when opened, including links to other links
- **Unlinking** (`tfs_unlink`): removing files and links, refusing to delete a file that's still open
- **Copying in from the host** (`tfs_copy_from_external_fs`): importing a file from the real file system
- **Thread safety**: the whole API can be called from many threads at once, using **mutexes** and **read-write locks** on the inode table, the open-file table, the free-block map and each inode

**Testing:** besides the course's tests, we wrote 9 of our own, covering edge cases (duplicate names, deleting open files, links to missing files, names that are too long, links to links) and multithreaded runs of links and copies. All tests are built with **ThreadSanitizer** to catch data races.

## Project 2: Message Broker

A publish–subscribe **message broker** (`mbroker`) that stores its message boxes in TecnicoFS. Separate client programs talk to the server through **named pipes (FIFOs)**:

| Program | Role |
|---|---|
| `mbroker` | The server: listens on a registration pipe and hands each session to a pool of worker threads |
| `pub` | Publisher: connects to a box and writes messages to it |
| `sub` | Subscriber: connects to a box and receives its messages |
| `manager` | Creates, removes and lists boxes |

Requests and replies follow a fixed binary **protocol**, with an operation code, the client's pipe name and the box name.

## Build

Each project has its own Makefile:

```bash
cd Project1
make            # builds the file system and all tests
./tests/test1   # run a test from the Project1 folder
```

```bash
cd Project2
make            # builds mbroker, pub, sub and manager
```

The Makefiles compile with `-Werror`. Recent versions of GCC flag a few warnings that older ones didn't, so if the build stops on one of those, add `-Wno-error` to `CFLAGS` in the Makefile.

## Repository Structure

```
Project1/
├── fs/          # TecnicoFS: operations (API) and state (inodes, blocks, open files)
└── tests/       # Course tests and our own, including multithreaded ones
Project2/
├── fs/                  # TecnicoFS, used to store the boxes
├── mbroker/             # The broker server
├── publisher/           # Publisher client
├── subscriber/          # Subscriber client
├── manager/             # Box manager client
├── producer-consumer/   # Producer–consumer queue
└── utils/               # Logging and assertions
```

## Authors

- João Fidalgo
- José Lopes
