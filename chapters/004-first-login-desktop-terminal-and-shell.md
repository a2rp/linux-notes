# Chapter 004: First Login, Desktop, Terminal, and Shell

## Goals

After this chapter, you can distinguish the Linux desktop, terminal emulator, shell, and command; open a terminal; recognize a prompt; run basic inspection commands; and safely end a terminal session.

## 1. Desktop, terminal, and shell

A graphical desktop shows windows, menus, icons, and applications. A **terminal emulator** is an application window that displays text and sends keyboard input to a command-line program. A **shell** reads commands and starts programs. Bash is a common shell, though zsh, fish, and others are also used.

These terms refer to different layers:

~~~text
You type
  ↓
Terminal emulator displays text
  ↓
Shell interprets your command
  ↓
Linux starts a program or performs a shell action
~~~

A terminal is not the operating system itself. It is a way to interact with the system. On a server, you may access a shell remotely without a graphical desktop.

## 2. Open a terminal

On a Linux desktop, search the application menu for Terminal, Console, or a similar name. Keyboard shortcuts vary by desktop and distribution. In WSL, open the installed distribution from the Start menu or Windows Terminal.

When a terminal opens, you may see a prompt resembling:

~~~text
learner@computer:~$
~~~

The parts often mean:

- learner: current account name.
- computer: host name.
- ~: current directory, usually the user's home directory.
- $: a normal-user prompt marker on many shells. Some systems use different symbols.

The prompt is configurable, so do not rely on its exact appearance. A root shell may display #, but prompt characters can be customized. Verify identity with commands rather than assuming from appearance.

## 3. Run your first commands

Type a command and press Enter. Start with commands that only display information:

~~~bash
whoami
pwd
date
uname -s
~~~

The shell waits for a command, runs it, prints output, then shows another prompt. If output spans several lines, that is normal.

You can run several commands by entering them on separate lines. Later, pipes and command chaining will let us connect commands. For now, keep them separate to understand each result.

## 4. Command history and editing

Most interactive shells keep a command history. Press the up-arrow key to recall a previous command; down-arrow moves forward through the history. Left and right arrows move the cursor within the current line. Home and End often move to the beginning and end of the line.

History may be saved to a file depending on shell settings. Avoid typing passwords, access tokens, or other secrets directly into commands: commands may be saved in history, process listings, or logs.

If you accidentally type a command but have not pressed Enter, use Ctrl+C to cancel the current input line. If a program is actively running, Ctrl+C often sends an interrupt request. It does not undo work already completed.

## 5. Tab completion

Press Tab to ask the shell to complete a filename or command when there is a unique match. Pressing Tab twice may show possible matches. Behavior varies by shell configuration.

For example, type the beginning of a command name and press Tab; or type part of a path after a command that accepts a path. Completion reduces spelling mistakes but does not prove a command is safe. Review the full command before pressing Enter.

## 6. Where commands come from

A command may be:

- A shell built-in, handled directly by the shell.
- An executable file found in directories listed in the PATH variable.
- A program invoked with an explicit path.

Use these read-only checks:

~~~bash
echo "$SHELL"
type cd
command -v uname
~~~

SHELL commonly records the user's configured login shell. type reports whether a name is a builtin, alias, or executable according to the shell. command -v locates a command in PATH if available.

The command cd is usually a shell built-in because changing directory must change the shell's own working directory. A separate child program cannot change its parent's directory.

## 7. Shells and login

A **login shell** starts as part of a login session and may read login configuration files. An **interactive shell** accepts commands from a user. A shell can be interactive without being a login shell. Configuration file names and startup behavior vary by shell and distribution.

Check the current shell process with:

~~~bash
ps -p "$$" -o comm=
~~~

This uses the shell's process ID variable and asks ps to display its command name. If the command or option differs on your system, consult its manual page.

Do not edit shell startup files yet. A syntax error in a startup file can make new terminals confusing to use. We study environment variables and shell customization later.

## 8. Exit and disconnect

To close an interactive shell, type:

~~~bash
exit
~~~

You can also press Ctrl+D at an empty prompt. In a terminal tab, closing the shell may close that tab. In a remote session, exiting usually ends the remote shell connection.

Before exiting a remote shell, save work and check whether long-running tasks need a more persistent session manager. Do not close the terminal if an important foreground program is still doing work unless you understand what will happen.

## 9. Common beginner errors

- **Command not found:** check spelling, capitalization, and whether the package is installed.
- **No output:** some successful commands are quiet. Try a command that prints a result, such as pwd.
- **Unexpected prompt:** prompt style is configurable. Run whoami and pwd to inspect your session.
- **Permission denied:** you may not own the file or have permission. Do not immediately add sudo; first inspect the task and permissions.
- **A command seems stuck:** it may be waiting for input or running. Ctrl+C requests interruption, but consider what the program is doing first.
- **Text appears in the terminal but does not run:** the command may not have been submitted. Press Enter only after reviewing it.

## 10. Exercises

1. Explain the difference between a terminal emulator and a shell.
2. Run whoami and pwd. What does each show?
3. What does Tab completion do? Why should you still inspect the completed command?
4. What key commonly recalls the previous command?
5. How can you cancel a command line before submitting it?
6. Why should you avoid typing a secret directly as a command argument?
7. What does exit do at an interactive shell prompt?

### Answers

1. The terminal emulator displays text and passes keyboard input; the shell interprets commands and starts programs.
2. whoami prints the current user name; pwd prints the current working directory.
3. It completes a command or path. Completion does not assess safety, so review the full command and its arguments.
4. The up-arrow key.
5. Ctrl+C usually cancels the current input line.
6. It may be stored in shell history or visible to other processes or logs.
7. It closes the current shell; in a remote terminal it commonly ends that session.

## 11. Hands-on challenge

Open a terminal, identify your user and current directory, inspect the current shell, use history to recall a safe command, and exit cleanly.

### Example solution

Run whoami, pwd, echo "$SHELL", and ps -p "$$" -o comm=. Press the up arrow to recall one of these harmless commands, review it, then press Enter. Type exit to close the shell. Output differs across systems and shells.

## Key takeaways

- The desktop, terminal emulator, shell, and commands are separate parts of the user experience.
- A prompt is a configurable display; verify important facts with commands.
- Use command history and Tab completion carefully.
- Avoid putting secrets on command lines.
- Ctrl+C requests interruption; it does not undo completed work.

## Further reading

- [Bash Reference Manual: What is a shell?](https://www.gnu.org/software/bash/manual/html_node/What-is-a-shell_003f.html)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
