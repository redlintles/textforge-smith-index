# slugify

Turns each line into a slug: lowercase, without accents, and with only letters, digits and hyphens.

```sh
echo "Olá, Mundo! Café & Cia." | txfs exec -p slugify
```

```text
ola-mundo-cafe-cia
```

Since it works line by line, a list of titles becomes a list of slugs in the same order.

## Limitations

- **Only the Latin alphabet survives.** Chinese, Arabic, Cyrillic and other scripts disappear, and so do emojis. A line with nothing else becomes an empty line.
- **Slugs may repeat.** "C++" and "C#" both become "c". The pipeline does not add numbers to tell them apart.
- **Symbols are not translated.** "&" does not become "and", and "50%" becomes "50".
- **An apostrophe becomes a hyphen**, as in "don-t".
- **There is no length limit.**
