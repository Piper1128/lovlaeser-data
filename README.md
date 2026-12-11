# lovlaeser-data

Data packages for the Lovlæser app (Android). The app downloads a package from here after the user agrees. The code that builds the packages is not in this repository.

## Contents

Each release `datapakke-YYYYMMDD` has two files:

- `lovlaeser-YYYYMMDD.sqlite.gz`: one gzipped SQLite database.
- `manifest.json`: version, file name, bytes, sha256, unpacked size and the search index fingerprint. The app checks the sha256 before it uses the package.

The package covers the documents in force in Retsinformation, the Danish legal information system. The text is reproduced verbatim (in Danish) and can be looked up section by section where the source can be read. For documents that cannot be looked up, the reason is stored. The package also holds references, tables of contents and word search (FTS5) on Danish stems. Amending acts are not merged into the text. They are shown verbatim under the section they amend.

## Source

The legal texts come from [retsinformation.dk](https://www.retsinformation.dk). The package is not official. Neither Retsinformation nor the Danish Civil Affairs Agency (Civilstyrelsen) is behind it or has approved it. The text on retsinformation.dk is always the authoritative one. The package is not legal advice.

## License

The structure of the package and the data added to it are released under CC0 1.0 (see `LICENSE`). Acts, executive orders and other legal rules are not protected by copyright in Denmark (Danish Copyright Act, section 9).
