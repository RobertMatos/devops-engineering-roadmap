
# Linux Fundamentals

## 1. What is a Kernel?

The kernel is the core component of an operating system. It manages communication between software and hardware resources such as CPU, memory, storage and peripheral devices.

Its main responsibilities include:

- Process scheduling and management.
- Memory allocation and management.
- Device management.
- Hardware resource management.
- Providing system calls.
- Enforcing security and access controls.

The kernel is loaded during the boot process and remains in memory while the system is running.

## 2. UNIX and Portability

An important milestone in UNIX history was its rewriting in the C programming language.

This made UNIX more portable because C allowed much of the operating system to be adapted to different hardware architectures with fewer changes.

## 3. Basic Terminal Commands

### Navigation

| Command | Description |
|---|---|
| `cd` | Changes the current directory |
| `pwd` | Prints the current working directory |

Example:

```bash
cd /home/labex/project/first-commands
pwd
```

A directory is the term used in Linux for a folder.

### Displaying Text

The `echo` command writes text to standard output.

```bash
echo "Hello, World!"
```

### Output Redirection

The `>` operator redirects standard output to a file.

```bash
echo "Hello, World!" > greeting.txt
```

Important: If the file already exists, its previous content is overwritten.

To append content instead, use `>>`.

### Reading Files

The `cat` command displays file contents.

```bash
cat greeting.txt
```

## 4. Working with Dates and Calendars

### date

Displays the current date and time.

```bash
date
```

The `+` symbol allows custom date formatting.

```bash
date +%F
```

`%F` represents the ISO date format: YYYY-MM-DD.

Save the date to a file:

```bash
date +%F > today.txt
```

### cal

Displays a calendar in the terminal.

```bash
cal
```

## 5. Arithmetic Operations

The `expr` command evaluates simple arithmetic expressions.

```bash
expr 5 + 3
expr 5 - 3
expr 5 / 3
expr 5 \* 3
```

The multiplication operator requires escaping because the shell interprets `*` as a wildcard.

Another way to perform arithmetic in Bash is:

```bash
echo $((5 * 3))
```

## 6. Text Formatting

### figlet

The `figlet` command converts text into ASCII art.

```bash
figlet "Linux"
```

You can select a font with the `-f` option:

```bash
figlet -f slant "Linux"
```

### head

Displays the first 10 lines of a file by default.

```bash
head file.txt
```

You can specify the number of lines:

```bash
head -n 5 file.txt
```

### clear

Clears the terminal screen.

```bash
clear
```

## 7. Practical Lab: Terminal Greeting

### Objective

Generate an ASCII-art banner using the default FIGlet font.

### Command

```bash
figlet "Welcome" > welcome-banner.txt
```

### What I Practiced

- Executing terminal commands.
- Using command arguments.
- Redirecting standard output.
- Creating files from command output.
- Using FIGlet for ASCII-art generation.

## 8. Key Takeaways

I learned the basic terminal interaction pattern: execute a command, inspect its output and understand how it affects the system.

I practiced navigation, text output, date formatting, arithmetic operations, file reading and output redirection.

I also learned how the Linux kernel interacts with hardware and manages system resources.

## 9. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils](https://www.gnu.org/software/coreutils/manual/)

## 10. Linux Architecture

A Linux system can be divided into three main components:

- **Hardware:** Physical components such as CPU, memory and storage devices.
- **Linux Kernel:** The core of the operating system. It manages hardware resources and facilitates communication between hardware and software.
- **User Space:** The environment where users interact with the system through applications and command-line interfaces.

## 11. Linux Distributions

A Linux distribution combines the Linux kernel with system utilities, package managers, applications and configuration tools.

Different distributions have different goals, release models and package management systems.

Examples:

| Distribution | Package Manager | Package Format |
|---|---|---|
| Debian | APT | DEB |
| Ubuntu | APT | DEB |
| Red Hat Enterprise Linux | DNF | RPM |
| Fedora | DNF | RPM |
| Arch Linux | Pacman | PKG |
| openSUSE | Zypper | RPM |

Linux distributions can be designed for different purposes, such as servers, desktop environments, enterprise infrastructure and security testing.

## 12. User Identification

Linux identifies users through numerical IDs and organizes them into groups to manage permissions and access to system resources.

### whoami

Displays the username of the current effective user.

```bash
whoami
```

### id

Displays the current user's UID, primary GID and group memberships.

```bash
id
```

Example output:

```text
uid=1000(robert) gid=1000(robert) groups=1000(robert),27(sudo)
```

### id root

Displays identification information for the root user.

```bash
id root
```

The root user has UID 0 and is the system's superuser.

### id -un

Displays only the current effective username.

```bash
id -un
```

### Key Concepts

- **UID:** User ID, a numerical identifier assigned to a user.
- **GID:** Group ID, identifying a group.
- **Groups:** Collections of users used to manage permissions.
- **Root:** The superuser account, identified by UID 0.
