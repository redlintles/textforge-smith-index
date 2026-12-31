# unwrap_pdf

Text copied from a PDF has a line break at the end of every printed line. This pipeline joins those lines, puts words cut by a hyphen back together, and keeps the breaks between paragraphs and before list items.

```sh
txfs exec -p unwrap_pdf -f copied.txt -o text.txt
```

```text
This is an exam-            This is an example of text.
ple of
text.              becomes
                            Another paragraph.
Another paragraph.
```

## Limitations

- **Real hyphens at the end of a line are lost.** "well-" followed by "known" becomes "wellknown", because it looks just like a cut word. Hyphens in the middle of a line are safe.
- **Paragraphs need a blank line between them.** Without one, they become a single paragraph. For the same reason, code, poems, addresses and tables are ruined.
- **A line that looks like a list item starts a new line.** It is one if it begins with `-`, `*`, `•` or a similar bullet, or with `1.`, `1)`, `(1)`, `a)` or `(a)`, followed by a space.
- **Headers, footers and page numbers stay in the middle of the text**, and columns copied out of order stay out of order.
