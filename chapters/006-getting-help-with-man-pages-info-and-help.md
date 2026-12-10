# Chapter 006: Getting Help with man, info, and help

## Goals

Learn how to find reliable command documentation, interpret common manual-page sections, search help efficiently, and check which documentation system exists on your machine.

## 1. Why documentation matters

Linux distributions include thousands of commands and options. Nobody memorizes them all. Skilled users look up details before relying on a command, especially before changing files, users, services, disks, or network settings.

Prefer documentation that matches the installed command and distribution. A tutorial written for a different release may use an option that is unavailable or behaves differently.

## 2. The man command

Manual pages are commonly opened with man:

~~~bash
man ls
~~~

The output opens in a pager. Common pager keys include:

- Space: next page.
- b: previous page in many pagers.
- /word: search forward for word.
- n: next search match.
- q: quit.

Keys can vary with the pager configuration. The bottom of the screen may show hints.

A manual page commonly contains:

- NAME: command name and short purpose.
- SYNOPSIS: command syntax.
- DESCRIPTION: behavior.
- OPTIONS: supported flags.
- EXAMPLES: if provided.
- SEE ALSO: related pages.

Read the DESCRIPTION and OPTIONS, and check how arguments are interpreted. An option name alone does not explain every side effect.

## 3. Manual sections

Manual pages are grouped by section. Common section numbers include:

1. User commands.
2. System calls.
3. Library functions.
5. File formats and configuration files.
8. System administration commands.

The same word can appear in different sections. For example, a command and a configuration file may share a name. Specify the section when needed:

~~~bash
man 5 passwd
~~~

This asks for the section 5 page about the passwd file format, if installed. A normal man passwd may open a different page depending on the system.

To search installed manual-page names:

~~~bash
man -k passwd
~~~

This uses the manual database if it has been built. Some distributions use apropos as a separate command:

~~~bash
apropos passwd
~~~

## 4. The help option

Many executable programs provide concise help:

~~~bash
grep --help
~~~

This is often quicker than a full manual when you need to confirm option syntax. Some programs use -h or another form, and a few commands interpret --help differently. Check the manual when uncertain.

## 5. Bash built-in help

Shell built-ins are handled by Bash itself, not by an external executable. Use help for Bash built-ins:

~~~bash
help cd
help read
type cd
~~~

type identifies whether a command is a shell builtin, alias, function, or external program according to the shell.

The Bash manual is also available online and may be installed locally in Info format.

## 6. Info documentation

Some GNU projects provide structured Info manuals:

~~~bash
info coreutils
~~~

Inside the Info reader, common keys include ? for help, n for next node, p for previous node, and q to quit. Key behavior can depend on the reader.

You can also browse the GNU manuals on the official GNU website. A local Info manual may not be installed even if the program itself is installed.

## 7. Finding the right page

A practical sequence:

1. Identify the command: type command-name.
2. Ask for concise help: command-name --help, if supported.
3. Read the manual: man command-name.
4. Search by topic: man -k keyword or apropos keyword.
5. If the page describes a file format, try the relevant section such as man 5 name.
6. Check the distribution's official documentation for configuration or version-specific behavior.

Do not use an internet search result as the only authority for a command that can alter a system. Check the command's local documentation and official project documentation.

## 8. Errors and missing documentation

- **No manual entry:** The manual pages may not be installed, or the package may not provide one. Try --help and official project documentation.
- **Nothing appropriate found by man -k:** The manual database may be missing or stale. Try an exact man page or official docs.
- **Wrong page opened:** Specify its section, for example man 5 fstab.
- **Pager will not exit:** Press q. If a program is running rather than a pager, Ctrl+C requests interruption.
- **Output is hard to navigate:** Pipe help into a pager only when appropriate, such as command --help | less. Use q to exit less.
- **Online docs differ:** Confirm the software version and distribution release.

## 9. Exercises

1. How do you open the manual page for ls?
2. What does the NAME section usually contain?
3. Which manual section commonly documents file formats?
4. How do you ask Bash for help on its cd builtin?
5. What key normally quits the man pager?
6. What is the purpose of man -k?
7. What should you do if the online documentation is for a different program version?

### Answers

1. man ls.
2. The command name and a short description.
3. Section 5.
4. help cd.
5. q.
6. It searches the installed manual-page descriptions by keyword.
7. Check the installed version and find documentation that matches it, preferably from the official project or distribution.

## 10. Hands-on challenge

Look up documentation for one read-only command you have used. Record its purpose, one option, and one related command or page. Then find documentation for a configuration file using section 5.

### Example solution

Run man pwd, search the page for NAME or DESCRIPTION, and note the behavior described. Then try man 5 os-release if a page is installed. If it is unavailable, read the official distribution documentation. Quit each pager with q.

## Key takeaways

- Help pages are a normal part of command-line work.
- Use --help for a quick summary and man or info for detailed references.
- Manual section numbers distinguish command pages from file-format pages.
- Shell built-ins may require Bash help rather than a standalone man page.
- Confirm documentation matches the installed version.

## Further reading

- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Ubuntu documentation](https://help.ubuntu.com/)
