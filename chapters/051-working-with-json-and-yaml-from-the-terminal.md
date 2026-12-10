# Chapter 051: Working with JSON and YAML from the Terminal

## Goals

Recognize JSON and YAML structure, validate documents, query JSON with jq, understand YAML parser variation, and avoid editing machine configuration without review.

## 1. Structured data

JSON represents objects, arrays, strings, numbers, booleans, and null. YAML represents similar data with indentation-based structure. These formats are commonly used in APIs, configuration, and automation.

Example JSON:

~~~json
{
  "name": "Linux",
  "versions": [1, 2, 3],
  "active": true
}
~~~

Similar YAML:

~~~yaml
name: Linux
versions:
  - 1
  - 2
  - 3
active: true
~~~

Indentation matters in YAML. Tabs are generally not used for indentation.

## 2. Validate JSON

If jq is installed, validate a JSON file by parsing it:

~~~bash
jq . sample.json
~~~

jq prints formatted JSON and reports syntax errors. Check the exit status in scripts. Do not overwrite the source while testing transformations.

## 3. Query JSON with jq

Extract a property:

~~~bash
jq '.name' sample.json
~~~

Select an array:

~~~bash
jq '.versions[]' sample.json
~~~

Produce compact output:

~~~bash
jq -c '.versions[]' sample.json
~~~

A jq filter is its own expression language. Quote filters so the shell does not interpret their special characters.

## 4. YAML tools

YAML can be parsed with tools such as yq, but multiple programs use the name yq with different syntax. Identify the exact implementation and version before copying commands. Some tools convert YAML to JSON; others use jq-like expressions.

Do not use grep or sed as a general YAML parser. Indentation, quoting, multiline values, anchors, and types make structured formats more complex than simple text.

## 5. Safe editing workflow

1. Make a backup or use version control.
2. Validate the original.
3. Transform to a separate output file.
4. Review the diff and resulting structure.
5. Validate the result with the same parser.
6. Apply it only after confirming the target application expects that schema.

A syntactically valid file can still be semantically wrong for the application.

## 6. Exercises

1. In JSON, what do square brackets represent?
2. Why is indentation important in YAML?
3. What does jq . sample.json do?
4. Why quote a jq filter in the shell?
5. Can grep reliably parse arbitrary YAML?
6. What is the difference between syntax validity and application correctness?
7. Why should transformed output be written separately during practice?

### Answers

1. An array.
2. Indentation describes nesting and structure.
3. It parses and pretty-prints JSON.
4. To prevent shell interpretation of characters in the filter.
5. No. YAML has structure and features that require a parser.
6. Syntax validity means the document follows the format; application correctness means it has the expected schema and values.
7. To preserve the original and review the result before replacement.

## 8. Hands-on challenge

Create a small JSON file, validate it, extract its name and each version with jq, and save a transformed copy separately. Do not modify system configuration.

### Example solution

~~~bash
cat > sample.json <<'EOF'
{"name":"Linux","versions":[1,2,3],"active":true}
EOF
jq . sample.json
jq '.name' sample.json
jq '.versions[]' sample.json
jq '.active = false' sample.json > sample-updated.json
jq . sample-updated.json
~~~

If jq is unavailable, note that and consult official installation instructions. Do not install tools on a managed system without permission.

## Key takeaways

- JSON and YAML are structured formats, not merely text conventions.
- jq parses JSON and supports queries and transformations.
- yq implementations differ; verify the exact tool.
- Text substitutions do not replace a structured-data parser.
- Validate syntax and application schema before deployment.

## Further reading

- [jq manual](https://jqlang.org/manual/)
- [YAML specification](https://yaml.org/spec/)
- [JSON specification: RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
