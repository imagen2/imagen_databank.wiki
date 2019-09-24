We discuss software infrastructure of the Imagen project.

## Recruitment and acquisition centres

The Imagen project is a longitudinal study with 4 time points so far:

| ID  | Time point    | Age |
|:----|---------------|----:|
| BL  | _baseline_    |  14 |
| FU1 | _follow up 1_ |  16 |
| FU2 | _follow up 2_ |  19 |
| FU3 | _follow up 3_ |  22 |

The databank team collect, curate, and publish data from the following recruitment and acquisition centres:

| ID | CENTRE      |
|---:|-------------|
| 01 | LONDON      |
| 02 | NOTTINGHAM  |
| 03 | DUBLIN      |
| 04 | BERLIN      |
| 05 | HAMBURG     |
| 06 | MANNHEIM    |
| 07 | PARIS       |
| 08 | DRESDEN     |

## From acquisition centres to databank

Acquisition centres send pseudonymized data to the database team:
* Acquisition centres collect clinical and environmental data using [Psytools](https://www.delosis.com), [Dawba](http://dawba.info) and [Cantab](http://www.cambridgecognition.com/cantab/):
  * **Psytools data** are exported daily and automatically from the [Delosis server](https://www.delosis.com) into CSV files pseudonymized with _PSC1_.
  * The database team manually download **Dawba data** from the [Dawba server](https://dawbacore.net) into CSV files pseudonymized with specific _Dawba_ codes, different for each time point.
  * **Cantab data** are sent alongside neuroimaging data.
* Acquisition centres pseudonymize **biological samples** at the source using _PSC1_ codes. The biobank team collect samples and collate genetic data before sending them to the databank.
* Acquisition centres anonymize **DICOM files** before sending them to the databank. Again subjects are identified by their _PSC1_ code only.

The database team, acting as a trusted third party, pseudonymize data a second time, by converting dates to age and _PSC1_ identifiers to _PSC2_. We provide a list of [[valid identifiers]] to help end-users detect and investigate possible identifier errors.

## Databank operations

Databank operations are described in specific pages:
* [[Questionnaires]]: download, anonymize and preprocess questionnaires.