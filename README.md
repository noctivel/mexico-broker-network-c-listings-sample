# Mexico broker-network listing records, network C (January–July 2026): sample and aggregates

44,294 sale and rental listing records from the website of a real-estate broker network operating in Mexico, collected January 9 to July 1, 2026, in one table with unified columns, INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 450-row sample, listing counts by state, operation and property type, a coverage map in 0.1° cells, and the data dictionary.

These are listing records of the website, not a list of current offers: whether each listing was still available is not known.

**Full dataset:** 44,294 rows, one per listing; CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-broker-network-c-listings-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 listing records drawn for this copy from a 500-row selection spread across states. It is not representative of the full file |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state and operation, counted on the full file (with INEGI state keys) |
| `aggregates/listings_by_state_and_type.csv` | Listings per state and property type, counted on the full file (with INEGI state keys) |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of rows of the full file with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the full file

- 44,294 sale and rental listing records, collected January 9 to July 1, 2026.
- Each row is the record of one listing: operation (sale or rent), property type, asking price and currency, state, municipality (with its official INEGI code), neighborhood, city and coordinates, bedrooms, bathrooms, built and land area, a status where the source gave one, the date the record was collected and the date its price was read.

## What Noctivel adds

- A short common vocabulary for property type.
- State names written as the 32 federal entities and, where the municipality is known, its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on prices, areas and rooms that look implausible, kept and flagged rather than corrected.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listing facts collected January 9, 2026 to July 1, 2026 by Noctivel's own software from the website of a real-estate broker network operating in Mexico. The source took no part in the collection and does not endorse this dataset. The data was collected without an account or login, and without a license or agreement with the source. This edition carries no title, description or contact columns.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices as listed, not the prices at which properties sold or rented; not a property valuation. They are in the listing's currency (MXN or USD) and are not converted. Where a page named no currency, MXN was recorded.
- It is the inventory the website showed to our software, not the market: a single website, with no guarantee of completeness. Coverage by state is very uneven, and 4,038 records have no state.
- The source publishes no listing date: how long a listing had been up, or whether it was still available, is not known. Where listing_status has a value it is always the same one, so it does not tell either.
- Two price dates: 12,061 records saved in January were read again on July 1, 2026; there the price and currency are from July and the other facts from January (the price_seen_at column says when the price was read).
- Coordinates are present on 79.55% of the records, as published and not checked against the address. Land listings rarely give an area (38 of 3,781 do).
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 41 rows of the full file the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- 1,362 records repeat the operation, type, price, areas and description of an earlier one; they are flagged, not removed.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 9 to July 1, 2026: there are no later deliveries and no price history.
- The sample is not representative: do not use it to estimate proportions or prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico broker-network listing records, network C: sample and aggregates. Version v2026.12.
