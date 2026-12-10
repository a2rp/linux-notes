# Chapter 061: Glossary, Review Exercises, Answers, and Admin Checklist

## How to use this review

Try the questions before reading the answer key. Use the linked chapters to revisit unfamiliar topics. Commands shown are examples; confirm syntax and behavior on your distribution.

## Glossary

- **Absolute path:** path beginning at /.
- **Archive:** container that groups files and directory structure.
- **Bash:** a common command shell.
- **Block device:** storage device that reads and writes blocks of data.
- **Bootloader:** software that loads a kernel and starts the operating system.
- **cgroup:** Linux mechanism for grouping processes and accounting for or limiting resources.
- **Command:** program or shell operation invoked from a command line.
- **Container:** isolated application environment that usually shares the host kernel.
- **Distribution:** packaged operating system built around the Linux kernel and system tools.
- **Environment variable:** named value passed from a shell to child processes.
- **Filesystem:** structure for organizing files and metadata.
- **Glob:** shell filename pattern such as *.txt.
- **Group:** collection of user identities used for access control.
- **Kernel:** core component that manages hardware and system resources.
- **Mount point:** directory where a filesystem is attached to the directory tree.
- **Package manager:** tool for installing, updating, and removing software packages.
- **PID:** numeric process identifier.
- **Pipe:** connection from one process's standard output to another's standard input.
- **Process:** running instance of a program.
- **Repository:** package source or, in Git, a project and its history.
- **Relative path:** path interpreted from the current working directory.
- **Root directory:** top of the filesystem tree, written /.
- **Root user:** privileged account commonly named root.
- **Shell:** command interpreter that reads and runs commands.
- **Standard error:** conventional stream for diagnostic output.
- **Standard input:** conventional stream for input data.
- **Standard output:** conventional stream for normal command output.
- **Systemd:** init system and service manager used by many distributions.
- **Umask:** setting that masks permissions on newly created files and directories.
- **Virtual machine:** software-defined computer that runs a guest operating system.
- **Working directory:** current location used to interpret relative paths.

## Review exercises

1. Explain the difference between Linux kernel and distribution.
2. How do absolute and relative paths differ?
3. What is the difference between > and >>?
4. Why quote shell variable expansions?
5. Which command searches the manual-page database by keyword?
6. How do owner, group, and other permissions work?
7. What is the difference between a process and a program?
8. What is the difference between a service start and enable operation?
9. Why can a checksum not prove publisher identity by itself?
10. What are the risks of a broad recursive deletion?
11. What does DNS do?
12. What should you verify before accepting a changed SSH host key?
13. What is the difference between a VM and a typical Linux container?
14. Why can a filesystem have free bytes but no free inodes?
15. What should be tested before relying on a backup?
16. Why should you inspect a wildcard match before using it with rm?
17. What does grep status 1 commonly mean?
18. Why should a production network change have a rollback plan?
19. What is least privilege?
20. Why should logs be redacted before being posted publicly?

## Answer key

1. The kernel manages hardware and resources; a distribution packages it with tools, libraries, software, defaults, and update mechanisms.
2. An absolute path starts at /; a relative path starts at the current directory.
3. > replaces output; >> appends.
4. To keep spaces together and prevent unintended word splitting and glob expansion.
5. man -k keyword or apropos keyword.
6. Access is evaluated for the owning user, owning group, and everyone else, with additional controls potentially applying.
7. A program is stored instructions; a process is a running instance.
8. start runs now; enable configures startup at boot.
9. It only compares bytes with an expected value; authenticity requires trust in the publisher or signing key.
10. It can remove many unintended files and be difficult or impossible to reverse.
11. DNS resolves names into resource records such as IP addresses.
12. Verify the fingerprint through an independent trusted channel.
13. A VM has a guest OS and its own kernel; a typical Linux container shares the host kernel and uses kernel isolation features.
14. A huge number of small files can exhaust inode capacity.
15. The restore procedure and recovered data.
16. The pattern may match more files or directories than expected.
17. No match was found, although larger status values commonly indicate an error.
18. A bad change can disconnect access; rollback restores known-good connectivity.
19. Grant only the authority needed for a task.
20. Logs can contain usernames, addresses, paths, customer information, and secrets.

## Command review

Read-only identity and location checks:

~~~bash
whoami
id
pwd
uname -r
cat /etc/os-release
~~~

File inspection and search:

~~~bash
ls -lah
file sample.txt
find "$HOME" -type f -name '*.md'
grep -n 'word' sample.txt
~~~

System observation:

~~~bash
uptime
free -h
df -h
df -i
ip -br address
ss -tuln
~~~

Use only commands appropriate to the system. Some utilities or options vary. Reading output can still reveal private information.

## Final administrator checklist

### Before a change

- Confirm the system, account, and authorization.
- Read distribution and service documentation.
- Understand exact targets, scope, and expected effect.
- Check backups, recovery access, and maintenance window.
- Record current state and relevant logs.
- Ensure secrets are protected.
- Plan rollback.

### During the change

- Use least privilege.
- Make one controlled change at a time.
- Monitor output and preserve useful errors.
- Stop if the result differs from expectation.
- Avoid broad recursive operations and unreviewed scripts.

### After the change

- Verify the requested behavior.
- Check service status, logs, network, and capacity as relevant.
- Confirm monitoring and backups remain healthy.
- Document what changed and how to reverse it.
- Remove temporary credentials and test data according to policy.

## Final practical challenge

Create a one-page runbook for a Linux service you control. Include system identity, owner, service purpose, status and log commands, network exposure, backup location, restore procedure, update method, and rollback. Keep all credentials out of the document.

### Sample answer outline

- Host: disposable Linux VM with distribution and release recorded.
- Owner: named maintainer or team.
- Purpose: static web page for a lab.
- Status: systemctl status SERVICE on a systemd host.
- Logs: journalctl -u SERVICE with sensitive output redacted.
- Exposure: documented private interface and allowed lab clients.
- Backup: separate storage with timestamped archives and checksums.
- Restore: tested into a separate directory.
- Updates: distribution-supported package manager and maintenance window.
- Rollback: restore previous configuration or VM snapshot, then verify service health.

## Continuing beyond this course

Linux tools, distributions, and security guidance change. For unfamiliar work:

1. Identify the exact distribution, version, and environment.
2. Read local manual pages and official documentation.
3. Test commands in a disposable environment.
4. Preserve backups and recovery access.
5. Review changes and learn from their results.

## Further reading

- [Linux Kernel documentation](https://docs.kernel.org/)
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [Debian documentation](https://www.debian.org/doc/)
- [Fedora documentation](https://docs.fedoraproject.org/)
