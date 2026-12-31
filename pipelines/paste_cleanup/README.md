# paste_cleanup

Makes text copied from a PDF or a word processor usable again: joins the broken lines of each paragraph, replaces curly quotes, special spaces and invisible characters with plain ones, and removes extra whitespace.

```sh
txfs exec -p paste_cleanup -f pasted.txt -o text.txt
```

It is `unwrap_pdf`, `fix_typography` and `clean_whitespace`, in this order.

## Limitations

Those of [unwrap_pdf](../unwrap_pdf), [fix_typography](../fix_typography) and [clean_whitespace](../clean_whitespace) apply here:

- **Every line of a paragraph is joined.** Code, poems, addresses and tables are ruined, and paragraphs need a blank line between them.
- **Real hyphens at the end of a line are lost.** "well-" followed by "known" becomes "wellknown".
- **Headers, footers and page numbers stay** in the middle of the text.
- **Dashes and angle quotes stay**, and direction marks are removed.
- **Repeated spaces inside a line stay.**
