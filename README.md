# lovlaeser-data

Data packages for the Lovlæser app (Android). The app downloads a package from here after the user agrees. The code that builds the packages is not in this repository.

## Contents

Each release `datapakke-VERSION` (format 2, from `datapakke-20261211b`) has three files:

- `lovlaeser-VERSION.sqlite.gz`: the core. Text, amendments, tables of contents and word search. About 94 MB, 382 MB unpacked.
- `lovlaeser-VERSION-henvisninger.sqlite.gz`: optional references in and out of each provision. About 51 MB, 452 MB unpacked. It only fits the core of the same build (`kerne` fingerprint).
- `manifest.json`: format, version, the core's fingerprint, and per file its name, bytes, sha256 and unpacked size. The app checks the sha256 before it uses a file.

`datapakke-20261211` is format 1 (one file, 963 MB unpacked) and is kept for reference. The app reads format 2.

The package covers the documents in force in Retsinformation, the Danish legal information system. The text is reproduced verbatim (in Danish) and can be looked up section by section where the source can be read. For documents that cannot be looked up, the reason is stored. The core also holds tables of contents and word search (FTS5) on Danish stems; references are in the optional file. Amending acts are not merged into the text. They are shown verbatim under the section they amend.

## Source

The legal texts come from [retsinformation.dk](https://www.retsinformation.dk). The package is not official. Neither Retsinformation nor the Danish Civil Affairs Agency (Civilstyrelsen) is behind it or has approved it. The text on retsinformation.dk is always the authoritative one. The package is not legal advice.

## License

The structure of the package and the data added to it are released under CC0 1.0 (see `LICENSE`). Acts, executive orders and other legal rules are not protected by copyright in Denmark (Danish Copyright Act, section 9).
