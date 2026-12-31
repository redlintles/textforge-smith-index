# strip_html

Turns HTML into plain text: removes tags, comments, scripts, styles and the `<head>`, decodes entities such as `&amp;`, and keeps paragraphs, line breaks and list items apart.

```sh
echo "<h1>Hello</h1><p>Tom &amp; <b>Ana</b></p><ul><li>one<li>two</ul>" | txfs exec -p strip_html
```

```text
Hello

Tom & Ana

- one
- two
```

## Limitations

- **Spaces are not preserved.** Repeated spaces and line breaks become one, as in a browser, but that also happens inside `<pre>`, so code loses its lines and indentation.
- **Links and images lose their data.** Only the visible text of a link stays; its address does not. The `alt` text of images is dropped.
- **Tables become lines** with the cells separated by a space.
- **It does not run the page.** Text created by JavaScript does not appear, and text hidden by CSS does.
- **Most entities need their `;`.** Only the most common ones, such as `&nbsp` and `&amp`, are accepted without it.
- **It is not a sanitizer.** `&lt;script&gt;` becomes `<script>` in the result, so do not put the result inside another HTML page without escaping it.
