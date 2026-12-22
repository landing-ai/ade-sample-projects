# Search Warrant

**On the website:** [landing.ai/document-type/search-warrant](https://landing.ai/document-type/search-warrant)

The face page of a Los Angeles County search warrant and affidavit. It is a printed court
form with the affiant's sworn statement, the Penal Code 1524 grounds as a row of
X-or-blank lines, the magistrate's signature and issuance block, the Superior Court seal,
a "FILED" stamp and a fax header printed upside down along the bottom edge.

| | |
|---|---|
| Pages | 1 |
| Fields in the extraction schema | 16 |

DPT-3 Pro ran at standard tier through the jobs API, and the extraction used
`extract-20261111`.
Times are the processing time the API reports (`metadata.duration_ms`), not counting
time queued. Costs are the credits billed (`metadata.billing.total_credits`).

## Parse performance

| | DPT-3 Pro |
|---|---|
| Snapshot | `dpt-3-pro-20261111` |
| Output | [`runs/dpt-3-pro-20261111/`](runs/dpt-3-pro-20261111/) |
| Processed (UTC) | 2026-12-22 18:09 |
| Region | US |

### Parse accuracy

| | DPT-3 Pro |
|---|---|
| Characters returned | 3,128 |
| Accuracy | To come |

### Parse speed

Times are from a single run of each model. They vary from run to run with
server load, so treat small differences between models as noise.

| | DPT-3 Pro |
|---|---|
| Total | 36.4 s |
| Per page | 36.4 s |

### Parse cost

| | DPT-3 Pro |
|---|---|
| Total | 1.3 credits |
| Per page | 1.30 credits |

## Extract performance

The Pro markdown was extracted with the schema. "Per value
returned" divides by every non-empty value extracted, so an array of six items counts
six.

| | Pro markdown |
|---|---|
| Snapshot | `extract-20261111` |
| Output | [`runs/dpt-3-pro-20261111/extract-20261111/`](runs/dpt-3-pro-20261111/extract-20261111/) |
| Processed (UTC) | 2026-12-22 18:09 |
| Region | US |

### Extract accuracy

| | Pro markdown |
|---|---|
| Fields requested | 16 |
| Non-null fields returned | 16 |
| Accuracy | To come |

### Extract speed

Times are from a single run of each model. They vary from run to run with
server load, so treat small differences between models as noise.

| | Pro markdown |
|---|---|
| Total | 24.4 s |
| Per schema field (16) | 1.53 s |
| Per value returned | 1.53 s |

### Extract cost

| | Pro markdown |
|---|---|
| Total | 1.3 credits |
| Per schema field (16) | 0.081 credits |
| Per value returned | 0.081 credits |

## Origin

`source/search-warrant-page-3.pdf` is page 3 of an 11-page fax of the **search warrant
and affidavit** filed with the Superior Court of California, County of Los Angeles, in
the 2009 Chris Brown case. It is **1 page, portrait**, a faxed and scanned image with an
OCR text layer.

| | |
|---|---|
| Publisher | Superior Court of California, County of Los Angeles (court filing; the affidavit is by a Los Angeles Police Department detective) |
| Source | [Scribd upload](https://www.scribd.com/document/81929901/Chris-Brown-Police-Report), page 3 of 11, extracted and downloaded by hand |
| Retrieved | 2026-11-16 |
| Clearance | Public |

The detective's affidavit was widely published by news media in March 2009, for example
by NBC Washington ("LAPD Detective's Affidavit Details Alleged Beating By Chris Brown Of
Rihanna"). Scribd is not the publisher; the uploader there is only where this copy came
from.

This page names only officials acting in their role: the detective who swore the
affidavit and the Superior Court judge who issued the warrant. The people and places to
be searched are on the pages it refers to ("SEE PAGE NO. 2 thru 4"), which are not
included. Nothing needed redacting, and the text layer was read to confirm that. The PDF
metadata was cleared and nothing else was changed. Full provenance is in `manifest.json`
under `source.origin`.

## Why this document

### Who processes it

Search warrants move between police, prosecutors, courts and defense counsel, usually as
scans or faxes of signed paper forms.

- **Courts and clerks:** file, index and seal warrants and their returns.
- **Prosecutors:** track which warrants support which evidence in a case.
- **Defense attorneys:** review warrants in discovery and challenge their grounds or
  scope.
- **Law enforcement records units:** log warrants issued, served and returned.
- **Legal research and journalism:** read warrants that have become part of the public
  record.

### What it contains

- **A faxed, filed and scanned court form,** with a stamp running vertically through the
  text and an upside-down fax header.
- **Grounds marked with a bare "X"** in one of six blanks; only the marked one applies.
- **Printed and handwritten values side by side:** the typed affiant and judge, the
  handwritten date, time, district and department.
- **Bracketed checkboxes** for Hobbs sealing and night search, asked twice: once by the
  affiant and once by the judge.
- **Signatures and a court seal** over the issuance block.
