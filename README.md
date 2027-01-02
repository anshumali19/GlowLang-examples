# GlowLang Examples

Small, complete programs that show how to build things with
[GlowLang](https://github.com/anshumali19/GlowLang-core). The original examples use words added in
GlowLang 1.17.1, such as `give back` and `loop when`, so they need that version or newer.
The new report examples need **1.17.6**. Run each program from its own directory. Use the runtime, bundled libraries and package manager from
the same core build.

| Example | What it shows | Needs |
|---------|---------------|-------|
| [`reports/workbook.glow`](reports/workbook.glow) | Export records to an Excel sheet | GlowLang 1.17.6 |
| [`reports/compress.glow`](reports/compress.glow) | Pack a report and unpack it with a 1 KiB limit | GlowLang 1.17.6 |
| [`reports/draft.glow`](reports/draft.glow) | Prepare a mail attachment offline | GlowLang 1.17.6 |
| [`http_server`](http_server) | A web server with routes, using the built-in `http` module and a `blueprint` | — |
| [`json_parser`](json_parser) | `json.parse` / `json.stringify`, path queries and pretty-printing | `gdu install json` |
| [`db_connector`](db_connector) | Creating, filling and querying a SQLite database | `gdu install database` |
| [`ai_example`](ai_example) | Matrix multiplication and a small neural network | `gdu install ai` |
| [`ai_example/csv_ai_training.glow`](ai_example/csv_ai_training.glow) | Displays the CSV, then fits a linear model to three age and target pairs defined in the script | — |
| [`flagship_showcase`](flagship_showcase) | Native modules together: JSON, BLAKE3, INT4 weights, socket polling, PNG headers | — |

## Running an example

```bash
cd json_parser
gdu install json            # only for examples that need a package
glowlang run app.glow
```

`gdu install` puts the package in `.glow_pkg/` inside the example folder, where `use "json"`
finds it.

## Report examples in 1.17.6

Run these from the repository root in a fresh checkout.

```bash
cd reports
glowlang run workbook.glow
glowlang run compress.glow
glowlang run draft.glow
```

The workbook contains an Orders sheet with two records. Move `orders.xlsx` before
running the example again because `excel.write` refuses to overwrite it.
The gzip example prints `Tea,12.50`. The default output limit is 64 MiB.
The mail example prints `Daily orders orders.csv.gz` without connecting to a server.
To deliver a draft, `mail.send(server, note)` needs an SMTP server configuration.

## What to check

- The JSON example prints `Country: India` before the formatted JSON.
- Run the database example in a folder without an existing `users.db`.
  It drops the users table, reports two users older than 28 and deletes
  the database file on completion.
- The matrix product is `[2, 4, 6, 8]`. Run `glowlang run csv_ai_training.glow`
  separately in `ai_example`. Changing the CSV changes the displayed
  table. The training values come from the tensor assignments.
- In `flagship_showcase`, run `glowlang run enterprise_sovereign_pipeline.glow`.
  It reads dimensions of 1920 by 1080 from a constructed PNG header.
- See the [HTTP instructions](http_server/README.md) to start and stop the server.

## Installing GlowLang

* **Pre-built:** download an archive from the
  [Releases page](https://github.com/anshumali19/GlowLang-packages/releases), or run
  `gdu install glowlang`. Releases can lag behind the source.
* **From source** (newest): clone [GlowLang-core](https://github.com/anshumali19/GlowLang-core)
  and run `make` (Linux/macOS) or `.\build.bat` (Windows). The examples that use bundled
  libraries (`dataframe`, `glowtorch`, `tensor_utils`) need the `lib/` folder that comes with
  GlowLang next to the `glowlang` binary.

To build only `gdu`, run `make tools` in GlowLang-core. [`gdu`](gdu/GDU_DESIGN.md) holds a copy of its
source from GlowLang 1.17.8, with the signed registry check.

## Contributing

New examples are welcome: keep them small, make sure they run with the current build, and
describe only what the code really does. See
[CONTRIBUTING.md in GlowLang-core](https://github.com/anshumali19/GlowLang-core/blob/main/CONTRIBUTING.md).
