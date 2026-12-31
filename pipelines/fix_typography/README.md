# fix_typography

Turns the characters that word processors and web pages insert into the ones on your keyboard. Useful before pasting text into code, a terminal or a configuration file, and before searching or comparing texts.

```sh
echo "“It’s here…”" | txfs exec -p fix_typography
```

```text
"It's here..."
```

It replaces curly quotes, the ellipsis, the typographic hyphens, the minus sign and special spaces (such as the non-breaking one), and removes zero width spaces, BOMs, soft hyphens and direction marks.

## Limitations

- **Dashes stay.** En and em dashes (– —) have a meaning of their own, and so do angle quotes (« »).
- **Direction marks are removed.** They are rare, but in Arabic or Hebrew mixed with Latin text they can change the order in which the text is displayed.
- **Zero width joiners stay.** Emojis and some scripts need them.
