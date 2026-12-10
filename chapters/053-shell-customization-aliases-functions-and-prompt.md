# Chapter 053: Shell Customization — Aliases, Functions, and Prompt

## Goals

Learn temporary aliases and functions, understand prompt customization, and edit shell startup files cautiously so you can recover from mistakes.

## 1. Temporary aliases

An alias gives a short name to a command in many interactive shells:

~~~bash
alias ll='ls -alF'
ll
~~~

This alias lasts only in the current shell unless saved in a startup file. Aliases are mainly intended for interactive use; scripts should use explicit commands or functions because aliases may not be enabled in noninteractive shells.

Inspect aliases with alias. Remove one with unalias NAME.

Do not alias safety options away or hide important command behavior from yourself.

## 2. Functions

Functions can take arguments and work in scripts:

~~~bash
mkcd() {
    mkdir -p "$1" && cd "$1"
}
~~~

This is a Bash function and should be used only with a carefully chosen directory name. A function can be clearer than a complex alias. Validate arguments in reusable functions.

## 3. Prompt basics

Bash uses the PS1 variable for the interactive prompt. A prompt can show username, host, directory, exit status, or Git branch. Avoid including secrets or excessive dynamic commands that make every prompt slow.

Inspect the current setting:

~~~bash
printf '%s\n' "$PS1"
~~~

Prompt escape sequences differ between shells. Do not copy a zsh prompt into Bash or vice versa without understanding the syntax.

## 4. Startup files

Bash commonly reads ~/.bashrc for interactive shells and may read ~/.profile or ~/.bash_profile for login configuration. Exact behavior depends on how the shell is launched and distribution defaults.

Before editing:

1. Identify the shell.
2. Read its startup-file documentation.
3. Back up the file.
4. Add one simple line.
5. Start a new terminal to test.
6. Keep a second working shell available to undo mistakes.

A syntax error can affect every new shell. Never source a file you have not reviewed; sourcing executes its contents in the current shell.

## 5. Exercises

1. What is an alias useful for?
2. Do aliases normally persist after closing the terminal?
3. Why are functions often better inside scripts?
4. What does Bash PS1 control?
5. Why keep an existing shell open when testing startup changes?
6. What happens when you source a shell file?
7. Why should prompt customization avoid secrets?

### Answers

1. A short interactive name for a command or common command line.
2. No, unless configured persistently in a startup file or another mechanism.
3. Scripts may not expand interactive aliases; functions are explicit reusable code.
4. The interactive prompt.
5. It provides a way to undo a broken startup configuration.
6. Its commands execute in the current shell process.
7. The prompt may be visible in screenshots, logs, or terminal recordings.

## 6. Hands-on challenge

Create a temporary alias and a simple function in the current shell. Use them, then remove the alias and exit. Do not modify startup files.

### Example solution

~~~bash
alias ll='ls -alF'
ll
greet() { printf 'Hello, %s\n' "$1"; }
greet learner
unalias ll
~~~

The alias and function disappear when the shell closes. This avoids persistent configuration changes.

## Key takeaways

- Aliases are convenient for interactive commands.
- Functions are clearer for reusable logic and scripts.
- Prompt settings are shell-specific.
- Startup files execute shell code and can break new sessions.
- Test temporary customizations before saving them permanently.

## Further reading

- [GNU Bash manual: Aliases](https://www.gnu.org/software/bash/manual/html_node/Aliases.html)
- [GNU Bash manual: Shell Functions](https://www.gnu.org/software/bash/manual/html_node/Shell-Functions.html)
- [GNU Bash manual: Controlling the Prompt](https://www.gnu.org/software/bash/manual/html_node/Controlling-the-Prompt.html)
- [GNU Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
