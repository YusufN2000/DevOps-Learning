# Bash Scripting Learning Notes 🖥️

These notes cover Bash scripting fundamentals, variables, parameters, arithmetic, conditional statements, loops, functions, piping, error handling, environment variables, file handling and checksums.

---

## 1. Introduction to Bash Scripting

Bash stands for **Bourne Again Shell**.

Bash scripting allows you to write a collection of Linux commands into a file and execute them together as a script.

Instead of manually typing commands into the terminal every time, you can create a script that automatically carries out the required tasks.

### Creating a Bash script

Bash script files conventionally end with `.sh`.

Example:

```bash
script.sh
```

For a script to be executed directly, it needs executable permissions.

You can grant these permissions using:

```bash
chmod +x script.sh
```

You can then execute the script from its directory:

```bash
./script.sh
```

Alternatively, you can run it using Bash:

```bash
bash script.sh
```

Running a script with `bash script.sh` does not require the executable permission because Bash reads and executes the file itself.

### Shebang `#!`

The shebang is placed on the first line of a script.

It tells the operating system which interpreter should be used to execute the script.

For a Bash script:

```bash
#!/bin/bash
```

Other examples include:

```bash
#!/bin/zsh
```

```bash
#!/usr/bin/python3
```

The shebang must be the first line of the script.

### Comments

Comments allow you to write explanations inside your script without those explanations being executed as commands.

**Single-line comments**

Use `#` followed by your comment.

```bash
# This is a single-line comment
echo "Hello World"
```

**Multi-line comments**

One common Bash technique uses `:` followed by a quoted block of text.

```bash
: '
This is a multi-line comment.
You can write multiple lines here.
Bash does not execute the text inside the quotes.
'
```

This is technically a no-operation command (`:`) receiving a string, rather than a dedicated multi-line comment syntax.

---

## 2. Variables

Variables allow you to store information that can be used throughout a script.

They can store information such as names, numbers, file paths and other values.

### Creating a variable

The structure is:

```bash
variable_name="content"
```

Example:

```bash
name="Yusuf"
```

You do not need spaces around the equals sign when assigning a variable.

For numbers, quotation marks are optional:

```bash
age=25
```

### Accessing a variable

Use `$` followed by the variable name to access its contents.

```bash
echo $name
```

Output:

```text
Yusuf
```

You can also use curly braces:

```bash
echo ${name}
```

Curly braces are particularly useful when combining a variable with other text.

```bash
echo "${name} is learning Bash"
```

### Using variables inside commands

You can include variables inside a string.

```bash
name="Yusuf"

echo "Hello, $name"
```

Output:

```text
Hello, Yusuf
```

### Arrays

Arrays allow you to store multiple values inside one variable.

Create an array using parentheses:

```bash
fruits=("apple" "banana" "orange")
```

Each value is stored at a numbered position, starting from `0`.

| Position | Value |
|---|---|
| `0` | apple |
| `1` | banana |
| `2` | orange |

To access an individual value:

```bash
echo "${fruits[0]}"
```

Output:

```text
apple
```

To access the entire array:

```bash
echo "${fruits[@]}"
```

To display the number of elements in an array:

```bash
echo "${#fruits[@]}"
```

To access all array indexes:

```bash
echo "${!fruits[@]}"
```

---

## 3. Parameters

Parameters allow you to pass information into a script when executing it.

This means you can use the same script with different information without having to change the script itself.

### Positional parameters

Positional parameters are represented by `$1`, `$2`, `$3` and so on.

Each number represents a value passed into the script.

Example script:

```bash
#!/bin/bash

echo "Hello, $1"
```

Run the script:

```bash
./script.sh Yusuf
```

Output:

```text
Hello, Yusuf
```

Here, `Yusuf` replaces `$1`.

### Important positional parameters

| Parameter | Meaning |
|---|---|
| `$0` | The name or path used to run the script. |
| `$1` | The first argument passed into the script. |
| `$2` | The second argument passed into the script. |
| `$@` | All arguments passed into the script, treated as separate values when quoted correctly. |
| `$#` | The number of arguments passed into the script. |

Example:

```bash
#!/bin/bash

echo "Script name: $0"
echo "First argument: $1"
echo "All arguments: $@"
echo "Number of arguments: $#"
```

Run:

```bash
./script.sh Yusuf Linux Bash
```

Output:

```text
Script name: ./script.sh
First argument: Yusuf
All arguments: Yusuf Linux Bash
Number of arguments: 3
```

**Important:** `$@` and `$#` are also used inside functions. When used inside a function, they refer to the arguments passed to that function rather than the script's original arguments.

---

