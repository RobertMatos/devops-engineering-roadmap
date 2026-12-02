# Linux File Management

## 1. Working Environment

Before managing files, it is important to understand the current working directory and the home directory.

### pwd

Displays the current working directory.

```bash
pwd
```

### echo ~

Displays the path to the current user's home directory.

```bash
echo ~
```

### ls

Lists the contents of the current directory or another specified directory.

```bash
ls
ls ~
```

The home directory is represented by `~`.

## 2. Navigating the File System

Linux uses a hierarchical filesystem, structured like a tree starting from the root directory `/`.

### Relative Navigation

```bash
cd ..
```

Moves to the parent directory.

```bash
cd project
```

Moves into a directory named `project` inside the current directory.

```bash
cd ~
```

Moves to the current user's home directory.

### Absolute Paths

An absolute path specifies the complete location of a file or directory, starting from `/`.

```bash
cd /home/user/project
```

### Path References

| Symbol | Description |
|---|---|
| `/` | Root directory |
| `~` | Current user's home directory |
| `.` | Current directory |
| `..` | Parent directory |

## 3. Creating Files and Directories

### touch

Creates an empty file.

```bash
touch file1.txt
```

If the file already exists, `touch` updates its timestamps without changing its contents.

### mkdir

Creates a new directory.

```bash
mkdir testdir
```

### Creating Files with Output Redirection

The `>` operator redirects standard output into a file.

```bash
echo "Hello, Linux" > file2.txt
```

If the file does not exist, it is created. If it already exists, its previous contents are overwritten.

### Hidden Files

In Linux, file and directory names that begin with a dot (`.`) are considered hidden by convention.

```bash
echo "Hidden file" > .hiddenfile
```

## 4. Listing Directory Contents

### Basic Listing

```bash
ls
```

### Detailed Listing

The `-l` option displays information such as permissions, owner, size and modification date.

```bash
ls -l
```

### Show Hidden Files

The `-a` option includes hidden files.

```bash
ls -a
```

### Combine Options

```bash
ls -la
```

Combines detailed listing with hidden-file visibility.

### List a Specific Directory

```bash
ls -l testdir
```

### Recursive Listing

The uppercase `-R` option lists directory contents recursively.

```bash
ls -R
```

## 5. Copying Files and Directories

### cp

Copies a file.

```bash
cp file1.txt file1_copy.txt
```

Copies a file into another directory.

```bash
cp file2.txt testdir/
```

### Recursive Copy

The `-r` option copies a directory and its contents recursively.

```bash
cp -r testdir testdir_copy
```

## 6. Moving and Renaming Files and Directories

The `mv` command moves or renames files and directories.

Rename a file:

```bash
mv file1.txt newname.txt
```

Move a file into another directory:

```bash
mv newname.txt testdir/
```

Rename a directory:

```bash
mv testdir_copy new_testdir
```

Move and rename a file in one command:

```bash
mv testdir/newname.txt ./original_file1.txt
```

## 7. Removing Files and Directories

Removing files from the command line is potentially permanent. The `rm` command generally does not move files to a recycle bin.

### rm

Removes a file.

```bash
rm original_file1.txt
```

### Interactive Removal

The `-i` option asks for confirmation before deleting.

```bash
rm -i file2.txt
```

### rmdir

Removes an empty directory.

```bash
rmdir empty_directory
```

It fails if the directory contains files or other directories.

### Recursive Removal

The `-r` option removes a directory and its contents recursively.

```bash
rm -r testdir
```

### Force Removal

The `-f` option forces removal without prompting for confirmation.

```bash
rm -f file.txt
```

### Recursive and Force Removal

The combination `rm -rf` recursively removes directories and their contents without confirmation.

```bash
rm -rf temp_dir
```

**Warning:** Use `rm -rf` with extreme caution. Always verify the target path before executing it. A mistake can result in permanent data loss.

## 8. Understanding Command Options

Command options modify how a command behaves.

Examples from this lab:

- `-l`: Detailed listing with `ls`.
- `-a`: Include hidden entries with `ls`.
- `-r`: Recursive operation with `cp` and `rm`.
- `-R`: Recursive listing with `ls`.
- `-i`: Interactive confirmation with `rm`.
- `-f`: Force removal with `rm`.

Options are specific to each command. The same letter can have different meanings depending on the command.

## 9. Getting Help with man

Linux provides manual pages that explain commands and their available options.

```bash
man ls
man cp
man mv
man rm
```

Manual pages are useful for understanding command behavior before executing unfamiliar operations.

## 10. Practical Lab: File Operations

Run the following commands in a dedicated practice directory, not in a system directory or a directory containing important files.

```bash
mkdir -p ~/linux-labs/file-management
cd ~/linux-labs/file-management

touch file1.txt
echo "Hello, Linux" > file2.txt
echo "Hidden file" > .hiddenfile
mkdir testdir

ls -la

cp file1.txt file1_copy.txt
cp file2.txt testdir/
cp -r testdir testdir_copy

mv file1_copy.txt renamed_file.txt

ls -R
```

Practice removal:

```bash
rm -i renamed_file.txt
rmdir testdir_copy
```

The `rmdir` command will fail because `testdir_copy` contains `file2.txt`. This is expected: `rmdir` only removes empty directories.

Remove the directories and their contents:

```bash
rm -r testdir
rm -r testdir_copy
```

## 11. Key Takeaways

I learned how to manage files and directories using the Linux command line.

I practiced:

- Identifying the current and home directories.
- Navigating using absolute and relative paths.
- Creating files and directories with `touch` and `mkdir`.
- Listing files with different `ls` options.
- Copying files and directories with `cp`.
- Moving and renaming files with `mv`.
- Removing files and directories with `rm` and `rmdir`.
- Using command options and consulting manual pages.

File management is a fundamental Linux skill, especially when working with servers and automating system administration tasks.

## 12. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [GNU Findutils Manual](https://www.gnu.org/software/findutils/manual/)
