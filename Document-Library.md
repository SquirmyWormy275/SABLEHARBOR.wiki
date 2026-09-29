# Document library

[Company index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Use cases](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Using-the-Sable-Harbor-Universe) · [Source and format guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Sources-Formats-and-Reading-the-Archive)

Use the subject pages for a guided introduction. Use this complete file inventory to reach the underlying Markdown records, PDFs and Excel workbooks without parsing source data. Current and historical files remain visible; read each document's status and successor references.

| Collection | Files |
|---|---:|
| [Businesses and professional practice](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Business) | 62 |
| [People, governance and departments](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-People) | 238 |
| [Finance, transactions and operating cases](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Finance) | 474 |
| [Controls, services and runtime](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Controls) | 82 |
| [Geography and facilities](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Places) | 318 |
| [Identity and collateral](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Identity) | 15 |
| [Canon, history and decisions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-History) | 56 |
| [Reader guides and subject pages](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Reader) | 79 |
| [Implementation, source guides and delivery evidence](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Technical) | 220 |

## Format coverage

The inventory contains 1042 Markdown files, 454 PDFs and 48 Excel workbooks. The existing publication manifest verifies 148 Markdown/PDF pairs.

Every inventoried file has a path, title, format, collection, size and SHA-256 in `reader_file` within the [institutional database](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/b40ba58e8c1f7c89b244ac8a35da636b57a77804/docs/internal/institutional_catalog.sqlite3). `reader_publication_pair` records verified source/PDF links; `reader_search` supports text search. `reader_evidence_link` separately connects validated evidence packets to their native accounting IDs and MD/PDF/XLSX files without declaring publication approval. These are discovery tables. Native accounting and operating databases retain their transaction records.
`reader_evidence_package` preserves accounting/legal package registers and review states; `reader_counterpart_audit` records applicable dated counterpart evidence.

The [format-review queue](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Format-Review) lists every unpaired non-navigation Markdown record for reconciliation. Unpaired documents have not been certified against the new three-form requirement. Release-only records are reached through release guides; their archive contents are not silently counted as files in this checkout. Code, raw data, imagery and packaged binaries are reached through their domain guides and manifests. Generated library pages are excluded from their own inventory.

## Rebuild

Run `python tools/documents/build_institutional_catalog.py` from the repository root. The generator updates this library and the existing database together. It does not change source records or issue new publications.
