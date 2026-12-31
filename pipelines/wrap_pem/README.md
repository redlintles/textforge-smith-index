# wrap_pem

Keys and certificates in the PEM format have 64 characters per line. This pipeline breaks a long base64 text that way.

```sh
base64 -w0 key.der | txfs exec -p wrap_pem
```

It uses the read mode `chunk-64`: `txf` hands it 64 characters at a time, and the pipeline only adds the line break. The file is never loaded whole, so its size does not matter.

## Limitations

- **The base64 must be in a single line.** A line break in the middle counts as one of the 64 characters. It is removed, so the result is still the same base64, but the lines come out uneven. A single one at the end of the file is fine.
- **The BEGIN and END lines are not added.** Do not include them in the input either, or they are broken like the rest.
- **It does not check the content.** Any text is broken every 64 characters, and loses its spaces.
