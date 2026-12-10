# Chapter 007: Filesystem Hierarchy and Important Directories

## Goals

Learn how Linux organizes files as one directory tree, recognize common top-level directories, inspect paths safely, and distinguish system files from user files.

## 1. One directory tree

Linux presents files through a directory tree that begins at the root directory, written as /. Directories can contain files and other directories. A path describes how to locate an item in this tree.

~~~text
/
├── home
│   └── learner
├── etc
├── usr
├── var
└── tmp
~~~

This is a simplified illustration. Your exact system has more directories. A storage device can be mounted into the tree, so the layout is not simply “one disk equals one directory.”

Do not confuse the root directory / with the root user's home directory, commonly /root. They are different paths.

## 2. Important directories

- /: top of the filesystem hierarchy.
- /home: personal home directories for regular users, often /home/username.
- /root: home directory for the administrative root account.
- /etc: system-wide configuration files.
- /usr: many user-space programs, libraries, documentation, and shared read-only data.
- /var: data expected to change, such as logs, caches, spool files, and some service data.
- /tmp: temporary files; cleanup behavior depends on the system.
- /dev: device nodes and interfaces to devices.
- /proc: virtual information about processes and kernel state.
- /sys: interfaces for devices and kernel features.
- /boot: files used during system startup, often including kernels and bootloader data.
- /run: volatile runtime state created during boot.
- /mnt and /media: common mount locations, with conventions varying by distribution.

Not every system uses every directory in the same way. Containers, WSL, embedded systems, and desktop distributions may differ.

## 3. Filesystem and storage

A filesystem organizes stored data and metadata. A mounted filesystem becomes accessible at a directory called a mount point. For example, a separate disk may be mounted under /data. A network share may also be mounted into the tree.

The command df -h reports mounted filesystem capacity in readable units:

~~~bash
df -h
~~~

The command lsblk lists block devices and their mount points on systems that provide it:

~~~bash
lsblk
~~~

These are inspection commands. Do not use formatting or partition commands unless you are intentionally managing a disk and have verified the target.

## 4. Inspecting directories

List the root directory:

~~~bash
ls /
~~~

Inspect configuration directory names:

~~~bash
ls /etc
~~~

Check information about a directory without changing it:

~~~bash
ls -ld /home
~~~

Read a small text file, if permitted:

~~~bash
cat /etc/os-release
~~~

Some system files require elevated permissions to read. Do not use sudo automatically; first ask whether the information is necessary and consult the relevant documentation.

## 5. Configuration versus user data

System-wide configuration commonly lives under /etc. A user's own configuration often lives in hidden files or directories under their home folder, such as ~/.config. The tilde is normally expanded by the shell to the current user's home directory.

User documents and projects should generally live in the home directory or another designated data location, not in system directories such as /etc or /usr. Service data may have its own location under /var or another configured directory.

Before editing a system configuration file, make a backup using the distribution's supported procedure and understand how the service reads it.

## 6. Hidden names and file names

A file whose name begins with a dot is hidden from a normal ls listing. For example, .config is usually a directory of user configuration.

Show hidden names:

~~~bash
ls -a
~~~

Long listing, including hidden names:

~~~bash
ls -la
~~~

“Hidden” is a display convention, not a security feature. Permissions control access.

## 7. Common directory questions

- Where are system settings? Often under /etc, though some applications store other settings elsewhere.
- Where are my files? Usually under your home directory, which pwd and echo "$HOME" can help identify.
- Where are logs? Commonly under /var/log and/or the system journal.
- Where are removable drives? Desktop systems often mount them below /media or /run/media.
- Is /tmp permanent? No. Its cleanup policy varies; do not store the only copy of important data there.

## 8. Safety habits

1. Check your current directory with pwd before using a relative path.
2. Inspect the target with ls before changing or deleting anything.
3. Use absolute paths when ambiguity could cause harm.
4. Never assume a path is safe because its name looks familiar.
5. Be especially careful in /, /etc, /boot, /dev, /proc, and /sys.
6. Do not recursively change permissions across system directories as a troubleshooting shortcut.

## 9. Exercises

1. What is the top of the Linux directory tree?
2. Where are many system-wide configuration files stored?
3. Where are regular users' home directories commonly located?
4. What kind of information is commonly found under /var?
5. Is /tmp a safe place for the only copy of an important file?
6. What is a mount point?
7. Does a dot-prefixed filename have special access protection?

### Answers

1. The root directory, /.
2. /etc.
3. /home, commonly with one subdirectory per user.
4. Changing data such as logs, caches, service state, and spool files.
5. No. Temporary data may be cleaned; keep important data in a backed-up location.
6. A directory where a filesystem or resource is attached into the directory tree.
7. No. The leading dot usually hides it from normal listings, but permissions control access.

## 10. Hands-on challenge

Explore the directory tree without modifying files. List /, inspect your home path, check filesystem usage, and identify a mounted filesystem.

### Example solution

Run:

~~~bash
pwd
echo "$HOME"
ls /
df -h
~~~

Use lsblk if available. Write down which paths look like system configuration, user data, and temporary storage. Do not edit anything during this challenge.

## Key takeaways

- Linux presents files through a tree rooted at /.
- Important directories have common conventions, but exact layouts vary.
- Mounted filesystems appear at directories called mount points.
- Hidden filenames are not protected; permissions provide access control.
- Inspect paths and working directory before changing data.

## Further reading

- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux man-pages: hier(7)](https://man7.org/linux/man-pages/man7/hier.7.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
