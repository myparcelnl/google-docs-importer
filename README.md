# Google Docs importer

The Google Docs importer is a command line tool and a JavaScript library. It reads a sheet
from a Google Sheets spreadsheet and writes one JSON file for each value column. With one
column for each language, you can keep the translations of your project in a spreadsheet.
MyParcel uses it for the translations of its open source projects.

## Installation

```shell
npm install --save-dev @myparcel-dev/google-docs-importer
```

The package is an ES module. `engines` in [`package.json`](package.json) sets the Node.js
version that it needs.

## Sheet access

The importer sends no credentials to Google. Share the spreadsheet so that anyone with the
link can view it.

## Sheet format

The first row holds the names of the columns. Give each column a name, and do not leave an
empty column between two named columns. The first column holds the keys. Each next column
holds the values for one JSON file, and its name is the name of that file.

| key            | nl_NL | en_GB |
| -------------- | ----- | ----- |
| my_translation | woord | word  |

This sheet gives `nl_NL.json`:

```json
{
  "my_translation": "woord",
  "lang": "nl_NL"
}
```

It also gives `en_GB.json`:

```json
{
  "my_translation": "word",
  "lang": "en_GB"
}
```

The `lang` entry holds the name of the column. The `--columnKey` option changes the name of
this entry.

A file leaves out a key when the cell of that key is empty in its column. A row with the key `key`
is skipped.

### Namespaces

To group the keys, name the first column `namespace`. The second column then holds the
keys. A key with an empty namespace goes in the group `default`.

| namespace    | key            | nl    |
| ------------ | -------------- | ----- |
| my_namespace | my_translation | woord |

This sheet gives `nl.json`:

```json
{
  "my_namespace": {
    "my_translation": "woord"
  },
  "lang": "nl"
}
```

## Command line usage

```shell
npx google-docs-importer --documentId <document-id> --sheetId <sheet-id>
```

The URL of a sheet has the form
`https://docs.google.com/spreadsheets/d/<document-id>/edit#gid=<sheet-id>`.

| Option         | Alias | Default        | Description                                                 |
| -------------- | ----- | -------------- | ----------------------------------------------------------- |
| `--documentId` | `-d`  |                | ID of the spreadsheet. Required, as option or variable.     |
| `--sheetId`    | `-s`  | `0`            | ID of the sheet in the spreadsheet (`gid`).                 |
| `--output`     | `-o`  | `translations` | Output directory.                                           |
| `--columnKey`  | `-c`  | `lang`         | Name of the entry with the column name. `""` leaves it out. |
| `--prefix`     | `-p`  |                | Text to put before each key. Namespaces do not get it.      |
| `--envFile`    | `-e`  | `.env`         | File with environment variables.                            |
| `--verbose`    | `-v`  |                | `-vv` also logs each column and each file that it writes.   |

The command reads these environment variables, also from the file of `--envFile`. An option
has priority over its variable.

| Variable             | Option         |
| -------------------- | -------------- |
| `GOOGLE_DOCUMENT_ID` | `--documentId` |
| `KEY_PREFIX`         | `--prefix`     |

## Output files

The importer writes `<output directory>/<column name>.json`. It creates the directory when
it does not exist, and it replaces a file that has the same name.

## Usage from code

`importSheet` takes a config, a logger and a verbosity level:

```js
import {
  createConfig,
  createDebugger,
  importSheet,
} from "@myparcel-dev/google-docs-importer";

await importSheet({
  config: createConfig({
    documentId: "<document-id>",
    sheetId: "0",
    outputDir: "translations",
  }),
  debug: createDebugger({ enabled: true }),
  verbosity: 0,
});
```

Pass `sheetId` as a string. `createConfig` also accepts `columnKey`, `prefix` and
`filenamePrefix`. `filenamePrefix` is put before the name of each file.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open an issue or a pull request.
