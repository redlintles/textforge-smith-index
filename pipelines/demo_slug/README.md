# demo_slug

Demonstration pipeline for textforge-smith. It cleans up the spaces in the text, capitalizes the first letter and adds a signature at the end.

```sh
echo "red   Orange" | txfs exec -p demo_slug
```

```text
Red Orange — processed by TextForge!!
```

## Limitations

- **It joins everything into one line.** Line breaks, tabs and repeated spaces become a single space. Do not use it on text whose lines matter.
- **Only the first letter changes.** The other words stay as they are, and "ÉLAN" is still "ÉLAN".
- **An empty input does not stay empty.** The result is only the signature.
- **It is made for the `all` mode.** In `line`, every line gets its own signature, even the empty ones.
