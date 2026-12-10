# Chapter 009: Creating, Copying, Moving, and Removing Files

## Goals

Practice creating, copying, renaming, and removing files and directories. Learn how to preview targets before changing them. Commands that delete data are demonstrated only inside a disposable practice directory.

## 1. Start in a safe place

The examples use a directory named linux-file-practice inside your home directory. Create it and enter it:

~~~bash
mkdir -p "$HOME/linux-file-practice"
cd "$HOME/linux-file-practice"
pwd
~~~

The -p option creates missing parent directories and does not complain if the directory already exists. Confirm pwd shows the practice directory before continuing.

Never run deletion exercises in /, your home directory, a project directory, or a system directory. Check the exact target first.

## 2. Create directories

mkdir creates directories:

~~~bash
mkdir notes
mkdir -p class/week1
~~~

The first creates notes. The second creates both class and week1 if needed. List the result:

~~~bash
find . -maxdepth 3 -type d
~~~

find options vary slightly between implementations; consult man find if needed.

## 3. Create files

A simple way to create an empty file is touch:

~~~bash
touch todo.txt
~~~

touch also updates timestamps on an existing file; it does not erase existing contents. To create a text file with a line of content, use printf:

~~~bash
printf '%s\n' 'Practice safely' > todo.txt
~~~

The > redirection replaces the file's current contents. Use it only when replacement is intended. To append a line instead, use >>:

~~~bash
printf '%s\n' 'Second reminder' >> todo.txt
~~~

Read the result:

~~~bash
cat todo.txt
~~~

## 4. Copy files and directories

cp copies a file:

~~~bash
cp todo.txt todo-copy.txt
~~~

Check both files:

~~~bash
ls -l todo.txt todo-copy.txt
cmp todo.txt todo-copy.txt
~~~

cmp normally prints nothing when files match and returns success. To copy a directory and its contents, use recursive mode:

~~~bash
cp -r notes notes-backup
~~~

Recursive copying can copy far more than expected. Inspect the source and destination before using it. For preserving metadata, GNU cp has options such as -a; check the local manual because implementations vary.

## 5. Move and rename

mv moves a file or renames it:

~~~bash
mv todo-copy.txt archive.txt
mkdir saved
mv archive.txt saved/
~~~

The first command renames the copy; the second moves it into saved. If the destination exists, mv may replace it depending on options and circumstances. Use interactive mode where supported, such as mv -i, and inspect destinations first.

Moving across filesystems may behave like copy followed by removal. Do not assume a move is atomic across separate mounted filesystems.

## 6. Remove files and directories

rm removes files. The following is safe only because we created this exact disposable file in the practice directory:

~~~bash
rm todo.txt
~~~

Before deleting, inspect the current directory and target:

~~~bash
pwd
ls -l -- todo.txt
~~~

To remove an empty directory, use rmdir:

~~~bash
rmdir notes
~~~

rmdir refuses a nonempty directory. Recursive removal with rm -r deletes a directory tree and is powerful. For practice, remove only a directory you just created and verified:

~~~bash
rm -r notes-backup
~~~

Never add sudo to a deletion command as a quick fix. Avoid rm -rf on paths you have not checked. Shell expansion and a wrong current directory can make a deletion much larger than intended.

## 7. Use interactive and no-clobber options

Many GNU file utilities support options to prompt before overwriting or avoid overwriting, such as cp -i or mv -i. Some support -n for no-clobber. Check man cp or man mv for your implementation and version.

A prompt reduces risk but does not replace checking the source and destination. A script may not be able to answer an interactive prompt, so learn the options before automating.

## 8. Common errors

- **Permission denied:** inspect ownership and permissions; do not change them blindly.
- **Destination exists:** decide whether to keep, rename, or intentionally replace it.
- **No such file:** check pwd, spelling, capitalization, and quoting.
- **Directory not empty:** rmdir intentionally refuses nonempty directories; inspect contents before deciding what to do.
- **Unexpected recursive copy:** use a practice directory and inspect the source with find or ls first.
- **Wrong file contents after >:** > truncates the destination before writing. Use >> to append, or edit with a text editor when appropriate.

## 9. Exercises

Use only the practice directory.

1. Create a directory named drafts and an empty file named idea.txt.
2. Add the line “first idea” to idea.txt, then append “second idea”.
3. Copy idea.txt to idea-copy.txt and compare them.
4. Rename idea-copy.txt to old-idea.txt.
5. Move old-idea.txt into drafts.
6. Why is rm -r more dangerous than rmdir?
7. What does > do to an existing destination file?
8. Name three checks to make before removing a file.

### Answers

1. Run mkdir drafts and touch idea.txt.
2. Run printf '%s\n' 'first idea' > idea.txt, then printf '%s\n' 'second idea' >> idea.txt.
3. Run cp idea.txt idea-copy.txt and cmp idea.txt idea-copy.txt.
4. Run mv idea-copy.txt old-idea.txt.
5. Run mv old-idea.txt drafts/.
6. rm -r can remove a directory and its contents recursively; rmdir only removes an empty directory.
7. It truncates and replaces the destination contents with the new output.
8. Check pwd, list the exact target, and verify the path, spelling, and intended contents.

## 10. Hands-on challenge

Inside linux-file-practice, make a folder named submission, create a two-line file, make a backup copy, rename the original, verify both with cmp, then remove only the temporary backup. Keep the submission folder.

### Example solution

~~~bash
cd "$HOME/linux-file-practice"
mkdir -p submission
printf '%s\n' 'Linux practice' 'Files and paths' > submission/notes.txt
cp submission/notes.txt submission/notes-backup.txt
mv submission/notes.txt submission/final-notes.txt
cmp submission/final-notes.txt submission/notes-backup.txt
pwd
ls -l submission
rm submission/notes-backup.txt
~~~

Before rm, confirm pwd and verify that the named backup is the only file being removed.

## Key takeaways

- mkdir and touch create directories and files.
- cp copies; mv moves or renames; rm removes.
- > replaces file contents, while >> appends.
- Inspect current directory and exact targets before destructive actions.
- Practice recursive operations only on disposable data.

## Further reading

- [GNU Coreutils manual: File utilities](https://www.gnu.org/software/coreutils/manual/html_node/File-utilities.html)
- [GNU Coreutils manual: rm invocation](https://www.gnu.org/software/coreutils/manual/html_node/rm-invocation.html)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
