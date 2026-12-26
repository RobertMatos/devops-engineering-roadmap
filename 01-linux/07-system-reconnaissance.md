# System Reconnaissance

## Overview

This lab introduces the initial reconnaissance tasks performed by a Junior Linux System Administrator when accessing a new server.

The objective is to identify the system environment, inspect user permissions, monitor system performance, and generate a basic system status report.

## 1. User and Kernel Identification

### Commands

```bash
whoami
uname
```

- `whoami`: displays the current username.
- `uname`: displays the operating system kernel name.

## 2. System Information and Uptime

### Commands

```bash
uname -a
uptime
```

- `uname -a`: displays complete system information, including kernel version, hostname, and hardware architecture.
- `uptime`: displays how long the system has been running, logged-in users, and system load averages.

### Load Average

The three load average values represent the average system load over:

- 1 minute
- 5 minutes
- 15 minutes

Load average is not a direct CPU utilization percentage.

## 3. User and Group Information

### Command

```bash
id
```

Displays the current user's:

- UID (User ID)
- Primary GID (Group ID)
- Supplementary group memberships

Group membership influences which resources and operations a user can access.

## 4. Real-time System Monitoring

### Command

```bash
top
```

The `top` utility provides a real-time view of system activity.

It displays:

- System uptime and load averages.
- Total processes and their states.
- CPU utilization.
- Memory and swap usage.
- Running processes and resource consumption.

Press `q` to exit.

## 5. Generating a System Status Report

The lab required creating a report containing the current user, system information, and uptime.

### Commands

```bash
cd ~/project

whoami > system_report.txt
uname -a >> system_report.txt
uptime >> system_report.txt

cat system_report.txt
```

### Output Redirection

- `>` creates a file or overwrites its existing content.
- `>>` appends output without removing existing content.

The resulting `system_report.txt` contains a snapshot of the system's basic state.

## Key Takeaways

- Identify the current user and operating system.
- Inspect kernel, hostname, and architecture information.
- Understand system uptime and load averages.
- Inspect UID, GID, and group memberships.
- Monitor CPU, memory, and processes using `top`.
- Generate basic system reports using output redirection.

## References

- LabEx — Become a Junior System Administrator
- Lab 01 — The Lay of the Land