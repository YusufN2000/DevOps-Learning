# Linux Learning Notes 🐧

These notes cover Linux fundamentals, filesystem navigation, file management, permissions, users, groups, shells, environment variables, aliases, package management, Vim and SSH.

---

## 1. Introduction to Linux

Linux is an open-source operating system (OS). It manages the computer's hardware and software and allows users to interact with the system through commands.

### Linux filesystem

Linux uses a hierarchical filesystem structure. Everything starts from the root directory.

| Symbol | Meaning |
|---|---|
| `/` | Root directory – the starting point of the Linux filesystem. |
| `.` | Current directory – the directory you are currently in. |
| `..` | Parent directory – the directory one level above your current location. |
| `~` | Home directory – the personal directory belonging to your user. |

**Examples:**

```bash
cd ..
```
Moves up one directory level.

```bash
cd /
```
Takes you to the root directory.

```bash
cd ~
```
Takes you to your home directory.

---

## 2. Basic Linux Commands

### `ls` – List directory contents

Displays the files and directories in your current location.

```bash
ls
```

Useful options:

| Command | What it does |
|---|---|
| `ls -a` | Shows all files, including hidden files. |
| `ls -l` | Displays detailed information, including permissions, ownership and file size. |
| `ls -R` | Displays directory contents recursively, including subdirectories. |
| `ls -la` | Combines detailed information with hidden files. |

**Hidden files:** Files beginning with a dot (`.`) are hidden by default.

### `cd` – Change directory

Moves you from one directory to another.

```bash
cd Documents
```

To move into a directory with spaces in its name, use quotation marks or a backslash.

```bash
cd "My Documents"
```

Or:

```bash
cd My\ Documents
```

### `pwd` – Print working directory

Displays the full path of the directory you are currently in.

```bash
pwd
```

### `touch` – Create a file

Creates a new, empty file.

```bash
touch file.txt
```

If the file already exists, `touch` updates its timestamps rather than replacing its contents.

### `mkdir` – Make directory

Creates a new directory.

```bash
mkdir Documents
```

Use `-p` to create nested directories, including parent directories that do not already exist.

```bash
mkdir -p Documents/Work/Projects
```

For directory names containing spaces:

```bash
mkdir "My Documents"
```

### `rmdir` – Remove directory

Removes an empty directory.

```bash
rmdir Documents
```

It will not remove a directory containing files or other directories.

### `rm` – Remove files and directories

Removes a file.

```bash
rm file.txt
```

Use `-r` to remove directories and their contents recursively.

```bash
rm -r Documents
```

Use `-f` to force removal without prompting for confirmation.

```bash
rm -rf Documents
```

**Warning:** `rm -rf /` attempts to remove the entire Linux filesystem. Modern Linux systems commonly protect against this particular command, but it is extremely destructive and should never be run.

### `cp` – Copy files and directories

Copies a file and its contents.

```bash
cp file.txt copy.txt
```

Use `-r` to copy directories and their contents.

```bash
cp -r Documents Documents-copy
```

### `mv` – Move or rename files

Moves a file to another directory.

```bash
mv file.txt Documents/
```

Renames a file when the source and destination are in the same directory.

```bash
mv oldname.txt newname.txt
```

### `file` – Identify file types

Identifies the type of a file.

```bash
file file.txt
```

To identify all files in the current directory:

```bash
file ./*
```

### `dir` – List directory contents

Displays directory contents in a basic listing format.

```bash
dir
```

To list the contents of the current directory:

```bash
dir ./*
```

---

## 3. Working with Files and Text

### `echo` – Display or write text

Displays text in the terminal.

```bash
echo "Hello World"
```

You can also write text into a file using redirection.

```bash
echo "Hello World" > file.txt
```

This creates the file if it does not exist, or overwrites its existing contents.

To append text without overwriting the existing contents:

```bash
echo "Another line" >> file.txt
```

Quotation marks are useful when the text contains spaces or special characters.

### `cat` – Display file contents

