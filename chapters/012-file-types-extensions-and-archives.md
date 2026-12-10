# Chapter 012: File Types, Extensions, and Archives

## Goals

Understand that Linux identifies files by content and metadata rather than requiring extensions, inspect common file types safely, recognize symbolic links, and create or inspect simple archives.

## 1. Names, extensions, and file content

A filename is a label. Linux does not require a file extension, and an extension does not guarantee the file's content. A file named report.txt could contain binary data; a file named script could contain shell commands.

Many programs inspect a file's content, extension, permissions, or metadata to determine how to handle it. Do not trust an extension alone, especially for downloaded files.

## 2. Identify a file

The file command attempts to classify a file by examining its contents and metadata:

~~~bash
file notes.txt
~~~

It may report plain text, a script, an image format, or another type. It may not be installed on minimal systems, and its answer is an identification aid, not a security guarantee.

To inspect basic metadata:

~~~bash
ls -l notes.txt
stat notes.txt
~~~

stat output varies by platform. It can show size, timestamps, permissions, and inode details.

Avoid printing unknown binary data directly with cat. It may display control characters or make the terminal behave unexpectedly.

## 3. Regular files, directories, and links

Common filesystem objects include:

- Regular files: text, images, programs, and other data.
- Directories: names that map to entries within the filesystem.
- Symbolic links: references that point to another path.
- Device nodes, sockets, and pipes: special objects used for system and process communication.

Use a long listing to see the first character of each entry's mode on typical Linux systems:

~~~bash
ls -l
~~~

A leading d commonly indicates a directory; l indicates a symbolic link; - indicates a regular file. The listing format is not a complete explanation of every filesystem object.

Create a symbolic link in a practice directory:

~~~bash
ln -s notes.txt notes-link.txt
ls -l notes-link.txt
~~~

A link can point to a target that later moves or disappears. Inspect a link before following it.

## 4. Archives and compression

An **archive** combines files and directory structure into one container. **Compression** reduces data size. They are separate ideas, though common formats combine both.

### tar archive

Create an uncompressed tar archive from a practice directory:

~~~bash
tar -cf practice.tar linux-file-practice
~~~

List its contents without extracting:

~~~bash
tar -tf practice.tar
~~~

Extract into a new, empty practice directory:

~~~bash
mkdir extract-test
tar -xf practice.tar -C extract-test
~~~

Tar options and conventions vary. Before extracting an unfamiliar archive, list its contents, inspect paths, and extract into a disposable directory. Archives can contain unexpected paths, many files, or very large data.

### gzip compression

Compress a copy of a text file:

~~~bash
gzip -c notes.txt > notes.txt.gz
~~~

The -c option writes compressed data to standard output, and redirection saves it under a new name. Decompress for viewing:

~~~bash
gzip -dc notes.txt.gz
~~~

Do not use redirection to overwrite the source file. Check the command's help or manual for options that preserve originals.

### zip archives

The zip and unzip tools may not be installed by default. Their command options differ from tar. Check the manual and list archive contents before extraction.

## 5. Checksums and integrity

A checksum summarizes file bytes. It can help detect accidental changes when compared to a trusted checksum:

~~~bash
sha256sum notes.txt
~~~

A checksum alone does not prove who created the file. For authenticity, verify signatures and keys using the publisher's official instructions.

## 6. Safe archive habits

1. Download from a source you trust.
2. List archive contents before extraction.
3. Extract into a new, empty directory.
4. Check free disk space before extracting large archives.
5. Be cautious with executable files and scripts from archives.
6. Compare a checksum or verify a signature when provided.
7. Do not run a script just because it arrived in an archive.

## 7. Exercises

1. Does a .txt extension prove a file contains plain text?
2. Which command can identify a file type?
3. How can you list a tar archive's contents without extracting it?
4. What is the difference between archiving and compression?
5. Why extract an unfamiliar archive into a new directory?
6. What can a matching SHA-256 checksum indicate, and what does it not prove by itself?
7. What does a symbolic link do?

### Answers

1. No. An extension is only part of a filename; it does not guarantee content.
2. file filename, when the utility is installed.
3. tar -tf archive.tar.
4. An archive groups files and paths; compression encodes data to reduce size. A format may combine them.
5. It isolates extracted files and makes unexpected paths or contents easier to inspect.
6. It can indicate the bytes match the expected checksum. A checksum alone does not establish the publisher's identity.
7. It refers to another path and can become dangling if the target is moved or removed.

## 8. Hands-on challenge

Identify a practice text file, calculate its SHA-256 checksum, create a tar archive of your practice directory, list archive contents, and extract into a separate directory. Compare the copied text file after extraction.

### Example solution

From the directory containing linux-file-practice:

~~~bash
file linux-file-practice/sample.txt
sha256sum linux-file-practice/sample.txt
tar -cf practice.tar linux-file-practice
tar -tf practice.tar
mkdir extract-test
tar -xf practice.tar -C extract-test
cmp linux-file-practice/sample.txt extract-test/linux-file-practice/sample.txt
~~~

Only use a small, disposable practice directory. Inspect paths before extraction, and do not extract as root.

## Key takeaways

- Extensions are labels, not proof of file content.
- file and stat help inspect data and metadata.
- Archives and compression solve related but distinct problems.
- List and inspect archives before extracting them.
- Checksums detect byte differences but do not authenticate a publisher by themselves.

## Further reading

- [GNU tar manual](https://www.gnu.org/software/tar/manual/)
- [GNU gzip manual](https://www.gnu.org/software/gzip/manual/)
- [GNU Coreutils: sha2 utilities](https://www.gnu.org/software/coreutils/manual/html_node/sha2-utilities.html)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
