# Chapter 008: Absolute and Relative Paths and Navigation

## Goals

Learn the difference between absolute and relative paths, navigate with pwd and cd, use home and parent-directory shortcuts, and verify locations before file operations.

## 1. What is a path?

A path identifies a file or directory. Linux uses a forward slash / between directory names. For example:

~~~text
/home/learner/notes/todo.txt
~~~

This path starts at /, then enters home, learner, notes, and the file todo.txt.

Linux paths are usually case-sensitive. Notes, notes, and NOTES may be different names. Filenames can contain spaces and many other characters, so quote paths with spaces.

## 2. Absolute paths

An absolute path starts at the root directory / and identifies a location independently of the current directory.

Examples:

~~~text
/etc/os-release
/home/learner/Documents
/var/log
~~~

A path beginning with / is absolute. Running cd /var/log takes you to that directory from anywhere.

## 3. Relative paths

A relative path is interpreted from the current working directory. It does not start with /.

If your current directory is /home/learner and you run cd Documents, the shell looks for /home/learner/Documents.

The command pwd prints the current working directory:

~~~bash
pwd
~~~

Use it whenever you are unsure where a relative path points.

## 4. Navigation shortcuts

- . means the current directory.
- .. means the parent directory.
- ~ usually expands to your home directory.
- A leading / means an absolute path.

Examples:

~~~bash
cd /
cd /home
cd ..
cd .
cd ~
cd -
~~~

cd - returns to the previous working directory in many shells. A bare cd usually takes you home. The exact behavior is documented by your shell.

You can move up more than one level with a path such as ../.., but verify the result with pwd.

## 5. Navigation practice

Start from your home directory:

~~~bash
cd ~
pwd
~~~

Go to a child directory if it exists:

~~~bash
cd Documents
pwd
~~~

Return to the parent:

~~~bash
cd ..
pwd
~~~

Go to a known absolute location:

~~~bash
cd /tmp
pwd
~~~

Some systems may not have a Documents directory, or it may have a localized name. If cd reports that a directory does not exist, list the current directory with ls and choose a directory that is present.

## 6. Paths with spaces

Quote the entire path:

~~~bash
cd "$HOME/Project Notes"
~~~

The shell expands $HOME inside double quotes and keeps the resulting path together as one argument. Single quotes prevent variable expansion, so these two forms are not always interchangeable.

Backslash-escaping a space is another method, but quoting is easier to read:

~~~bash
cd Project\ Notes
~~~

Chapter 013 explains quoting and expansion in depth.

## 7. Useful inspection commands

~~~bash
pwd
~~~

Print current directory.

~~~bash
ls
~~~

List visible entries in the current directory.

~~~bash
ls -la
~~~

List visible and hidden entries in long format.

~~~bash
realpath .
~~~

Show an absolute resolved path when realpath is installed. It may not exist on every minimal system.

Do not infer that an empty listing means the directory is broken. It may simply contain no visible files.

## 8. Common path mistakes

- **No such file or directory:** check spelling, capitalization, current directory, and whether the target exists.
- **A relative path points somewhere unexpected:** run pwd and use an absolute path if needed.
- **The path includes spaces:** quote it.
- **Confusing ~ with /:** ~ is generally a user's home; / is the top of the filesystem.
- **Using Windows backslashes:** Linux paths use forward slashes. In WSL, Windows paths are exposed through a mount such as /mnt/c, depending on configuration.
- **Using cd on a file:** cd changes to directories, not regular files.

## 9. Exercises

1. Is /var/log an absolute or relative path?
2. If pwd prints /home/learner, what location does cd Documents try to enter?
3. What does .. mean?
4. How do you go to your home directory?
5. Why should you run pwd before using a relative path that changes files?
6. Write a quoted command to enter a directory named My Project in your home directory.
7. What is the difference between / and ~?

### Answers

1. Absolute; it begins with /.
2. /home/learner/Documents.
3. The parent directory.
4. Use cd or cd ~ in a typical shell.
5. A relative path is interpreted from the current directory, which may not be where you expect.
6. cd "$HOME/My Project".
7. / is the root of the entire directory tree; ~ normally expands to the current user's home directory.

## 10. Hands-on challenge

Starting in any directory, navigate to your home directory, list its contents, move to /tmp, then return home. Record pwd after each step. Do not create or delete files.

### Example solution

~~~bash
cd ~
pwd
ls
cd /tmp
pwd
cd ~
pwd
~~~

The output paths depend on your username and system, but the sequence should show that absolute paths work from anywhere and that ~ returns to your home.

## Key takeaways

- Absolute paths start at /; relative paths start from the current working directory.
- pwd tells you where you are.
- . means current directory and .. means parent.
- ~ normally expands to a user's home directory.
- Quote paths that contain spaces and check capitalization.

## Further reading

- [GNU Bash manual: Tilde Expansion](https://www.gnu.org/software/bash/manual/html_node/Tilde-Expansion.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [Linux man-pages: path_resolution(7)](https://man7.org/linux/man-pages/man7/path_resolution.7.html)
