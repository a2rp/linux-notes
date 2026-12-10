# Chapter 019: Text Processing with cut, sort, uniq, wc, and tr

## Goals

Use small command-line tools to count, select, sort, deduplicate, and translate text. Learn why input format assumptions matter and how to preserve the original file.

## 1. Prepare practice data

~~~bash
cat > people.txt <<'EOF'
Mina,blue
Raj,green
Mina,blue
Alex,red
EOF
~~~

This creates a small comma-separated example. Real CSV files can contain quoted commas, escaped characters, and newlines inside fields; simple cut is not a complete CSV parser.

## 2. Count with wc

~~~bash
wc people.txt
wc -l people.txt
wc -w people.txt
wc -c people.txt
~~~

wc reports line, word, and byte counts by default. Options request individual counts. Byte count is not always the same as character count for multibyte text.

Count lines from a pipeline:

~~~bash
cat people.txt | wc -l
~~~

A simpler form is wc -l < people.txt, which avoids printing the filename.

## 3. Select fields with cut

Select the first comma-delimited field:

~~~bash
cut -d ',' -f 1 people.txt
~~~

Select the second:

~~~bash
cut -d ',' -f 2 people.txt
~~~

cut works on simple delimiters and fixed character positions. It does not understand general quoted CSV syntax. For complex CSV, use a CSV-aware tool or programming language library.

## 4. Sort lines

~~~bash
sort people.txt
sort -t ',' -k 1,1 people.txt
~~~

The first command sorts full lines. The second uses comma as a field separator and sorts by the first field. Sort order can depend on locale. For repeatable machine output, choose a documented locale such as LC_ALL=C for that command, if appropriate.

Sorting does not modify the original unless output is redirected to a destination. Do not redirect back to the same file without understanding truncation behavior.

## 5. Remove adjacent duplicates with uniq

uniq removes repeated adjacent lines:

~~~bash
sort people.txt | uniq
~~~

Sorting first groups equal lines together. For counts:

~~~bash
sort people.txt | uniq -c
~~~

Some systems support sort -u for a similar outcome. Consult local manuals.

## 6. Translate characters with tr

Convert lowercase letters to uppercase:

~~~bash
printf '%s\n' 'Linux shell' | tr '[:lower:]' '[:upper:]'
~~~

Remove selected characters:

~~~bash
printf '%s\n' 'a-b-c' | tr -d '-'
~~~

tr processes streams of characters; it does not understand words, fields, or Unicode grapheme clusters in every way a user might expect.

## 7. Combine tools in a pipeline

Select colors, sort them, and count unique values:

~~~bash
cut -d ',' -f 2 people.txt | sort | uniq -c
~~~

Pipelines are readable when each step has one clear job. When debugging, run each part separately to inspect its output.

## 8. Exercises

Using people.txt:

1. Count its lines.
2. Print only the names.
3. Print unique full lines.
4. Count occurrences of each full line.
5. Why does uniq often follow sort?
6. Does cut -d ',' correctly parse every possible CSV file?
7. Convert the text Linux to uppercase using tr.

### Answers

1. wc -l people.txt prints 4.
2. cut -d ',' -f 1 people.txt.
3. sort people.txt | uniq.
4. sort people.txt | uniq -c.
5. uniq removes adjacent duplicates; sorting places identical lines next to each other.
6. No. Quoted commas and other CSV rules require a CSV-aware parser.
7. printf '%s\n' Linux | tr '[:lower:]' '[:upper:]'.

## 9. Hands-on challenge

From people.txt, produce a sorted list of unique color values and a count of how many records use each color. Preserve the source file.

### Example solution

~~~bash
cut -d ',' -f 2 people.txt | sort | uniq -c
~~~

This counts repeated colors after sorting. If your data includes quoted commas or inconsistent fields, use a real CSV parser instead.

## Key takeaways

- wc counts lines, words, and bytes.
- cut selects simple delimited or character fields but is not a full CSV parser.
- sort orders lines; locale can affect ordering.
- uniq removes adjacent duplicates, so sorting first is common.
- tr performs character-level translations on streams.
- Pipelines work best when each step is small and inspectable.

## Further reading

- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
- [GNU Coreutils: wc](https://www.gnu.org/software/coreutils/manual/html_node/wc-invocation.html)
- [GNU Coreutils: sort](https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html)
- [GNU Coreutils: cut](https://www.gnu.org/software/coreutils/manual/html_node/cut-invocation.html)
