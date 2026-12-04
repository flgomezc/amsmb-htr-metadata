# DDI-Codebook (DDI-C)

This folder holds the work on the dataset's DDI-Codebook 2.6 metadata.

## Starting point

We start from the DDI-Codebook XML that Dataverse exports for the dataset, `20261203_dataverse-export_original_ddi-codebook_v2_5.xml`. We keep it exactly as downloaded, so it stays on a single line, which is how Dataverse writes it. In that export:

- **`metadata.tab` is the only data file.** Dataverse ingests it as a tabular file, so it gets a `fileDscr`, and its columns are described as `var` elements in `dataDscr`.
- **Everything else is "Other Material".** The page images (`.jpg`), the PageXML transcriptions (`.xml`), and `Datasheet.pdf` are each listed as an `otherMat` element.

The PI considers the images and transcriptions to be the data itself, and `metadata.tab` to be metadata about them. The export reverses this, so this experiment tests whether DDI-C can describe the dataset the other way round.

The export is **DDI-Codebook 2.5** (`xmlns="ddi:codebook:2_5"`, `version="2.5"`), not 2.6. The plan relies on elements added in 2.6, such as `fileDerivation` and `typeOfOtherMaterial`. So the edited versions must move to the 2.6 namespace (`ddi:codebook:2_6`) and validate against the 2.6 schema. Note which parts of the 2.5 export need changes, if any, to validate against 2.6.

## Model

The XML Schema for DDI-Codebook 2.6 (publication version, 2026-04-15, namespace `ddi:codebook:2_6`):

<https://ddialliance.org/hubfs/Specification/DDI-Codebook/2.6/XMLSchema/codebook.xsd>

The schema is licensed under CC BY 4.0 by the DDI Alliance. Element documentation is embedded in the XSD as `xs:documentation`. The notes below come from reading it.

The top level of a codebook is:

```text
codeBook
├── docDscr      0..n   describes this metadata document
├── stdyDscr     1..n   describes the study (the dataset)
├── fileDscr     0..n   describes data files
├── dataDscr     0..n   describes variables (var, varGrp)
└── otherMat     0..n   other study-related materials
```

## Plan

### 1. Add semantics to the `metadata.tab` variables

Annotate each `var` from `metadata.tab` with a concept from a controlled vocabulary or thesaurus.

- **Element:** `var/concept` (0..n). The text is the term's label, and the vocabulary goes in attributes:
  - `vocab`: the vocabulary's name
  - `vocabURI`: the vocabulary's URI
  - `vocabInstanceURI`: the term's URI
  - `vocabInstanceCodeTerm`: the term's code
  - `xml:lang`: the label's language

  The element can repeat, so one concept can have labels in several languages.
- **Groups:** `varGrp` also has `concept`, so a group of variables can be typed too, for example all the archival identifiers.
- **Columns to cover:** `reference`, `split`, `date`, `archive`, `signature`, `scrivener/notary`, `type`, `material`, `folder`.
- **To decide:** which vocabularies to use. Candidates include the Getty Art & Architecture Thesaurus (AAT) for document types, materials, and roles such as notary or scrivener, and Wikidata or the UNESCO Thesaurus as general fallbacks.

Example:

```xml
<var ID="V_material" name="material">
  <labl>material</labl>
  <concept vocab="Getty AAT"
           vocabURI="http://vocab.getty.edu/aat/"
           vocabInstanceURI="http://vocab.getty.edu/aat/..."
           xml:lang="en">parchment</concept>
</var>
```

### 2. Add a file description for the JPEG and XML files

Describe the images and transcriptions as data files, each with its own `fileDscr/fileTxt`.

