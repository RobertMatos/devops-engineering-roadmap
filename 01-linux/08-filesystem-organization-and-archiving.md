# Filesystem Organization and Archiving

## Overview

This lab covers practical filesystem administration tasks, including directory organization, file relocation, configuration backups, and log archiving.

The objective is to maintain a structured project environment while preserving important data and removing obsolete resources safely.

## 1. Creating Directory Structures

### Command

```bash
mkdir src config docs
```

Creates multiple directories using a single command.

A structured project directory separates source code, configuration files, and documentation.

## 2. Moving Project Files

### Command

```bash
mv main_app.py src/
mv config.json config/
mv README.md docs/
```

The `mv` command relocates files and directories.

Syntax:

```bash
mv [SOURCE] [DESTINATION]
```

## 3. Creating Configuration Backups

### Command

```bash
cp config/config.json config/config.json.bak
```

The `cp` command creates a copy of the original configuration file.

A backup should be verified before modifying or replacing the original file.

## 4. Moving Shared Directories

### Command

```bash
mv ~/project/shared_docs ~/project/phoenix_project/docs/
```

The `mv` command can move entire directories, including their contents.

This is useful for reorganizing shared resources without manually moving each file.

## 5. Archiving and Compressing Log Files

### Command

```bash
tar -czf old_logs.tar.gz *_2023-*.log
```

Creates a compressed archive containing log files matching the specified pattern.

### Tar Options

| Option | Meaning |
|---|---|
| `-c` | Create a new archive |
| `-z` | Compress using gzip |
| `-f` | Specify the archive filename |

### Inspecting an Archive

```bash
tar -tzf old_logs.tar.gz
```

Lists the contents of a gzip-compressed tar archive without extracting it.

### Removing Archived Files

```bash
rm *_2023-*.log
```

Removes files matching the specified pattern.

**Important:** Verify the archive contents before deleting the original files. Wildcards should be used carefully to avoid removing unrelated data.

## Key Takeaways

- Organize project files using directory structures.
- Create multiple directories with `mkdir`.
- Relocate files and directories with `mv`.
- Create configuration backups with `cp`.
- Archive and compress files using `tar`.
- Inspect archive contents before deleting original files.
- Use wildcards carefully when performing cleanup operations.

## References

- LabEx — Become a Junior System Administrator
- Day 02 — The Digital Architect