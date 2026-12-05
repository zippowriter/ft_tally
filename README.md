# ft_tally

[日本語](README.ja.md)

ft_tally filters, groups, and summarizes CSV data. The command-line interface (CLI) outputs results as a table or JSON. The browser viewer updates the results as you change the grouping and aggregation settings. Both use the same JavaScript modules for data processing.

## Quick start

The CLI requires Node.js LTS (v22 or later). It runs without installing packages or building the project. Run the following commands from the repository root.

Save this sample as `views.csv`.

```csv
genre,device,minutes
anime,tv,40
drama,tv,25
anime,tv,15
news,mobile,10
```

Filter for TV views, sum the viewing minutes by genre, and sort the totals from highest to lowest.

```sh
node bin/ft_tally.js views.csv --where device=tv --group-by genre \
  --sum minutes --sort sum_minutes:desc
```

```text
genre  sum_minutes
anime           55
drama           25
```

## CLI

```text
node bin/ft_tally.js <file.csv> [options]
```

| Option | Description |
| --- | --- |
| `--where col=value` | Keep rows where the column equals the specified value. Repeat this option to require all conditions to match. Comparisons use the values after type conversion. |
| `--group-by col` | Group rows by a column's values. With an aggregate and no grouping column, all matching rows are aggregated together. |
| `--count` | Write the row count to the `count` column. |
| `--sum col` / `--avg col` / `--min col` / `--max col` | Calculate the sum, average, minimum, or maximum of a numeric column. Missing values are excluded. The output column is usually named after the operation and input column, such as `sum_minutes`. |
| `--sort col:asc` / `--sort col:desc` | Sort an output column in ascending or descending order. To sort by an aggregate, use its output column name. |
| `--limit n` | Return up to the first `n` rows. |
| `--format table` / `--format json` | Write a table (default) or pretty-printed JSON to standard output. |

Unreadable files, malformed CSV, unknown columns, and invalid options produce an error on standard error and an exit status of `1`.

## Browser viewer

Use the latest version of Chrome or Firefox. Serve the repository root with a local static HTTP server. If Python 3 is available, run the following command.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

1. [Open the viewer](http://127.0.0.1:8000/web/).
2. Choose `views.csv` in the CSV file picker labeled **CSV ファイル**.
3. Select `genre` under **グループ化列** (group by), **合計** (sum) under **集計方法** (aggregation), and `minutes` under **集計列** (aggregate column). The table updates as you change the settings.
4. Click a column header to toggle between ascending and descending order.

The viewer reads the CSV in the browser and displays file and aggregation errors on the page.

## CSV format

- Use UTF-8, separate fields with commas, and put the column names on the first line. Both LF and CRLF line endings are supported.
- Enclose fields containing commas or line breaks in double quotes. Write a literal double quote inside a quoted field as `""`.
- Empty or whitespace-only fields become `null`. Values such as `42` and `1e3` become numbers, and `true` and `false` become booleans. Other values remain strings.
- Errors for unclosed quotes or rows with a different number of fields from the header include the line number.

## Development and testing

| Path | Purpose |
| --- | --- |
| [`src/core/`](src/core/) | CSV parsing, type inference, querying, and aggregation |
| [`bin/ft_tally.js`](bin/ft_tally.js) | CLI argument parsing, file reading, and output |
| [`web/`](web/) | Browser viewer interface and interactions |
| [`test/`](test/) | Core, CLI, and viewer tests |

```sh
node --test
```

To include the browser tests, set `FT_TALLY_CHROME` to the path of the Chrome executable. Without this variable, the browser tests are skipped.

```sh
FT_TALLY_CHROME="/path/to/chrome" node --test
```

For the feature requirements and implementation constraints, see the [assignment specification (Japanese)](docs/ft_tally.md).
