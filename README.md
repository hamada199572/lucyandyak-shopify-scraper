# Lucy & Yak Product Data Extractor

## The problem and the solution

The client needs product catalog data in a structured format that is easy to review, analyze, and reuse. Collecting product details manually takes time, and extracting them from storefront HTML can break when page layouts change.

This Python project reads publicly available product data from the Shopify JSON endpoint, standardizes product and variant fields, and saves each product as a separate JSON line. It supports repeat runs by skipping product IDs already in the output, and uses request delays and retries for network errors and rate limits.

> The extractor reads publicly available data from the Lucy & Yak storefront. Results depend on the storefront endpoint and network connection being available at runtime.

## Run with one command on Windows

Install Python 3.10 or later, open PowerShell in the project folder, and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\run.ps1
```

The script creates a `.venv` virtual environment if needed, installs the dependency listed in `requirements.txt`, and starts the catalog extraction.

## Output files

- `data/processed/products_cleaned.jsonl` — cleaned product records, one product per line.
- `logs/scraper.log` — run progress and error logs.

By default, new products are appended and IDs already in the output file are skipped. To rebuild the output file from scratch, run:

```powershell
.\.venv\Scripts\python.exe -m src.main --overwrite
```

To limit a run to two pages:

```powershell
.\.venv\Scripts\python.exe -m src.main --max-pages 2
```

## Screenshots from a live run

The screenshots below document a successful run on December 13, 2026. The extractor fetched one page (up to 250 products); the store returned 247 products, which were saved to `data/processed/products_cleaned.jsonl`. The data screenshot shows fields from an actual record in that output file.

### Script output

![Formatted capture of the actual scraper console output](docs/screenshots/run-example.svg)

### Extracted product data

![Formatted capture of fields from an actual JSONL product record](docs/screenshots/data-example.svg)

## Product record format

Each JSON line can include fields such as `id`, `title`, `handle`, `product_type`, `vendor`, `tags`, product timestamps, `variants` (including price, SKU, and availability), and image URLs.

Example structure:

```json
{"id":123456789,"title":"Example Cotton Dungarees","handle":"example-cotton-dungarees","product_type":"Dresses","vendor":"Lucy & Yak","tags":["Cotton","Dungarees"],"variants":[{"id":987654321,"title":"Blue / S","price":"55.00","compare_at_price":null,"sku":"EX-BLU-S","available":true}],"images":["https://cdn.example.com/product.jpg"]}
```

## Additional commands

```powershell
# Show all command-line options
.\.venv\Scripts\python.exe -m src.main --help

# Write to a different output file
.\.venv\Scripts\python.exe -m src.main --output data/processed/client_export.jsonl

# Fetch one product by its handle
.\.venv\Scripts\python.exe -m src.scraper --handle yolanda-bed-set-in-red-gingham
```

## Project structure

```text
config/                 Store settings, request timing, and file paths
src/main.py             Catalog extraction and command-line interface
src/pipeline.py         Data cleaning, JSONL writing, and deduplication
src/scraper.py          Fetch a single product by handle
data/processed/         Cleaned product output
logs/                   Run logs
docs/screenshots/       Run and output screenshots
run.ps1                 One-command Windows setup and launch
```

## Usage notes

- An internet connection and access to `lucyandyak.com` are required.
- The scraper adds delays between requests and retries after `429` responses and network errors.
- JSONL is suitable for line-by-line processing with Python and data analysis tools.
- Generated data files are excluded from Git through `.gitignore`.

## License

This project is licensed under the [MIT License](LICENSE).