## 4. Arithmetic Expansion

Arithmetic expansion allows you to perform mathematical calculations inside a Bash script.

The structure is:

```bash
$(( calculation ))
```

### Mathematical operators

| Operator | Meaning |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus – returns the remainder. |
| `**` | Exponentiation – raises a number to a power. |

Example:

```bash
#!/bin/bash

num1=10
num2=5

result=$((num1 + num2))

echo "$result"
```

Output:

```text
15
```

Other calculations:

```bash
echo $((10 - 5))
echo $((10 * 5))
echo $((10 / 5))
echo $((10 % 3))
```

### Using parameters for calculations

You can pass numbers into a script through the command line and use them in arithmetic calculations.

Example:

```bash
#!/bin/bash

num1=$1
num2=$2

result=$((num1 + num2))

echo "The answer is $result"
```

Run:

```bash
./calculator.sh 10 5
```

Output:

```text
The answer is 15
```

**Note:** Bash arithmetic uses integers by default. It does not directly support decimal calculations.

---

## 5. Conditional Statements

Conditional statements allow a script to make decisions based on whether a condition is true or false.

The main conditional statements are:

- `if`
- `else`
- `elif`
- Nested `if` statements.

### If statements

An `if` statement checks whether a condition is true.

If the condition is true, the code inside the statement is executed.

Structure:

```bash
if [ condition ]
then
    # Code to execute if condition is true
fi
```

Example:

```bash
#!/bin/bash

age=25

if [ "$age" -ge 18 ]
then
    echo "You are an adult"
fi
```

Output:

```text
You are an adult
```

The `fi` at the end closes the `if` statement.

### Comparison operators

Comparison operators allow you to compare values.

**Numeric comparison operators**

| Operator | Meaning |
|---|---|
| `-eq` | Equal to |
| `-ne` | Not equal to |
| `-lt` | Less than |
| `-gt` | Greater than |
| `-le` | Less than or equal to |
| `-ge` | Greater than or equal to |

Example:

```bash
if [ "$num1" -gt "$num2" ]
then
    echo "The first number is greater"
fi
```

**String comparison operators**

| Operator | Meaning |
|---|---|
| `=` or `==` | Equal to |
| `!=` | Not equal to |

Example:

```bash
if [ "$name" == "Yusuf" ]
then
    echo "Name matches"
fi
```

For string comparisons, `=` is the portable choice with `[ ]`. Bash also supports `==`.

### Combining conditions

You can combine multiple conditions using logical operators.

| Operator | Meaning |
|---|---|
| `&&` | AND – both conditions must be true. |
| `||` | OR – at least one condition must be true. |

Example using AND:

```bash
if [ "$age" -ge 18 ] && [ "$age" -le 30 ]
then
    echo "You are between 18 and 30"
fi
```

Example using OR:

```bash
if [ "$name" == "Yusuf" ] || [ "$name" == "Ahmed" ]
then
    echo "Name recognised"
fi
```

### Else statements

An `else` statement provides alternative code to execute when the original condition is false.

```bash
if [ "$age" -ge 18 ]
then
    echo "You are an adult"
else
    echo "You are under 18"
fi
```

### Elif statements

`elif` stands for else if.

It allows you to check another condition if the first condition is false.

```bash
if [ "$age" -ge 18 ]
then
    echo "You are an adult"
elif [ "$age" -ge 13 ]
then
    echo "You are a teenager"
else
    echo "You are a child"
fi
```

### Nested if statements

A nested `if` statement is an `if` statement placed inside another `if` statement.

This allows you to check additional conditions after an earlier condition has been met.

```bash
#!/bin/bash

age=25
has_id=true

if [ "$age" -ge 18 ]
then
    if [ "$has_id" == "true" ]
    then
        echo "Access granted"
    else
        echo "ID required"
    fi
else
    echo "Access denied"
fi
```

---

## 6. Loops and Flow Control

Loops allow you to execute a block of code repeatedly without having to write the same commands multiple times.

The two main loops covered here are:

- `while`
- `for`

### While loops

A `while` loop executes a block of code as long as the specified condition remains true.

Structure:

```bash
while [ condition ]
do
    # Code to execute
done
```

Example:

```bash
#!/bin/bash

count=1

while [ "$count" -le 5 ]
do
    echo "$count"
    count=$((count + 1))
done
```

Output:

```text
1
2
3
4
5
```

The loop continues until the condition is no longer true.

### For loops

A `for` loop executes a block of code for every value in a specified list.

Structure:

```bash
for variable in list
do
    # Code to execute
done
```

Example:

```bash
#!/bin/bash

for fruit in apple banana orange
do
    echo "$fruit"
done
```

