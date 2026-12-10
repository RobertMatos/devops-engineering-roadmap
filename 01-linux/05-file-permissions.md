
# Linux File Permissions and Ownership

## 1. Creating Files with `touch`

The `touch` command creates an empty file or updates the timestamps of an existing file.

```bash
touch example.txt
ls
```

## 2. Understanding File Ownership

Use `ls -l` to inspect file permissions, owner, group, size and modification date.

```bash
ls -l example.txt
```

Linux associates each file with:
- An owner (user).
- A group.
- Permissions for the owner, group and others.

## 3. Changing Ownership with `chown`

The `chown` command changes the owner and group of a file.

```bash
sudo chown root:root example.txt
```

Syntax:

```bash
chown user:group file
```

Use `-R` to apply ownership changes recursively:

```bash
sudo chown -R root:root new-dir
```

Verify the result:

```bash
ls -l example.txt
ls -lR new-dir
```

## 4. Understanding Linux Permissions

Linux uses three basic permission types:

| Permission | Meaning | Numeric value |
|---|---|---:|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | No permission | 0 |

Permissions are assigned to three categories:

- `u`: User (owner).
- `g`: Group.
- `o`: Others.

Example:

```text
-rw-rw-r--
```

This represents:
- Owner: read and write.
- Group: read and write.
- Others: read only.

The first character indicates the file type:
- `-`: Regular file.
- `d`: Directory.
- `l`: Symbolic link.

## 5. Numeric Notation with `chmod`

The `chmod` command changes file and directory permissions.

Numeric permissions are calculated by adding the values of `r`, `w` and `x`.

| Value | Permissions |
|---:|---|
| 0 | `---` |
| 1 | `--x` |
| 2 | `-w-` |
| 3 | `-wx` |
| 4 | `r--` |
| 5 | `r-x` |
| 6 | `rw-` |
| 7 | `rwx` |

Examples:

```bash
chmod 700 example.txt
chmod 755 ~/test-dir
```

Meaning of `700`:
- Owner: read, write and execute.
- Group: no permissions.
- Others: no permissions.

Meaning of `755`:
- Owner: read, write and execute.
- Group: read and execute.
- Others: read and execute.

## 6. Symbolic Notation with `chmod`

Symbolic notation allows specific permissions to be added or removed.

| Symbol | Meaning |
|---|---|
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permissions |

Examples:

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o-r file.txt
```

To add execute permission to the owner:

```bash
chmod u+x script.sh
```

## 7. Permissions on Directories

Directory permissions have specific meanings:

- Read (`r`): Allows listing directory contents.
- Write (`w`): Allows creating and deleting entries within the directory, subject to other access restrictions.
- Execute (`x`): Allows accessing the directory and traversing it.

Inspect a directory's own permissions:

```bash
ls -ld ~/test-dir
```

## 8. Recursive Permission Changes

The `-R` option applies permission changes recursively:

```bash
chmod -R 755 ~/test-dir
```

**Important:** Be careful with recursive permission changes. Applying `755` indiscriminately can make regular files executable. Choose permissions according to the purpose of each file and directory.

## 9. Practical Lab: Creating and Executing a Script

Create a script:

```bash
cd ~/linux-labs
mkdir -p permissions
cd permissions

echo '#!/bin/bash' > script.sh
echo 'echo "Hello, World"' >> script.sh
```

Inspect its initial permissions:

```bash
ls -l script.sh
```

Try to execute it:

```bash
./script.sh
```

Add execute permission to the owner:

```bash
chmod u+x script.sh
```

Execute it again:

```bash
./script.sh
```

Expected output:

```text
Hello, World
```

## 10. Key Takeaways

- `touch` creates empty files and updates timestamps.
- `chown` changes file and directory ownership.
- `chown -R` applies ownership changes recursively.
- `chmod` modifies permissions.
- Numeric notation uses values from 0 to 7.
- Symbolic notation modifies individual permissions.
- `r`, `w` and `x` represent read, write and execute.
- Directory permissions determine listing, creation and traversal access.
- `ls -l` and `ls -ld` help inspect permissions and ownership.
- Incorrect permission changes can affect system security and functionality.

## 11. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
