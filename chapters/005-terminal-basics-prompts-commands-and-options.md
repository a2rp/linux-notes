# Chapter 005: Terminal Basics — Prompts, Commands, and Options

## Goals

This chapter teaches how to read a shell prompt, understand command names, options, arguments, exit status, and quoting, and use commands safely. Commands shown here are read-only unless clearly stated.

## 1. The command line

A shell reads a line of text, separates it into words according to shell rules, and interprets the first word as a command or shell feature. A common pattern is:

~~~text
command [options] [arguments]
~~~

For example:

~~~bash
uname -r
~~~

uname is the command and -r is an option. The option asks it to show the running kernel release.

A command can have multiple options and arguments:

~~~bash
ls -l /etc
~~~

Here ls lists directory entries, -l requests a long listing format, and /etc is the argument naming a directory. We study ls and paths in later chapters.

Square brackets in documentation usually mean “optional”; do not type the brackets unless they are shown as literal syntax.

## 2. Prompts and submitted commands

The prompt indicates that the shell is ready for input. It may show username, host, directory, and a symbol. Its appearance is configurable. After you type a command and press Enter, the prompt normally returns when the command finishes.

A program can keep running and delay the next prompt. Some programs ask questions or wait for keyboard input. Read the screen before typing more commands.

## 3. Options: short and long forms

Many programs support short options beginning with one dash and long options beginning with two dashes:

~~~bash
ls -l
ls --all
~~~

The meanings are specific to each program. Some commands allow short options to be combined, such as ls -la, while others do not. A long option may require a value, such as a hypothetical --color=always. Read the command's help or manual page instead of guessing.

Some options take a value separated by a space, and others use an equals sign. Follow the program's documentation.

## 4. Arguments and paths

Arguments tell a program what to inspect or change. For example, a filename may be an argument to a text viewer. Arguments are positional: changing their order may change the result.

When a path contains spaces, quote it:

~~~bash
ls "Project Notes"
~~~

Without quotes, the shell may treat Project and Notes as separate words. Quoting rules are explained further in Chapter 013.

## 5. Exit status

After a command finishes, it returns a numeric exit status. By convention, zero usually means success and a nonzero value indicates an error or another condition. The shell variable $? contains the status of the most recently completed command in Bash and many POSIX-style shells.

Example:

~~~bash
true
echo $?
~~~

This should print 0. Another harmless check:

~~~bash
false
echo $?
~~~

This should print a nonzero status, commonly 1. The exact nonzero value can depend on the program and condition.

Capture the status immediately. Running another command changes the value of $?.

## 6. Help before guessing

Many commands support --help:

~~~bash
ls --help
~~~

The manual page is another useful reference:

~~~bash
man ls
~~~

Some commands are shell built-ins and may use help rather than a separate manual entry:

~~~bash
help cd
type cd
~~~

Manual pages can be long. Search within them using the pager's search key, commonly / followed by a word, and press q to quit. Chapter 006 covers help systems in more detail.

## 7. Command completion and correction

Use Tab completion for command or path names. Use the arrow keys to edit history. Before pressing Enter, check for:

- The command name.
- Option spelling and capitalization.
- The target path.
- Whether the command changes or deletes data.
- Whether administrator privileges are involved.

A command copied from an online post may contain assumptions about the distribution, shell, or current directory. Read every part before running it.

## 8. Safe command habits

1. Start with commands that display information.
2. Use a test directory and disposable files while learning.
3. Avoid administrator privileges unless required and understood.
4. Read the manual page for unfamiliar options.
5. Do not paste commands that download and immediately execute code unless you have verified the source and understand the risks.
6. Keep backups of files that matter.
7. If a command includes recursive deletion, disk formatting, permission changes, or a pipe into a shell, stop and inspect it.

This course highlights risky examples, but a warning is not a substitute for checking a command's exact effect.

## 9. Exercises

1. In ls -l /etc, identify the command, option, and argument.
2. What does a zero exit status conventionally mean?
3. Which variable in Bash holds the most recent command's exit status?
4. Why is ls "Project Notes" quoted?
5. What should you do before using an unfamiliar destructive command?
6. Which command can display help for the cd shell builtin?
7. What does a prompt tell you?

### Answers

1. Command: ls; option: -l; argument: /etc.
2. Usually that the command completed successfully.
3. $? (dollar sign followed by question mark).
4. The quotes make the path with a space one argument.
5. Read its documentation, verify its target and effects, and try a safe disposable example or backup first.
6. help cd.
7. It indicates that the shell is ready for input, though the exact prompt text is configurable.

## 10. Hands-on challenge

Run a harmless command, inspect its exit status, view help for a command, and inspect a quoted path if one exists in your home directory.

### Example solution

~~~bash
true
echo $?
ls --help
ls "$HOME"
~~~

The first status should be 0. The help output may be long; use the terminal scrollback or a pager if needed. The home directory listing varies by account.

## Key takeaways

- A shell parses a command line into a command, options, and arguments.
- Options and argument order are defined by each program.
- Quoting keeps paths with spaces together.
- Exit status is a quick indication of the last command's result.
- Documentation and careful inspection are safer than guessing.

## Further reading

- [GNU Bash: Definitions](https://www.gnu.org/software/bash/manual/html_node/Definitions.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
