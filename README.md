# RailTally community catalog: data

The open data behind the [RailTally community catalog](https://catalog.railtally.app): model railroad products (catalog number, maker, scale, road name and number, car type or locomotive model, release, barcodes). [RailTally](https://railtally.com) uses it to fill in items you add, and anyone can download, fork or reuse it.

This repository is updated automatically. The catalog writes a fresh export every night (03:00 UTC), and a commit appears here only on nights when products changed. The same files are served live at `https://catalog.railtally.app/exports/v1/`.

## What's in it

```
v1/
  manifest.json          date, product counts, files with sizes and SHA-256 checksums, licences
  CREDITS.md             who to credit for CC BY products
  cc0/all.jsonl.gz       every CC0 product
  cc0/<scale>.jsonl.gz   the same, one file per scale (n.jsonl.gz, ho.jsonl.gz, ...)
  cc-by/...              CC BY 4.0 products, same layout
```

Each `.jsonl.gz` file is gzip-compressed [JSON Lines](https://jsonlines.org/): one product per line. `v1` is the format version; a breaking change to the format would go into `v2/` next to it.

## Licences

- **`cc0/`**: dedicated to the public domain ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)). Use it for anything; no credit needed. Facts entered by the community are always CC0.
- **`cc-by/`**: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), usually a manufacturer's own list shared with permission. You may use it for anything, but when you share it, credit the source named in each product's `credit` field and in `CREDITS.md`.

Keep the two apart if you need to know what came from where: every product also carries its own `licence` and `credit` fields.

## Corrections

Found a wrong catalog number or a missing product? Tell us through [RailTally's issue tracker](https://github.com/RailTally/railtally/issues). Changes made here directly are overwritten by the next export.

The RailTally name and logo are trademarks of Benjamin Caswell (see [BRANDING.md](https://github.com/RailTally/railtally/blob/main/BRANDING.md)); the data itself is under the licences above.
