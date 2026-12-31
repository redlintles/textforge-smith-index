# format_names

Fixes the names of a list, one per line, that came all in uppercase or all in lowercase.

```sh
printf "MARIA DA SILVA\njoão d'ávila\nANA-MARIA SOUZA II\n" | txfs exec -p format_names
```

```text
Maria da Silva
João D'Ávila
Ana-Maria Souza II
```

A name that already mixes both is taken as right, and only has the particles put in lowercase: "Maria Da Silva" becomes "Maria da Silva".

## Limitations

- **Mixed names are not corrected.** "José SILVA" stays as it is.
- **Only the Portuguese particles are known** (da, de, do, das, dos, e). "VINCENT VAN GOGH" becomes "Vincent Van Gogh".
- **Some capitals cannot be guessed.** "RONALD MCDONALD" becomes "Ronald Mcdonald", and "JB SMITH" becomes "Jb Smith".
- **Only the numerals II, III and IV at the end stay in uppercase.**
- **At most four letters after an apostrophe or a hyphen are capitalized** in each name.
- **The whole line is one name.** Do not use it on a table with other columns.
