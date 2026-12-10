# Chapter 010: Reading Files with cat, less, head, and tail

## Goals

Learn to preview text files safely, choose a viewer based on file size, inspect the start or end of a file, and avoid accidentally treating binary data as ordinary text.

## 1. Start with a text file

Create a sample in the practice directory from Chapter 009:

~~~bash
cd "$HOME/linux-file-practice"
printf '%s\n' 'Line one' 'Line two' 'Line three' 'Line four' > sample.txt
~~~

This writes four lines. The > operator replaces an existing file, so use it only when replacement is intended.

## 2. cat: print file contents

cat sends file contents to standard output:

~~~bash
cat sample.txt
~~~

It is convenient for short files. It does not provide an interactive scroll view by default, so a very large file may flood the terminal.

Number lines with GNU cat:

~~~bash
cat -n sample.txt
~~~

Options vary; use man cat to check them.

cat can also join multiple files:

~~~bash
cat first.txt second.txt
~~~

It prints them in order but does not add labels automatically.

## 3. less: browse a file

less opens a file in a pager:

~~~bash
less sample.txt
~~~

Common keys include Space for the next page, b for the previous page, /word to search, n for the next match, and q to quit. The screen usually shows key hints. less is useful for large logs and manuals because it does not print the entire file at once.

To read command output in a pager, use a pipe:

~~~bash
cat sample.txt | less
~~~

For reading a file, less sample.txt is simpler and avoids the extra cat process.

## 4. head: beginning of a file

head prints the first ten lines by default:

~~~bash
head sample.txt
~~~

Choose a line count with GNU head:

~~~bash
head -n 2 sample.txt
~~~

This displays the first two lines. Check local documentation because option syntax can vary across systems.

## 5. tail: end of a file

tail prints the last ten lines by default:

~~~bash
tail sample.txt
~~~

Choose a line count:

~~~bash
tail -n 2 sample.txt
~~~

For logs that are actively changing, tail -f follows new lines:

~~~bash
tail -f /path/to/application.log
~~~

Stop following with Ctrl+C. The path is only an example; use the actual log and make sure you have permission. Following a log does not alter it, but logs can contain private or sensitive information.

## 6. Inspect without changing

These commands only read files. Avoid redirecting their output to the same file you are reading: shell redirection opens and may truncate the output file before the command runs.

For example, do not use a pattern that sends output into the same source file. If you need to transform content, write to a separate temporary file and inspect the result before replacing anything.

Check file type before reading an unknown file:

~~~bash
file sample.txt
~~~

The file command may not be installed in a minimal system. Binary files can produce unreadable output or terminal control sequences if sent through cat.

## 7. Search within a file

less supports interactive search. For repeated or scripted search, grep is more suitable:

~~~bash
grep 'Line' sample.txt
~~~

Chapter 018 covers grep. For now, note that grep prints matching lines by default.

## 8. Troubleshooting

- **No such file:** verify the path with pwd and ls.
- **Permission denied:** check whether you should have access; do not change permissions blindly.
- **The terminal fills with text:** use less for large text files.
- **Unreadable characters:** the file may be binary or use a different encoding. Check with file and use an appropriate tool.
- **tail -f does not exit:** press Ctrl+C to request interruption.
- **Log output includes secrets:** do not paste it publicly; logs can contain account names, request data, or tokens.

## 9. Exercises

1. Which command is handy for a short text file?
2. Which tool lets you scroll and search interactively?
3. How do you print the first two lines using GNU head?
4. How do you print the last three lines using GNU tail?
5. How do you stop tail -f?
6. Why can cat be a poor choice for a very large file?
7. Why should you avoid using cat on an unknown binary file?

### Answers

1. cat.
2. less.
3. head -n 2 filename.
4. tail -n 3 filename.
5. Ctrl+C.
6. It may flood the terminal and is not an interactive pager.
7. Binary bytes may display as unreadable text or terminal control sequences.

## 10. Hands-on challenge

Create a ten-line file, display all lines, inspect only the first three and last two, then browse it in less and search for a word.

### Example solution

~~~bash
cd "$HOME/linux-file-practice"
seq 1 10 > ten-lines.txt
cat ten-lines.txt
head -n 3 ten-lines.txt
tail -n 2 ten-lines.txt
less ten-lines.txt
~~~

In less, type /7 and press Enter to search for 7, then q to quit. seq is common but not guaranteed on every minimal system; alternatively create the lines with an editor or repeated printf commands.

## Key takeaways

- cat is convenient for short text; less is better for interactive browsing.
- head shows the beginning; tail shows the end.
- tail -f follows new log lines and Ctrl+C stops it.
- Check file type before displaying unknown data.
- Reading a file is different from changing it; redirection can overwrite a destination.

## Further reading

- [GNU Coreutils: cat](https://www.gnu.org/software/coreutils/manual/html_node/cat-invocation.html)
- [GNU Coreutils: head](https://www.gnu.org/software/coreutils/manual/html_node/head-invocation.html)
- [GNU Coreutils: tail](https://www.gnu.org/software/coreutils/manual/html_node/tail-invocation.html)
- [less manual](https://www.greenwoodsoftware.com/less/)
