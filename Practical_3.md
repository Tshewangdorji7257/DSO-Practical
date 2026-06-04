# Practical Report: Linux File & Directory Commands

**Date:** 19 March 2026

**Subject:** Linux CLI — File & Directory Management

**Report Type:** Practical

---

## 1. Introduction

This practical session focused on essential Linux command-line interface (CLI) commands for managing files and directories. Proficiency with these commands is fundamental to working in any Linux-based environment, including servers, DevOps pipelines, and containerised systems such as Docker.

---

## 2. Objectives

- Learn how to navigate and view directory structures from the terminal.
- Create files and directories using CLI commands.
- Understand how to copy and remove files and directories.
- Distinguish between flat and nested directory creation.

---

## 3. Commands Covered

### 3.1 Viewing Directory Structure

```bash
tree .
```

Displays all files and directories recursively from the current directory (`.`) in a tree-like structure, making it easy to visualise the hierarchy at a glance.

**Example output:**
```
.
├── asia
│   └── india
│       └── bangalore
├── empty_dir
└── file.txt
```

---

### 3.2 Creating Files

#### Create an Empty File
```bash
touch file.txt
```
Creates a new, empty file named `file.txt`. If the file already exists, it updates the file's timestamp without modifying its contents.

#### Create a File with Content
```bash
nano file.txt
```
Opens the `nano` text editor in the terminal, allowing content to be written directly into the file.

**Saving in nano:**

| Key Combination | Action |
|---|---|
| `Ctrl + X` | Exit nano |
| `Y` | Confirm save |
| `Enter` | Confirm the filename and write |

---

### 3.3 Creating Directories

#### Create a Single Empty Directory
```bash
mkdir empty_dir
```
Creates a new directory named `empty_dir` in the current location.

#### Create a Nested Directory Hierarchy
```bash
mkdir -p asia/india/bangalore
```
Creates the full nested path `asia/india/bangalore` in a single command. The `-p` flag stands for **parent** — it creates all intermediate directories automatically. Without `-p`, the command would fail if `asia` or `india` did not already exist.

---

### 3.4 Copying Files and Directories

#### Copy a File
```bash
cp file.txt /path/to/destination
```
Copies `file.txt` to the specified destination path. The original file remains in place.

#### Copy a Directory Recursively
```bash
cp -r /source /destination
```
The `-r` flag stands for **recursive** — it copies the directory and all of its contents (subdirectories and files) to the destination. Without `-r`, `cp` cannot copy directories.

---

### 3.5 Removing Files and Directories

#### Remove a File
```bash
rm file.txt
```
Permanently deletes `file.txt`. Linux does not have a recycle bin — this action is irreversible.

#### Remove a Directory and All Its Contents
```bash
rm -rf /directory
```

| Flag | Meaning |
|---|---|
| `-r` | Recursive — removes the directory and all contents inside it |
| `-f` | Force — suppresses confirmation prompts and ignores non-existent files |

`rm -rf` is a destructive command. Running it on the wrong path (especially as root) can permanently delete critical system or project files. Always double-check the path before executing.

---

## 4. Command Summary Table

| Command | Description |
|---|---|
| `tree .` | Display directory tree from current location |
| `touch file.txt` | Create an empty file |
| `nano file.txt` | Create/edit a file with content in the nano editor |
| `mkdir empty_dir` | Create a single empty directory |
| `mkdir -p asia/india/bangalore` | Create a nested directory hierarchy |
| `cp file.txt /path/dest` | Copy a file to a destination |
| `cp -r /src /dest` | Copy a directory and its contents recursively |
| `rm file.txt` | Delete a file permanently |
| `rm -rf /dir` | Delete a directory and all its contents forcefully |

---

## 5. Practical Observations

- The `-p` flag in `mkdir` is particularly useful in scripting and DevOps workflows where directory structures need to be created programmatically without checking if parent directories exist.
- The `-r` flag is required for any `cp` or `rm` operation on directories, as Linux distinguishes between files and directories at the command level.
- `nano` is a beginner-friendly terminal text editor. Other common alternatives include `vim` and `gedit`.
- Care must be taken with `rm -rf` as Linux provides no built-in undo mechanism for file deletion.

---

## 6. Summary

This session covered the core Linux commands needed to manage files and directories from the terminal. These commands — `tree`, `touch`, `nano`, `mkdir`, `cp`, and `rm` — form the foundation of everyday Linux usage and are directly applicable to working with Docker containers, configuring servers, and writing shell scripts in DevOps environments.

---

## 7. References

- Linux man pages: `man <command>` in terminal (e.g., `man mkdir`)
- GNU Coreutils Documentation: [https://www.gnu.org/software/coreutils/manual](https://www.gnu.org/software/coreutils/manual)
- The Linux Command Line — William E. Shotts Jr.