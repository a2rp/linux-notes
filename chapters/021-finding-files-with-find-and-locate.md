# Chapter 021: Finding Files with find and locate

## Goals

Search directories by name, type, time, or size with find; understand locate's database-based search; and handle unusual filenames safely.

## 1. Search from a known directory

find walks a directory tree and evaluates tests and actions. Start in a directory you own:

~~~bash
find "$HOME/linux-file-practice" -type f
~~~

This lists regular files under the practice directory. Use an explicit starting path; searching from / can produce a huge amount of output and permission errors.

Find directories:

~~~bash
find "$HOME/linux-file-practice" -type d
~~~

## 2. Search by name

Find Markdown files, case-sensitively:

~~~bash
find "$HOME" -type f -name '*.md'
~~~

The quotes prevent the shell from expanding the wildcard before find receives it. Case-insensitive name matching is supported by GNU find with -iname:

~~~bash
find "$HOME" -type f -iname '*.txt'
~~~

Options vary; read man find on your system.

## 3. Combine tests

Find files larger than 1 megabyte under a chosen practice directory:

~~~bash
find "$HOME/linux-file-practice" -type f -size +1M
~~~

Find recently modified files with -mtime or newer-than tests, but understand their time units and boundaries before using them in scripts. Preview results before acting.

The default action is to print matching paths. Prefer this safe behavior first.

## 4. Actions: print, inspect, or delete

Use -print explicitly:

~~~bash
find "$HOME/linux-file-practice" -type f -name '*.tmp' -print
~~~

Do not add -delete or -exec rm until you have checked the matched set. Safer workflow:

1. Narrow the starting directory.
2. Add selection tests.
3. Print the results.
4. Verify each path.
5. Only then perform a deliberate action with a backup if needed.

find can handle filenames containing spaces and many unusual characters, but scripts must preserve them correctly. A newline-separated list is ambiguous if filenames contain newline characters.

## 5. -exec and safe argument handling

For a harmless operation such as showing file metadata, pass each match as an argument:

~~~bash
find "$HOME/linux-file-practice" -type f -exec file -- {} +
~~~

The {} placeholder represents matched paths; + batches arguments. Not every utility supports --, so check its manual. Another common form ends with \; to run once per file.

Avoid parsing find output with a simple for loop or word splitting; filenames can contain spaces. For robust pipelines, use null-delimited output with -print0 and a tool that accepts null delimiters, such as xargs -0.

## 6. locate

locate searches a prebuilt filename database, so it can be very fast:

~~~bash
locate sample.txt
~~~

The database can be stale and may omit recent files. Some systems require an administrator-managed update command, and database contents are subject to privacy and policy. Use find when you need current results in a specific directory.

## 7. Exercises

1. What does find search?
2. Why quote '*.md' when passing it to find?
3. What is the default action for many find expressions?
4. Why should you print and inspect matches before using -delete?
5. Why can filenames with spaces break naive shell loops?
6. What is a drawback of locate?
7. What do -print0 and xargs -0 help preserve?

### Answers

1. It walks the specified starting path and evaluates expressions against entries.
2. To stop the shell from expanding the wildcard before find receives it.
3. It prints matching paths.
4. A broad or mistaken pattern can include files you did not intend to remove.
5. Unquoted word splitting can treat one filename as several arguments.
6. Its database may be stale or may not include recently created files.
7. They delimit filenames with null bytes so spaces and many special characters remain part of one name.

## 8. Hands-on challenge

Find all regular .txt files in your practice directory, print them, and count the matches without deleting or changing anything.

### Example solution

~~~bash
find "$HOME/linux-file-practice" -type f -name '*.txt' -print
find "$HOME/linux-file-practice" -type f -name '*.txt' -print | wc -l
~~~

The second command counts output lines. Filenames containing newline characters are a rare edge case; use null delimiters for fully robust processing.

## Key takeaways

- find walks a tree and can filter by name, type, size, and time.
- Use an explicit starting directory and preview results.
- locate is fast but may rely on a stale database.
- Filenames can contain spaces; preserve argument boundaries.
- Treat delete and exec actions with extra care.

## Further reading

- [GNU findutils manual](https://www.gnu.org/software/findutils/manual/)
- [GNU findutils: find](https://www.gnu.org/software/findutils/manual/html_node/find-invocation.html)
- [GNU findutils: xargs](https://www.gnu.org/software/findutils/manual/html_node/xargs-invocation.html)
