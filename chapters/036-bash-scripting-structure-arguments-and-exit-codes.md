# Chapter 036: Bash Scripting — Structure, Arguments, and Exit Codes

## Goals

Build a small Bash script, handle arguments safely, use exit codes, understand shebangs and executable permissions, and test scripts before relying on them.

## 1. Script structure

A script is a text file containing commands. A common beginning is:

~~~bash
#!/usr/bin/env bash
set -u

# Script commands go here.
~~~

The shebang asks the system to run the script with Bash found through env. The set -u option treats an unset variable expansion as an error. It does not provide complete safety or error handling.

Save the file as report-args.sh. Run it explicitly with bash while learning:

~~~bash
bash report-args.sh
~~~

## 2. Positional arguments

Inside the script, $1 is the first argument, $2 the second, $# the number of arguments, and "$@" all arguments as separate values.

Example:

~~~bash
#!/usr/bin/env bash
set -u

printf 'Argument count: %s\n' "$#"
for value in "$@"; do
    printf 'Value: %s\n' "$value"
done
~~~

Test with values that include spaces:

~~~bash
bash report-args.sh one "two words"
~~~

If the script does not quote "$@", arguments containing spaces can be split incorrectly.

## 3. Validate arguments

Check the number of arguments before using them:

~~~bash
if [ "$#" -ne 1 ]; then
    printf 'Usage: %s NAME\n' "$0" >&2
    exit 2
fi
~~~

$0 is the script name. Sending usage text to standard error is conventional. Exit status 2 is often used for incorrect usage, though conventions vary by project.

Never assume a provided filename or name is safe for arbitrary operations. Validate allowed inputs and quote expansions.

## 4. Exit codes

Use exit with a status:

~~~bash
exit 0
~~~

Zero conventionally means success; nonzero means failure or another condition. A script can end with the status of its last command if there is no explicit exit. Be deliberate about what success means.

Inspect a script's status immediately:

~~~bash
bash report-args.sh one
printf 'Status: %s\n' "$?"
~~~

Running another command changes the value of $? in the current shell.

## 5. Make a script executable

On Linux, chmod can add execute permission:

~~~bash
chmod u+x report-args.sh
~~~

Then run it as:

~~~bash
./report-args.sh one
~~~

This changes file permissions. Verify with ls -l and only modify your own practice file. If the filesystem is mounted noexec or the script uses incompatible line endings or an interpreter path, direct execution may fail.

## 6. Functions and organization

Keep a script readable:

- Validate inputs near the beginning.
- Use functions for repeated work.
- Use clear variable names.
- Print useful errors to stderr.
- Return meaningful statuses.
- Separate reading, processing, and writing.
- Quote variables unless deliberate word splitting is needed.

For a larger script, add comments that explain why, not just what.

## 7. A complete harmless example

~~~bash
#!/usr/bin/env bash
set -u

if [ "$#" -ne 1 ]; then
    printf 'Usage: %s NAME\n' "$0" >&2
    exit 2
fi

name="$1"
printf 'Hello, %s!\n' "$name"
exit 0
~~~

Run:

~~~bash
bash greet.sh "Sam Lee"
~~~

The input is printed as text, not executed.

## 8. Exercises

1. What does the shebang specify?
2. What does $1 contain?
3. Why should "$@" be quoted?
4. What does exit 0 conventionally mean?
5. Where should an error or usage message usually go?
6. What does chmod u+x change?
7. Why check argument count before using arguments?

### Answers

1. The interpreter used when the script is executed directly.
2. The first positional argument.
3. It preserves every argument as a separate value, including spaces.
4. Successful completion.
5. Standard error, commonly using >&2.
6. It adds execute permission for the file owner.
7. So the script can show valid usage and avoid operating on missing or extra input.

## 9. Hands-on challenge

Create greet.sh that requires exactly one name, prints a greeting, and returns a nonzero status when the argument is missing. Test it with one name, a name containing a space, and no name.

### Example solution

Use the complete example above. Test:

~~~bash
bash greet.sh Mina
bash greet.sh "Sam Lee"
bash greet.sh
printf 'Last status: %s\n' "$?"
~~~

The first two should print greetings. The third should print usage to stderr and return status 2.

## Key takeaways

- Bash scripts are text files interpreted by a shell.
- Positional parameters provide arguments; quote "$@" to preserve them.
- Validate input and report usage clearly.
- Exit statuses communicate success or failure.
- Test with safe sample inputs before making a script executable or operational.

## Further reading

- [GNU Bash manual: Shell Scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)
- [GNU Bash manual: Positional Parameters](https://www.gnu.org/software/bash/manual/html_node/Positional-Parameters.html)
- [GNU Bash manual: Exit Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html)