Output:

```text
apple
banana
orange
```

You can also loop through an array:

```bash
fruits=("apple" "banana" "orange")

for fruit in "${fruits[@]}"
do
    echo "$fruit"
done
```

### Break

`break` immediately stops the current loop.

Example:

```bash
#!/bin/bash

for number in 1 2 3 4 5
do
    if [ "$number" -eq 3 ]
    then
        break
    fi

    echo "$number"
done
```

Output:

```text
1
2
```

The loop stops when the number reaches `3`.

### Continue

`continue` skips the current iteration of the loop and moves on to the next value.

Example:

```bash
#!/bin/bash

for number in 1 2 3 4 5
do
    if [ "$number" -eq 3 ]
    then
        continue
    fi

    echo "$number"
done
```

Output:

```text
1
2
4
5
```

The number `3` is skipped, but the loop continues.

---

## 7. Functions and Inputs

Functions allow you to create reusable blocks of code.

Instead of repeatedly writing the same commands, you can create a function and call it whenever needed.

### Creating a function

Structure:

```bash
function_name() {
    # Block of code
}
```

Example:

```bash
#!/bin/bash

greeting() {
    echo "Hello World"
}

greeting
```

Output:

```text
Hello World
```

The function is defined first and then called using its name.

### Function parameters

You can pass information into a function using arguments.

The parameters work similarly to script parameters.

| Parameter | Meaning inside a function |
|---|---|
| `$0` | Name or path of the script. |
| `$1` | First argument passed to the function. |
| `$2` | Second argument passed to the function. |
| `$@` | All arguments passed to the function. |
| `$#` | Number of arguments passed to the function. |

Example:

```bash
#!/bin/bash

greeting() {
    echo "Hello, $1"
}

greeting "Yusuf"
```

Output:

```text
Hello, Yusuf
```

You can pass multiple arguments:

```bash
#!/bin/bash

greeting() {
    echo "Hello, $1"
    echo "You are learning $2"
}

greeting "Yusuf" "Bash"
```

### `read` – Collect user input

The `read` command allows a script to ask the user for information and store their response in a variable.

Structure:

```bash
read -p "Prompt" variable
```

Example:

```bash
#!/bin/bash

read -p "What is your name? " name

echo "Hello, $name"
```

The `-p` option displays a prompt before collecting the input.

### `return` – Exit a function

The `return` command stops the current function and provides an exit status.

| Value | Meaning |
|---|---|
| `0` | Successful completion. |
| Non-zero | Indicates failure or another unsuccessful result. |

Example:

```bash
check_name() {
    if [ "$1" == "Yusuf" ]
    then
        echo "Name recognised"
        return 0
    else
        echo "Name not recognised"
        return 1
    fi
}
```

You can check the function's return status using `$?`.

**Important:** `return` exits the function, not the entire script.

### `exit` – Exit the entire script

The `exit` command stops the entire script and returns an exit status.

Example:

```bash
#!/bin/bash

echo "Starting script"

exit 0

echo "This will not run"
```

| Command | Meaning |
|---|---|
| `exit 0` | Ends the script successfully. |
| `exit 1` | Ends the script with a failure status. |

The numeric value after `exit` is the script's exit status.

---

## 8. Piping

Piping allows you to pass the output of one command directly into another command as its input.

The pipe symbol is:

```bash
|
```

Example:

```bash
ls | grep ".sh"
```

This takes the output from `ls` and passes it into `grep`, which searches for entries containing `.sh`.

Another example:

```bash
cat file.txt | grep "Linux"
```

This displays the contents of a file and passes them into `grep` to search for the word `Linux`.

**Important:** A pipe passes standard output from one command into standard input of another command. Standard error is not included automatically.

---

## 9. Error Handling and Exit Codes

Error handling allows you to identify problems within a script and control what happens when a command fails.

### `$?` – Check exit status

`$?` stores the exit status of the most recently executed command.

| Exit code | Meaning |
|---|---|
| `0` | Successful execution. |
| Non-zero | Failure or an unsuccessful condition. |

Example:

```bash
ls

echo $?
```

If the command executes successfully, the output should be:

```text
0
```

Another example:

```bash
ls missingfile

echo $?
```

This should return a non-zero exit status because the file does not exist.

**Important:** Check `$?` immediately after the command you want to inspect because another command will overwrite it.

### `set -e` – Exit when a command fails

Stops the script when a command returns a non-zero exit status, subject to Bash's conditional and other exceptions.

```bash
#!/bin/bash

set -e

echo "Starting script"

ls missingfile

echo "This will not run"
```

