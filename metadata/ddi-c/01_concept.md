# Task 1: concepts for the `metadata.tab` variables

Working notes for task 1 of the [plan](README.md): annotating each variable of `metadata.tab` with a concept from a controlled vocabulary.

Sources:

- **XML:** the `fileDscr` and `dataDscr` sections of `20261203_dataverse-export_original_ddi-codebook_v2_5.xml`. The snippets below add line breaks for readability and are otherwise unchanged.
- **Definitions:** the "Data Fields" section of `data/sample/Datasheet.pdf`.
- **Values:** counted from `metadata.csv` in the full dataset download, all 100 rows.

## What the export gives

Dataverse describes the variables with almost nothing: a name, a label that repeats the name, a format, and a fingerprint (UNF). There is no definition, no concept, and no category list. Everything that gives the columns meaning is in the datasheet, not in the codebook.

The file that the variables belong to:

```xml
<fileDscr ID="f520" URI="https://dataverse.bsc.es/api/access/datafile/520">
  <fileTxt>
    <fileName>metadata.tab</fileName>
    <dimensns>
      <caseQnty>100</caseQnty>
      <varQnty>9</varQnty>
    </dimensns>
    <fileType>text/tab-separated-values</fileType>
  </fileTxt>
  <notes level="file" type="VDC:UNF" subject="Universal Numeric Fingerprint">UNF:6:U0b+M2+5lwgcyjBeeZQ5nQ==</notes>
</fileDscr>
```

All 9 variables have `intrvl="discrete"` and `location fileid="f520"`.

| Variable | ID | Format | Distinct values | Definition (datasheet) |
| --- | --- | --- | --- | --- |
| `reference` | v29 | character | 100 | Name of the image and its PageXML file: archive acronym plus signature |
| `split` | v35 | character | 3 | Train, validation, or test |
| `date` | v30 | numeric | 90 | Year when the manuscript was written |
| `archive` | v33 | character | 1 | Acronym of the archive |
| `signature` | v34 | character | 100 | Signature of the manuscript |
| `scrivener/notary` | v31 | character | 81 | Notary or scrivener who wrote the manuscript |
| `type` | v28 | character | 29 | Type of document, in Catalan |
| `material` | v36 | character | 1 | Parchment or paper |
| `folder` | v32 | character | 30 | Physical folder where the manuscript is kept in the AMSMB archive |

## How a concept is written in DDI-C 2.6

`var/concept`, repeatable:

```xml
<concept vocab="..."
         vocabURI="..."
         vocabInstanceURI="..."
         vocabInstanceCodeTerm="..."
         xml:lang="en">label</concept>
```

- **`vocab`:** the vocabulary's name.
- **`vocabURI`:** the vocabulary's URI.
- **`vocabInstanceURI`:** the term's URI.
- **`vocabInstanceCodeTerm`:** the term's code.
- **Text:** the term's label in the language given by `xml:lang`. Repeat the element for other languages.

`catgry`, which describes a single value, has no `concept` element in 2.6. So concepts for individual values, such as each of the 29 document types, can't be attached there. See the open questions at the end.

## Variables

Fill in the "Concepts" list for each variable. Add more items if a variable needs more than one concept or vocabulary.

### `reference` (v29)

```xml
<var ID="v29" name="reference" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">reference</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:WuUa6WCKB/HY7SC9Q5LooQ==</notes>
</var>
```

