# strip_ansi

Removes the escape codes that programs use for colors, cursor movements, window titles and links, so that a saved terminal output can be read, searched and compared.

```sh
npm test --color=always 2>&1 | txfs exec -p strip_ansi -o test.log
```

Backspaces are applied too, so the bold and underlined text of `man` comes out clean.

It works line by line, so it can stay at the end of a long-running command.

## Limitations

- **Carriage returns stay.** A progress bar rewrites the same line many times with `\r`, and all the steps remain in the result.
- **Cursor movements are removed, not executed.** The output of full-screen programs, such as `vim` or `top`, comes out scrambled.
- **A window title or link split over two lines is not recognized.** Its text stays.
