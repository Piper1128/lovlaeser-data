# lovlaeser-data

Datapakker til Lovlæser-appen (Android). Appen henter pakken herfra efter brugerens samtykke. Koden, der bygger pakken, ligger ikke her.

## Indhold

Hver release `datapakke-ÅÅÅÅMMDD` har to filer:

- `lovlaeser-ÅÅÅÅMMDD.sqlite.gz`: én SQLite-database med gzip.
- `manifest.json`: version, filnavn, bytes, sha256, udpakket størrelse og søgeindeksets fingeraftryk. Appen kontrollerer sha256, før den tager pakken i brug.

Pakken dækker de gældende dokumenter i Retsinformation. Teksten er gengivet ordret, og den kan slås op paragraf for paragraf, hvor kilden kan læses. For de dokumenter, der ikke kan slås op, er grunden gemt. Pakken har også henvisninger, indholdsfortegnelser og ordsøgning (FTS5) på danske stammer. Ændringslove er ikke indarbejdet i lovteksten. De vises ordret under den paragraf, de ændrer.

## Kilde

Lovteksterne kommer fra [retsinformation.dk](https://www.retsinformation.dk). Pakken er ikke officiel, og hverken Retsinformation eller Civilstyrelsen står bag den eller har godkendt den. Den gældende tekst er altid den, der står på retsinformation.dk. Pakken er ikke juridisk rådgivning.

## Licens

Pakkens opbygning og de data, vi selv har lagt til, er frigivet under CC0 1.0 (se `LICENSE`). Love, bekendtgørelser og andre retsforskrifter er ikke omfattet af ophavsret (ophavsretslovens § 9).
