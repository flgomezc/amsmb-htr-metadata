# Task 3: the transcriptions derive from the images

Working notes for task 3 of the [plan](README.md): record that each PageXML transcription derives from its JPEG image, with `fileDerivation`.

**Scope:** the 3 charters in `data/sample/`, as in [task 2](02_file_description.md).

Sources:

- DDI-Codebook 2.6 XSD (`codebook.xsd`, 2026-04-15).
- `data/sample/Datasheet.pdf`: Preprocessing and Annotations sections.
- The project team (2026-12-04), for who did what and from which files.

## How the files were made

```text
parchment charter (AMSMB)
  → TIFF master          AMSMB digitization campaign; up to 650 MB; not in the dataset
  → JPEG                 converted with the Python PIL library by Mariona Coll Ardanuy
  → PageXML              transcribed from the JPEG by Ramon Sarobe in eScriptorium 0.14.2
```

- **TIFF to JPEG:** "Given the large size of the documents, resulting in large TIFF files (images up to 650MB), we programmatically converted the TIFF files to JPEG files using the PIL library for python" (Datasheet, Preprocessing). Mariona Coll Ardanuy did the conversion. The commands are not recorded.
- **JPEG to PageXML:** "A locally installed instance of the eScriptorium software (version 0.14.2) has been used to manually align the transcription with the image. Lines have been automatically detected using the default blla segmentation model provided by Kraken and eScriptorium, and have been manually reviewed and corrected" (Datasheet, Annotations).
  - Ramon Sarobe, the expert paleographer, made all 100 transcriptions, and corrected the text areas that Kraken detected.
  - He transcribed from the JPEG, so both the text and the layout of each PageXML file derive from its JPEG.
  - **Evidence in the data:** in the 3 sample files, the PageXML `Page/@imageWidth` and `@imageHeight` match the JPEG's pixels, so the coordinates are in the JPEG's space.
  - The Kraken commands and the number of manual steps are not recorded.

## The schema

```text
fileDscr
├── fileTxt                  @ID  ← the target of sourceFiles
├── fileDerivation           0..1
│   │   @sourceFiles         required, IDREFS to fileTxt
│   └── fileCommand          0..n, optional
│       ├── drvdesc          0..1, text description
│       ├── drvcmd           1..n, required in fileCommand; @syntax = command language (R, SPSS...)
│       └── fileDerivationVars   0..1, source and target variables
└── notes
```

- **`drvcmd` is required only inside `fileCommand`,** and `fileCommand` is optional. A `fileDerivation` with only `@sourceFiles` is valid.
- **The schema's example** is statistical processing: dropping variables, written as an SPSS command and as SDTL (JSON).

## Decision (2026-12-04): `sourceFiles` only, with the process in a note

- **What:** each transcription's `fileDscr` has `<fileDerivation sourceFiles="<reference>.jpg"/>`, with no `fileCommand`, followed by a `notes` element describing the process.
- **Why:** the commands are not known, and most of the work was done by hand. A `fileCommand` needs a `drvcmd`, so it would need an invented command.
- **Considered and set aside:** one `fileCommand` per step, naming the tool in `drvcmd` (for example `syntax="Kraken"`). It is closer to the schema's intent for the automatic line detection, but the manual steps would need a `drvcmd` such as "manual correction", which twists the element's meaning.
- **The TIFF masters:** no `fileDscr` for them, and no `fileDerivation` on the JPEG. Their provenance goes in a `notes` element on the JPEG. A `fileDscr` would list 100 files that aren't in the dataset as if they were data files, with no URI, checksum, or size.
- **People:** Ramon Sarobe is the `AuthEnty` of each transcription, with his ORCID (see [task 2](02_file_description.md)). Mariona Coll Ardanuy is named in the JPEG's provenance note, not as `AuthEnty`: a format conversion is not "substantive and intellectual content".

## Example for `AMSMB_1-1-17`

Only the parts that matter for task 3. The full `fileDscr` elements are in [task 2](02_file_description.md).

```xml
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/882">
  <fileTxt ID="AMSMB_1-1-17.jpg" mimeType="image/jpeg">
    <fileName>AMSMB_1-1-17.jpg</fileName>
    ...
  </fileTxt>
  <notes type="provenance" subject="Image provenance">Converted from the archive's TIFF master (up to 650 MB) to JPEG with the Python PIL library by Mariona Coll Ardanuy (BSC). The TIFF masters come from the AMSMB's digitization campaign; they are held by the archive and are not part of the dataset.</notes>
</fileDscr>
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/835">
  <fileTxt ID="AMSMB_1-1-17.xml" mimeType="text/xml">
    <fileName>AMSMB_1-1-17.xml</fileName>
    ...
  </fileTxt>
  <fileDerivation sourceFiles="AMSMB_1-1-17.jpg"/>
  <notes type="derivation" subject="Derivation">Transcribed from the JPEG image by Ramon Sarobe, an expert paleographer, in eScriptorium 0.14.2. Lines were detected automatically with Kraken's default blla segmentation model, then reviewed and corrected by hand, and the transcription was aligned with the image by hand. Exported from eScriptorium as PageXML (2019-07-15 schema). The commands and the number of manual steps are not recorded.</notes>
</fileDscr>
```

**Validation (2026-12-04):** the two full `fileDscr` examples in task 2, wrapped in a minimal 2.6 `codeBook`, validate against the 2.6 XSD with `xmllint`. As a control, the old example in the README, a `fileCommand` with no `drvcmd`, fails: "Missing child element(s). Expected is ( drvcmd )".

## Limitations of DDI-C found here

1. **`fileDerivation` assumes a command.** Every `fileCommand` needs at least one `drvcmd`, and the schema's examples are statistical commands (SPSS, SDTL). Manual work, such as a paleographer's transcription or the correction of automatic line detection, can't be described as a step. All DDI-C can record is the link (`sourceFiles`); the process can only be free text in `notes`.
2. **Derivation only links files in the same codebook.** `sourceFiles` is an IDREFS to a `fileTxt`, so the source must be described as a file in the codebook. The TIFF masters, held by the archive and not distributed, can't be the source of the JPEGs. The conversion that fits the schema best, a program (PIL) run on files, is the one DDI-C can't link.
3. **No place for an agent in a derivation.** `fileDerivation` and `fileCommand` have no element or attribute for who did the derivation. Ramon Sarobe can be credited as the transcription's author (`fileCitation/rspStmt/AuthEnty`), but not as the agent of the derivation itself.
4. **Derivation stops at the file.** DDI-C can say that a PageXML file derives from a JPEG, but not that a line or a signum derives from an area of the image. Those links are inside the PageXML (coordinates, and eScriptorium's `eSc_line_*` and `eSc_textblock_*` IDs), and are the job of the W3C annotations.

## Open questions

- Should the `notes` on derivation and provenance use a controlled `type`? DDI-C leaves `notes/@type` free; here it is `derivation` and `provenance`.
