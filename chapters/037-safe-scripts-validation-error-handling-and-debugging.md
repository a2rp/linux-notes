# Chapter 037: Safe Scripts, Validation, Error Handling, and Debugging

## Goals

Write scripts that validate input, handle failures, avoid unsafe assumptions, log useful messages, and can be debugged without risking important data.

## 1. Validate early

Check arguments and required tools before doing work. Fail with a helpful message and nonzero status.

~~~bash
#!/usr/bin/env bash
set -u

if [ "$#" -ne 1 ]; then
    printf 'Usage: %s FILE\n' "$0" >&2
    exit 2
fi

input="$1"
if [ ! -f "$input" ]; then
    printf 'Error: not a regular file: %s\n' "$input" >&2
    exit 1
fi

printf 'Input exists: %s\n' "$input"
~~~

This only checks existence and prints a message. It does not prove the file is safe, readable, or the intended data.

## 2. Check command success

A command's exit status indicates success or failure by convention. Use if to branch:

~~~bash
if grep -q 'needle' "$input"; then
    printf '%s\n' 'Match found'
else
    status=$?
    printf 'Search returned status %s\n' "$status" >&2
fi
~~~

For grep, status 1 means no match, while larger values commonly indicate an error. Scripts should distinguish expected conditions from genuine failures.

Bash's set -e can stop on many command failures, but has exceptions and context-dependent behavior. It is not a complete error-handling strategy. Understand the manual before relying on it.

## 3. Temporary files and cleanup

When a script needs temporary data, use a secure temporary-file tool such as mktemp and clean up deliberately. Trap handlers can remove temporary files on exit, but cleanup logic must be tested.

Never build a temporary filename from predictable values in a shared directory. Never remove a path unless the script itself created it and stored the exact path safely.

## 4. Quote and validate paths

Quote expansions:

~~~bash
printf '%s\n' "$input"
~~~

Avoid eval and avoid turning user input into shell code. Validate expected path roots when a script accepts paths. Quoting protects argument boundaries, but it does not by itself prevent every path traversal or authorization problem.

## 5. Debugging tools

Use Bash syntax checking without executing the script:

~~~bash
bash -n script.sh
~~~

Run with tracing to see commands as Bash executes them:

~~~bash
bash -x script.sh
~~~

Trace output may reveal secrets and private values. Use only with test data, and do not publish trace logs unredacted.

Add deliberate messages with printf. Prefer messages that explain the operation and the failure. Avoid printing credentials.

## 6. Idempotence and safe reruns

A script is idempotent when repeating it leads to the same intended result without harmful duplicate effects. For example, mkdir -p is designed to tolerate an existing directory. Creating cloud resources or users may not be safe to repeat unless the script checks current state.

Before rerunning after a partial failure, inspect what already changed.

## 7. Exercises

1. What does bash -n do?
2. Why is set -e not a complete substitute for error handling?
3. Why should trace output be treated as sensitive?
4. What makes predictable temporary filenames risky?
5. Does quoting a user-supplied path guarantee it is authorized?
6. What does idempotent mean?
7. How should a script distinguish grep “no match” from an error?

### Answers

1. It checks shell syntax without running the script.
2. It has exceptions and context-dependent behavior; explicit checks may still be necessary.
3. It can print secrets, paths, or private input values.
4. Another process may guess or create the same path, leading to unsafe overwrites or access.
5. No. Quoting preserves argument boundaries; authorization and path validation are separate.
6. Repeating an operation produces the same intended state without harmful duplicate effects.
7. Inspect grep's exit code: 0 means match, 1 usually means no match, and larger values commonly mean error.

## 8. Hands-on challenge

Write a read-only script that requires one file argument, verifies it is a regular readable file, prints its line count, and reports errors to stderr. Use a practice file.

### Example solution

~~~bash
#!/usr/bin/env bash
set -u

if [ "$#" -ne 1 ]; then
    printf 'Usage: %s FILE\n' "$0" >&2
    exit 2
fi

file="$1"
if [ ! -f "$file" ] || [ ! -r "$file" ]; then
    printf 'Error: file is missing or unreadable: %s\n' "$file" >&2
    exit 1
fi

wc -l -- "$file"
~~~

On systems where wc does not support --, consult its manual and use a path form appropriate for the platform. Test with a missing file and a valid practice file.

## Key takeaways

- Validate assumptions and inputs before making changes.
- Check failures explicitly and distinguish expected conditions.
- Use bash -n to check syntax; use bash -x only with safe data.
- Temporary files and cleanup require deliberate handling.
- Inspect partial effects before rerunning scripts.

## Further reading

- [GNU Bash manual: The Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html)
- [GNU Bash manual: Bash Conditional Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