Displays the contents of a file.

```bash
cat file.txt
```

You can combine the contents of two files into a new file.

```bash
cat file1.txt file2.txt > newfile.txt
```

To append the contents of one file to another:

```bash
cat file1.txt >> file2.txt
```

### `grep` – Search inside files

Searches for specific words or patterns within a file.

```bash
grep "Linux" file.txt
```

Quotation marks are particularly useful when searching for phrases containing spaces.

Useful options:

| Command | What it does |
|---|---|
| `grep -i` | Ignores uppercase and lowercase differences. |
| `grep -n` | Displays the line number containing the match. |
| `grep -r` | Searches recursively through directories. |
| `grep -v` | Displays lines that do not contain the search pattern. |

Example:

```bash
grep -n "Linux" file.txt
```

### `head` – Display the beginning of a file

Displays the first 10 lines of a file by default.

```bash
head file.txt
```

Use `-n` to specify how many lines you want to display.

```bash
head -n 5 file.txt
```

This displays the first five lines.

### `tail` – Display the end of a file

Displays the last 10 lines of a file by default.

```bash
tail file.txt
```

Use `-n` to specify how many lines you want to display.

```bash
tail -n 5 file.txt
```

This displays the last five lines.

---

## 4. Standard Streams and Redirection

Linux uses three standard streams to handle input, output and errors.

| Stream | Number | Meaning |
|---|---:|---|
| Standard input (stdin) | `0` | Information supplied to a command, usually through the keyboard. |
| Standard output (stdout) | `1` | The normal results produced by a command. |
| Standard error (stderr) | `2` | Error messages produced by a command. |

### Redirection operators

Redirection allows you to send command output or errors into files instead of displaying them in the terminal.

| Operator | What it does |
|---|---|
| `>` | Redirects standard output and overwrites the destination file. |
| `>>` | Redirects standard output and appends to the destination file. |
| `1>` | Explicitly redirects standard output and overwrites the destination file. |
| `2>` | Redirects error output and overwrites the destination file. |
| `2>>` | Redirects error output and appends to the destination file. |
| `&>` | Redirects both standard output and standard error to the same file, overwriting it. |

**Examples:**

Redirect normal output:

```bash
ls > output.txt
```

Append normal output:

```bash
ls >> output.txt
```

Redirect errors:

```bash
ls missingfile 2> errors.txt
```

Append errors:

```bash
ls missingfile 2>> errors.txt
```

Redirect both output and errors:

```bash
ls Documents missingfile &> results.txt
```

### `/dev/null`

`/dev/null` is a special file that discards anything sent to it. It is commonly used when you do not want command output or errors displayed or saved.

Discard standard output:

```bash
command > /dev/null
```

Discard error output:

```bash
command 2> /dev/null
```

Discard both:

```bash
command &> /dev/null
```

---

## 5. Linux Permissions

Linux uses permissions to control who can read, write or execute files and directories.

There are three permission categories:

| Category | Symbol | Meaning |
|---|---|---|
| User | `u` | The owner of the file. |
| Group | `g` | Users belonging to the file's group. |
| Other | `o` | Everyone else. |

There are three main permissions:

| Permission | Symbol | Numeric value | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | View file contents. |
| Write | `w` | 2 | Modify file contents. |
| Execute | `x` | 1 | Execute a file or access a directory. |

### `chmod` – Change permissions

Changes the permissions of files and directories.

There are two main ways to assign permissions: symbolic values and numeric values.

### Symbolic permissions

The command follows this structure:

```bash
chmod [user/group/other][+/-/=][permission] file
```

| Symbol | Meaning |
|---|---|
| `u` | User |
| `g` | Group |
| `o` | Other |
| `a` | All users |
| `+` | Grant permission |
| `-` | Remove permission |
| `=` | Set permissions exactly as specified |

Examples:

Give the owner execute permission:

```bash
chmod u+x file.txt
```

Remove write permission from the group:

```bash
chmod g-w file.txt
