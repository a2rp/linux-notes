# Chapter 013: Wildcards, Globbing, and Quoting

## Goals

Understand how the shell expands wildcard patterns before a command runs, use common glob patterns to select filenames, quote literal text safely, and verify which files a pattern matches before changing them.

## 1. What is globbing?

A shell expands an unquoted wildcard pattern into matching filenames before it starts the program. This is called pathname expansion or globbing.

Common patterns:

- * matches zero or more characters within one path component.
- ? matches exactly one character.
- [abc] matches one character from the listed set.
- [0-9] can match one character in the range.
- [!abc] or [^abc] may mean any character except these, depending on shell.

For example, *.txt may expand to every filename ending in .txt in the current directory. The program receives the resulting filenames as separate arguments; it usually does not see the original *.

## 2. Practice in a disposable directory

Create sample files safely:

~~~bash
mkdir -p "$HOME/glob-practice"
cd "$HOME/glob-practice"
touch a.txt b.txt notes.md image.png
~~~

List all entries:

~~~bash
printf '%s\n' *
~~~

The shell expands * to matching names, and printf prints one per line. Hidden files are normally not matched by * in Bash unless shell options change.

List only text files:

~~~bash
printf '%s\n' *.txt
~~~

If there are no matches, Bash commonly leaves the pattern unchanged by default, but settings can change this behavior. Always inspect output before using a pattern for a destructive command.

## 3. Match one character or a set

~~~bash
printf '%s\n' ?.txt
~~~

Matches names with exactly one character before .txt, such as a.txt.

~~~bash
printf '%s\n' [ab].txt
~~~

Matches a.txt or b.txt. Character ranges can be locale-sensitive, so explicit sets are clearer for small groups.

Brackets have special meaning to the shell in an unquoted pattern. To search for a literal bracket, quote or escape it.

## 4. Quoting prevents unwanted expansion

Single quotes preserve the characters inside literally:

~~~bash
printf '%s\n' '*.txt'
~~~

This prints the literal text *.txt rather than expanding it.

Double quotes also prevent wildcard expansion but allow variable and command substitutions:

~~~bash
printf '%s\n' "$HOME"
~~~

The shell expands HOME and keeps the result as one argument, even if it contains spaces.

An unquoted variable may split into multiple words and then expand patterns:

~~~bash
name='Project Notes'
printf '%s\n' "$name"
~~~

Prefer quoting variable references in scripts unless you have a specific reason not to.

## 5. Wildcards are not regular expressions

A glob such as *.txt is a shell filename pattern. A regular expression is a pattern language used by tools such as grep. The syntax overlaps but is not the same. For example, in a glob, * means any sequence of characters; in a basic regular expression, * modifies the preceding expression.

The shell expands a glob before running a command. grep usually receives its search pattern as an argument and interprets it according to its own regex rules.

## 6. Safe use of patterns

Before using a wildcard with cp, mv, or rm:

1. Run printf '%s\n' pattern or ls pattern to see the matches.
2. Confirm the current directory with pwd.
3. Confirm that every match should be affected.
4. Use an interactive mode or a disposable directory while learning.
5. Quote variable expansions in scripts.

Do not assume a pattern matches only one file. A broad pattern such as * may match many files. Hidden-file behavior and shell options also vary.

## 7. Common mistakes

- **Pattern printed literally:** there may be no match, or shell settings may affect unmatched globs.
- **Too many files selected:** inspect expansions before acting.
- **Spaces split a variable:** quote the variable, for example "$path".
- **Expected hidden files are missing:** leading-dot names are generally excluded by * in Bash.
- **Confusing glob and regex:** identify which program interprets the pattern.
- **A wildcard matches directories too:** * matches names, regardless of whether each is a file or directory.

## 8. Exercises

Assume the practice directory contains a.txt, b.txt, notes.md, and image.png.

1. Which pattern matches both .txt files?
2. What does ?.txt match?
3. Does *.txt match hidden names such as .secret.txt in Bash by default?
4. How do single quotes affect the pattern '*.txt'?
5. Why should a wildcard be previewed before using it with rm?
6. What is the difference between a shell glob and a grep regular expression?
7. Write a command that prints the value of a variable named path as one argument.

### Answers

1. *.txt.
2. A filename with exactly one character before .txt, such as a.txt or b.txt.
3. Usually no; Bash normally excludes dot-prefixed names unless options are changed.
4. They prevent shell expansion and preserve the literal characters.
5. It may match many files or directories, and deletion can be irreversible.
6. A glob is expanded by the shell into filenames; grep interprets its own regex pattern after the shell passes it as an argument.
7. printf '%s\n' "$path".

## 9. Hands-on challenge

In glob-practice, create three .log files and one filename with a space. Print the matches for *.log, then print the spaced filename safely. Do not delete anything.

### Example solution

~~~bash
cd "$HOME/glob-practice"
touch app.log error.log access.log
touch 'meeting notes.txt'
printf '%s\n' *.log
printf '%s\n' 'meeting notes.txt'
~~~

The log pattern should print three names. Quoting keeps the spaced name as a single argument.

## Key takeaways

- The shell expands unquoted filename patterns before executing a program.
- * matches many names; ? matches one character.
- Quote variables and literal patterns when expansion is not intended.
- Globs and regular expressions are different pattern systems.
- Preview patterns before copying, moving, or deleting files.

## Further reading

- [GNU Bash manual: Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash manual: Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
