
# File Inspection and Comparison

## 1. Viewing File Contents with `cat`

The `cat` command displays the entire contents of a file in the terminal.

```bash
cat /tmp/hello
```

Example output:

```text
Hi,
I am Labby!
```

### Displaying Line Numbers

Use `-n` to number all output lines:

```bash
cat -n /tmp/hello
```

Example output:

```text
     1  Hi,
     2  I am Labby!
```

This is useful when inspecting configuration files, scripts, and logs.

## 2. Viewing the Beginning of a File with `head`

The `head` command displays the beginning of a file.

By default, it displays the first 10 lines:

```bash
head /tmp/hello
```

Use `-n` to specify how many lines to display:

```bash
head -n1 /tmp/hello
```

Use `-c` to display a specific number of bytes:

```bash
head -c1 /tmp/hello
```

This displays only the first byte of the file.

## 3. Viewing the End of a File with `tail`

The `tail` command displays the end of a file.

By default, it displays the last 10 lines:

```bash
tail /tmp/hello
```

Use `-n` to specify how many lines to display:

```bash
tail -n1 /tmp/hello
```

Use `-c` to display a specific number of bytes from the end:

```bash
tail -c1 /tmp/hello
tail -c2 /tmp/hello
```

The last byte may be a newline character, which is invisible in the terminal.

**Important:** `head -c` and `tail -c` count bytes, not necessarily characters. In UTF-8 text, some characters occupy multiple bytes.

## 4. Comparing Files with `diff`

The `diff` command compares the contents of two files and displays their differences.

```bash
diff file1 file2
```

Example output:

```text
1c1
< this is file1
---
> this is file2
```

Understanding the output:

- `1c1`: line 1 in the first file needs to change to match line 1 in the second file.
- `<`: indicates content from the first file.
- `>`: indicates content from the second file.
- `---`: separates the two versions.

`diff` does not modify either file. It only reports differences.

## 5. Comparing Directories

Use `diff -r` to recursively compare two directories, including their contents and subdirectories.

```bash
diff -r ~/Desktop ~/Code
```

The `-r` option tells `diff` to inspect directories recursively.

Example output:

```text
Only in /home/user/Desktop: file.txt
```

This means that `file.txt` exists in the Desktop directory but not in the Code directory.

## 6. Practical Lab: Inspecting and Comparing Files

Create a small practice environment:

```bash
mkdir -p ~/linux-labs/file-inspection
cd ~/linux-labs/file-inspection
```

Create two files with different contents:

```bash
echo "Linux is powerful" > file1.txt
echo "Linux is flexible" > file2.txt
```

Practice inspecting their contents:

```bash
cat file1.txt
cat -n file1.txt
head -n1 file1.txt
tail -n1 file1.txt
```

Compare the files:

```bash
diff file1.txt file2.txt
```

Create a copy and compare again:

```bash
cp file1.txt file3.txt
diff file1.txt file3.txt
```

No output from `diff` means the files have identical contents.

Create two directories and compare them:

```bash
mkdir directory1 directory2

echo "Same content" > directory1/example.txt
echo "Different content" > directory2/example.txt

diff -r directory1 directory2
```

## 7. Key Takeaways

- `cat` displays the complete contents of a file.
- `cat -n` displays file contents with line numbers.
- `head` displays the beginning of a file.
- `tail` displays the end of a file.
- `-n` controls the number of lines displayed.
- `-c` controls the number of bytes displayed.
- `diff` compares two files.
- `diff -r` recursively compares directories.
- `man` provides documentation for commands and their options.

## 8. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [GNU Diffutils Manual](https://www.gnu.org/software/diffutils/manual/)