Because the `ls` command fails, the script normally stops before reaching the final `echo`.

### `set -u` – Treat unset variables as errors

Stops the script when it tries to use an unset variable.

```bash
#!/bin/bash

set -u

echo "$username"
```

If `username` has not been defined, Bash reports an error.

### `set -x` – Debugging

Displays commands as they are executed.

This helps you understand what a script is doing and identify problems.

```bash
#!/bin/bash

set -x

name="Yusuf"

echo "$name"
```

To stop displaying commands:

```bash
set +x
```

### `set -eux` – Combine options

Combines three useful Bash settings:

| Option | Purpose |
|---|---|
| `-e` | Exit when a command fails, subject to Bash's exceptions. |
| `-u` | Treat unset variables as errors. |
| `-x` | Display commands as they execute. |

Example:

```bash
#!/bin/bash

set -eux

name="Yusuf"

echo "$name"
```

### Equivalent long-form options

You can also use the following commands:

| Command | Equivalent |
|---|---|
| `set -u` | `set -o nounset` |
| `set -e` | `set -o errexit` |
| `set -o pipefail` | Enables pipeline failure detection. |

### `set -o pipefail` – Handle pipeline failures

Normally, the exit status of a pipeline is the exit status of its final command.

`set -o pipefail` changes this behaviour so that the pipeline returns a non-zero status if a command in the pipeline fails.

Example:

```bash
#!/bin/bash

set -o pipefail

false | true

echo $?
```

Without `pipefail`, the pipeline would return `0` because the final command (`true`) succeeds.

With `pipefail`, it returns a non-zero status because `false` failed.

**Note:** `set -euxo pipefail` is another common combination used to enable these error-handling and debugging options together.

---

## 10. Environment Variables and PATH

Environment variables store information that the shell and applications can access.

One important environment variable is `PATH`.

### Understanding PATH

`PATH` contains a list of directories that the shell searches when you enter a command.

You can view the current PATH using:

```bash
echo $PATH
```

When you type a command, the shell searches these directories to find the executable file.

### Running scripts from anywhere

Normally, you need to be in the directory containing your script or provide its full path.

However, you can add a directory containing your scripts to the PATH variable.

For example, create a directory for your scripts:

```bash
mkdir -p ~/scripts
```

Move your script into that directory:

```bash
mv script.sh ~/scripts/
```

Make the script executable:

```bash
chmod +x ~/scripts/script.sh
```

Add the directory to PATH permanently.

For Zsh:

```bash
echo 'export PATH="$PATH:$HOME/scripts"' >> ~/.zshrc
```

For Bash:

```bash
echo 'export PATH="$PATH:$HOME/scripts"' >> ~/.bashrc
```

Reload your shell configuration.

For Zsh:

```bash
source ~/.zshrc
```

For Bash:

```bash
source ~/.bashrc
```

You can now run your script from another directory by typing:

```bash
script.sh
```

**Important:**

- `$PATH` must be uppercase.
- `$HOME` refers to your home directory.
- `~` also represents your home directory.
- Adding a directory to PATH allows the shell to locate executable files inside it.
- The directory must be added to the correct shell configuration file.

### Using environment variables inside scripts

You can assign an existing environment variable to another variable to make your scripts easier to read.

Example:

```bash
#!/bin/bash

script_directory="$HOME/scripts"

echo "$script_directory"
```

This stores the value of `$HOME/scripts` inside `script_directory`.

---

## 11. Working with Files

Bash scripts can read information from files and write information into files.

This allows scripts to process data, store results and automate file-related tasks.

### Reading files

You can create a function that reads a file line by line.

The `IFS= read -r line` structure is useful because it reads each line without removing leading or trailing whitespace or interpreting backslashes.

Example:

```bash
#!/bin/bash

read_file() {
    while IFS= read -r line
    do
        echo "$line"
    done < "$1"
}

read_file "file.txt"
```

**Breaking down the command:**

| Part | Meaning |
|---|---|
| `read_file()` | Defines the function. |
| `while` | Starts the loop. |
| `IFS=` | Prevents the default removal of leading and trailing whitespace. |
| `read` | Reads information from the file. |
| `-r` | Prevents backslashes from being treated as escape characters. |
| `line` | Stores the current line. |
| `echo "$line"` | Displays the line. |
| `done` | Ends the loop. |
| `< "$1"` | Redirects the file specified by the first function argument into the loop. |

The function uses `$1` to identify which file should be read.

### Writing to files

You can create a function that accepts two parameters:

- `$1` – File path.
- `$2` – Data to write into the file.

Example:

```bash
#!/bin/bash

write_file() {
    echo "$2" >> "$1"
}

write_file "file.txt" "Hello World"
```

