# clean_whitespace

Tidies the whitespace of a text file without touching its content: Windows line endings become `\n`, spaces at the end of lines disappear, several blank lines become one, and the file ends with exactly one line break.

```sh
txfs exec -p clean_whitespace -f notes.txt -o clean.txt
```

## Limitations

- **Markdown line breaks are lost.** Two spaces at the end of a line mean a line break in Markdown, and this pipeline removes them. Use `\` or `<br>` there instead.
- **Only the ends of lines are cleaned.** Indentation, tabs and repeated spaces inside a line stay as they are.
- **Blank lines inside code or quoted text are reduced too.** The pipeline does not know what the text means.
