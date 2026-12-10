# Chapter 020: sed, awk, and Practical Text Transforms

## Goals

Learn basic stream editing with sed, field processing with awk, how to preview transformations, and why complex data formats need dedicated parsers.

## 1. Practice data and safe output

Use a small text file:

~~~bash
cat > inventory.txt <<'EOF'
item,quantity
notebook,4
pen,12
folder,3
EOF
~~~

Transformations below print to the terminal or write to a separate file. Do not overwrite valuable data until you have inspected the result.

## 2. sed: stream editor

sed processes text line by line. Print selected lines without printing all others:

~~~bash
sed -n '1p' inventory.txt
sed -n '2,3p' inventory.txt
~~~

Replace text in output:

~~~bash
sed 's/pen/pencil/' inventory.txt
~~~

The substitution form is s/old/new/. By default, the first match on each line is replaced. Add g after the final delimiter to replace every match on a line:

~~~bash
printf '%s\n' 'red red blue' | sed 's/red/green/g'
~~~

sed output goes to standard output. Save it separately:

~~~bash
sed 's/pen/pencil/' inventory.txt > inventory-edited.txt
~~~

Some sed implementations offer in-place editing with -i, but option syntax and backup behavior vary. Use it only after checking the manual and keeping a backup.

## 3. awk: records and fields

awk reads records, commonly lines, and splits them into fields. By default, fields are separated by whitespace. The variable $1 refers to the first field, $2 to the second, and $0 to the whole record.

~~~bash
awk '{ print $1 }' words.txt
~~~

For comma-separated data in this simple example:

~~~bash
awk -F, '{ print $1, $2 }' inventory.txt
~~~

-F sets the input field separator. awk prints a space between values by default. This basic split is not a full CSV parser; quoted commas need a CSV-aware tool.

Skip the header and print names with quantities:

~~~bash
awk -F, 'NR > 1 { print $1, $2 }' inventory.txt
~~~

NR is the current record number.

## 4. Conditions and calculations

Print rows whose quantity is greater than 3:

~~~bash
awk -F, 'NR > 1 && $2 > 3 { print $1, $2 }' inventory.txt
~~~

awk treats numeric-looking fields as numbers in numeric comparisons, but malformed input requires validation. Do not assume a file is well-formed just because one example works.

## 5. Combine tools

Find inventory rows containing a letter pattern, then select fields:

~~~bash
grep -i 'p' inventory.txt | awk -F, '{ print $1 }'
~~~

For a real workflow, decide whether awk can do the filtering itself. Fewer commands can make a pipeline simpler, but clarity is more important than minimizing command count.

## 6. Regular-expression details

sed and awk use regular expressions for pattern matching. Syntax has common foundations but can differ between basic and extended forms. Anchors such as ^ and $ match the start and end of a line. A dot generally matches one character. Escape special characters when you need them literally.

Test patterns with sample input before applying them to important files.

## 7. Exercises

Using inventory.txt:

1. Print only its first line using sed.
2. Replace pen with pencil in displayed output.
3. Use awk to print the first field of each line.
4. Skip the header and print items with quantity greater than 3.
5. Why is -F, used with awk?
6. Why should sed output go to a separate file during practice?
7. Can this simple awk split handle every CSV file?

### Answers

1. sed -n '1p' inventory.txt.
2. sed 's/pen/pencil/' inventory.txt.
3. awk -F, '{ print $1 }' inventory.txt.
4. awk -F, 'NR > 1 && $2 > 3 { print $1, $2 }' inventory.txt.
5. It sets the input field separator to a comma.
6. So the source remains unchanged and the result can be inspected before replacement.
7. No. Quoted fields containing commas and other CSV rules require a CSV-aware parser.

## 8. Hands-on challenge

Create a small comma-separated inventory file. Use awk to show only items with quantity at least 5, and use sed to change the displayed word “item” to “product” without modifying the original file.

### Example solution

~~~bash
awk -F, 'NR > 1 && $2 >= 5 { print $1, $2 }' inventory.txt
sed 's/^item,/product,/' inventory.txt
~~~

The first command filters rows. The second prints transformed output only. Check the original with cat afterward to confirm it was not changed.

## Key takeaways

- sed edits streams and can select or substitute text.
- awk is useful for records, fields, conditions, and small calculations.
- Write transformations to a separate destination while learning.
- Delimited-text examples are not full CSV parsers.
- Validate input before using text transforms in automation.

## Further reading

- [GNU sed manual](https://www.gnu.org/software/sed/manual/)
- [GNU awk manual](https://www.gnu.org/software/gawk/manual/)
- [GNU Coreutils manual](https://www.gnu.org/software/coreutils/manual/)
