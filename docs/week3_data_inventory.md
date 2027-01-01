# Data Inventory — Week 3

Pathway: A (PDF/TXT). Raw PDFs are kept in the Colab workspace and are not committed to GitHub (redistribution terms not yet verified).

## Requirement-to-Data Mapping (Step A1)

| Requirement ID | Needed information / feature | Candidate source | Why usable / constraint |
|---|---|---|---|
| FR1-FR3: answer applicability, required fields, and process questions | Current e-Invoice rules, document types, data fields, and submission process | S01 LHDN e-Invoice Guideline; S02 LHDN e-Invoice Specific Guideline; S03 LHDN e-Invoice FAQs | Official and public (hasil.gov.my), so authoritative. Long, versioned PDFs; S02 contains tables that extract as fragments. S03 is question-and-answer style and has no version number. |
| FR4 / RAI2: cite document, version, and section | Document name, version, and page identity for every chunk | S01, S02, and S03 (cover page version or date, page numbers), plus filename and SHA-256 | Printed page numbers match PDF page order on sampled pages (1, 32, 67), so page-level citation is feasible. |
| RAI3 / NFR4: version awareness and easy updates | Version and publication date of each source; a rerunnable pipeline | Cover page text of S01, S02, and S03; pipeline manifest checksums | Versions are read from the PDF cover, not independently verified. |

## Data Inventory (Step A4)

| Source ID | Filename / URL | Type and purpose | Version / date / owner | Access / rights | Inspection evidence |
|---|---|---|---|---|---|
| S01 | IRBM-e-Invoice-Guideline.pdf — https://www.hasil.gov.my/wp-content/uploads/IRBM-e-Invoice-Guideline.pdf | Unstructured text (PDF); main knowledge source for FR1-FR4, RAI2, RAI3 | Version 4.8, published 30 Aug 2026 / Inland Revenue Board of Malaysia (LHDN) | Public on hasil.gov.my; redistribution terms not verified | 62 pages, 75,704 characters, 0 pages with almost no text. Sampled pages 1 and 32 read cleanly. Header "E-INVOICE GUIDELINE (VERSION 4.8)" and page number repeat on every page. Occasional stray spaces inside words (e.g. "utili ses"). |
| S02 | irbm-e-invoice-specific-guideline.pdf — https://www.hasil.gov.my/wp-content/uploads/irbm-e-invoice-specific-guideline.pdf | Unstructured text (PDF); specific rules and worked examples for FR1-FR3 | Version 4.7, published 20 Apr 2026 / Inland Revenue Board of Malaysia (LHDN) | Public on hasil.gov.my; redistribution terms not verified | 132 pages, 154,193 characters, 0 pages with almost no text. Sampled pages 1 and 67 readable. Header "E-INVOICE SPECIFIC GUIDELINE (VERSION 4.7)" repeats on every page. Tables extract as short fragments (e.g. "Number", "included by", "Additional Remarks"). Stray spaces inside some words (e.g. "C ee Sdn Bhd"). |
| S03 | lhdnm-e-invoice-general-faqs.pdf — https://www.hasil.gov.my/wp-content/uploads/lhdnm-e-invoice-general-faqs.pdf | Unstructured text (PDF), question-and-answer style; supports FR1-FR3 and FR5 | No version number; published 16 Dec 2026 / Inland Revenue Board of Malaysia (LHDN) | Public on hasil.gov.my; redistribution terms not verified | 62 pages, 112,495 characters, 0 pages with almost no text. Cover shows "UPDATED ON 16 DECEMBER 2026" and no version number. Sampled pages 1 and 32 readable; page 32 contains lettered lists and bullets. No repeated header line detected; the page number appears as the first line of each page. Table of contents on page 1. Fixed-size chunking gives 225 chunks; page-aware chunking gives 268, covering 62 of 62 pages. |

## Checkpoint A
- FR1-FR3 need the content of both guidelines.
- FR4 / RAI2 need document, version, and page identity on each chunk.
- RAI3 / NFR4 need version and date metadata and a rerunnable pipeline.

## Known Limitations (carried to Topic 4)
- Table content in S02 is partly flattened, so field-level questions (FR2) need review.
- Hyphenated words can break across lines in the extracted text ("e-\nInvoice": 3 times in S02, 7 in S03), and spelling varies ("e-Invoice", "E-INVOICE", "e-invoice"), which may affect exact-match checks. The Week 4 check found 0 chunks with a stray space before a hyphen (e.g. "e -Invoice") in all three sources.
- Table-of-contents pages contain dotted lines and produce low-value text. The Week 4 rule (under 40 letters, or over 35% dots, digits, or dashes) flagged 24 of 194 chunks in S01 (12.4%), 40 of 381 in S02 (10.5%), and 18 of 268 in S03 (6.7%). They are not filtered in V1.
- Week 4 also found 1 duplicated text in S02 (S02-0079 and S02-0147, 2 chunks), and 2 S03 chunks (pages 14 and 59) that contain email addresses. No mobile numbers or MyKad-style numbers were found in any source.
- Versions are read from the PDF cover and not independently verified; rights to redistribute are not verified.
- S01 changed from v4.7 to v4.8 during this project, which supports the need for version-aware citation (RAI3).
- S02 v4.10 has been released since S02 v4.7 was loaded. V1 stays on v4.7; v4.10 will be loaded later as the update test (NFR3, RAI3).
- S03 has no version number, so version-aware citation uses its publication date (16 Dec 2026). Page-based chunking can separate a question from its answer.
- Only the English versions are loaded. Bahasa Melayu versions and the MyInvois SDK documentation are excluded (listed as further improvements).
