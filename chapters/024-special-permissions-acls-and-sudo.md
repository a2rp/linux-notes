# Chapter 024: Special Permissions, ACLs, and sudo

## Goals

Recognize special permission bits, inspect access-control lists (ACLs), understand sudo's purpose, and know when to stop and consult an administrator.

## 1. Special permission bits

Linux has permission bits beyond ordinary read, write, and execute:

- setuid: for certain executable files, the process may run with the file owner's effective identity.
- setgid: behavior depends on whether it is an executable file or directory; on directories, new entries commonly inherit the directory's group.
- sticky bit: on a shared writable directory, users are generally restricted from removing or renaming entries they do not own, subject to privilege and filesystem rules.

These bits affect security and should not be changed casually. View them in a long listing; their characters appear in execute positions or alongside them.

Examples of familiar system directories may use a sticky bit, but do not copy special modes to arbitrary files. Understand the intended behavior first.

## 2. ACLs

An ACL can grant or restrict access for named users or groups beyond the traditional owner/group/other mode bits.

Inspect ACLs with getfacl if installed:

~~~bash
getfacl filename
~~~

Set an ACL with setfacl only when you understand the desired access and have permission. ACL mask entries can limit effective permissions. A trailing plus sign in ls -l often indicates an extended ACL, but consult local documentation.

To experiment, use a disposable file and first inspect current ACLs. Do not alter system or shared project permissions as a learning exercise.

## 3. sudo

sudo runs a command with elevated privileges if policy authorizes the current user. It may ask for the user's password, record an audit log, and apply a configured environment policy. Details are system-specific.

Before using sudo:

1. Read the full command and all arguments.
2. Confirm the target path and expected effect.
3. Prefer a narrow command to a root shell.
4. Use official instructions and understand how to undo the change.
5. Never paste a command involving sudo from an untrusted source.

sudo does not make a command correct or safe. It only grants authority.

## 4. Root shells and environment

A root shell can make subsequent commands powerful, including commands typed accidentally. Avoid staying logged in as root for routine work. If administrator access is required, elevate the smallest possible operation and verify the result.

Never use sudo to bypass an unexplained permission error. First inspect ownership, mode bits, ACLs, mount options, and the documentation for the task.

## 5. Inspect before changing

For a file or directory, gather information:

~~~bash
ls -ld path
getfacl path
id
~~~

If getfacl is unavailable, the system may not have ACL tools installed or the filesystem may not support ACLs. Do not install packages or change a mount to complete this introductory exercise.

## 6. Exercises

1. What does setgid commonly do on a directory?
2. What problem does the sticky bit help address in a shared writable directory?
3. What does a POSIX ACL provide beyond basic owner/group/other permissions?
4. Does sudo make a dangerous command safe?
5. Why prefer a narrow sudo command instead of remaining in a root shell?
6. What might a plus sign at the end of a mode listing indicate?
7. What should you inspect before trying to bypass “permission denied”?

### Answers

1. It commonly causes new entries to inherit the directory's group.
2. It restricts users from deleting or renaming other users' entries in that directory, subject to system rules.
3. It can grant or restrict access for named users or groups.
4. No. It grants authority; the command can still be wrong or destructive.
5. It limits the period and scope in which mistakes have elevated privileges.
6. An extended ACL may be present.
7. Path, ownership, mode bits, ACLs, mount behavior, and the intended operation.

## 7. Hands-on challenge

Inspect the permissions, current identity, and ACL (if available) of a practice file. Do not alter special bits, ACLs, or system files.

### Example solution

~~~bash
cd "$HOME/linux-file-practice"
touch acl-practice.txt
id
ls -l acl-practice.txt
getfacl acl-practice.txt
~~~

If getfacl is missing, record that and consult your distribution's documentation. Do not use sudo for this exercise.

## Key takeaways

- Special bits modify execution or directory behavior and have security consequences.
- ACLs provide additional named-user and group rules.
- sudo grants privileges but does not validate a command.
- Inspect access controls before changing them.
- Keep administrative sessions narrow and brief.

## Further reading

- [Linux man-pages: capabilities(7)](https://man7.org/linux/man-pages/man7/capabilities.7.html)
- [Linux man-pages: sudo(8)](https://man7.org/linux/man-pages/man8/sudo.8.html)
- [getfacl manual](https://man7.org/linux/man-pages/man1/getfacl.1.html)
- [sudo documentation](https://www.sudo.ws/docs/)
