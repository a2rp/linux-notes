# Chapter 016: Bash Conditionals, Loops, and Functions

## Goals

Learn Bash if statements, test conditions, for and while loops, functions, and safe ways to test scripts. Examples operate only on text and counters.

## 1. A Bash script structure

Create a practice file with an interpreter line:

~~~bash
#!/usr/bin/env bash
set -u

printf '%s\n' 'Script started'
~~~

The shebang identifies an interpreter when the file is run directly. set -u asks Bash to report references to unset variables. It is useful, but scripts still need careful validation and error handling.

Run the script with bash filename.sh. Later we will make scripts executable and handle errors more fully.

## 2. if statements

A basic conditional:

~~~bash
score=82
if [ "$score" -ge 60 ]; then
    printf '%s\n' 'Pass'
else
    printf '%s\n' 'Try again'
fi
~~~

The square brackets are a command named test in shell syntax; spaces around the brackets are required. Numeric tests include -eq (equal), -ne (not equal), -lt (less than), -le (less or equal), -gt, and -ge.

For text, common tests include = and !=. Use quotes around variables to avoid problems when a value is empty or contains spaces.

Bash also supports [[ ... ]] with additional pattern matching features. It is Bash-specific rather than POSIX sh syntax. Learn which shell will run a script.

## 3. File tests

Bash tests can check file properties:

~~~bash
path="$HOME"
if [ -d "$path" ]; then
    printf '%s\n' 'The path is a directory'
fi
~~~

Common tests include -e for an existing path, -f for a regular file, -d for a directory, and -r for readability. Test syntax and filesystem race conditions matter in robust scripts; a test result can become stale if another process changes the file afterward.

## 4. for loops

Loop over a fixed list:

~~~bash
for color in red green blue; do
    printf 'Color: %s\n' "$color"
done
~~~

Loop over numbers using Bash brace expansion:

~~~bash
for number in {1..3}; do
    printf 'Number: %s\n' "$number"
done
~~~

Brace expansion is performed by Bash before variable expansion, so {1..$count} does not work as a variable range in the way beginners may expect. Use a C-style loop or another explicit method for variable bounds.

## 5. while loops

A while loop runs while its condition succeeds:

~~~bash
count=1
while [ "$count" -le 3 ]; do
    printf 'Count: %s\n' "$count"
    count=$((count + 1))
done
~~~

Ensure the loop makes progress. A condition that never changes can create an infinite loop. Ctrl+C requests interruption in an interactive terminal.

## 6. Functions

A function groups commands for reuse:

~~~bash
greet() {
    local person="$1"
    printf 'Hello, %s!\n' "$person"
}

greet 'Sam Lee'
~~~

local limits a variable's scope to the function. Function arguments use positional parameters, just like script arguments. Quote them and validate expected input.

Bash functions return an exit status, not arbitrary text. Use printf for output or an explicit variable/command substitution when appropriate.

## 7. break and continue

Inside loops, break exits the loop and continue skips to the next iteration. These are useful but can make complex control flow harder to follow. Prefer clear loop conditions and small functions.

## 8. Safe script design

- Quote variable expansions.
- Validate inputs before using them.
- Use meaningful variable names.
- Keep scripts small and test on sample data.
- Avoid eval and untrusted command construction.
- Do not use sudo inside a script unless necessary and carefully designed.
- Add clear messages and check command failures; Chapter 037 covers error handling.

## 9. Exercises

1. What keyword closes a Bash if statement?
2. Why are spaces required around [ and ] in a test?
3. Which test checks whether a path is a directory?
4. What must change in a while loop to avoid running forever?
5. What does local do inside a Bash function?
6. Write a loop that prints the numbers 1, 2, and 3.
7. Why should a script validate user input before using it?

### Answers

1. fi.
2. The bracket syntax invokes the test command; the brackets must be separate tokens.
3. -d.
4. The loop body or condition must change so the condition eventually becomes false.
5. It makes a variable local to the function rather than leaving it in the global shell scope.
6. Example: for number in {1..3}; do printf '%s\n' "$number"; done.
7. To ensure the input has the expected form and cannot cause unintended operations or unsafe paths.

## 10. Hands-on challenge

Write a script that accepts a name as its first argument, prints a greeting if one is supplied, and prints a helpful usage message if it is missing. Do not execute the input as a command.

### Example solution

~~~bash
#!/usr/bin/env bash
set -u

if [ "$#" -lt 1 ]; then
    printf 'Usage: %s NAME\n' "$0"
    exit 2
fi

name="$1"
printf 'Hello, %s!\n' "$name"
~~~

Try the script with a name containing a space by quoting the argument: bash greet.sh "Sam Lee". Then run it without an argument and observe the usage message.

## Key takeaways

- if selects commands based on a test result.
- for and while repeat commands; ensure loop conditions make progress.
- Functions package reusable behavior and can use local variables.
- Quote and validate inputs.
- Keep examples safe and test scripts with disposable values.

## Further reading

- [GNU Bash manual: Conditional Constructs](https://www.gnu.org/software/bash/manual/html_node/Conditional-Constructs.html)
- [GNU Bash manual: Looping Constructs](https://www.gnu.org/software/bash/manual/html_node/Looping-Constructs.html)
- [GNU Bash manual: Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
