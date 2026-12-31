# format_cpf

Turns `12345678909` into `123.456.789-09`, in a list with one number per line, such as a column copied from a spreadsheet.

```sh
printf '12345678909\n98765432100\n' | txfs exec -p format_cpf
```

```text
123.456.789-09
987.654.321-00
```

## Limitations

- **The line must have the 11 digits and nothing else.** Lines with other text, spaces, or an already formatted CPF stay as they are.
- **A CPF that lost its zeros at the start stays as it is.** Spreadsheets drop them, leaving 10 digits or fewer. The pipeline does not guess.
- **It does not check the number.** The check digits are not verified, and a mobile number with its area code also has 11 digits, so it would be formatted as a CPF.