This appends `Hello World` to `file.txt`.

To overwrite the file instead, use `>`:

```bash
write_file() {
    echo "$2" > "$1"
}
```

**Difference:**

| Operator | Purpose |
|---|---|
| `>` | Creates or overwrites a file. |
| `>>` | Creates a file if needed or appends to its existing contents. |

---

## 12. Checksums and File Integrity

A checksum is a value generated from the contents of a file.

It can be used to check whether a file has changed or whether two files have identical contents.

If the contents of a file change, its checksum will normally change too.

### `md5sum` – Generate an MD5 checksum

Generates an MD5 checksum for a file.

```bash
md5sum file.txt
```

MD5 produces a 128-bit hash, usually displayed as 32 hexadecimal characters.

It can be useful for basic file comparison, but MD5 is considered cryptographically insecure because collisions can be deliberately created.

### `sha256sum` – Generate a SHA-256 checksum

Generates a SHA-256 checksum for a file.

```bash
sha256sum file.txt
```

SHA-256 produces a 256-bit hash, usually displayed as 64 hexadecimal characters.

It is more secure than MD5 and is commonly used for file integrity and verification.

### Comparing checksums

You can compare the checksums of two files to check whether their contents match.

```bash
sha256sum file1.txt
sha256sum file2.txt
```

If both checksums match, the files have the same contents, assuming the same hashing algorithm was used.

If the checksums are different, the files have different contents.

### Using a script to compare checksums

You can automate checksum verification using a Bash script.

```bash
#!/bin/bash

file1=$1
file2=$2

checksum1=$(sha256sum "$file1" | awk '{print $1}')
checksum2=$(sha256sum "$file2" | awk '{print $1}')

if [ "$checksum1" == "$checksum2" ]
then
    echo "The files match"
else
    echo "The files do not match"
fi
```

Run the script:

```bash
./compare.sh file1.txt file2.txt
```

**Breaking down the commands:**

| Command | Purpose |
|---|---|
| `sha256sum` | Generates the checksum of a file. |
| `awk` | Extracts a specific field from the command output. |
| `$(...)` | Executes a command and stores its output inside a variable. |
| `if` | Checks whether the two checksums match. |
| `==` | Compares the two strings. |

**Important:** Matching checksums provide strong evidence that two files have identical contents. However, a checksum alone does not prove that a file is authentic or has not been tampered with if an attacker can also replace the expected checksum.

---

## 13. Bash Scripting Command Revision Table

| Command / Symbol | Purpose |
|---|---|
| `#!/bin/bash` | Specifies Bash as the script interpreter. |
| `#` | Creates a single-line comment. |
| `:` | No-operation command, often used for quoted multi-line comment blocks. |
| `chmod +x` | Gives a script executable permissions. |
| `bash script.sh` | Executes a script using Bash. |
| `echo` | Displays text or variable contents. |
| `$variable` | Accesses a variable's contents. |
| `${array[0]}` | Accesses an individual array element. |
| `${array[@]}` | Accesses all array elements. |
| `$1`, `$2` | Access positional parameters. |
| `$0` | Accesses the script name or path. |
| `$@` | Accesses all positional arguments. |
| `$#` | Returns the number of arguments. |
| `$(( ))` | Performs arithmetic expansion. |
| `if` | Checks a condition. |
| `elif` | Checks another condition if the previous one is false. |
| `else` | Executes alternative code. |
| `fi` | Ends an if statement. |
| `while` | Repeats code while a condition is true. |
| `for` | Repeats code for each value in a list. |
| `do` | Begins the loop's code block. |
| `done` | Ends a loop. |
| `break` | Stops the current loop. |
| `continue` | Skips the current loop iteration. |
| `read` | Collects user input or reads a line. |
| `return` | Exits a function with a status. |
| `exit` | Exits the entire script. |
| `\|` | Passes output from one command to another. |
| `$?` | Returns the previous command's exit status. |
| `set -e` | Exits when a command fails, subject to Bash exceptions. |
| `set -u` | Treats unset variables as errors. |
| `set -x` | Displays commands as they execute. |
| `set +x` | Turns off command tracing. |
| `set -eux` | Combines error exit, unset-variable checking and tracing. |
| `set -o pipefail` | Detects failures within a pipeline. |
| `export` | Creates or exports environment variables. |
| `source` | Loads a shell configuration file into the current session. |
| `$PATH` | Contains directories searched for executable commands. |
| `md5sum` | Generates an MD5 checksum. |
| `sha256sum` | Generates a SHA-256 checksum. |
| `awk` | Processes text and extracts field. |

---
