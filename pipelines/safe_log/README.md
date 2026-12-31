# safe_log

Prepares a log to be shared, in an issue or a chat: it removes the terminal colors and replaces emails, phone numbers, cards, CPFs and CNPJs with labels.

```sh
txfs exec -p safe_log -f app.log -o shareable.log
```

It is `strip_ansi` followed by `mask_pii`. The order matters, because a color code in the middle of a number would keep it from being recognized.

## Limitations

**It reduces the risk, but does not guarantee anonymity. Read the result before sharing it.**

Those of [mask_pii](../mask_pii) and [strip_ansi](../strip_ansi) apply here:

- **Names, addresses, birth dates, passwords and keys are not masked.** Logs often have tokens, so look for them.
- **Phone numbers from other countries need the `+`**, and a CNPJ without punctuation stays.
- **It looks at the format only.** A 16-digit identifier is masked as a card.
- **Carriage returns stay**, so progress bars leave every step they drew.
