# Document library

[Company index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [All files](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Files) · [Audit practice](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Audit) · [Source and format guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Sources-Formats-and-Reading-the-Archive)

Browse company documents by subject, including Markdown records, PDFs and Excel workbooks. For datasets, maps, artwork, programs and every other repository file, open [All files](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Files). Each collection links directly to the originals. Earlier editions remain available with their dates and status.

| Collection | Files |
|---|---:|
| [Businesses and professional practice](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Business) | 62 |
| [People, governance and departments](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-People) | 238 |
| [Finance, transactions and operating cases](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Finance) | 474 |
| [Controls, services and runtime](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Controls) | 82 |
| [Geography and facilities](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Places) | 318 |
| [Identity and collateral](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Identity) | 15 |
| [Canon, history and decisions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-History) | 56 |
| [Reader guides and subject pages](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Reader) | 81 |
| [Implementation, source guides and delivery evidence](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Technical) | 365 |

## Format coverage

The inventory contains 1189 Markdown files, 454 PDFs and 48 Excel workbooks. The existing publication manifest verifies 148 Markdown/PDF pairs.

## Published formats

The [format-review list](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Format-Review) tracks source documents whose formatted companions need checking. The [release guides](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Using-the-Sable-Harbor-Universe#downloads-and-tools) link complete downloadable packages and their manifests.

<details>
<summary>Catalog and maintenance</summary>

The [institutional database](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/b3afd76ca505cd5191c94a511430718cd30785fe/docs/internal/institutional_catalog.sqlite3) stores file paths, titles, formats and hashes in `reader_file`. `reader_search` provides text search; `reader_publication_pair` records verified source/PDF links. Evidence-package and counterpart tables retain the associated review records. Transaction data remains in the relevant accounting and operating databases.

<a id="rebuild"></a>
Run `python tools/documents/build_institutional_catalog.py` from the repository root to update this library and its database. The build updates discovery records; it does not issue new publications. Generated library pages are excluded from their own inventory.

</details>
