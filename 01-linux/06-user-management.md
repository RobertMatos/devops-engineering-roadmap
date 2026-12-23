
# Linux User Account Management

## 1. Creating Users with `useradd`

The `useradd` command creates a new user account.

```bash
sudo useradd joker
```

To create a user with a home directory:

```bash
sudo useradd -m bob
```

The `-m` option creates the user's home directory, usually under `/home`.

Verify user creation:

```bash
sudo grep -w 'joker' /etc/passwd
sudo ls -ld /home/bob
```

## 2. Understanding `/etc/passwd`

The `/etc/passwd` file contains information about user accounts.

Example:

```text
joker:x:5001:5001::/home/joker:/bin/sh
```

The fields represent:

1. Username: `joker`
2. Password placeholder: `x`
3. User ID (UID): `5001`
4. Group ID (GID): `5001`
5. User information (GECOS): empty in this example
6. Home directory: `/home/joker`
7. Default shell: `/bin/sh`

The `x` indicates that the password hash is stored separately, in `/etc/shadow`.

## 3. Setting User Passwords with `passwd`

Use `passwd` to set or change a user's password.

```bash
sudo passwd joker
```

The system prompts for the new password twice.

Password characters are not displayed while typing.

In real-world environments, always use strong, unique passwords and follow the organization's security policies.

## 4. Modifying Users with `usermod`

The `usermod` command modifies existing user account properties.

### Changing the Home Directory

```bash
sudo usermod -d /home/wayne joker
```

The `-d` option changes the home directory path associated with the user.

Verify the change:

```bash
sudo grep -w 'joker' /etc/passwd
```

Note: Changing the home directory field does not automatically move the user's existing files or create the new directory.

### Changing the Default Shell

```bash
sudo usermod -s /bin/bash joker
```

The `-s` option changes the user's default shell.

Common shells include:
- `/bin/sh`: Bourne-compatible shell.
- `/bin/bash`: Bourne Again Shell.

Verify the change:

```bash
sudo grep -w 'joker' /etc/passwd
```

## 5. Managing Groups

Groups allow administrators to organize users and manage access permissions.

### Adding a User to a Group

```bash
sudo usermod -aG sudo joker
```

The options mean:

- `-a`: Append the user to supplementary groups.
- `-G`: Specify supplementary groups.
- `sudo`: The group to add the user to.
- `joker`: The user being modified.

The `-a` option is important because it preserves the user's existing supplementary group memberships.

Verify group membership:

```bash
groups joker
```

### Switching Users

```bash
su - joker
```

The `su -` command switches to another user and starts a login shell.

To return to the original user:

```bash
exit
```

### Understanding the `sudo` Group

On Ubuntu and many Debian-based systems, membership in the `sudo` group grants administrative privileges through the `sudo` command, according to the system's sudo configuration.

Users should only receive these privileges when necessary.

## 6. Locking and Unlocking Accounts

Linux allows administrators to lock and unlock user passwords.

### Locking an Account Password

```bash
sudo passwd -l joker
```

The `-l` option locks the user's password.

### Unlocking an Account Password

```bash
sudo passwd -u joker
```

The `-u` option unlocks the user's password.

Important: Password locking is not necessarily equivalent to disabling every possible login method. Other authentication mechanisms, such as SSH keys, may still need separate controls.

## 7. Deleting Users with `userdel`

The `userdel` command removes a user account.

To delete a user and their home directory:

```bash
sudo userdel -r bob
```

The `-r` option also removes the user's home directory and mail spool.

Verify deletion:

```bash
sudo grep -w 'bob' /etc/passwd
sudo ls -ld /home/bob
```

Both commands should return no matching user or home directory.

Be careful: deleting an account and its home directory can permanently remove user data.

## 8. Important Linux User Management Commands

| Command | Purpose |
|---|---|
| `useradd` | Create a user |
| `useradd -m` | Create a user with a home directory |
| `passwd` | Set or change a password |
| `usermod` | Modify user properties |
| `groups` | Display group memberships |
| `su -` | Switch to another user |
| `passwd -l` | Lock a password |
| `passwd -u` | Unlock a password |
| `userdel` | Delete a user |
| `userdel -r` | Delete a user and their home directory |

## 9. Key Takeaways

- Linux user accounts have unique user IDs (UIDs).
- Groups organize users and help manage permissions.
- `/etc/passwd` stores user account information.
- `/etc/shadow` stores password hashes and related password information.
- `useradd` creates user accounts.
- `usermod` modifies existing accounts.
- `passwd` manages user passwords.
- `usermod -aG` adds a user to a supplementary group without removing existing memberships.
- The `sudo` group grants administrative privileges when configured.
- User passwords can be locked and unlocked.
- `userdel -r` removes a user and their home directory.

## 10. References

- [Linux Journey](https://labex.io/pt/linuxjourney)
- [Ubuntu Server Documentation](https://ubuntu.com/server/docs/)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)



## Practical Challenge: Joker's Trick

### Objective

Practice creating, modifying and deleting Linux user accounts with different configurations.

### 1. Creating User Accounts

Create a user with a home directory:

```bash
sudo useradd -m joker
```

Create another user with a custom home directory:

```bash
sudo useradd -m -d /home/gotham batman
```

Verify:

```bash
grep -w joker /etc/passwd
grep -w batman /etc/passwd
```

### 2. Managing User Passwords

Set passwords:

```bash
sudo passwd joker
sudo passwd batman
```

Check password status:

```bash
sudo passwd -S joker
sudo passwd -S batman
```

The status `P` indicates that the account has a usable password.

### 3. Modifying User Accounts

Change Joker's home directory:

```bash
sudo usermod -d /home/arkham joker
```

Change Batman's default shell:

```bash
sudo usermod -s /bin/bash batman
```

Verify:

```bash
grep -w joker /etc/passwd
grep -w batman /etc/passwd
```

### 4. Deleting User Accounts

Delete Joker without removing the home directory:

```bash
sudo userdel joker
```

Delete Batman and their home directory:

```bash
sudo userdel -r batman
```

Verify:

```bash
grep -w joker /etc/passwd
grep -w batman /etc/passwd
ls -ld /home/gotham
```

### 5. Key Concepts Practiced

- Creating users with `useradd -m`.
- Assigning custom home directories with `-d`.
- Setting passwords with `passwd`.
- Checking password status with `passwd -S`.
- Modifying account properties with `usermod`.
- Changing the default shell.
- Deleting users with and without removing home directories.
- Understanding UID and GID assignments.
