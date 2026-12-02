# Linux Filesystem

## 1. The Linux Filesystem Hierarchy

Linux organizes files and directories in a hierarchical structure that starts at the root directory, represented by `/`.

Unlike systems that use separate drive letters, Linux exposes filesystems through a single directory tree.

## 2. Important Directories

| Directory | Purpose |
|---|---|
| `/` | Root of the entire filesystem hierarchy |
| `/home` | Contains regular users' home directories |
| `/root` | Home directory of the root user |
| `/etc` | System-wide configuration files |
| `/var` | Variable data such as logs, caches and application data |
| `/var/log` | System and application log files |
| `/tmp` | Temporary files; contents may be removed automatically |
| `/usr` | User-space applications, libraries and shared resources |
| `/opt` | Optional or third-party application software |

These are common conventions defined by the Linux filesystem hierarchy. Exact contents can vary between distributions and systems.

## 3. The Root Directory `/`

The root directory is the starting point of the Linux filesystem.

```bash
ls /
```

This lists the directories and files directly under `/`.

Remember:

- `/` is the root of the filesystem.
- `/root` is the home directory of the root user.
- These are different locations.

## 4. Exploring Directories

### pwd

Displays the current working directory.

```bash
pwd
```

### ls

Lists directory contents.

```bash
ls
ls /
ls /etc
```

### Detailed Listing

The `-l` option displays details such as permissions, owner, size and modification time. The `-a` option includes hidden entries.

```bash
ls -lah
```

### cd

Changes the current working directory.

```bash
cd /var/log
pwd
```

Return to the home directory:

```bash
cd ~
```

Move to the parent directory:

```bash
cd ..
```

## 5. Absolute and Relative Paths

An **absolute path** starts at the root directory `/` and identifies a location from there.

```bash
cd /var/log
```

A **relative path** identifies a location in relation to the current working directory.

```bash
cd ..
cd Documents
```

Useful path symbols:

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |

## 6. Checking Disk Usage

### df

Displays filesystem disk space usage.

```bash
df -h
```

The `-h` option displays sizes in human-readable units such as MB and GB.

### du

Estimates the disk space used by files and directories.

```bash
du -sh /var/log
```

- `-s` displays a summary instead of listing every item.
- `-h` uses human-readable units.

Use these commands to distinguish available filesystem space (`df`) from the space used by a particular directory (`du`).

## 7. Identifying the Linux System

### uname

Displays system information.

```bash
uname -a
```

Displays the kernel release:

```bash
uname -r
```

### /etc/os-release

Contains identification information about the Linux distribution.

```bash
cat /etc/os-release
```

This is useful when checking which distribution and version a server is running.

## 8. Practical Lab: Explore the Filesystem

Run these commands and inspect the output:

```bash
pwd
ls -lah
ls /
ls /home
ls /etc
ls /var
ls /var/log
ls /tmp
ls /usr
ls /opt
df -h
du -sh /var/log
uname -a
cat /etc/os-release
```

Some directories may be empty, inaccessible, or contain different entries depending on the machine and permissions.

## 9. Key Takeaways

I learned that Linux uses a single hierarchical filesystem starting at `/`.

I practiced:

- Identifying important system directories.
- Distinguishing `/` from `/root`.
- Navigating with absolute and relative paths.
- Listing directory contents with `ls`.
- Checking filesystem capacity with `df`.
- Inspecting directory disk usage with `du`.
- Identifying the kernel and Linux distribution.

Understanding the filesystem hierarchy is essential when administering Linux servers, inspecting logs, configuring services and troubleshooting storage issues.

## 10. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Ubuntu Server Documentation](https://ubuntu.com/server/docs/)
