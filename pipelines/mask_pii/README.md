# mask_pii

Replaces personal data with labels, to make a log or a message safer to share. It recognizes emails, phone numbers, payment cards and the Brazilian CPF and CNPJ documents.

```sh
echo "Ana, ana@example.com, 123.456.789-09, (11) 91234-5678" | txfs exec -p mask_pii
```

```text
Ana, [EMAIL], [CPF], [PHONE]
```

| Label | What it replaces |
|---|---|
| `[EMAIL]` | email addresses |
| `[CPF]` | `123.456.789-09` or `123456789-09` |
| `[CNPJ]` | `12.345.678/0001-95`, also with letters |
| `[CARD]` | 16 digits together or in groups of four, and the 15 of American Express |
| `[PHONE]` | numbers that start with `+`, and Brazilian ones with an area code or starting with 55 |
| `[CPF_OR_PHONE]` | 11 digits in a row, which could be either |

## Limitations

**It reduces the risk, but does not guarantee anonymity. Read the result before sharing it.**

- **Names, addresses, birth dates, passwords and keys are not masked.**
- **Phone numbers from other countries need the `+`.** `555-123-4567` stays. So does a Brazilian number without an area code.
- **A CNPJ without punctuation (14 digits) stays**, because many identifiers have 14 digits.
- **It looks at the format, not at the check digits.** A 16-digit order number is masked as a card, and a mistyped CPF is masked as well.
- **Cards with 13, 14 or 19 digits**, which are rare, stay.
- **A signed number can be taken for a phone**, such as `+12345678`.
- **A number split over two lines is not recognized.**
