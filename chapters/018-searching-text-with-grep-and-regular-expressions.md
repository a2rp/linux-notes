# Chapter 018: Searching Text with grep and Regular Expressions

## Goals

Search text files with grep, use common options, understand basic regular-expression patterns, and avoid confusing shell globs with regular expressions.

## 1. Basic search

Create sample text:

~~~bash
printf '%s\n' 'Linux is flexible' 'I use Linux daily' 'Shell tools are useful' > sample-lines.txt
~~~

Search for a word:

~~~bash
grep 'Linux' sample-lines.txt
~~~

grep prints lines that match. The search is case-sensitive by default on common implementations.

## 2. Useful grep options

- -i: ignore case.
- -n: show line numbers.
- -v: show lines that do not match.
- -r: search directories recursively.
- -l: print matching filenames.
- -E: use extended regular-expression syntax.

Examples:

~~~bash
grep -in 'linux' sample-lines.txt
grep -v 'Linux' sample-lines.txt
~~~

Always check local documentation with man grep because options and implementation details may differ.

## 3. Basic regular expressions

grep interprets its pattern according to a regular-expression syntax. Common basic-regex concepts include:

- A plain word matches those characters.
- . matches one character.
- ^ anchors a match at the beginning of a line.
- $ anchors a match at the end.
- [abc] matches one character in the set.
- [0-9] matches a digit in that range.

For example:

~~~bash
grep '^Linux' sample-lines.txt
grep 'useful$' sample-lines.txt
~~~

The first selects lines beginning with Linux; the second lines ending in useful.

## 4. Extended expressions

With grep -E, + means one or more of the preceding expression, ? means zero or one, and | means alternation:

~~~bash
grep -E 'Linux|Shell' sample-lines.txt
~~~

Regular expressions are a language of their own. Start with simple, anchored patterns and test them on sample text. A pattern that is too broad may match unexpected lines.

## 5. Search files recursively

Search a directory tree:

~~~bash
grep -Rni 'TODO' "$HOME/linux-file-practice"
~~~

Recursive search can print sensitive content if the tree contains credentials or private logs. Limit the search to a directory you understand. Some grep variants follow symbolic links only with specific options.

## 6. Literal special characters

Characters such as ., [, *, and ^ have special meanings in regex. Escape or quote them according to the shell and grep syntax when you want a literal character.

To search for a literal dot in basic grep:

~~~bash
grep '\.' sample-lines.txt
~~~

Shell quoting controls how the shell passes the pattern; regex escaping controls how grep interprets it. These are separate parsing stages.

## 7. Exit status

grep commonly returns status 0 if it finds a match, 1 if it finds no match, and a value greater than 1 for an error. This behavior makes grep useful in scripts, but distinguish “no match” from a failed search.

Example:

~~~bash
if grep -q 'Linux' sample-lines.txt; then
    printf '%s\n' 'Found'
else
    printf '%s\n' 'Not found or search failed'
fi
~~~

For production scripts, handle grep errors separately where necessary.

## 8. Exercises

Use sample-lines.txt from the example.

1. Which option ignores case?
2. Which option prints line numbers?
3. What does ^Linux match?
4. What does useful$ match?
5. How do you search for either Linux or Shell with extended syntax?
6. What are the usual grep statuses for match and no match?
7. How does a shell glob differ from grep regex?

### Answers

1. -i.
2. -n.
3. Lines beginning with Linux.
4. Lines ending with useful.
5. grep -E 'Linux|Shell' sample-lines.txt.
6. Usually 0 for a match and 1 for no match; larger values commonly indicate errors.
7. A glob is expanded by the shell to select filenames; grep interprets its regex against file contents.

## 9. Hands-on challenge

Create a text file with lines for three services and two statuses. Search case-insensitively for one service, show matching line numbers, then search for lines beginning with ERROR. Do not use private log files.

### Example solution

~~~bash
cat > services.txt <<'EOF'
web: OK
database: OK
Web: ERROR
cache: OK
database: ERROR
EOF
grep -in 'web' services.txt
grep '^database' services.txt
grep 'ERROR$' services.txt
~~~

The first search ignores case and shows line numbers. The next two use anchors to select lines by beginning or ending text.

## Key takeaways

- grep searches file contents and prints matching lines.
- Options such as -i, -n, -v, -R, and -E change behavior.
- Anchors and character sets make useful basic expressions.
- Shell quoting and regex escaping solve different parsing problems.
- Handle grep's no-match status correctly in scripts.

## Further reading

- [GNU grep manual](https://www.gnu.org/software/grep/manual/)
- [Linux man-pages project](https://www.kernel.org/doc/man-pages/)
