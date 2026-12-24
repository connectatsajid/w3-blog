---
draft: true
title: "GNU Coreutils: stat, touch, cp, mv, mkdir, and cat"
imageNameKey: "gnu-core-utils-part2"
date: "2026-12-22T15:19:09+05:00"
description:
author: "AbuTurab"
image: "gnu-coreutils-part2-cover.webp"
tags: ["Coreutils Series", "Linux"]
categories: ["SysAdmin"]
keywords:
  [
    "how to use ls, cp, mv, mdkir, touch, cat on Linux",
    "how to see contents of a file in a CLI on Linux",
    "how to make folders in Linux",
    "how move and rename file in Linux via Terminal/CLI",
    "how to create empty file on Linux via Terminal",
    "file copy and paste in Terminal on Linux",
  ]
lastmod: ""
---

<!-- markdownlint-disable MD014 -->

In the first part of [GNU Coreutils](/tags/coreutils-series/) series, we have learned in detail about `ls`, `vdir`, and `realpath`.

Today we will learn about few new commands in the GNU Coreutils arsenal.

## `stat` — Display File and Filesystem Status

To print detailed metadata information for the specified file:

```console
$ stat <filename>
```

![`stat` --- metadata information for a file](gnu-core-utils-part2-2.webp)

To show only filesystem info:

```console
$ stat -f <filename>
```

The `-f`/`--file-system` command will show file system status instead of file status.
![`stat` --- showing file system status only](gnu-core-utils-part2-3.webp)

## `touch` — Create a File or Change File Timestamps

The `touch` command offer ability to create a new file, or change the last modified timestamp for a file without opening it from the CLI.

### Creating an Empty File

To create an empty file:

```console {linenos=false}
$ touch newfile.txt
```

The above run will create an empty text file named `newfile`.

> [!NOTE]
> The timestamps will be updated instead, in case, similar named file exists in the directory where the command is run.

### Change Access Timestamps

To change last access, modify, and change timestamps to the current system time:

```console {linenos=false}
$ touch newfile.txt
```

It will change the timestamps to the current system time, except creation/birth timestamp.
![`touch` --- showing modified timestamps](gnu-core-utils-part2-1.webp)

If you want to change timestamps, but don't want to create a new file, if the file doesn't exist already:

```console {linenos=false}
$ touch -c nonexistent_file.txt
```

The `-c`(`--no-create`) command will quietly exit, without creating a nonexistent file. It can be helpful if you misspelled the filename (use your own imagination and comment below if you can think of any other use case).

To change access and modify time to your specified time and date **STRING**:

```console
$ touch --date=STRING
  #OR
$ touch -d STRING
```

The **STRING** maybe `'15:30 Nov 24, 2004'`, or `YYYY-MM-DD HH:MM:SS` or `next sunday`, or `next month` etc. A STRING may contain items indicating calendar date, time of day, time zone, day of week, relative time, relative date, and numbers. An empty STRING would indicate the beginning of the day.

## `cp` — Copy Files and Directories

This is the CLI copy tool on Unix-based systems. It copies **SOURCE** to **DESTINATION** or multiple **SOURCES** to a directory.

## References

- [GNU Coreutils - `touch`](https://www.gnu.org/savannah-checkouts/gnu/coreutils/manual/html_node/touch-invocation.html) — Change file timestamps
- GNU Coreutils Manual Pages

```sh {linenos=false}
man <command-name>
```
