# html_to_text

Extracts the text of an HTML page and leaves it ready to use: without tags, with plain quotes and spaces, and without extra blank lines.

```sh
curl -s https://example.com | txfs exec -p html_to_text
```

It is `strip_html`, `fix_typography` and `clean_whitespace`, in this order. Use `strip_html` alone if you want to keep the original quotes and invisible characters.

## Limitations

Those of [strip_html](../strip_html), [fix_typography](../fix_typography) and [clean_whitespace](../clean_whitespace) apply here:

- **Spaces are not preserved**, not even inside `<pre>`, so code loses its lines and indentation.
- **Links and images lose their data**: addresses and `alt` texts are dropped.
- **It does not run the page.** Text created by JavaScript does not appear.
- **It is not a sanitizer.** `&lt;script&gt;` becomes `<script>` in the result.
- **Direction marks are removed**, and dashes and angle quotes stay.
