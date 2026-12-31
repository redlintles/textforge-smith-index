# strip_markdown

Turns Markdown into plain text: headings, emphasis, quotes, code marks, links and images keep only their text. Lists stay as lists, always with `-`.

```sh
txfs exec -p strip_markdown -f README.md -o readme.txt
```

```text
# Title                        Title
See **the** [docs](x.md).      See the docs.
* item with `code`             - item with code
```

## Limitations

- **Addresses are dropped.** `[docs](x.md)` becomes "docs". A link written as `<https://...>` keeps the address, since it is the text.
- **Code is treated like text.** The fences go away and the lines stay, but a `*` or `_` around a word, or a `#` at the start of a line, is removed as if it were formatting. So is a backslash before a symbol. `snake_case` is safe.
- **Tables keep the `|` between cells.** Only the line of dashes is removed.
- **Inline HTML stays.** Run `strip_html` afterwards if you need to remove it, knowing that it also joins lines.
- **HTML entities stay**, such as `&copy;`.
- **Emphasis with a single `*` inside a word stays**, as in `2*3*4`, although Markdown would accept it.
- **A file that starts with `---` loses everything up to the next `---`**, because that is where the metadata goes.
- **Links written only as `[name]` keep the brackets**, because the pipeline cannot check that the name is defined elsewhere in the file.
