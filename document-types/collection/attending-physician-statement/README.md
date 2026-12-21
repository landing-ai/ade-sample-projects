# Attending Physician Statement

**On the website:** [landing.ai/document-type/attending-physician-statement](https://landing.ai/document-type/attending-physician-statement)

Part B of California EDD form DE 2501, the Physician or Practitioner's Certificate
for a State Disability Insurance claim, filled with specimen data. The treating
physician certifies the patient's treatment period, when the disability began, the ICD
diagnosis codes, findings and treatment, prior treatment and surgery, and whether the
condition is work-related.

| | |
|---|---|
| Pages | 3 |
| Fields in the extraction schema | 35 |

DPT-3 Pro ran at standard tier through the jobs API, and the extraction used
`extract-20261111`.
Times are the processing time the API reports (`metadata.duration_ms`), not counting
time queued. Costs are the credits billed (`metadata.billing.total_credits`).

## Parse performance

| | DPT-3 Pro |
|---|---|
| Snapshot | `dpt-3-pro-20261111` |
| Output | [`runs/dpt-3-pro-20261111/`](runs/dpt-3-pro-20261111/) |
| Processed (UTC) | 2026-12-21 20:23 |
| Region | US |

### Parse accuracy

| | DPT-3 Pro |
|---|---|
| Characters returned | 7,242 |
| Accuracy | To come |

### Parse speed

Times are from a single run of each model. They vary from run to run with
server load, so treat small differences between models as noise.

| | DPT-3 Pro |
|---|---|
| Total | 14.2 s |
| Per page | 4.7 s |

### Parse cost

| | DPT-3 Pro |
|---|---|
| Total | 3.4 credits |
| Per page | 1.13 credits |

## Extract performance

The Pro markdown was extracted with the schema. "Per value
returned" divides by every non-empty value extracted, so an array of six items counts
six.

| | Pro markdown |
|---|---|
| Snapshot | `extract-20261111` |
| Output | [`runs/dpt-3-pro-20261111/extract-20261111/`](runs/dpt-3-pro-20261111/extract-20261111/) |
| Processed (UTC) | 2026-12-21 20:24 |
| Region | US |

### Extract accuracy

| | Pro markdown |
|---|---|
| Fields requested | 35 |
| Non-null fields returned | 28 |
| Accuracy | To come |

### Extract speed

Times are from a single run of each model. They vary from run to run with
server load, so treat small differences between models as noise.

| | Pro markdown |
|---|---|
| Total | 49.6 s |
| Per schema field (35) | 1.42 s |
| Per value returned | 1.77 s |

### Extract cost

| | Pro markdown |
|---|---|
| Total | 2.6 credits |
| Per schema field (35) | 0.074 credits |
| Per value returned | 0.093 credits |

## Origin

`source/de2501-physician-certificate-sample.pdf` is Part B, the Physician or
Practitioner's Certificate, of California EDD form DE 2501, Application for Disability
Insurance Benefits (Rev. 82, 10-24). The EDD fills it with specimen data. It is
**3 pages, portrait**, with a text layer:

- Page 1 (printed page 11): patient, the practitioner and their license, the treatment
  period, and when the disability began
- Page 2 (printed page 12): ICD diagnosis codes, diagnosis, findings and treatment
- Page 3 (printed page 13): prior treatment, surgery, work-relatedness, and the signed
  certification

**This is a state disability-insurance physician certificate, not an insurance
carrier's Attending Physician Statement (APS).** California's State Disability
Insurance program requires one from the treating physician for every claim. A carrier
APS for a life, disability or long-term-care policy asks for the same core information:
who treated the patient, since when, the diagnosis and ICD codes, the treatment, and when
the patient is expected back at work. Publishers rarely release a filled-in carrier APS,
and this is the closest public specimen.

| | |
|---|---|
| Publisher | State of California Employment Development Department (EDD), State Disability Insurance program |
| Source | https://edd.ca.gov/siteassets/files/pdf_pub_ctr/de2501.pdf |
| Retrieved | 2026-10-04, downloaded by script |
| Clearance | Public |

The EDD's Forms and Publications page links this file as "DE 2501 - Sample claim
form", and the same filled pages appear in its paper-claim tutorial. Every page carries a
red "SAMPLE, this page for reference only" banner. The patient is "Sample Claimant", the
SSN is all zeros, and the physician's address is in "Anywhere, CA", so there is no
personal data and nothing was redacted.

The original has 13 pages. Pages 1-10 are instructions, the claimant's authorization
and Part A (the claimant's own statement), so only pages 11-13 were kept. The PDF
metadata was cleared. Full provenance is in `manifest.json` under `source.origin`.

## Why this document

### Who processes it

A physician's statement is the medical evidence behind a disability, life or long-term
care claim. Insurers and benefit programs ask the treating doctor for the same core
facts: diagnosis, treatment, and how long the patient cannot work.

- **State disability insurance programs:** California's SDI requires this certificate
  from the treating physician for every claim.
- **Disability and long-term-care insurers:** claims examiners use an APS to approve
  benefits and set the expected return-to-work date.
- **Life insurance underwriting:** underwriters order an APS to review an applicant's
  medical history.
- **Employers and leave administrators:** they use physician certifications to manage
  leave and return to work.
- **Workers' compensation:** the work-relatedness answers decide which program pays.

### What it contains

- **Comb boxes.** Almost every value is printed one character per box, and dates are
  eight digits with no separators (`01252025`).
- **A red form.** White entry boxes sit on a red ground, and every page carries a red
  SAMPLE banner.
- **Checkbox groups** for treatment interval and yes/no questions, some left unanswered.
- **ICD-10 diagnosis codes** in their own boxes, one of them misprinted by the publisher
  with the digit 5 in place of the letter S.
- **Free-text diagnosis, findings and treatment** written across rows of character
  boxes.
- **A signed certification** on the last page.
