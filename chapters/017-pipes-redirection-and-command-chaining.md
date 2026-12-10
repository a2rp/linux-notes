# Chapter 017: Pipes, Redirection, and Command Chaining

## Goals

Connect commands with pipes, redirect standard output and errors, understand common chaining operators, and protect files from accidental truncation.

## 1. Standard streams

Programs commonly read from standard input and write normal output to standard output. Diagnostic messages usually go to standard error. The shell can redirect these streams.

Write output to a file:

~~~bash
printf '%s\n' 'hello' > hello.txt
~~~

This replaces the destination contents. Append instead:

~~~bash
printf '%s\n' 'another line' >> hello.txt
~~~

Use > only when replacement is intended. The shell opens the destination before running the command, so even a failing command can leave a file truncated.

## 2. Redirect input and errors

Read a file as standard input:

~~~bash
sort < names.txt
~~~

Send error output to a file:

~~~bash
some-command 2> errors.txt
~~~

Send normal output and errors to the same destination in Bash:

~~~bash
some-command > output.txt 2>&1
~~~

Order matters: the shell processes redirections from left to right. The form &> output.txt is also supported by Bash, but not by every shell.

## 3. Pipes

A pipe | connects the standard output of the command on the left to standard input of the command on the right:

~~~bash
printf '%s\n' pear apple plum | sort
~~~

sort receives the three lines and prints them in order. More examples:

~~~bash
printf '%s\n' alpha beta alpha | sort | uniq
~~~

A pipeline can connect many small tools. By default, a pipeline's exit status in Bash is usually the status of its last command; set -o pipefail changes this behavior so a failure earlier in the pipeline can be detected. Script error handling is covered in Chapter 037.

A pipe does not automatically pass standard error to the next command.

## 4. Command chaining

- A ; runs the next command after the previous one finishes, regardless of its status.
- && runs the next command only if the previous command succeeds.
- || runs the next command only if the previous command fails.

Examples:

~~~bash
mkdir -p demo && cd demo
~~~

The second command runs only if directory creation succeeds.

~~~bash
cd missing-directory || printf '%s\n' 'Could not enter directory'
~~~

The message appears if cd fails.

Read a chained command carefully. A later command may have side effects, and chaining does not make an unsafe operation safe.

## 5. Here documents

A here document feeds several lines to a command's standard input:

~~~bash
cat <<'EOF'
This is sample text.
It is supplied as input.
EOF
~~~

The quoted delimiter prevents variable and command expansion inside the body in Bash. Here documents are useful in scripts, but avoid placing secrets in scripts or shell history.

## 6. Avoid accidental truncation

This command is dangerous if output.txt contains data:

~~~bash
some-command > output.txt
~~~

It replaces the file before command execution. Safer habits include writing to a clearly named temporary file, checking the output, and then replacing the original only when the result is correct. Use backups when data matters.

Do not use cat file > file; the shell truncates the destination before cat reads it.

## 7. Exercises

1. What does | connect?
2. What is the difference between > and >>?
3. What does && do?
4. What does || do?
5. Which stream is descriptor 2?
6. In Bash, how can you send stdout and stderr to the same file?
7. Why is cat file > file unsafe?

### Answers

1. It connects the left command's standard output to the right command's standard input.
2. > replaces the destination; >> appends.
3. It runs the next command only if the previous command succeeds.
4. It runs the next command only if the previous command fails.
5. Standard error.
6. some-command > output.txt 2>&1, with redirection order as shown.
7. The shell truncates the destination before cat reads the source, so the content can be lost.

## 8. Hands-on challenge

Create a three-line text file, sort it through a pipeline, save sorted output in a new file, and compare the original and result. Keep the original untouched.

### Example solution

~~~bash
printf '%s\n' pear apple plum > fruit.txt
sort < fruit.txt > fruit-sorted.txt
cat fruit-sorted.txt
cmp fruit.txt fruit-sorted.txt
~~~

cmp will report a difference because the lines are reordered. This is expected. Inspect both files with cat.

## Key takeaways

- Redirection connects input and output streams to files.
- > truncates; >> appends.
- Pipes connect one command's stdout to another command's stdin.
- && and || conditionally run the next command.
- Redirection order matters, and pipelines can hide earlier failures unless configured otherwise.

## Further reading

- [GNU Bash manual: Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)
- [GNU Bash manual: Pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)
- [GNU Bash manual: Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
