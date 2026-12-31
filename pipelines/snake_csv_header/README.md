# snake_csv_header

Prepares the column names of a CSV for a database or for code, without touching the data.

```sh
txfs exec -p snake_csv_header -f customers.csv -o clean.csv
```

```text
First Name,Último Acesso,"Total, net",userID      first_name,ultimo_acesso,total_net,user_id
Ana Lima,2026-01-02,"1,50",A7                becomes  Ana Lima,2026-01-02,"1,50",A7
```

It accepts commas, semicolons, tabs and `|` as separators, without having to be told which. A separator inside quotes is part of the name.

## Limitations

- **A name can disappear.** Symbols and other alphabets are removed, so "%" or "名前" leaves an empty name. The number of columns stays the same.
- **Names can repeat.** "Price ($)" and "Price (€)" both become "price".
- **Any of the four separators counts.** In a file separated by commas, a name such as `Yes|No` without quotes keeps the `|`.
- **The header is the first line.** If the file starts with a title or a blank line, that is the line that changes. A name with a line break inside the quotes is not supported.
- **Runs of capitals stay together**: "HTTPServer" becomes "httpserver".
