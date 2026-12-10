# Chapter 022: Users, Groups, and Account Management

## Goals

Understand Linux user and group identities, inspect the current account, learn the purpose of account-management tools, and recognize why administrative changes require care.

## 1. Why users and groups exist

A user account gives processes an identity. The kernel uses user and group identifiers to decide which files and resources a process may access. A group lets administrators grant similar access to several accounts.

The root account has broad administrative authority. Daily work should use a regular account and elevate privileges only for a specific, understood task.

## 2. Inspect the current account

~~~bash
whoami
id
groups
~~~

whoami prints the effective user name. id shows user ID, primary group, and supplementary groups. groups lists group memberships. Output can vary by system and account configuration.

Account records are commonly stored in files such as /etc/passwd and /etc/group, but passwords are not stored as readable plaintext in /etc/passwd on modern systems. Do not try to edit these databases manually.

## 3. System and service accounts

Not every account is a person. Services may run under dedicated accounts with limited permissions. This reduces the damage a compromised service can cause. Some system accounts have no interactive login.

Do not remove an account just because its name looks unfamiliar. Identify which package or service owns it first.

## 4. Administrative commands

On Debian-family systems, useradd or adduser may create an account; on other distributions, tools and defaults vary. Common account-management tasks include adding users, assigning group membership, setting passwords, and locking or disabling accounts. These operations often require administrator privileges and may affect active sessions or services.

For learning, inspect documentation rather than modifying real accounts:

~~~bash
man useradd
man usermod
man passwd
~~~

Use the tools recommended by the distribution. Some distributions provide a friendly adduser interface; useradd is a lower-level utility. Never copy account commands into production without understanding each option.

## 5. Privilege and sudo

sudo runs an authorized command with elevated privileges according to system policy. Whether a user can use sudo depends on configuration and group membership. Use it only when necessary and review the complete command first.

A safer habit is to elevate one command rather than opening a permanent root shell. Avoid running graphical applications as root unless the distribution explicitly documents a safe method.

## 6. Permissions overview

Access decisions also depend on file permissions and ownership, covered in Chapter 023. A user may belong to a group but still lack access if the file's group or mode does not grant it.

Use ls -l to inspect ownership and permissions. Do not change system ownership recursively as a troubleshooting shortcut.

## 7. Exercises

1. What is the purpose of a group?
2. Which command displays your numeric user and group IDs?
3. Why should you avoid editing /etc/passwd manually?
4. Why do some services have their own user account?
5. What does sudo do?
6. Should you remove an unfamiliar service account immediately?
7. Why should daily work use a regular account?

### Answers

1. A group organizes accounts so access can be granted to members collectively.
2. id.
3. Account databases have strict formats and related files; manual mistakes can prevent logins or break services.
4. A dedicated low-privilege identity limits the impact if the service is compromised.
5. It runs an authorized command with elevated privileges according to policy.
6. No. Identify the service or package and consult distribution documentation first.
7. It reduces the chance that mistakes or compromised applications can alter the whole system.

## 8. Hands-on challenge

Without changing any account, record your current username, numeric IDs, and groups. Then inspect the manual pages for the account-creation tools used by your distribution.

### Example solution

~~~bash
whoami
id
groups
man useradd
~~~

If useradd is not the recommended front-end on your distribution, look up its official account-management documentation. Do not add, lock, or delete users for this exercise.

## Key takeaways

- User and group IDs provide identities for access control.
- Service accounts are often restricted identities, not people.
- Use distribution-supported tools for account changes.
- Use sudo only for a specific, reviewed task.
- Never remove or modify accounts without identifying their role.

## Further reading

- [Linux man-pages: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html)
- [Linux man-pages: passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html)
- [Ubuntu server user management](https://documentation.ubuntu.com/server/how-to/security/user-management/)
- [Red Hat system administration documentation](https://docs.redhat.com/)
