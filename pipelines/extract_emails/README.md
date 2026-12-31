# extract_emails

Finds every email address in a text and lists them one per line, without repetition, in the order they first appear.

```sh
echo "Write to Ana@Example.com or bob@test.org. (ana@example.com)" | txfs exec -p extract_emails
```

```text
ana@example.com
bob@test.org
```

## Limitations

- **Everything comes out in lowercase**, so that the same address written in two ways appears once.
- **Only Latin letters are recognized**, with or without accents. Addresses in other scripts are left out, and so are the ones with a quoted name or with rare symbols, such as `&`, before the `@`.
- **Disguised addresses are not found**, such as "ana at example dot com".
- **It does not check that an address exists**, only that it looks like one. `icon@2x.png` looks like one.
