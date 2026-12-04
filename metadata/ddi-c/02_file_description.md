# Task 2: file descriptions for the images and transcriptions

Working notes for task 2 of the [plan](README.md): describe the 100 page images (`.jpg`) and the 100 PageXML transcriptions (`.xml`) as data files, each with its own `fileDscr`.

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
fileDscr          @ID, @URI
├── fileTxt       @ID, @mimeType
│   ├── fileName
│   ├── fileCitation
│   │   ├── titlStmt/titl        required if fileCitation is used
│   │   └── prodStmt
│   │       ├── language         0..n, @typeOfLanguageCode, @languageCode
│   │       ├── prodDate         @date
│   │       └── software
│   ├── dataFingerprint
│   ├── fileCont
│   ├── fileType                 @charset
│   ├── format                   controlled vocabulary, same attributes as concept
│   └── verStmt/version          @date
├── fileDerivation               task 3
└── notes
```

## Decisions

- **IDs and URIs:** reuse the Dataverse IDs and access URIs from the export (`f882`, `https://dataverse.bsc.es/api/access/datafile/882`). The `fileTxt` gets its own ID (`ft882`), which task 3 needs for `fileDerivation/@sourceFiles`.
- **MIME types:** `image/jpeg` and `text/xml`, as recorded by Dataverse. RFC 7303 recommends `application/xml`, but the two are otherwise equivalent; `text/xml` keeps the codebook consistent with what Dataverse serves.
- **Format:** `format` uses the EU Vocabularies file-type authority, as in the XSD's own example. The terms `JPEG` and `XML` exist (checked 2026-12-03). The XSD's example misspells the attributes (`vocabINstanceURI`, `vocabIntanceCodeTerm`), so don't copy them from it.
- **Titles:** "digitized image of the charter" and "transcription of the charter (PageXML)". The charters are single sheets, so "page" (PageXML's term) would be misleading.
- **Image size:** DDI-C has no element for pixel dimensions, so they go in `fileCont` as text.
- **Transcription dates:** `prodDate` is PageXML `Metadata/Created`, and `verStmt/version/@date` is `Metadata/LastChange`.
- **Not included yet: checksums.** The export has no file checksums. `dataFingerprint` would need the MD5s from the Dataverse API.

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
<fileDscr ID="f882" URI="https://dataverse.bsc.es/api/access/datafile/882">
  <fileTxt ID="ft882" mimeType="image/jpeg">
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
    <fileCont>Digitized image of the parchment charter AMSMB 1-1-17. 3611 x 2838 pixels, 300 dpi, RGB.</fileCont>
    <fileType>JPEG image (JFIF 1.01)</fileType>
    <format vocab="EU Vocabularies: File Type"
            vocabURI="http://publications.europa.eu/resource/authority/file-type"
            vocabInstanceURI="http://publications.europa.eu/resource/authority/file-type/JPEG"
            vocabInstanceCodeTerm="JPEG"
            xml:lang="en">JPEG</format>
  </fileTxt>
  <notes type="language" subject="Languages">Provisional: the dataset's languages are given for every file. The charters are mainly in Medieval Latin; Catalan appears in verbatim statements and in some document types, such as wills and marriage contracts (Datasheet, Languages). Which charters contain Catalan has not been checked. Medieval Catalan will be removed from the files of charters that are entirely in Medieval Latin.</notes>
</fileDscr>
```

### Transcription (PageXML)

```xml
<fileDscr ID="f835" URI="https://dataverse.bsc.es/api/access/datafile/835">
  <fileTxt ID="ft835" mimeType="text/xml">
    <fileName>AMSMB_1-1-17.xml</fileName>
    <fileCitation>
      <titlStmt>
        <titl>AMSMB_1-1-17: transcription of the charter (PageXML)</titl>
      </titlStmt>
      <prodStmt>
        <language typeOfLanguageCode="RFC5646" languageCode="la">Medieval Latin</language>
        <language typeOfLanguageCode="Glottolog" languageCode="medi1250">Medieval Latin</language>
        <language typeOfLanguageCode="RFC5646" languageCode="ca">Medieval Catalan</language>
        <language typeOfLanguageCode="Glottolog" languageCode="oldc1251">Medieval Catalan</language>
        <prodDate date="2025-02-06">2025-02-06</prodDate>
        <software>eScriptorium</software>
      </prodStmt>
    </fileCitation>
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
  <notes type="language" subject="Languages">Provisional: the dataset's languages are given for every file. The charters are mainly in Medieval Latin; Catalan appears in verbatim statements and in some document types, such as wills and marriage contracts (Datasheet, Languages). Which charters contain Catalan has not been checked. Medieval Catalan will be removed from the files of charters that are entirely in Medieval Latin.</notes>
</fileDscr>
```

## Open questions

- **For the specialists: which charters are entirely in Medieval Latin?** Their files lose the Medieval Catalan `language` elements, and their `notes` can be removed.
- **One `fileDscr` per file or per kind of file?** The examples use one per file (200 in all), which matches Dataverse's model and lets each transcription point to its own image in task 3.
- **Checksums:** fetch the MD5s from the Dataverse API for `dataFingerprint`?
