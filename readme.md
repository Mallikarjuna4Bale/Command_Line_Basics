# Basic Linux Commands Guide

Linux commands help users interact with the operating system through the terminal. These commands are essential for navigating directories, creating files and folders, viewing contents, and managing the file system efficiently.

---

## `pwd` — Print Working Directory

The `pwd` command displays the current directory path where the user is working.

### Syntax

```bash
pwd
```

### Example

```bash
pwd
```

### Purpose

* Shows the current location in the file system.
* Useful while navigating between directories.

---

## `ls` — List Directory Contents

The `ls` command is used to display files and folders inside a directory.

### Syntax

```bash
ls
```

### Common Options

```bash
ls -l     # Detailed list
ls -a     # Show hidden files
ls -lh    # Human-readable file sizes
```

### Example

```bash
ls -la
```

### Purpose

* View available files and directories.
* Inspect file permissions and details.
* Identify hidden files.

---

## `cd` — Change Directory

The `cd` command is used to move between directories.

### Syntax

```bash
cd <directory_name>
```

### Examples

```bash
cd Documents
cd ..
cd ~
```

### Purpose

* Navigate through the Linux file system.
* Move to parent, home, or specific directories.

### Notes

* `cd ..` moves one level up.
* `cd ~` moves to the home directory.

---

## `mkdir` — Make Directory

The `mkdir` command creates new directories or folders.

### Syntax

```bash
mkdir <folder_name>
```

### Example

```bash
mkdir Projects
```

### Create Multiple Directories

```bash
mkdir dir1 dir2 dir3
```

### Purpose

* Organize files into folders.
* Create project or workspace directories.

---

## `touch` — Create Empty Files

The `touch` command creates new empty files or updates file timestamps.

### Syntax

```bash
touch <file_name>
```

### Example

```bash
touch notes.txt
```

### Purpose

* Quickly create text or configuration files.
* Update modification timestamps of existing files.

---

## `rm` — Remove Files or Directories

The `rm` command deletes files and directories.

### Syntax

```bash
rm <file_name>
```

### Examples

```bash
rm notes.txt
rm -r Projects
```

### Common Options

```bash
rm -r    # Remove directories recursively
rm -f    # Force deletion without confirmation
```

### Purpose

* Delete unwanted files.
* Remove directories and their contents.

### Caution

The `rm` command permanently deletes files. Use it carefully because deleted files may not be recoverable.

---

# Summary Table

| Command | Description               | Example          |
| ------- | ------------------------- | ---------------- |
| `pwd`   | Shows current directory   | `pwd`            |
| `ls`    | Lists directory contents  | `ls -la`         |
| `cd`    | Changes directory         | `cd Documents`   |
| `mkdir` | Creates directories       | `mkdir Projects` |
| `touch` | Creates empty files       | `touch file.txt` |
| `rm`    | Removes files/directories | `rm -r folder`   |

---

# Conclusion

These Linux commands form the foundation of terminal-based file system management. Learning them helps users efficiently navigate directories, create and manage files, and maintain the operating system environment using the command line.
