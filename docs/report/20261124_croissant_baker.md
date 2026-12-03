# Croissant Baker on the AMSMB sample: V1 and V2

2026-11-24

## Question

- Can Croissant Baker generate Croissant metadata that lets an agent understand the AMSMB dataset and train an HTR model from it?
- Two versions of the same 3-document sample, one per split (train, validation, test):
  - **V1:** the dataset as published on BSC Dataverse: images and PageXML.
  - **V2:** the same images, with the PageXML replaced by W3C Web Annotations (JSON-LD).

## Setup

- Croissant Baker 0.9.0 (MIT Laboratory for Computational Physiology), built on `mlcroissant` 1.1.1.
- Installed with pip in the project's conda environment.
- Same command for both versions:
  - Dataset metadata: name, description, Dataverse URL, license (CC BY-SA 4.0), citation, 3 creators, publisher, languages (`la`, `ca`), temporal coverage (1208/1499), keywords.
  - Excluded: `amsmb_metadata_with_summaries.json` (not part of Dataverse V1) and the sample's `README.md`.
  - `--report` writes a JSON list of every file and what happened to it.
- Run on a 3-document sample. The full dataset (100 documents) has the same structure.

## V1: images and PageXML

- Input: `data/sample/`. Output: `metadata/croissant/v1_raw_dataset_xml/`.
- 8 files scanned: 4 described, 4 not described.
  - Described: `metadata.csv` and the 3 JPEGs.
  - Not described ("no handler"): the 3 PageXML files and `Datasheet.pdf`.
- 2 record sets:
  - `metadata`: the 9 CSV columns, with types inferred (`date` as an integer).
  - `images`: one image field, with sizes and format.
- **Baker has no handler for XML.** The PageXML files, which hold every transcription, line and baseline, are left out.
- An agent reading the Croissant file finds the images and the catalogue, but no transcriptions: it cannot build image and text pairs for training.

## V2: images and W3C annotations

- Input: `data/sample_with_json/`, with the XML excluded. Output: `metadata/croissant/v2_raw_dataset_json_wc3/`.
- Only the W3C annotation files (`data/sample_with_json/data/*/*.json`) are tracked in git. The rest of the folder is a copy of `data/sample/`, so restore it before running again: `cp -rn data/sample/. data/sample_with_json/`.
- 8 files scanned: 7 described, 1 not described (`Datasheet.pdf`).
- 5 record sets:
  - `metadata`: the 9 CSV columns, as in V1.
  - One record set per charter (`AMSMB_1-1-17`, `AMSMB_1-3-100`, `AMSMB_1-62-39`), each with **one row**: the whole `AnnotationPage`.
    - Fields: `@context`, `id`, `type`, and `items`.
    - `items` has the sub-fields `body`, `id`, `motivation`, `target` and `type`.
  - `images`: as in V1.
- **The annotations are now visible to Croissant.** An agent learns that each charter has annotations with motivations, bodies and targets.
- **But only one level down:** the transcription, the SegmOnto type, the polygon and the baseline are inside `body` and `target`, and are not described as fields. An agent still has to open the JSON to find the text.

## V1 and V2 side by side

| | V1 (PageXML) | V2 (W3C JSON-LD) |
| --- | --- | --- |
| Files described | 4 of 8 | 7 of 8 |
| Annotation files described | 0 of 3 | 3 of 3 |
| Record sets | 2 | 5 |
| Transcriptions reachable from the Croissant file | No | Only inside `items` |
| Baselines and polygons reachable | No | Only inside `items` |

## Problems in both

- **No links between files.** Nothing connects an image to its annotations or to its CSV row, although all three share the `reference`.
- **Splits are only a text column** (`split` in the CSV), not Croissant splits.
- **File locations are local paths** (`data/test/AMSMB_1-3-100.jpg`), not Dataverse links.
- **`Datasheet.pdf` is not described** in either version.
- **Missing dataset metadata:** no publication date in either version. In V2 the version defaulted to `1.0.0`.

## Problem in V2 only

- **One record set per charter.** With 100 charters, there would be 100 record sets with the same structure. One record set covering all the annotation files would be the right shape.

## Conclusions

- Croissant Baker works well for tables and images, and cannot see PageXML.
- Converting PageXML to W3C JSON-LD makes the annotations visible, but not usable: the text and shapes stay nested.
- Baker is a good starting point, but the record sets for the annotations need to be restructured.

## Next steps

- Restructure the annotations for Croissant: one record set for all files, with the transcription, SegmOnto type, polygon and baseline as their own fields.
  - Option: flatten the W3C annotations to one annotation per line (JSONL).
  - Option: edit the record set by hand.
- Link images, annotations and CSV rows through `reference`.
- Declare the train, validation and test splits.
- Use Dataverse links for the files.
- Add the publication date and decide on the version.
- Test with an agent: can it build image and text pairs from the Croissant file alone?
- Run on the full dataset (100 documents) once the design is settled.

## Note

- `metadata/croissant/v1_raw_dataset_xml/` still holds an earlier test run on the old 2-document sample, with the summaries included and placeholder metadata. The V1 results above come from a run on the 3-document sample with the same settings as V2.
