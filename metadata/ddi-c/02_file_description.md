# Task 2: file descriptions for the images and transcriptions

Working notes for task 2 of the [plan](README.md): describe the page images (`.jpg`) and the PageXML transcriptions (`.xml`) as data files, each with its own `fileDscr`.

**Scope:** for now, only the 3 charters in `data/sample/` (6 files), to learn how to build the description. Once it is validated, the same pattern will be applied to the other 97 charters (194 files).

Sources:

- DDI-Codebook 2.6 XSD (`codebook.xsd`, 2026-04-15), for elements and their order.
- The Dataverse export, `20261203_dataverse-export_original_ddi-codebook_v2_5.xml`, for file IDs, URIs, and MIME types.
- The sample files in `data/sample/data/`, for image size and PageXML dates.
- `data/sample/Datasheet.pdf`, for the languages.

## What the export gives

Each image and transcription is an `otherMat` element with a Dataverse ID, an access URI, a label, and the MIME type as a note. For `AMSMB_1-1-17`:

```xml
<otherMat ID="f882" URI="https://dataverse.bsc.es/api/access/datafile/882" level="datafile">
  <labl>AMSMB_1-1-17.jpg</labl>
  <notes level="file" type="DATAVERSE:CONTENTTYPE" subject="Content/MIME Type">image/jpeg</notes>
</otherMat>
<otherMat ID="f835" URI="https://dataverse.bsc.es/api/access/datafile/835" level="datafile">
  <labl>AMSMB_1-1-17.xml</labl>
  <notes level="file" type="DATAVERSE:CONTENTTYPE" subject="Content/MIME Type">text/xml</notes>
</otherMat>
```

The access URIs download the file directly, without a license prompt (checked 2026-12-03).

## Element order in DDI-C 2.6

```text
fileDscr          @URI (@ID optional)
├── fileTxt       @ID, @mimeType
│   ├── fileName
│   ├── fileCitation
│   │   ├── titlStmt/titl        required if fileCitation is used
│   │   ├── rspStmt/AuthEnty     @agentIdentifier, @typeOfAgentIdentifier, @isPersistentIdentifier
│   │   └── prodStmt
│   │       ├── language         0..n, @typeOfLanguageCode, @languageCode
│   │       ├── prodDate         @date
│   │       └── software         @version
│   ├── dataFingerprint          @type (data | dataFile)
│   │   ├── digitalFingerprintValue
│   │   └── algorithmSpecification
│   ├── fileCont
│   ├── fileType                 @charset
│   ├── format                   controlled vocabulary, same attributes as concept
│   └── verStmt/version          @date
├── fileDerivation               task 3
└── notes
```

## Decisions

- **IDs (decided 2026-12-04):** the `fileTxt` ID is the file name, for example `AMSMB_1-1-17.jpg`. Task 3 points to it from `fileDerivation/@sourceFiles`, and only the `fileTxt` is pointed to, so the `fileDscr` needs no ID.
  - **Why not the Dataverse IDs** (`f882`, from the export): they are datafile numbers, which change if the dataset is migrated to a new one with a DOI (a pending task). File names don't change, and they are readable.
  - **Why not `reference`:** the image and the transcription share it, and an ID must be unique in the document.
  - **No persistent ID per file:** the file's `persistentId` in `dataset.json` is empty, and BSC Dataverse doesn't assign per-file DOIs. `storageIdentifier` is the file's name on Dataverse's disk, not a public identifier.
  - **Valid XML IDs:** a file name such as `AMSMB_1-1-17.jpg` is a valid `xs:ID` (it starts with a letter, and `-`, `_` and `.` are allowed).
