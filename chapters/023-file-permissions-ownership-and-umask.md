# Chapter 023: File Permissions, Ownership, and umask

## Goals

Read Linux permission listings, understand owner/group/other access, use symbolic and numeric mode notation, inspect ownership, and learn how umask influences newly created permissions.

## 1. Read a permission listing

Create a practice file, then inspect it:

~~~bash
cd "$HOME/linux-file-practice"
touch permission-demo.txt
ls -l permission-demo.txt
~~~

A typical result begins with something like -rw-r--r--. The first character identifies the object type; the next nine characters are permission bits grouped as:

~~~text
owner  group  others
 rwx    rwx    rwx
~~~

For regular files, r means read contents, w means write contents, and x means execute as a program. For directories, these bits have different meanings: read lists names, write creates/removes entries (subject to other controls), and execute/search allows traversing names in the directory.

## 2. Ownership

Every file has a user owner and a group owner. Inspect them with:

~~~bash
ls -l permission-demo.txt
stat permission-demo.txt
~~~

The command chown changes ownership and often requires administration. chgrp changes group ownership. Do not use either recursively on system directories without a specific plan; incorrect ownership can break services or expose data.

## 3. Symbolic permission changes

chmod changes mode bits. In a disposable practice file, make it readable only by the owner:

~~~bash
chmod 600 permission-demo.txt
ls -l permission-demo.txt
~~~

The numeric example is explained below. Symbolic notation expresses classes and operations. For example, chmod u+x script.sh adds execute permission for the owner. Inspect current permissions before and after. The exact class letters are u (user/owner), g (group), o (others), and a (all).

Never make sensitive files world-readable or scripts world-writable without a reason.

## 4. Numeric permissions

Each permission has a numeric value: read is 4, write is 2, execute is 1. Add values for each class:

- 7 = read + write + execute.
- 6 = read + write.
- 5 = read + execute.
- 4 = read only.
- 0 = no permissions.

Thus chmod 640 file means owner gets 6 (read/write), group gets 4 (read), and others get 0. Directories often need execute/search permission to access entries.

The familiar mode 755 gives owner read/write/execute and group/others read/execute. That may be appropriate for some public directories or executable files, but is not a universal default.

## 5. umask

umask controls which permission bits are removed from the default mode when a process creates files or directories. Inspect it:

~~~bash
umask
umask -S
~~~

A common umask is 022, but systems may use different defaults. The effective permissions also depend on the mode requested by the application. umask does not simply grant permissions; it masks them off.

Changing umask can affect files created by the current shell and its child processes. Do not alter a shared service account's umask without understanding the consequences.

## 6. Permissions are only one layer

Access can also depend on ACLs, filesystem mount options, capabilities, mandatory access control systems, and application-specific checks. A mode listing is useful but may not explain every access decision.

If a file is unexpectedly accessible, inspect ACLs and security policy rather than assuming chmod alone determines access.

## 7. Safe workflow

1. Inspect with ls -l and, if needed, stat.
2. Confirm the exact file and current owner.
3. Understand the desired access for owner, group, and others.
4. Change a practice file first.
5. Verify the result immediately.
6. Avoid recursive chmod/chown commands on broad paths.

## 8. Exercises

1. In -rw-r--r--, what can the owner do?
2. What does execute permission mean for a directory?
3. What numeric value represents read and write together?
4. What does mode 640 mean for owner, group, and others?
5. Does umask grant permissions?
6. Why is chmod -R risky?
7. Can mode bits explain every Linux access denial?

### Answers

1. Read and write the regular file; it is not executable.
2. It allows searching or traversing the directory to access named entries, subject to other permissions.
3. 6.
4. Owner read/write, group read, others no access.
5. No. It masks off permissions from the mode requested when a file or directory is created.
6. It changes permissions throughout a tree and may expose or break many files.
7. No. ACLs, mount options, security modules, and other controls can also apply.

## 9. Hands-on challenge

Create a disposable file, record its initial mode, set mode 600, and verify that only the owner has read/write access. Then restore or remove only that practice file.

### Example solution

~~~bash
cd "$HOME/linux-file-practice"
touch mode-test.txt
ls -l mode-test.txt
chmod 600 mode-test.txt
ls -l mode-test.txt
~~~

The result should show rw------- for a regular file. Remove it only after confirming pwd and the exact filename, or leave it in the practice directory.

## Key takeaways

- Permissions are grouped by owner, group, and others.
- Read/write/execute mean different things for files and directories.
- chmod changes mode bits; chown and chgrp change ownership.
- umask removes permissions from newly created objects.
- Inspect targets and avoid broad recursive permission changes.

## Further reading

- [Linux man-pages: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [Linux man-pages: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html)
- [GNU Coreutils: File permissions](https://www.gnu.org/software/coreutils/manual/html_node/File-permissions.html)
