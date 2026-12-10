# Chapter 015: Bash Variables, Input, and Output

## Goals

Use Bash variables, print formatted output, read simple input, understand standard input and output, and avoid unsafe handling of user-provided text.

## 1. Assign and expand variables

In Bash, assignment has no spaces around the equals sign:

~~~bash
name='Mina'
count=3
~~~

Use a dollar sign to expand a variable:

~~~bash
printf 'Hello, %s!\n' "$name"
printf 'Count: %s\n' "$count"
~~~

Quote expansions to keep spaces together and prevent accidental word splitting or wildcard expansion. Braces can mark the boundary of a variable name when adjoining text; consult the Bash manual for parameter expansion syntax.

## 2. Print with printf

printf formats output predictably:

~~~bash
printf 'Name: %s\nAge: %d\n' "$name" 20
~~~

Common format placeholders include %s for text, %d for an integer, and \n for a new line. Use printf rather than relying on shell-specific echo behavior for scripts.

Keep the format string fixed and trusted. Do not treat untrusted input as a printf format string.

## 3. Read a line of input

Bash read stores user input in a variable:

~~~bash
read -r name
printf 'Hello, %s\n' "$name"
~~~

The -r option prevents backslash interpretation. In an interactive script, give the user a prompt:

~~~bash
printf 'Enter your name: '
read -r name
printf 'Hello, %s\n' "$name"
~~~

Input is text. Validate it before using it in paths, arithmetic, commands, or security-sensitive decisions.

## 4. Command substitution

Capture command output with $(...):

~~~bash
today=$(date +%F)
printf 'Today is %s\n' "$today"
~~~

Command substitution removes trailing newline characters from output. It is useful for values, but do not use it to capture huge output unnecessarily. Older backtick syntax exists but is harder to nest and read; prefer $(...).

## 5. Positional parameters and special variables

Inside a script, $1 is the first argument, $2 the second, and $@ represents all arguments. Use "$@" to preserve each argument as a separate item:

~~~bash
printf 'Argument: %s\n' "$@"
~~~

Other useful Bash variables include:

- $# — number of positional arguments.
- $? — status of the most recently finished command.
- $$ — process ID of the current shell.
- $HOME — home directory.
- $PATH — command search path.

Meanings depend on context, so consult Bash documentation when in doubt.

## 6. Standard input, output, and error

Programs commonly use three streams:

- Standard input (stdin): data read by a program, commonly file descriptor 0.
- Standard output (stdout): normal output, file descriptor 1.
- Standard error (stderr): diagnostic output, file descriptor 2.

Redirect output to a file:

~~~bash
printf '%s\n' 'hello' > greeting.txt
~~~

Append instead of replacing:

~~~bash
printf '%s\n' 'again' >> greeting.txt
~~~

Redirect standard error to a separate file:

~~~bash
some-command 2> errors.txt
~~~

Only use that last form with a command you intend to run and understand. Redirection can replace existing files.

## 7. Avoid unsafe input use

Do not construct commands by concatenating raw input into a string and evaluating it. In Bash, eval executes text as shell code and can turn data into commands. Avoid eval for ordinary scripts.

If a user types a filename, quote it when passing it to a command:

~~~bash
printf '%s\n' "$filename"
~~~

Validate whether it is an allowed path before any destructive action. Quoting prevents many parsing mistakes but is not a complete security policy.

## 8. A small safe script

Create greeting.sh in the practice directory:

~~~bash
#!/usr/bin/env bash
set -u

printf 'What is your name? '
read -r name
printf 'Hello, %s!\n' "$name"
~~~

Run it with Bash:

~~~bash
bash greeting.sh
~~~

The example reads and prints text only. The shebang identifies an interpreter when a script is run directly. For now, invoking bash filename.sh is enough.

## 9. Exercises

1. How do you assign “hello there” to a Bash variable named message?
2. Why should variable expansions commonly be quoted?
3. What does read -r do?
4. What is the difference between > and >>?
5. Which stream is used for error messages by convention?
6. What does "$@" represent inside a Bash script?
7. Why should ordinary scripts avoid eval?

### Answers

1. message='hello there'.
2. Quoting prevents word splitting and wildcard expansion and preserves spaces as one argument.
3. It reads a line while treating backslashes literally.
4. > replaces a destination file; >> appends to it.
5. Standard error, file descriptor 2.
6. All positional arguments, preserving each argument separately.
7. eval interprets text as shell syntax and can execute untrusted input.

## 10. Hands-on challenge

Write a Bash script that asks for a favorite color, stores it, and prints a sentence with printf. Test it with a value containing a space. It must not run commands based on the input.

### Example solution

~~~bash
#!/usr/bin/env bash
set -u
printf 'Favorite color? '
read -r color
printf 'You chose: %s\n' "$color"
~~~

Run it using bash favorite-color.sh and enter “deep blue”. The quoted expansion should preserve the space.

## Key takeaways

- Bash variables are assigned without spaces around =.
- Quote variable expansions and use printf for reliable output.
- read -r safely reads a line without interpreting backslashes.
- Keep user input as data; do not pass it through eval.
- Redirection can overwrite files, so inspect destinations first.

## Further reading

- [GNU Bash manual: Shell Parameters](https://www.gnu.org/software/bash/manual/html_node/Shell-Parameters.html)
- [GNU Bash manual: Bash Builtin Commands](https://www.gnu.org/software/bash/manual/html_node/Bash-Builtins.html)
- [GNU Bash manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