- **URIs:** `fileDscr/@URI` is the Dataverse access URI, `https://dataverse.bsc.es/api/access/datafile/<number>`. It is the only place that depends on Dataverse, so it is the only thing to update after a migration.
- **MIME types:** `image/jpeg` and `text/xml`, as recorded by Dataverse. RFC 7303 recommends `application/xml`, but the two are otherwise equivalent; `text/xml` keeps the codebook consistent with what Dataverse serves.
- **Format:** `format` uses the EU Vocabularies file-type authority, as in the XSD's own example. The terms `JPEG` and `XML` exist (checked 2026-12-03). The XSD's example misspells the attributes (`vocabINstanceURI`, `vocabIntanceCodeTerm`), so don't copy them from it.
- **Titles:** "digitized image of the charter" and "transcription of the charter (PageXML)". The charters are single sheets, so "page" (PageXML's term) would be misleading.
- **Image size:** DDI-C has no element for pixel dimensions (`dimensns` counts cases and variables), so the width, height, and resolution go in the image's `fileCont` as text.
- **Transcription dates:** `prodDate` is PageXML `Metadata/Created`, and `verStmt/version/@date` is `Metadata/LastChange`.
- **Software:** `<software version="0.14.2">eScriptorium</software>`. The datasheet gives the version (Annotations section).
- **Responsibility (decided 2026-12-04):** Ramon Sarobe, the expert paleographer, made all 100 transcriptions and corrected the text areas that Kraken detected. He is the `AuthEnty` of each transcription, with his ORCID (`https://orcid.org/0000-0003-2099-3567`).
  - **Rule:** a file credits only the people who made that file's content. Everyone else who worked on the dataset belongs in the study's citation (`stdyDscr/citation/rspStmt`), not in each file.
  - **Images:** no `AuthEnty`. Their provenance (the archive's TIFF masters, converted to JPEG by Mariona Coll Ardanuy) goes in a note; see [task 3](03_file_derivation.md).
- **Checksums:** `dataFingerprint` with `type="dataFile"` (a checksum of the whole file, not of the data values), the MD5 as `digitalFingerprintValue`, and `MD5` as `algorithmSpecification`. MD5 is also Dataverse's default checksum.
  - The MD5s were computed from the local files with `md5sum`.
  - **Checked against Dataverse (2026-12-04):** all 6 MD5s and file sizes match the checksums in the Dataverse native API (`GET /api/datasets/:persistentId/?persistentId=perma:BSC/0VB0MC`, dataset version 1.1). The response is saved in this folder as `dataset.json`. It was fetched from a local machine, because the API can't be reached from the MareNostrum 5 login nodes. The sample files are exact copies of the published ones.

## The sample files

From the Dataverse export (ID, URI, MIME type), the JPEG headers (`file`), the PageXML `Metadata`, and `md5sum`. The width and height in each PageXML `Page` match its JPEG.

| Charter | Split | File | Dataverse datafile | MIME type | Size (pixels) | Resolution | Created | Last change | MD5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `AMSMB_1-1-17` | train | `.jpg` | 882 | `image/jpeg` | 3611 x 2838 | 300 dpi | | | `6e4e390a618b6ee159bae0e198f6a56e` |
| | | `.xml` | 835 | `text/xml` | | | 2025-02-06 | 2025-02-17 | `2612eb21421aeb1899d531aa8ee8c54e` |
| `AMSMB_1-62-39` | validation | `.jpg` | 870 | `image/jpeg` | 6450 x 3596 | 300 dpi | | | `e6acd9fd712ab3b841f6e084df6481b4` |
| | | `.xml` | 826 | `text/xml` | | | 2025-02-06 | 2025-02-18 | `baf0c3bacb0c6f5b28e46eb9b60f0d40` |
| `AMSMB_1-3-100` | test | `.jpg` | 889 | `image/jpeg` | 3042 x 1517 | 300 dpi | | | `2493694c751e68e3a48c64aa15fbc2f0` |
| | | `.xml` | 821 | `text/xml` | | | 2025-02-06 | 2025-02-17 | `de545aacc4cbda72e638503184b8d2d2` |

- **URI:** `https://dataverse.bsc.es/api/access/datafile/<number>`, for example `.../datafile/882`. The export uses the same numbers as IDs, with an `f` in front (`f882`).
- **All images:** JPEG (JFIF 1.01), 3 colour components, 8 bits per component.

## Languages

### What the datasheet says

Languages section (p. 3–4):

> "The manuscripts are written primarily in Medieval Latin, but there is a strong linguistic influence from the vernacular Catalan language, both lexically (through loanwords and expressions) and syntactically (e.g., mirroring Catalan word order). In addition, Catalan is used instead of Latin in verbatim statements or utterances, and in specific documents such as wills and marriage contracts."

So Catalan can appear in any charter, as a quoted statement, and some document types may be mostly in Catalan. Which charters contain Catalan is not recorded anywhere in the dataset, and can't be told without reading the transcriptions.

### Codes

RFC 5646 has no code for either medieval variety. The IANA language subtag registry (2026-11-30) has only the variants `peano` for Latin and `valencia` for Catalan, and ISO 639 has no codes for them. Glottolog does, and Wikidata links to them (both checked 2026-12-03):

| Language | RFC 5646 | Glottolog | Wikidata | Parent |
| --- | --- | --- | --- | --- |
| Medieval Latin | `la` | `medi1250` | Q1163234 | Latin (Q397) |
| Medieval Catalan | `ca` | `oldc1251` (Old Catalan) | Q15478520 (Old Catalan) | Catalan (Q7026) |

`language` repeats, and `typeOfLanguageCode` is free text, so each language is given twice: an RFC 5646 code that generic tools understand, and a Glottolog code for the medieval variety.

### Decision (2026-12-03): both languages on every file, for now

- **What:** every image and every transcription lists Medieval Latin and Medieval Catalan.
- **Why:** these are the dataset's languages. Without a per-charter check, listing Catalan only on some files would be a guess.
- **Note in the codebook:** each `fileDscr` carries a `notes` element saying the list is provisional.
- **To correct later:** the specialists should say which charters are entirely in Medieval Latin. Remove Medieval Catalan from those charters' files (both the image and the transcription).

## Examples for `AMSMB_1-1-17`

### Image (JPEG)

```xml
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/882">
  <fileTxt ID="AMSMB_1-1-17.jpg" mimeType="image/jpeg">
    <fileName>AMSMB_1-1-17.jpg</fileName>
    <fileCitation>
      <titlStmt>
        <titl>AMSMB_1-1-17: digitized image of the charter</titl>
      </titlStmt>
      <prodStmt>
        <language typeOfLanguageCode="RFC5646" languageCode="la">Medieval Latin</language>
        <language typeOfLanguageCode="Glottolog" languageCode="medi1250">Medieval Latin</language>
        <language typeOfLanguageCode="RFC5646" languageCode="ca">Medieval Catalan</language>
        <language typeOfLanguageCode="Glottolog" languageCode="oldc1251">Medieval Catalan</language>
      </prodStmt>
    </fileCitation>
    <dataFingerprint type="dataFile">
      <digitalFingerprintValue>6e4e390a618b6ee159bae0e198f6a56e</digitalFingerprintValue>
      <algorithmSpecification>MD5</algorithmSpecification>
    </dataFingerprint>
    <fileCont>Digitized image of the parchment charter AMSMB 1-1-17. 3611 x 2838 pixels, 300 dpi, colour.</fileCont>
    <fileType>JPEG image (JFIF 1.01)</fileType>
    <format vocab="EU Vocabularies: File Type"
            vocabURI="http://publications.europa.eu/resource/authority/file-type"
            vocabInstanceURI="http://publications.europa.eu/resource/authority/file-type/JPEG"
            vocabInstanceCodeTerm="JPEG"
            xml:lang="en">JPEG</format>
  </fileTxt>
  <notes type="provenance" subject="Image provenance">Converted from the archive's TIFF master (up to 650 MB) to JPEG with the Python PIL library by Mariona Coll Ardanuy (BSC). The TIFF masters come from the AMSMB's digitization campaign; they are held by the archive and are not part of the dataset.</notes>
  <notes type="language" subject="Languages">Provisional: the dataset's languages are given for every file. The charters are mainly in Medieval Latin; Catalan appears in verbatim statements and in some document types, such as wills and marriage contracts (Datasheet, Languages). Which charters contain Catalan has not been checked. Medieval Catalan will be removed from the files of charters that are entirely in Medieval Latin.</notes>
</fileDscr>
```

### Transcription (PageXML)

```xml
<fileDscr URI="https://dataverse.bsc.es/api/access/datafile/835">
  <fileTxt ID="AMSMB_1-1-17.xml" mimeType="text/xml">
    <fileName>AMSMB_1-1-17.xml</fileName>
    <fileCitation>
      <titlStmt>
        <titl>AMSMB_1-1-17: transcription of the charter (PageXML)</titl>
      </titlStmt>
      <rspStmt>
        <AuthEnty agentIdentifier="https://orcid.org/0000-0003-2099-3567"
                  typeOfAgentIdentifier="ORCID"
                  isPersistentIdentifier="true">Sarobe, Ramon</AuthEnty>
      </rspStmt>
      <prodStmt>
        <language typeOfLanguageCode="RFC5646" languageCode="la">Medieval Latin</language>
        <language typeOfLanguageCode="Glottolog" languageCode="medi1250">Medieval Latin</language>
        <language typeOfLanguageCode="RFC5646" languageCode="ca">Medieval Catalan</language>
        <language typeOfLanguageCode="Glottolog" languageCode="oldc1251">Medieval Catalan</language>
        <prodDate date="2025-02-06">2025-02-06</prodDate>
        <software version="0.14.2">eScriptorium</software>
      </prodStmt>
    </fileCitation>
    <dataFingerprint type="dataFile">
      <digitalFingerprintValue>2612eb21421aeb1899d531aa8ee8c54e</digitalFingerprintValue>
      <algorithmSpecification>MD5</algorithmSpecification>
    </dataFingerprint>
    <fileCont>Layout and line-level transcription of AMSMB_1-1-17.jpg: regions and lines with polygons, baselines, and semi-diplomatic text.</fileCont>
    <fileType charset="UTF-8">PAGE XML, 2019-07-15 schema (http://schema.primaresearch.org/PAGE/gts/pagecontent/2019-07-15)</fileType>
    <format vocab="EU Vocabularies: File Type"
            vocabURI="http://publications.europa.eu/resource/authority/file-type"
            vocabInstanceURI="http://publications.europa.eu/resource/authority/file-type/XML"
            vocabInstanceCodeTerm="XML"
            xml:lang="en">XML</format>
    <verStmt>
      <version date="2025-02-17">Last change in eScriptorium</version>
    </verStmt>
  </fileTxt>
  <fileDerivation sourceFiles="AMSMB_1-1-17.jpg"/>
  <notes type="derivation" subject="Derivation">Transcribed from the JPEG image by Ramon Sarobe, an expert paleographer, in eScriptorium 0.14.2. Lines were detected automatically with Kraken's default blla segmentation model, then reviewed and corrected by hand, and the transcription was aligned with the image by hand. Exported from eScriptorium as PageXML (2019-07-15 schema). The commands and the number of manual steps are not recorded.</notes>
  <notes type="language" subject="Languages">Provisional: the dataset's languages are given for every file. The charters are mainly in Medieval Latin; Catalan appears in verbatim statements and in some document types, such as wills and marriage contracts (Datasheet, Languages). Which charters contain Catalan has not been checked. Medieval Catalan will be removed from the files of charters that are entirely in Medieval Latin.</notes>
</fileDscr>
```

## Open questions

- **For the specialists: which charters are entirely in Medieval Latin?** Their files lose the Medieval Catalan `language` elements, and their `notes` can be removed.
- ~~One `fileDscr` per file or per kind of file?~~ **Decided: one per file** (6 for the sample). Each transcription has to point to its own image in task 3, and each file has its own checksum and URI.