- **MIME type:** `fileTxt/@mimeType`, for example `image/jpeg` and `application/xml`.
- **File format:** `fileTxt/format` takes a controlled vocabulary, and the XSD's own example uses the EU Vocabularies file-type authority (`http://publications.europa.eu/resource/authority/file-type`). For the XML files, a format entry can also name the PageXML 2019-07-15 schema.
- **File type and character set:** use `fileTxt/fileType/@charset`, for example `UTF-8` for the XML files.
- **Language:** `fileTxt` has no language element of its own. The `language` element is only allowed in `prodStmt`, so the path is `fileTxt/fileCitation/prodStmt/language`, with `typeOfLanguageCode="RFC5646"` and a `languageCode`. `xml:lang` would not work here, because it gives the language of the metadata text, not of the file.
  - The transcriptions are Medieval Latin, with some Medieval Catalan. RFC 5646 has `la` and `ca`, but no code for the medieval varieties, so each language is also given with its Glottolog code (`medi1250`, `oldc1251`). See `02_file_description.md`.
- **Content:** `fileTxt/fileCont` gives a free-text description of the file's contents.
- **Checksums:** `fileTxt/dataFingerprint` could carry the checksums that Dataverse already computes.
- **Dates of the transcriptions:** each PageXML file has `Metadata/Created` and `Metadata/LastChange`, written by eScriptorium. They range from 2024-12-10 to 2025-02-27 across the 100 files. Those dates belong to the file, not to the charter, whose year is the `date` column in `metadata.tab`. Candidates for where to put them:
  - `fileTxt/fileCitation/prodStmt/prodDate` for `Created`.
  - `fileTxt/verStmt/version/@date` for `LastChange`.
  - Or a range for the whole set, if we use one `fileDscr` per kind of file.
- **Decided:** one `fileDscr` per file, with the file name as the `fileTxt` ID. See `02_file_description.md`.

### 3. Add `fileDerivation`: the transcriptions derive from the images

`fileDerivation` is a child of `fileDscr` (0..1).

- **Source:** `@sourceFiles` (IDREFS, required) lists the `ID`s of the source `fileTxt` elements, so the image's `fileTxt` needs an `ID`.
- **Process:** `fileCommand` (optional) holds `drvdesc`, a description, and `drvcmd`, the command that ran. `drvcmd` is required inside `fileCommand`.
- **Mismatch:** the schema's example is about statistical processing, such as dropping variables with SPSS or SDTL. Here the commands are not known, and most of the work was done by hand.
- **Dependency:** task 2 has to come first, because the images must be in `fileDscr`. An `otherMat` element can't be the target of `sourceFiles`.
- **Decided:** `sourceFiles` only, with no `fileCommand`, and the process described in a `notes` element. See `03_file_derivation.md`, which also lists the limitations of DDI-C found here.

Example:

```xml
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/882">
  <fileTxt ID="AMSMB_1-1-17.jpg" mimeType="image/jpeg">
    <fileName>AMSMB_1-1-17.jpg</fileName>
  </fileTxt>
</fileDscr>
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/835">
  <fileTxt ID="AMSMB_1-1-17.xml" mimeType="text/xml">
    <fileName>AMSMB_1-1-17.xml</fileName>
  </fileTxt>
  <fileDerivation sourceFiles="AMSMB_1-1-17.jpg"/>
  <notes type="derivation" subject="Derivation">Transcribed from the JPEG image by Ramon Sarobe in eScriptorium 0.14.2 ...</notes>
</fileDscr>
```

### 4. Explore placing `metadata.tab` as Other Material with a `table`

Move `metadata.tab` from `fileDscr` to `otherMat`, and embed its contents as a `table`.

- **`otherMat`:** allows `typeOfOtherMaterial` (controlled vocabulary, which replaces the deprecated `@type`), `labl`, `txt`, `notes`, `table`, `citation`, and nested `otherMat`. It also has `@level` (required) and `@URI`.
- **`table`:** follows the CALS table model, `table/titl` and `table/tgroup[@cols]/{colspec, thead, tbody}`, so the 100 rows could be embedded directly.
- **Open question:** the `var` elements point to their file through `var/@files` and `var/location/@fileid`, and both are IDREFs to `fileTxt`. If `metadata.tab` stops being a `fileDscr`, the variables lose that anchor, and we lose the semantics added in task 1. Possible answers to compare:
  1. Keep a `fileDscr` for `metadata.tab` for the variables, and also describe it in `otherMat` for its role.
  2. Describe the table only in `otherMat/table` and drop the `var` elements. This is simple, but it loses the semantics.
  3. Keep the variables, but re-anchor them, for example to the PageXML files' `fileTxt`, since the columns describe those documents.

