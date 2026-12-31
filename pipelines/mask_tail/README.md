# mask_tail

Hides a list of values, such as cards, keys or account numbers, leaving only the end so that they can be recognized.

```sh
printf '4111111111111111\nsk_live_abc123\n' | txfs exec -p mask_tail
```

```text
************1111
**********c123
```

Lines with up to 4 characters are hidden completely, since their end would be everything. Spaces around the value are removed first, so that they do not take the place of the visible characters.

## Limitations

- **The length is still visible**, because each hidden character becomes one `*`.
- **Short values show too much.** Of 5 characters, only one is hidden. Do not use it on short passwords or PINs.
- **The whole line is one value.** In `key=value`, the name is hidden too, and in a table only the end of the last column stays.
- **Emojis and letters with separate accents count as more than one character.**