- **Definition:** "Name of the digitized image and corresponding transcription in the PageXML format. The reference is composed of the acronym of the archive and the signature of the manuscript (e.g., 'AMSMB_1-1-17')."
- **Values:** unique per row. There are two styles, `AMSMB_1-1-17` and `AMSMB_C1-F1-09`.
- **Role:** the identifier that links each row to its `.jpg` and `.xml` files.
- **Earlier DDI-CDI work** (`amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Reference` (`ConceptualVariable`):** "Archival identifier of a charter. The unique identifier that unambiguously designates a specific charter within the dataset. Composed of the archive acronym and the manuscript signature, separated by an underscore. [...] the primary key linking all dataset files (JPEG image, PageXML transcription, CSV metadata row)."
  - **`amsmb:RV_Reference`:** `TextRepresentation`, format `{ARCHIVE_ACRONYM}_{SIGNATURE}`, with no missing values.
  - **Checked against the data:** `reference` equals `archive` + `_` + `signature` in **99 of 100** rows. The exception is `AMSMB_1-1-17`, whose signature is `1-1-7` (see `docs/project_notes.md`). So "derived from" is true by design, but not true of every value.
  - **Overclaim:** DDI-CDI also says the reference is "designed to be globally unique across archive collections". Nothing guarantees that, because it is a local string, not a persistent identifier. Leave that sentence out.
- **Concepts:**
  - **Concept:** Identifier
  - **Vocabulary:** DCMI Metadata Terms (Dublin Core), namespace `http://purl.org/dc/terms/`
  - **Term URI:** `http://purl.org/dc/terms/identifier`
  - **Definition:** "An unambiguous reference to the resource within a given context." It is a subproperty of Dublin Core Elements 1.1 `http://purl.org/dc/elements/1.1/identifier`. We use the `dcterms:` term to match `created` and `creator`.
  - **Notes:**
    - **"Within a given context":** this fits. The reference is unambiguous within this dataset.
    - **Not a persistent identifier:** DCMI recommends giving persistent identifiers as HTTP URIs. The reference is a local string. The persistent identifiers are the Dataverse file URIs, for example `https://dataverse.bsc.es/api/access/datafile/889`, and those belong in task 2.
    - **Which resource:** the reference identifies the charter, and it also names its two files (`<reference>.jpg`, `<reference>.xml`). So it is the key that task 2's file descriptions and task 3's derivations can point to.
  - **Draft:**

    ```xml
    <var ID="v29" name="reference" intrvl="discrete">
      ...
      <txt>Identifier of the charter within the dataset, formed as the archive acronym and the shelfmark joined by an underscore (e.g. AMSMB_1-1-17). Also the file name stem of the charter's JPEG image and PageXML transcription.</txt>
      <concept vocab="DCMI Metadata Terms"
               vocabURI="http://purl.org/dc/terms/"
               vocabInstanceURI="http://purl.org/dc/terms/identifier"
               vocabInstanceCodeTerm="identifier"
               xml:lang="en">Identifier</concept>
    </var>
    ```

### `split` (v35)

```xml
<var ID="v35" name="split" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">split</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:qq8D5mp86YDFusSSew0fVg==</notes>
</var>
```

- **Definition:** "Either 'train', 'validation', or 'test'."
- **Values:** `train` (60), `validation` (20), `test` (20).
- **Role:** the machine learning split. It describes how the dataset is used, not the manuscript.
- **Earlier DDI-CDI work:** `~/gitlab/ddi-cdi-for-amsmb-dataset/ddi-cdi/jsonld/blocks/amsmb_block5_variables.jsonld`, a separate repository that isn't in this one. It modelled `split` on three levels:
  - **`amsmb:CV_Split` (`ConceptualVariable`):** "Machine learning dataset partition. The partition of the dataset to which a charter belongs for the purposes of training, validating, and testing handwritten text recognition models. Partitioning was performed at the document level to minimise the presence of lines written by the same hand across different splits."
  - **`amsmb:CD_Split` (`ConceptualDomain` and `skos:ConceptScheme`):** "ML split categories", declared `owl:sameAs` Wikidata **Q3985153**. It has three `skos:Concept`s:

    | Value | Count | Use | Wikidata |
    | --- | --- | --- | --- |
    | `train` | 60 charters, 2067 lines | model training | `skos:exactMatch` **Q3997298** |
    | `validation` | 20 charters, 661 lines | hyperparameter tuning | none |
    | `test` | 20 charters, 641 lines | final evaluation | none |

  - **`amsmb:RV_Split` (`RepresentedVariable`):** a `CodeRepresentation`, string, with 3 values and no missing values.
- **Wikidata, checked on 2026-12-03:**
  - **Q3985153:** "training, validation, and test data sets", "three datasets used in machine learning". Labels in en, ca, and es.
  - **Q3997298:** "training set", "facet of machine learning". It is an instance of Q3985153.
  - **No items for validation or test sets:** a search found none, which explains why only `train` has a match.
  - **URI form:** the DDI-CDI file uses page URLs (`https://www.wikidata.org/wiki/Q...`). The entity URIs are `http://www.wikidata.org/entity/Q...`, so use those here.
- **Concepts:**
  - **Concept:** training, validation, and test data sets
  - **Vocabulary:** Wikidata, `http://www.wikidata.org/`
  - **Term URI:** `http://www.wikidata.org/entity/Q3985153`
  - **Notes:**
    - **Not a formal controlled vocabulary:** the earlier work used a local SKOS scheme linked to Wikidata, not a vocabulary published by an authority.
    - **Alternative:** Croissant has split terms of its own (`cr:TrainingSplit`, `cr:ValidationSplit`, `cr:TestSplit`), and the project already uses Croissant. It is worth checking whether they have URIs that resolve.
    - **Values:** `catgry` can't take a `concept`, so the descriptions of each value go in `catgry/labl` and `catgry/txt`. `train` could also carry its Q3997298 link there, as text.
  - **Draft:**

    ```xml
    <var ID="v35" name="split" intrvl="discrete">
      ...
      <txt>The partition of the dataset to which a charter belongs for training, validating, and testing HTR models. Partitioning was done at the document level to minimise lines by the same hand across splits.</txt>
      <catgry><catValu>train</catValu><labl>Training set (60 charters, 2067 lines)</labl></catgry>
      <catgry><catValu>validation</catValu><labl>Validation set (20 charters, 661 lines)</labl></catgry>
      <catgry><catValu>test</catValu><labl>Test set (20 charters, 641 lines)</labl></catgry>
      <concept vocab="Wikidata"
               vocabURI="http://www.wikidata.org/"
               vocabInstanceURI="http://www.wikidata.org/entity/Q3985153"
               vocabInstanceCodeTerm="Q3985153"
               xml:lang="en">training, validation, and test data sets</concept>
    </var>
    ```

    The child order follows the 2.6 `varType` sequence: `txt`, then `catgry`, then `concept`.

### `date` (v30)

```xml
<var ID="v30" name="date" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">date</labl>
  <sumStat type="vald">100.0</sumStat>
  <sumStat type="stdev">81.00586024442549</sumStat>
  <sumStat type="medn">1316.5</sumStat>
  <sumStat type="mean">1337.49</sumStat>
  <sumStat type="min">1208.0</sumStat>
  <sumStat type="mode">.</sumStat>
  <sumStat type="max">1499.0</sumStat>
  <sumStat type="invd">0.0</sumStat>
  <varFormat type="numeric"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:wL1TxNPharmrb9WQBWjfHg==</notes>
</var>
```

- **Definition:** "Year when the manuscript was written."
- **Values:** years from 1208 to 1499, with 90 distinct values.
- **Role:** date of creation, as a year only. Dataverse treats it as a number, so it computed a mean and a standard deviation, which mean little for a year.
- **Format (found):** DDI Alliance controlled vocabulary **Date Type**.
  - **Term:** `GYear`, labelled "Year": "Defines a part of a date - the year (YYYY)."
  - **Vocabulary:** Date Type, version 1.1.2 (2019-11-25), DDI Alliance, CC BY 4.0.
  - **Vocabulary URI:** `http://rdf-vocabulary.ddialliance.org/cv/DateType`
  - **URN:** `urn:ddi:int.ddi.cv:DateType:1.1.2`
  - **Term URI:** `http://rdf-vocabulary.ddialliance.org/cv/DateType/1.1.2/08a1af4`
  - **Browse:** <https://vocabularies.cessda.eu/vocabulary/DateType>, where CESSDA manages the vocabulary, and <https://rdf-vocabulary.ddialliance.org/ddi-cv/DateType/1.1.0/DateType.html>, the DDI Alliance's RDF view of it.
  - **RDF:** the term URIs resolve. An HTTP request with `Accept: text/turtle` returns a `skos:Concept` with `skos:notation "GYear"` and labels in English, Estonian, and Norwegian. The URI without a version, `http://rdf-vocabulary.ddialliance.org/cv/DateType`, returns the 1.1.2 `skos:ConceptScheme`, so 1.1.2 is the current version.
  - **Versions:** the code ID `08a1af4` is the same in every version, but the URI path is not: `.../DateType/1.1.0/08a1af4` and `.../DateType/1.1.2/08a1af4`. The 1.1.0 HTML page says "Version: 1.1.1" and gives the URN `...:DateType:1.1.1`, although its canonical URI is `/1.1.0/`. We use **1.1.2** throughout, because the URI without a version resolves to it.
  - **Where it goes:** the vocabulary's own DDI usage note says that in DDI-Codebook it belongs in `/codeBook/dataDscr/var/varFormat/@otherCategory`, with `category="other"`, and that `controlledVocabUsed` in `docDscr` must declare it. The 2.6 XSD says the same, naming "DataType", "DateType", and "NumericType" for that attribute. **So this is the variable's format, not its concept,** and it goes in `varFormat`, not in `var/concept`.
  - **Status:** CESSDA marks this version as `archived: true` and `discoverable: false`, but not withdrawn, and it is the only published version. Before relying on it, ask CESSDA or DDI whether a successor exists.
  - **Draft:**

    ```xml
    <!-- in dataDscr -->
    <var ID="v30" name="date" intrvl="discrete">
      ...
      <varFormat type="numeric" schema="ISO" category="other" otherCategory="GYear"
                 URI="http://rdf-vocabulary.ddialliance.org/cv/DateType/1.1.2/08a1af4"/>
    </var>

    <!-- in docDscr -->
    <controlledVocabUsed>
      <codeListID>DateType</codeListID>
      <codeListName>Date Type</codeListName>
      <codeListAgencyName>DDI Alliance</codeListAgencyName>
      <codeListVersionID>1.1.2</codeListVersionID>
      <codeListURN>urn:ddi:int.ddi.cv:DateType:1.1.2</codeListURN>
      <usage>
        <selector>/codeBook/dataDscr/var/varFormat</selector>
        <attribute>@otherCategory</attribute>
      </usage>
    </controlledVocabUsed>
    ```

  - **Corrected (2026-12-04) after validating against the 2.6 XSD:** `selector` takes a simple path with no `[@name='date']` filter, and `attribute` needs a leading `@`. Without the filter, the selector covers every `varFormat`, which is accurate here, because `date` is the only variable that uses `otherCategory`.

  - **Why `URI`:** `otherCategory` only takes a code (`xs:NMTOKEN`), so the term's URI can't go there. `varFormat/@URI`, "a network identifier for the format definition", is the attribute that can hold it.
  - **Note:** `category` also accepts `date` directly, but that only says "a date". `other` plus `GYear` is what records "year only".
- **Concepts** (what the variable means, as distinct from its format):
  - **Concept:** Date Created
  - **Vocabulary:** DCMI Metadata Terms (Dublin Core), namespace `http://purl.org/dc/terms/`
  - **Term URI:** `http://purl.org/dc/terms/created`
  - **Definition:** "Date of creation of the resource." It is a subproperty of `dcterms:date`, and DCMI recommends expressing the value as for `dcterms:date`, which a year (YYYY) satisfies.
  - **Notes:**
    - **Resource:** here the resource is the **original charter**, written between 1208 and 1499, not the JPEG or the PageXML file. If we later describe the files themselves, as in task 2, their creation dates are different and must not use this value.
    - **Annotation dates:** these are not in the table. Each PageXML file records its own in `PcGts/Metadata`, written by eScriptorium: `Created` and `LastChange`, both timestamps in ISO 8601. Across the 100 files, `Created` ranges from 2024-12-10 to 2025-02-20, and `LastChange` from 2024-12-11 to 2025-02-27. These dates describe the transcription file, so they belong to task 2, not to this variable. They map to `dcterms:created` and `dcterms:modified` of the file.
    - **Kind of term:** `dcterms:created` is an `rdf:Property`, not a SKOS concept. It still works as a `vocabInstanceURI`, because the attribute takes any URI.
  - **Draft:**

    ```xml
    <concept vocab="DCMI Metadata Terms"
             vocabURI="http://purl.org/dc/terms/"
             vocabInstanceURI="http://purl.org/dc/terms/created"
             vocabInstanceCodeTerm="created"
             xml:lang="en">Date Created</concept>
    ```

### `archive` (v33)

```xml
<var ID="v33" name="archive" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">archive</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:9TNf4xCEOzpOF2AdhbfjTg==</notes>
</var>
```

- **Definition:** "Acronym of the archive."
- **Values:** always `AMSMB`, the Archive of the Marquises of Santa Maria de Barberà, in Vilassar de Dalt.
- **Role:** the holding institution.
- **Earlier DDI-CDI work** (`amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Archive` (`ConceptualVariable`):** "Custodian archive of a charter. The archive institution that holds the physical charter and made it available for digitization. Identifies the provenance and custody chain of the physical document."
  - **`amsmb:CD_Archive` (`ConceptualDomain` and `skos:ConceptScheme`):** "Archive institutions", currently with one entry, "designed to be extended as documents from other archives are added".
  - **`amsmb:cat_archive_AMSMB`:** "Archive of the Marquises of Santa Maria de Barberà, Vilassar de Dalt, Catalonia", `owl:sameAs` `amsmb:org_AMSMB`. That organisation node links to Wikidata **Q117227139** in `blocks/amsmb_block12_structure.jsonld` only, not in the other two copies.
- **Wikidata, checked on 2026-12-03:** Q117227139 is "Archive of the Marquises of Santa Maria de Barberà" (ca: "Arxiu dels Marquesos de Santa Maria de Barberà"), "archive in Catalonia, located in the Castle of the Marquises of Santa Maria de Barberà".
- **Concepts:**
  - **Concept:** has or had holder
  - **Vocabulary:** Records in Contexts Ontology (RiC-O), version 1.1 (2025-05-22), International Council on Archives (ICA). Namespace `https://www.ica.org/standards/RiC/ontology#`
  - **Term URI:** `https://www.ica.org/standards/RiC/ontology#hasOrHadHolder`
  - **Definition:** the inverse of `rico:isOrWasHolderOf`, which "connects an Agent to a Record Resource or Instantiation that the Agent holds or held". The domain is `rico:RecordResource` or `rico:Instantiation`, the range is `rico:Agent`, and it is a subproperty of `rico:hasOrHadManager`.
  - **Why this term:** the column means custodianship of the physical charter. Two alternatives were considered and rejected:
    - **`edm:dataProvider`:** "The name or identifier of the organisation who contributes data indirectly to an aggregation service". It describes who supplies the data, and its domain is `ore:Aggregation`, not the object. The holder and the data provider are often the same institution, but not necessarily.
    - **`schema:holdingArchive`:** "ArchiveOrganization that holds, keeps or maintains the ArchiveComponent". It fits too, but RiC-O is the archival community's own standard, and "has or had" allows custody to change over time.
  - **Notes:**
    - **Several archives:** the concept describes the variable, so it holds for any number of archives. Each new archive is one more value (`catgry`).
    - **Value links:** `catgry` has no `concept`, so the Wikidata link of each archive goes in its `catgry/txt`.
  - **Draft:**

    ```xml
    <var ID="v33" name="archive" intrvl="discrete">
      ...
      <txt>Archive institution that holds the physical charter and made it available for digitization.</txt>
      <catgry>
        <catValu>AMSMB</catValu>
        <labl>Archive of the Marquises of Santa Maria de Barberà (Vilassar de Dalt, Catalonia)</labl>
        <txt>Wikidata: http://www.wikidata.org/entity/Q117227139</txt>
      </catgry>
      <concept vocab="Records in Contexts Ontology (RiC-O)"
               vocabURI="https://www.ica.org/standards/RiC/ontology"
               vocabVersionID="1.1"
               vocabAgencyName="International Council on Archives"
               vocabInstanceURI="https://www.ica.org/standards/RiC/ontology#hasOrHadHolder"
               vocabInstanceCodeTerm="hasOrHadHolder"
               xml:lang="en">has or had holder</concept>
    </var>
    ```

### `signature` (v34)

```xml
<var ID="v34" name="signature" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">signature</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:1T6+m9G28jn89TTCDeXg8g==</notes>
</var>
```

- **Definition:** "Signature of the manuscript (e.g., '1-1-17')."
- **Values:** unique per row, such as `1-1-17` and `C1-F1-09`. One known error in the source: `AMSMB_1-1-17` has signature `1-1-7`.
- **Role:** the archival call number, or shelfmark. Here "signature" means the call number, not a person's signature.
- **Earlier DDI-CDI work** (`amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Signature` (`ConceptualVariable`):** "Shelfmark (signatura topogràfica) of a charter within its custodian archive. [...] the local identifier assigned to the physical charter within the AMSMB archive's cataloguing system. It encodes the hierarchical physical location of the document: drawer, folder, and charter number, separated by hyphens. The drawer component may be numeric (e.g. '7') or alphanumeric (e.g. 'C1')."
  - **`amsmb:RV_Signature`:** `TextRepresentation`, a hyphen-separated code, for example `1-1-17`, `C1-F1-09`, or `C1-F14-55`. It is local to the AMSMB archive, with no missing values.
- **Checked against the data:** the signatures follow **two systems**:

  | System | Rows | Example | Relation to `folder` |
  | --- | --- | --- | --- |
  | Alphanumeric, `C1-F1-09` | 52 | `C1-F1-09`, in folder `F1` | The folder is always the middle part, the letter+number block before the charter number. |
  | Numeric, `1-1-17` | 48 | `1-55-24`, in folder `D1` | The folder never appears. Almost all start with `1-` (two start with `37-` and `11-`), but their folders vary: `C1` (15), `A1` (6), `C4` (3), and 19 others. |

  So only the alphanumeric signatures encode the folder. The numeric ones look like an older catalogue system, with `folder` giving where the charter is kept now. **Ask Ramon Sarobe or the AMSMB** to confirm before stating it.
- **Concepts** (two, at different levels):
  1. **What the variable is: an identifier assigned by the archive.**
     - **Concept:** identifier
     - **Vocabulary:** Records in Contexts Ontology (RiC-O), version 1.1, ICA. It is the same vocabulary as `archive` (`rico:hasOrHadHolder`).
     - **Term URI:** `https://www.ica.org/standards/RiC/ontology#identifier`
     - **Definition:** "A word, number, letter, symbol, or any combination of these used to uniquely identify or reference an individual instance of an entity within a specific information domain." Its examples include "F 1204 (example of a local identifier for a record set assigned by a repository)".
     - **Scope note:** "Both the domain within which the identifier is unique, and the rules used in forming the identifier value should be provided with the identifier value." The draft's `txt` does that.
     - **Note:** RiC-O has no "shelfmark" term. Its pattern is an identifier plus an `IdentifierType`, and concept 2 plays the role of that type.
  2. **What kind of identifier it is: a shelfmark.**
     - **Concept:** shelf marks
     - **Vocabulary:** Getty Art & Architecture Thesaurus (AAT)
     - **Term URI:** `http://vocab.getty.edu/aat/300404704`. The web view is `http://vocab.getty.edu/page/aat/300404704`.
     - **Scope note:** "Identifying numeric or alpha codes found, usually on the spine, of a manuscript, book or other volume, giving the location where the item can be found in the library."
     - **Hierarchy:** its broader term is `aat:300417447`, "identification numbers and codes", in the Objects Facet under "identifying artifacts". So AAT itself classes shelf marks as identifiers.
     - **Notes:**
       - **Book wording:** the scope note is written for books ("spine", "library"). The meaning, a location-based code for a manuscript, fits the *signatura topogràfica*.
       - **Source:** the scope note and hierarchy were read from the AAT page by the user on 2026-12-03. Getty refused automated queries from this environment.
- **Not `dcterms:identifier`:** `reference` already uses it as the dataset's own key. RiC-O and AAT keep the archive's shelfmark distinct from it.
- **Draft:**

  ```xml
  <var ID="v34" name="signature" intrvl="discrete">
    ...
    <txt>Shelfmark (signatura topogràfica) of the charter: the local identifier assigned by the AMSMB archive, unique within that archive. Hyphen-separated alphanumeric code (e.g. 1-1-17, C1-F1-09).</txt>
    <concept vocab="Records in Contexts Ontology (RiC-O)"
             vocabURI="https://www.ica.org/standards/RiC/ontology"
             vocabVersionID="1.1"
             vocabAgencyName="International Council on Archives"
             vocabInstanceURI="https://www.ica.org/standards/RiC/ontology#identifier"
             vocabInstanceCodeTerm="identifier"
             xml:lang="en">identifier</concept>
    <concept vocab="Getty Art &amp; Architecture Thesaurus (AAT)"
             vocabURI="http://vocab.getty.edu/aat/"
             vocabAgencyName="Getty Research Institute"
             vocabInstanceURI="http://vocab.getty.edu/aat/300404704"
             vocabInstanceCodeTerm="300404704"
             xml:lang="en">shelf marks</concept>
  </var>
  ```

  The `txt` leaves out "drawer, folder, charter number" until the question about `folder` is answered.

### `scrivener/notary` (v31)

```xml
<var ID="v31" name="scrivener/notary" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">scrivener/notary</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:u8eF9oelAfboiX/Av87vJA==</notes>
</var>
```

- **Definition:** "Name of the notary or scrivener who wrote the manuscript."
- **Values:** 81 distinct names, in Catalan form, for example `Pere Pometa`, `Arnau d'Illes`, and `Jaume Maimó (àlies Talamanca)`.
- **Role:** the person who wrote the document: its hand, or scribe. The sample JSON calls this field `hand`.
- **Earlier DDI-CDI work** (`~/gitlab/ddi-cdi-for-amsmb-dataset/ddi-cdi/jsonld/blocks/amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Notary` (`ConceptualVariable`):** "Name of the notary or scrivener of a charter. The personal name of the legal professional (notary or scrivener) responsible for writing and authenticating the charter. In medieval notarial practice, the notary's identity is attested by their personal Signum (cross-signature) and by the subscription formula at the end of the document."
  - **`amsmb:CD_Notary` (`SentinelConceptualDomain`):** free text, with names as they appear in the manuscript, capitalized, and spelling variants not normalized. It declares a sentinel value for unknown authors:
    - **`s.n.`** (*sine nomine*, "without a name"), `owl:sameAs` Wikidata **Q257086**, "Latin expression meaning 'without a name'". The data has **8** rows with this value.
- **Concepts:**
  - **Concept:** Creator
  - **Vocabulary:** DCMI Metadata Terms (Dublin Core), namespace `http://purl.org/dc/terms/`
  - **Term URI:** `http://purl.org/dc/terms/creator`
  - **Definition:** "An entity responsible for making the resource." It is a subproperty of `dc:creator` and `dcterms:contributor`, and equivalent to `foaf:maker`. Its range includes `dcterms:Agent`.
  - **Notes:**
    - **Pairs with `date`:** `dcterms:created` gives when the resource was made, and `dcterms:creator` gives who made it. Both describe the same resource, **the original charter**.
    - **Not the transcriber:** this column holds the medieval notary or scrivener. The person who transcribed the charter (Ramon Sarobe) and the tool that made the PageXML (eScriptorium) created the transcription file, so they belong in task 2's file description, not here.
    - **Names, not identifiers:** DCMI recommends identifying the creator with a URI. The values here are plain names, with no authority identifiers, so they are literals. Linking them to a person authority, such as VIAF or Wikidata, is possible future work, if the notaries exist there.
    - **`s.n.`:** describe it as a category in its own right: `catgry` with `catValu` `s.n.` and a label saying "sine nomine: notary or scrivener unknown". Possibly mark it `missing="Y"`; to be decided.
  - **Draft:**

    ```xml
    <var ID="v31" name="scrivener/notary" intrvl="discrete">
      ...
      <txt>Name of the notary or scrivener who wrote and authenticated the charter, attested by their Signum and subscription formula. Names are transcribed as they appear in the manuscript; spelling variants are not normalized.</txt>
      <catgry missing="Y">
        <catValu>s.n.</catValu>
        <labl>sine nomine: notary or scrivener unknown</labl>
      </catgry>
      <concept vocab="DCMI Metadata Terms"
               vocabURI="http://purl.org/dc/terms/"
               vocabInstanceURI="http://purl.org/dc/terms/creator"
               vocabInstanceCodeTerm="creator"
               xml:lang="en">Creator</concept>
    </var>
    ```

### `type` (v28)

```xml
<var ID="v28" name="type" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">type</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:DA71vPZ7DhzvQ9X5kdjSeA==</notes>
</var>
```

- **Definition:** "Type of document (e.g., last will, oath, donation). Note that this field is in Catalan."
- **Role:** the kind of legal act recorded in the charter.
- **Values:** 29 distinct values, in Catalan, with their counts:

| Value | Count | Value | Count |
| --- | --- | --- | --- |
| Venda | 29 | Àpoca | 2 |
| Establiment | 20 | Concòrdia | 2 |
| Donació | 8 | Reconeixement | 2 |
| Testament | 5 | Permuta | 1 |
| Confirmació | 3 | Afranquiment | 1 |
| Definició | 3 | Donació entre vius | 1 |
| Infeudació | 2 | Comunitat de béns | 1 |
| Homenatge | 2 | Capítols matrimonials | 1 |
| Jurament | 2 | Sentència arbitral | 1 |
| Àpoca dotal | 2 | Sentència | 1 |
| Dot | 2 | Inventari | 1 |
| Absolució | 2 | Clàusula testamentària | 1 |
| | | Promesa | 1 |
| | | Reducció de cens | 1 |
| | | Poders | 1 |
| | | Esponsalici | 1 |
| | | Institució d'aniversari | 1 |

- **Earlier DDI-CDI work** (`amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Type` (`ConceptualVariable`):** "Legal nature of a notarial charter". "The type of legal act recorded in the charter, determined by its content and formal structure. Classified by Ramon Sarobe according to standard medieval diplomatic typology."
  - **Note in the earlier work:** "Future work: ontological alignment of the 29 categories to Getty AAT, CIDOC-CRM or a domain-specific medieval diplomatic..." The VID below is that domain-specific vocabulary.
- **Vocabulary: VID**, the *Vocabulaire international de la diplomatique*.
  - **Source:** Commission Internationale de Diplomatique, ed. M. Milagros Cárcel Ortí, 2nd edition, Universitat de València, 1997. Published as SKOS by the Charters Encoding Initiative (CEI, LMU Munich), maintained by Georg Vogeler.
  - **Online:** <http://www.cei.lmu.de/VID/>, SKOS file <http://www.cei.lmu.de/VID/skos/VID.skos.ttl>. Term URIs are fragments, such as `http://www.cei.lmu.de/VID/#VID_484`.
  - **Languages:** French is the base language. Every one of its 1,202 terms has a French `prefLabel`. Other languages are `altLabel`s, and not every term has them:

    | Language | altLabels |
    | --- | --- |
    | German | 938 |
    | Latin | 915 |
    | Spanish | 719 |
    | Italian | 636 |
    | English | 588 |
    | Old French | 36 |
    | Catalan | 21 |
    | Portuguese | 10 |

  - **Caveat:** the VID site says the conversion from print is not finished. Some labels have OCR errors, such as Catalan `àpocà` for *àpoca*.
- **Concepts:**
  - **Concept:** nature juridique des actes (es: *naturaleza jurídica de los documentos*). The VID has no English label for it.
  - **Vocabulary:** VID, `http://www.cei.lmu.de/VID/`
  - **Term URI:** `http://www.cei.lmu.de/VID/#VID_424`
  - **Definition:** "La nature juridique des actes est déterminée par le type des droits et des obligations que la volonté de leurs auteurs fait naître, modifier, renouveler, confirmer ou éteindre." In English: the legal nature of an act is determined by the kind of rights and obligations that its authors' will creates, changes, renews, confirms or ends.
  - **Notes:**
    - **Matches the earlier work:** it is almost word for word the DDI-CDI title, "Legal nature of a notarial charter".
    - **Considered and set aside:**
      - `dcterms:type`, "The nature or genre of the resource". Correct, but too general.
      - `rico:hasDocumentaryFormType`. RiC-O defines documentary form by "extrinsic and intrinsic elements". That is the VID's *nature diplomatique*, the form of the document, not its legal nature.
    - **Labels:** VID_424 has only French and Spanish labels. The concept can repeat, so give one `concept` per language.
- **Values:** a VID term for each of the 29 types.
  - **Status: to be validated** by the specialists, especially the rows marked uncertain or with no match. The matching was done from the labels.
  - **Where it goes:** `catgry` has no `concept` element, so each term's URI goes in `catgry/txt`, as for `material`.

  | Type | Count | VID term | VID URI | Match |
  | --- | --- | --- | --- | --- |
  | Venda | 29 | vente (es: venta) | `#VID_484` | Good |
  | Establiment | 20 | concession en emphythéose (es: enfitéusis) | `#VID_450` | Good |
  | Donació | 8 | donation (es: donación) | `#VID_425` | Good |
  | Testament | 5 | testament (es: testamento) | `#VID_428` | Good |
  | Confirmació | 3 | confirmation (es: confirmación) | `#VID_51` | Uncertain: in the VID's general section, perhaps the confirmation of an earlier act by an authority |
  | Definició | 3 | none | | Uncertain: the VID has only renunciation *clauses* (`#VID_222`, `#VID_223`), not a renunciation act |
  | Infeudació | 2 | concession en fief (es: infeudación) | `#VID_470` | Good |
  | Homenatge | 2 | serment de fidélité, hommage (es: homenaje) | `#VID_474` | Good |
  | Jurament | 2 | serment de fidélité | `#VID_474` | Uncertain: only if it is a feudal oath |
  | Àpoca dotal | 2 | quittance (es: carta de pago) | `#VID_487` | Broader term |
  | Dot | 2 | dot (es: carta dotal) | `#VID_439` | Good |
  | Absolució | 2 | none | | No match |
  | Àpoca | 2 | quittance (ca: àpoca) | `#VID_487` | Good |
  | Concòrdia | 2 | none | | No match |
  | Reconeixement | 2 | reconnaissance (es: reconocimiento, cabrevación) | `#VID_463` | Good |
  | Permuta | 1 | acte d'échange (es: permuta) | `#VID_486` | Good |
  | Afranquiment | 1 | none | | No match |
  | Donació entre vius | 1 | donation | `#VID_425` | Broader term |
  | Comunitat de béns | 1 | none | | No match |
  | Capítols matrimonials | 1 | contrat de mariage (la: capitulatio matrimonii) | `#VID_439a` | Good |
  | Sentència arbitral | 1 | none | | No match |
  | Sentència | 1 | notice de plaid (es: sentencia) | `#VID_389` | Uncertain: an early-medieval record of a court case |
  | Inventari | 1 | none | | No match: the VID's *inventaire* is an archival finding aid |
  | Clàusula testamentària | 1 | testament | `#VID_428` | Broader term |
  | Promesa | 1 | none | | No match |
  | Reducció de cens | 1 | cens (es: censo) | `#VID_461a` | Broader term |
  | Poders | 1 | none | | No match |
  | Esponsalici | 1 | douaire (ca: exovar) | `#VID_441` | Good |
  | Institució d'aniversari | 1 | fondation d'anniversaire (es: fundación de aniversario) | `#VID_437` | Good |

  - **Totals:** 13 good matches (76 charters), 4 broader terms (5 charters), 4 uncertain (9 charters), and 8 with no match (10 charters).
  - **No match:** leave the `catgry` without a VID link, with a note that the VID has no term for it.
- **For the specialists:** the same mapping, grouped by how sure the match is. VID terms are given by their French label, with a Spanish label where the VID has one. All URIs start with `http://www.cei.lmu.de/VID/`.

  **OK** (13 types, 76 charters): please confirm.

  | Count | Type | VID match |
  | --- | --- | --- |
  | 29 | Venda | vente (es: venta), `#VID_484` |
  | 20 | Establiment | concession en emphythéose (es: enfitéusis), `#VID_450` |
  | 8 | Donació | donation (es: donación), `#VID_425` |
  | 5 | Testament | testament (es: testamento), `#VID_428` |
  | 2 | Infeudació | concession en fief (es: infeudación), `#VID_470` |
  | 2 | Homenatge | serment de fidélité, hommage (es: homenaje), `#VID_474` |
  | 2 | Dot | dot (es: carta dotal), `#VID_439` |
  | 2 | Àpoca | quittance (es: carta de pago; ca: àpoca), `#VID_487` |
  | 2 | Reconeixement | reconnaissance (es: reconocimiento), `#VID_463` |
  | 1 | Permuta | acte d'échange (es: permuta), `#VID_486` |
  | 1 | Capítols matrimonials | contrat de mariage (la: capitulatio matrimonii), `#VID_439a` |
  | 1 | Esponsalici | douaire (ca: exovar), `#VID_441` |
  | 1 | Institució d'aniversari | fondation d'anniversaire (es: fundación de aniversario), `#VID_437` |

  **In doubt** (8 types, 14 charters): is the match right, or is there a better term?

  | Count | Type | VID match | Doubt |
  | --- | --- | --- | --- |
  | 3 | Confirmació | confirmation (es: confirmación), `#VID_51` | In the VID's general section; may mean confirmation by an authority |
  | 3 | Definició | - | The VID has only renunciation clauses (`#VID_222`, `#VID_223`), not a renunciation act |
  | 2 | Jurament | serment de fidélité, `#VID_474` | Right only if it is a feudal oath |
  | 2 | Àpoca dotal | quittance, `#VID_487` | Broader term |
  | 1 | Donació entre vius | donation, `#VID_425` | Broader term |
  | 1 | Clàusula testamentària | testament, `#VID_428` | Broader term |
  | 1 | Reducció de cens | cens (es: censo), `#VID_461a` | Broader term |
  | 1 | Sentència | notice de plaid (es: sentencia), `#VID_389` | An early-medieval record of a court case |

  **Not found** (8 types, 10 charters): is there a VID term we missed, or another vocabulary to use?

  | Count | Type | VID match |
  | --- | --- | --- |
  | 2 | Absolució | - |
  | 2 | Concòrdia | - |
  | 1 | Afranquiment | - |
  | 1 | Comunitat de béns | - |
  | 1 | Sentència arbitral | - |
  | 1 | Inventari | - (the VID's *inventaire* is an archival finding aid) |
  | 1 | Promesa | - |
  | 1 | Poders | - |
- **Draft:**

  ```xml
  <var ID="v28" name="type" intrvl="discrete">
    ...
    <txt>Legal nature of the act recorded in the charter, in Catalan, as classified by Ramon Sarobe following medieval diplomatic typology.</txt>
    <catgry>
      <catValu>Venda</catValu>
      <labl>Venda (sale)</labl>
      <txt>VID: vente, http://www.cei.lmu.de/VID/#VID_484</txt>
    </catgry>
    <!-- ... one catgry per type ... -->
    <concept vocab="Vocabulaire international de la diplomatique (VID)"
             vocabURI="http://www.cei.lmu.de/VID/"
             vocabAgencyName="Commission Internationale de Diplomatique"
             vocabInstanceURI="http://www.cei.lmu.de/VID/#VID_424"
             vocabInstanceCodeTerm="VID_424"
             xml:lang="fr">nature juridique des actes</concept>
    <concept vocab="Vocabulaire international de la diplomatique (VID)"
             vocabURI="http://www.cei.lmu.de/VID/"
             vocabAgencyName="Commission Internationale de Diplomatique"
             vocabInstanceURI="http://www.cei.lmu.de/VID/#VID_424"
             vocabInstanceCodeTerm="VID_424"
             xml:lang="es">naturaleza jurídica de los documentos</concept>
  </var>
  ```

### `material` (v36)

```xml
<var ID="v36" name="material" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">material</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:MWMBAb9OQslPCYpApw0EzA==</notes>
</var>
```

- **Definition:** "Either parchment or paper (in this dataset, it is always 'parchment')."
- **Values:** always `parchment`.
- **Role:** the writing support of the manuscript.
- **Earlier DDI-CDI work** (`amsmb_block5_variables.jsonld`):
  - **`amsmb:CV_Material` (`ConceptualVariable`):** "Writing support material of a charter. The physical material on which the charter text is written. Relevant for preservation assessment, digitization parameters, and palaeographic analysis. All charters in this dataset are on parchment (animal skin), which were the formal copies delivered to clients. Notarial protocols (drafts) kept by the notary were written on paper and are not included in this dataset."
  - **`amsmb:CD_Material` (`ConceptualDomain` and `skos:ConceptScheme`):** "Writing support material", with two values:
    - **`parchment`:** "Animal skin processed for writing", `owl:sameAs` Wikidata **Q226697**. It is used for all 100 charters.
    - **`paper`:** declared for future additions but not present, `owl:sameAs` Wikidata **Q11472**.
- **Wikidata, checked on 2026-12-03:** Q226697 is "parchment", "animal skin processed for writing or painting on". Q11472 is "paper", "thin, flexible material mainly used for writing upon, printing upon, drawing or for packaging".
- **Concepts:**
  - **Concept:** Medium
  - **Vocabulary:** DCMI Metadata Terms (Dublin Core), namespace `http://purl.org/dc/terms/`
  - **Term URI:** `http://purl.org/dc/terms/medium`
  - **Definition:** "The material or physical carrier of the resource." Its domain includes `dcterms:PhysicalResource`, and its range includes `dcterms:PhysicalMedium`, "A physical material or carrier", whose examples include "paper, canvas, or DVD". It is a subproperty of `dcterms:format`.
  - **Notes:**
    - **Resource:** the original charter, the physical document, as for `date` and `scrivener/notary`. The JPEG and PageXML files have formats (task 2), not a medium.
    - **Consistent with other variables:** this is the fourth Dublin Core term in the codebook, after `identifier`, `created`, and `creator`.
    - **Values:** `catgry` has no `concept`, so the Wikidata link of `parchment` goes in its `catgry/txt`. `paper` isn't in the data. A `catgry` for it can be added once paper documents are included.
    - **Possible later step:** the material values could also be linked to Getty AAT, which the codebook already uses for `signature`. Not checked yet.
  - **Draft:**

    ```xml
    <var ID="v36" name="material" intrvl="discrete">
      ...
      <txt>Material on which the charter is written. All charters in this dataset are on parchment, the formal copies delivered to clients; the notaries' paper drafts (protocols) are not included.</txt>
      <catgry>
        <catValu>parchment</catValu>
        <labl>parchment</labl>
        <txt>Animal skin processed for writing. Wikidata: http://www.wikidata.org/entity/Q226697</txt>
      </catgry>
      <concept vocab="DCMI Metadata Terms"
               vocabURI="http://purl.org/dc/terms/"
               vocabInstanceURI="http://purl.org/dc/terms/medium"
               vocabInstanceCodeTerm="medium"
               xml:lang="en">Medium</concept>
    </var>
    ```

### `folder` (v32)

```xml
<var ID="v32" name="folder" intrvl="discrete">
  <location fileid="f520"/>
  <labl level="variable">folder</labl>
  <varFormat type="character"/>
  <notes subject="Universal Numeric Fingerprint" level="variable" type="Dataverse:UNF">UNF:6:I26Elk8AB7iY4R8DZC1sEw==</notes>
</var>
```

- **Definition:** "Physical folder where the physical manuscript is stored in the AMSMB archive."
- **Values:** 30 distinct values, such as `F3` (18), `C1` (15), `F2` (13), and `F1` (10).
- **Role:** the physical location of the manuscript in the archive.
- **Decision (2026-12-03): treated like `signature`,** as another shelfmark-type identifier assigned by the archive, with the same two concepts.
  - **Why:** how a folder relates to a shelfmark depends on each archive's cataloguing system. Choosing a location concept from AMSMB's particular case would generalize one archive's practice to every archive the dataset might include. Treating the folder as an identifier assigned by the archive holds for any archive.
  - **What the AMSMB data shows** (details under `signature`): in the 52 alphanumeric signatures, the folder is part of the signature. In the 48 numeric ones it isn't.
  - **Considered and set aside:** `edm:currentLocation`, "The geographic location and/or name of the repository, building, site, or other entity whose boundaries presently include the resource". It is equivalent to CIDOC-CRM `P55 has current location`.
- **Concepts** (the same as `signature`):
  1. **Concept:** identifier. RiC-O 1.1, ICA. Term URI `https://www.ica.org/standards/RiC/ontology#identifier`
  2. **Concept:** shelf marks. Getty AAT. Term URI `http://vocab.getty.edu/aat/300404704`
- **Draft:**

  ```xml
  <var ID="v32" name="folder" intrvl="discrete">
    ...
    <txt>Folder in which the physical charter is stored in the AMSMB archive: an alphanumeric code assigned by the archive (e.g. F1, C1).</txt>
    <concept vocab="Records in Contexts Ontology (RiC-O)"
             vocabURI="https://www.ica.org/standards/RiC/ontology"
             vocabVersionID="1.1"
             vocabAgencyName="International Council on Archives"
             vocabInstanceURI="https://www.ica.org/standards/RiC/ontology#identifier"
             vocabInstanceCodeTerm="identifier"
             xml:lang="en">identifier</concept>
    <concept vocab="Getty Art &amp; Architecture Thesaurus (AAT)"
             vocabURI="http://vocab.getty.edu/aat/"
             vocabAgencyName="Getty Research Institute"
             vocabInstanceURI="http://vocab.getty.edu/aat/300404704"
             vocabInstanceCodeTerm="300404704"
             xml:lang="en">shelf marks</concept>
  </var>
  ```

## Open questions

- **Concepts for values:** `catgry` has no `concept` element, so where can a concept for each value of `type` (or of `material`) go? Options include `catgry/txt` with the term's URI, or listing the values in `otherMat`.
- **`type` values, for the specialists:** confirm the VID matches in the `type` table, and suggest terms for the uncertain and unmatched types (Confirmació, Definició, Jurament, Sentència, Absolució, Concòrdia, Afranquiment, Comunitat de béns, Sentència arbitral, Inventari, Promesa, Poders).
- **Definitions:** should the datasheet definitions go into the codebook too? `var/txt` holds a variable's definition, so this would fill the biggest gap in the export.
- **Grouping:** should the variables be grouped with `varGrp`, which also takes a `concept`? For example: identification (`reference`, `archive`, `signature`, `folder`), description (`date`, `scrivener/notary`, `type`, `material`), and machine learning (`split`).
