---
draft: true
title: "GNU Coreutils: stat, touch, cp, mv, mkdir, and cat"
imageNameKey: "gnu-core-utils-part2"
date: "2026-12-22T15:19:09+05:00"
description: "Let's learn the terminal commands to show file's metadata information | create new files, copy, move and rename | make new folders | and read contents of the files. All from the comfort of your Linux Terminal!"
author: "AbuTurab"
image: "gnu-coreutils-part2-cover.webp"
tags: ["Coreutils Series", "Linux"]
categories: ["SysAdmin"]
keywords:
  [
    "how to see files metadata information on linux",
    "how to use ls, cp, mv, mdkir, touch, cat on Linux",
    "how to see contents of a file in a CLI on Linux",
    "how to make folders in Linux",
    "how to make multiple folder at once on linux",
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
> The timestamps will be updated instead, in case, similar named file exists in the folder where the command is run.

### Batch Creation of New Files

Let's suppose you want to create 5 empty text files with their names in the sequence.

```console
$ touch file{1..5}.txt
```

It will create `file1.txt`, `file2.txt`, till `file5.txt`.

![Batch file creation successful](gnu-core-utils-part2-4.webp)

To confirm which new files will be created:

```console
$ echo file{1..5}.txt
file1.txt file2.txt file3.txt file4.txt file5.txt
```

The `echo` command will print out what files will be created without actually creating them. As `touch` itself doesn't have any native **dry run** flag, `echo` can provide a substitute dry run ability.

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

This is the CLI copy tool on Unix-based systems. It copies **SOURCE(S)** to **DESTINATION** to a folder.

### Copy a/ File(S)

To copy a file:

```console
$ cp filename DEST/
```

It will copy the **filename** to destination folder.

To use verbose copy:

```console
$ cp -v filename DEST/
'filename' -> '/home/username/DEST/filename'
```

The `-v`/`--verbose` flag will show the filename and the destination it's copied to.

> [!CAUTION]
> If the similarly named file already exists at the destination folder, it will overwrite it without any warning.

To copy a file interactively:

```console
$ cp -i filename DEST/
cp: overwrite '/home/username/DEST/filename'? (y | n)
```

The `-i`/`--interactive` flag will ask for confirmation before overwriting any existing file. To overwrite reply with `y` or cancel the transfer type `n`.

To copy multiple files to the DEST:

```console
$ cp -i file1 file2 file3 DEST/
'file1' -> 'DEST/file1'
'file2' -> 'DEST/file2'
'file3' -> 'DEST/file3'
```

Let's copy all the files in the SOURCE folder to the DEST folder:

```console
$ cp -v SOURCE/* DEST/
```

- `-v`/`--verbose` shows what's being copied
- The asterisk `*` sign, acts as a wildcard universal selector to copy all files from SOURCE to the DEST folder.

### Copy a\ Folder(S)

To copy a folder/directory to the DEST:

```console
$ cp -r SOURCE/ DEST/
```

It will copy/overwrite all the `SOURCE/` folder data inside the `DEST/SOURCE/` folder.

Without `-r`/`--recursive` you will get `cp: -r not specified; omitting directory '../SOURCE'` error. The `-r` flag will overwrite any existing files at the destination with the SOURCE files.

To only copy files of the folder which aren't already present at the destination:

```console
$ cp -riv SOURCE/ DEST/ -n
'SOURCE/uniquefile' -> 'DEST/SOURCE/uniquefile'
```

It copies the unique contents `SOURCE/` folder inside the `DEST/SOURCE` folder. The `-riv` and `-n` flags break down:

- `-r`/`--recursive` copies directories recursively
- `-i`/`--interactive` prompt before overwrite
- `-v`/`--verbose` explains what's being done
  \-`-n` at the end makes sure you don't have to type <kbd>n</kbd> to deny any overwrite prompts. Without `-n`, you will be typing <kbd>n</kbd> for each and every file that exists both at the SOURCE and DEST folders to avoid overwriting them.

### Replace DEST Files, Older than the SOURCE

If you want to only copy files that are changed, since your last copy, on the SOURCE:

```console
$ cp -uv SOURCE DEST/
```

The `-u`/`--update=older`/`--update` results in files being replaced if they are older than the corresponding source file.

> [!Note] Info
> When no `-u`/`--update` flag is provided, same as `--update=all`, it replaces all existing files on the DEST.

### Duplicate a File Inside the Same Folder

You want to duplicate the existing file (with different name of course) inside the current folder:

```console
$ cp -v file.txt file_dup.txt
'file.txt' -> 'file_dup.txt'
```

### Make Archival/Back up Copy

To make a backup of SOURCE data preserving all permissions, ownership, timestamps(atime and mtime only) etc.:

```console
$ cp -av SOURCE DEST
'SOURCE' -> 'DEST'
```

The `-a`/`--archive` flag copies data to the destination preserving ownership, permissions, timestamps etc.

> [!NOTE]
> Due to Kernel level limitations only modified, and last access timestamps are preserved with `-a` flag. For true archival, use `dd` or other block level copy tools on unmounted disks.

## References

- GNU Coreutils Manual Pages `man <command>`
- [GNU Coreutils](https://www.gnu.org/savannah-checkouts/gnu/coreutils/manual/html_node/touch-invocation.html) — `touch` Change file timestamps
- [Medium](https://hopeness.medium.com/master-the-linux-touch-command-a-comprehensive-guide-61d9dc13c55) — Master the Linux `touch` Command: A Comprehensive Guide
- [FOSSLinux](https://www.fosslinux.com/36290/13-ways-to-use-the-copy-command-in-linux-with-examples.htm) — cp Command in Linux: 13 Essential Copy Techniques (2026)