## Validation

Validate each output against the 2.6 XSD, for example with `xmllint --noout --schema codebook.xsd <file>.xml`.

The XSD imports `xml.xsd`, `ddi-xhtml11.xsd`, and `dcterms.xsd` from the same directory, and those import more files. Assembling the set takes three sources (checked 2026-12-04):

- **From the 2.6 directory** (`https://ddialliance.org/hubfs/Specification/DDI-Codebook/2.6/XMLSchema/`): `codebook.xsd`, `xml.xsd`, `dcterms.xsd`, `dc.xsd`, `dcmitype.xsd`, `ddi-xhtml11.xsd`, `ddi-xhtml11-model-1.xsd`, and `ddi-xhtml11-modules-1.xsd`.
- **From the 2.5 directory's `XHTML/` folder** (`https://ddialliance.org/hubfs/Specification/DDI-Codebook/2.5/XMLSchema/XHTML/`): the XHTML modules that `ddi-xhtml11-modules-1.xsd` includes from `XHTML/`. The 2.6 directory doesn't publish them, and W3C's current modules don't work with DDI's redefinitions.
- **From W3C** (`http://www.w3.org/MarkUp/SCHEMA/`): the remaining XHTML modules that DDI doesn't publish, such as `xhtml-edit-1.xsd`.

`xmllint` then warns about missing `.ent` entity files and duplicate imports of `xml.xsd`; neither affects validation.

**`xmllint` doesn't check that ID references resolve.** A `fileDerivation/@sourceFiles` pointing to a file that doesn't exist still validates (checked 2026-12-04). So also check that every `sourceFiles`, `location/@fileid` and `var/@files` value matches an `ID` in the document.

## Files

- `README.md`: this plan.
- `01_concept.md`: task 1 working notes. For each variable, it gives the original description, the concepts chosen, and a draft of the XML.
- `02_file_description.md`: task 2 working notes, with the decisions and an example `fileDscr` for an image and a transcription.
- `03_file_derivation.md`: task 3 working notes, with how the files were made, the decision, and the limitations of DDI-C found.
- `20261203_dataverse-export_original_ddi-codebook_v2_5.xml`: the original DDI-Codebook 2.5 export from BSC Dataverse, downloaded on 2026-12-03. Don't edit it.
- `20261203_dataverse-export_beauty_ddi-codebook_v2_5.xml`: the same export, indented with line breaks so it can be read. Its XML content is identical to the original; only whitespace differs.
- `dataset.json`: the dataset's record from the Dataverse native API (`GET https://dataverse.bsc.es/api/datasets/:persistentId/?persistentId=perma:BSC/0VB0MC`), fetched on 2026-12-04. It gives the published version (1.1), dates, and each file's ID, size, and MD5 checksum. Don't edit it.
- `20261204_sample-tasks1-3_ddi-codebook_v2_6.xml`: the first DDI-Codebook 2.6 codebook, built by hand from the export and tasks 1 to 3. It covers the study, `metadata.tab` with its 9 variables and their concepts, the 6 files of the 3 sample charters with their derivations, and `Datasheet.pdf` as `otherMat`. It validates against the 2.6 XSD, and all its ID references resolve. Task 4 isn't applied: `metadata.tab` is still a `fileDscr`.
- Edited versions, added as the tasks progress. Name them after the original, with the task and the target version, for example `20261203_task1-concepts_ddi-codebook_v2_6.xml`.
