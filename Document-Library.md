# Document library

[Company index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [All files](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Files) · [Audit practice](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Audit) · [Source and format guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Sources-Formats-and-Reading-the-Archive)

Browse company documents by subject, including Markdown records, PDFs and Excel workbooks. For datasets, maps, artwork, programs and every other repository file, open [All files](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Files). Each collection links directly to the originals. Earlier editions remain available with their dates and status.

| Collection | Files |
|---|---:|
| [Businesses and professional practice](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Business) | 62 |
| [People, governance and departments](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-People) | 242 |
| [Finance, transactions and operating cases](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Finance) | 483 |
| [Controls, services and runtime](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Controls) | 84 |
| [Geography and facilities](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Places) | 331 |
| [Identity and collateral](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Identity) | 19 |
| [Canon, history and decisions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-History) | 58 |
| [Reader guides and subject pages](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Reader) | 81 |
| [Implementation, source guides and delivery evidence](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Technical) | 381 |

## Format coverage

The inventory contains 1232 Markdown files, 459 PDFs and 50 Excel workbooks. The existing publication manifest verifies 148 Markdown/PDF pairs.

## Published formats

The [format-review list](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library-Format-Review) tracks source documents whose formatted companions need checking. The [release guides](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Using-the-Sable-Harbor-Universe#downloads-and-tools) link complete downloadable packages and their manifests.

<details>
<summary>Catalog and maintenance</summary>

The [institutional database](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/49e8845c4dc764a2f96bb89eb3f74f17289018b1/docs/internal/institutional_catalog.sqlite3) stores file paths, titles, formats and hashes in `reader_file`. `reader_search` provides text search; `reader_publication_pair` records verified source/PDF links. Evidence-package and counterpart tables retain the associated review records. Transaction data remains in the relevant accounting and operating databases.

<a id="rebuild"></a>
Run `python tools/documents/build_institutional_catalog.py` from the repository root to update this library and its database. The build updates discovery records; it does not issue new publications. Generated library pages are excluded from their own inventory.

</details>
