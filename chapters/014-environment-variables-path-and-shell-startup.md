# Chapter 014: Environment Variables, PATH, and Shell Startup

## Goals

Learn what environment variables are, inspect common variables, understand how PATH helps locate commands, set temporary values safely, and recognize that shell startup files vary across shells and distributions.

## 1. Variables and the environment

A shell variable is a named value available to the current shell. An environment variable is exported so that child processes inherit it.

Inspect common values:

~~~bash
printf '%s\n' "$HOME"
printf '%s\n' "$SHELL"
printf '%s\n' "$PATH"
~~~

HOME commonly names your home directory. SHELL often names your configured login shell. PATH is a colon-separated list of directories the shell searches for executable commands. Values can differ by user, shell, and distribution.

## 2. Shell variables versus exported variables

In Bash, assign a variable without spaces around the equals sign:

~~~bash
greeting='Hello Linux'
printf '%s\n' "$greeting"
~~~

To pass a variable to child processes, export it:

~~~bash
export greeting
bash -c 'printf "%s\n" "$greeting"'
~~~

A variable assignment like greeting='Hello Linux' applies to the current shell but is not automatically exported. Exporting it makes it part of the environment inherited by child processes.

A one-command environment assignment can be written as:

~~~bash
MODE=demo command-name
~~~

This sets MODE for that command's environment, subject to shell syntax.

## 3. PATH and command lookup

When you type a command without a slash, the shell searches directories listed in PATH from left to right. Inspect command location:

~~~bash
command -v ls
type ls
~~~

If you run an executable by an explicit path, for example ./program, normal PATH searching is bypassed for that name.

Do not add untrusted or writable directories to PATH before system directories. A malicious executable with a common command name could be run accidentally.

## 4. Temporarily changing PATH

You can add a trusted personal bin directory for the current shell session:

~~~bash
mkdir -p "$HOME/bin"
PATH="$HOME/bin:$PATH"
export PATH
~~~

This change affects only the current shell and its child processes. Verify the result:

~~~bash
printf '%s\n' "$PATH"
command -v some-command
~~~

Do not copy commands into $HOME/bin unless you trust and understand them. Avoid placing the current directory (.) at the front of PATH.

## 5. Setting variables for one command

A variable can be scoped to one command:

~~~bash
LANG=C date
~~~

This runs date with a temporary locale setting if supported. It does not permanently change the environment of the current shell.

The syntax VAR=value command is common in POSIX-style shells. For a persistent setting, shell-specific configuration is needed, but first identify the right startup file and make a backup.

## 6. Shell startup files

Shells may read different configuration files for login and interactive sessions. Bash commonly uses files such as ~/.bashrc and ~/.profile, while zsh uses files such as ~/.zshrc. Exact startup rules vary by shell, distribution, and terminal configuration.

Before editing a startup file:

1. Identify the current shell with ps or echo "$SHELL".
2. Read the shell's official startup documentation.
3. Back up the file.
4. Make one small change.
5. Open a new terminal to test it.
6. Keep a recovery path if a syntax error breaks startup.

A startup file runs shell code. Do not paste an unknown snippet into it.

## 7. Unsetting variables and secrets

Remove a variable from the current shell with unset:

~~~bash
unset greeting
~~~

Environment variables are convenient for configuration, but they are not automatically a secure secret store. They may be visible to child processes, diagnostics, crash reports, or other users depending on system permissions. Avoid placing long-lived credentials into shell startup files or command history. Use an approved secret manager or protected configuration mechanism for sensitive credentials.

## 8. Troubleshooting

- **Command not found:** inspect PATH and use command -v to see whether the executable is available.
- **Wrong program runs:** check type and command -v; an alias, function, or earlier PATH entry may take precedence.
- **Variable is empty in a child process:** export it, or use VAR=value command.
- **Startup change does not apply:** open a new session or source the correct file only after inspecting it.
- **Terminal startup errors:** review recent edits and restore the backup from a separate shell or recovery console.
- **Different shell than expected:** SHELL is usually the configured login shell, while the running process may differ; use ps to inspect.

## 9. Exercises

1. What is the purpose of PATH?
2. In Bash, how do you print the HOME variable?
3. What does export do?
4. Why is a current-directory entry at the front of PATH risky?
5. Does setting PATH in one terminal automatically make it permanent?
6. Name one common Bash startup file and one common zsh startup file.
7. Are environment variables a guaranteed secure place for passwords?

### Answers

1. It lists directories searched for commands typed without an explicit path.
2. printf '%s\n' "$HOME".
3. It marks a shell variable to be included in the environment passed to child processes.
4. A program in the current directory could shadow a trusted command and run unexpectedly.
5. No. It lasts for that shell session unless configured in a startup file or another persistent mechanism.
6. Bash commonly uses ~/.bashrc; zsh commonly uses ~/.zshrc.
7. No. Child processes and diagnostics may expose them; use an approved secret-handling mechanism.

## 10. Hands-on challenge

Create a variable named COURSE with a harmless value, print it in the current shell, export it, read it in a child Bash process if Bash is installed, then unset it. Do not store any secret.

### Example solution

~~~bash
COURSE='Linux basics'
printf '%s\n' "$COURSE"
export COURSE
bash -c 'printf "%s\n" "$COURSE"'
unset COURSE
printf '%s\n' "$COURSE"
~~~

The final output is blank because the variable was removed from the current shell. Shell behavior can vary; consult Bash documentation for exact assignment and export rules.

## Key takeaways

- Shell variables and exported environment variables have different scopes.
- PATH controls command lookup order.
- Do not put untrusted or writable locations ahead of trusted system directories.
- Startup files execute shell code and should be edited carefully.
- Environment variables are not a secret vault.

## Further reading

- [GNU Bash manual: Environment](https://www.gnu.org/software/bash/manual/html_node/Environment.html)
- [GNU Bash manual: Bash Startup Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
- [GNU Bash manual: Bourne Shell Variables](https://www.gnu.org/software/bash/manual/html_node/Bash-Variables.html)
