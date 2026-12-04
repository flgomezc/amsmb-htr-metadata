# Project notes

Notes for anyone working in this repository, with or without an AI assistant. For the project's goals, see the root `README.md`.

## Commit messages

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/).

## Repository layout

The layout is modeled on Cookiecutter Data Science:

- `data/sample/`: a sample of the published dataset that keeps its structure. This project works on the metadata, not the data, so treat it as read-only.
- `metadata/`: the metadata this project produces, in `croissant/`, `ddi-cdi/`, and `w3c_annotations/`.
- `environments/`: environment definitions.
- `src/`: reusable code.
- `notebooks/`: exploratory work.
- `docs/`: project documentation.

There is no code yet, so there is no build, lint, or test tooling. Directories with no content yet hold a `.gitkeep`; remove it once the directory has real files.

## HTML files

Every `.html` file in this repository must end with this copyright footer, placed just before `</body>`:

```html
<footer>
  © 2025 Mariona Coll Ardanuy, Coral Cuadrada, and Ramon Sarobe. Image and transcriptions are from
  <a href="https://dataverse.bsc.es/dataset.xhtml?persistentId=perma:BSC/0VB0MC">“A Dataset for Handwritten Text Recognition in Medieval Notarial Charters Written on Parchment”</a>
  (BSC Dataverse, V1), licensed under
  <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>.
</footer>
```

## Source data: `data/sample/`

This is a 3-document subset of the 100-document AMSMB HTR dataset, one document per split, kept small enough to read the files by hand. The dataset contains medieval notarial charters on parchment, 1208-1499, mainly in Medieval Latin with some Medieval Catalan. The original is on [BSC Dataverse](https://dataverse.bsc.es/dataset.xhtml?persistentId=perma:BSC/0VB0MC) under CC BY-SA 4.0. `Datasheet.pdf` documents the full dataset, including transcription conventions and vocabularies.

Each document is identified by its `reference`, which links these files:

| File | Coverage | Contents |
| --- | --- | --- |
| `data/{train,validation,test}/<reference>.jpg` | Subset (3 documents) | Page image |
| `data/{train,validation,test}/<reference>.xml` | Subset (3 documents) | PageXML (2019-07-15 schema) exported from eScriptorium; `Page/@imageFilename` names the image in the same directory |
| `metadata.csv` | Subset (3 rows) | `reference, split, date, archive, signature, scrivener/notary, type, material, folder` |
| `amsmb_metadata_with_summaries.json` | Subset (3 records) | The CSV fields plus a Catalan `summary`. Prepared for publication on Dataverse; not part of V1 |

The subset contains `AMSMB_1-1-17` (train), `AMSMB_1-62-39` (validation), and `AMSMB_1-3-100` (test).

The full 100-row `metadata.csv` is in the published dataset on Dataverse, and in this repository's history: `git show aed80bf:data/sample/metadata.csv`. Use it for counts across the whole dataset, such as charters per split or values per variable.

## Local Data pitfalls

- **Local counts are not dataset counts.** The local `metadata.csv` has only the 3 sample rows. Counts across the dataset need the full CSV (see above).
- **The hand field has two names.** It is `scrivener/notary` in the CSV and `hand` in the JSON.
- **Don't derive `reference` from `signature`.** `AMSMB_1-1-17` has signature `1-1-7` in both the CSV and JSON, while the datasheet and filename use `1-1-17`. It is the only such mismatch in the full 100-row CSV, so it looks like an error in the source. Use `reference` as the key, and don't silently correct the value.
- **`date` is a year only.** It is an integer in the JSON and a string when read from the CSV.
- **`type` and `summary` are in modern Catalan.** The transcriptions are Latin and Ancient Catalan.

## PageXML structure

- **Layout types:** types use a simplified SegmOnto vocabulary and are stored in the `custom` attribute, for example `structure {type:MainZone;}`, not in the PAGE `type` attribute, so they must be parsed out of that string.
  - Regions: `MainZone`, `MarginTextZone`, `DropCapitalZone`, `GraphicZone:Signum`, `GraphicZone:Other`
  - Lines: `DefaultLine`, `InterlinearLine`
- **Missing types:** `custom` can be absent. 13 of the 24 lines and one region in `AMSMB_1-3-100.xml` have none, so don't assume every element is typed.
- **Regions without text:** in these three files, only `MainZone` regions contain `TextLine`s, and a page can have several of them. Signum and drop capital regions have only `Coords`.
- **Line geometry:** each `TextLine` has `Coords` (polygon), `Baseline`, and `TextEquiv/Unicode`. IDs look like `eSc_line_*` and `eSc_textblock_*`.
- **Coordinates:** these are pixels in the JPG, and `Page` gives `imageWidth` and `imageHeight`.

## Transcription conventions

Transcription conventions are explained in `data/sample/Datasheet.pdf`.

Transcriptions are semi-diplomatic, which matters when treating the text as data:

- Abbreviations are expanded, except abbreviated first names such as `B.`.
- Punctuation and capitalization are normalized, but spelling irregularities are kept.
- Proper names are not modernized or translated, so `Fontisrubei` stays as written.
- A line is not always a complete written line: a large gap or a cross signature splits it into separate `TextLine`s, as in `Sig` / `num Petri de Bages...`. `+` marks a cross signature within a line, as in `Sig+num`.

## Environment

`environments/amsmb-htr-metadata.yml` defines the project's conda environment. It uses `conda-forge` with `nodefaults`, not Anaconda's official channels.

```bash
conda env create -f environments/amsmb-htr-metadata.yml
```

The environment provides `pdftotext` and `pdftoppm` for reading PDFs such as `data/sample/Datasheet.pdf`.
