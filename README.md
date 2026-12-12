# tool-tasting-data

Factual metadata for 110 directory tools, published as a small open dataset under CC0 1.0. Use it freely — copy, modify and distribute, even commercially, without asking permission.

Source directory: [Tool Tasting — dir.newkwlab.com](https://dir.newkwlab.com/?utm_source=github&utm_medium=referral&utm_campaign=20261213-cc0-readme)

The directory's same-sample tests (the evidence layer) live on the site, not in this repo:

- Issue 01 — bulk image resizers without sign-up: https://dir.newkwlab.com/tests/product-image-resizers/
- Issue 02 — compress a batch to 200KB, keep filenames: https://dir.newkwlab.com/tests/compress-to-200kb/
- Issue 03 — background removal after remove.bg shut down: https://dir.newkwlab.com/tests/background-removal/

## Files

- `tools.json` — 110 directory-tool records as a JSON array.
- `tools.csv` — the same 110 records in CSV (header row plus 110 data rows, same order).
- `LICENSE` — CC0 1.0 Universal.

## Fields

| Field | Meaning |
| --- | --- |
| `name` | Tool name |
| `category` | Directory category (`image`, `text-writing`, `developer`, `productivity`, `marketing`, `audio-video`) |
| `pricing` | Pricing model (`Free`, `Freemium` or `Paid`) |
| `url` | Tool homepage |
| `tagline` | Short factual description |

Category counts in the current snapshot: image 23, text-writing 19, developer 19, productivity 18, audio-video 16, marketing 15. Pricing counts: Freemium 85, Paid 16, Free 9.

## Notes

Records contain factual metadata only (names, categories, pricing models, URLs and short taglines) — no verdicts, no rankings, no affiliate links. Test verdicts and evidence stay at Tool Tasting; this repo is the factual layer only. Pricing and features change over time; check each tool's official homepage for current terms.

## Contribute

Add or correct a tool: fork, edit `tools.json` and `tools.csv` (keep both in sync, same field order), open a PR. Factual fields only — name, category, pricing model, official URL, one-line tagline. No affiliate links, no marketing copy; verdicts are not accepted here, they come from same-sample tests at dir.newkwlab.com. By contributing you release your contribution under CC0 1.0.

## License

CC0 1.0 Universal — see `LICENSE`.
