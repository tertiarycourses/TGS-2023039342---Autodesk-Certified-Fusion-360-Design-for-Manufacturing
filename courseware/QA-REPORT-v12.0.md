# QA Report — Product Design with Fusion 360 v12.0

Audit date: 22 August 2026  
Course code: TGS-2021005540

## Overall verdict

PASS — the current PPT/PDF, Learner Guide, Lesson Plan, ten labs, and four v4.0 assessment documents meet the applicable build, visual, alignment, and privacy gates.

The published checklist requests a practice-exam slide. It is intentionally omitted because the user explicitly instructed “do not add practice exam”; this is a scoped exception, not a missing artifact.

## A. PPT quality audit — PASS

- 165 slides rendered and visually reviewed through six contact sheets; representative high-resolution pages were rechecked after the final rebuild.
- Two visual trainer profiles are present: a general fill-in template and Dr Alfred Ang.
- Course-material download, assessment briefing, assessment flow, TRAQOM attendance, and closing sequence are present as visual layouts.
- Cover has one version label, v12.0, matching the PPTX filename.
- Two editable native PowerPoint charts are present on slides 33 and 152.
- No off-canvas objects, clipping, bad image crops, chart defects, legacy course titles, or click-by-click procedures were found.

## B. Assessment quality audit — PASS

- Instrument types and current reference counts are preserved: WA/SAQ has 8 open-ended questions; PP has 6 tasks.
- Timings remain WA 60 minutes and PP 90 minutes.
- Question papers render in the fixed order: cover, candidate instructions/grading, then content from page 3.
- All four rendered papers pass `verify_assessment.py`.
- Every PP task explicitly cites its practice lab(s); answer keys remain trainer-only.

| Criterion | Assessment item | Practice source |
|---|---|---|
| K1 | WA Q1 | Topics 1 and 5 |
| K2 | WA Q2 | Topics 1, 2, and 6 |
| K3 | WA Q3 | Topics 2 and 3; Lab 10 |
| K4 | WA Q4 | Topic 2; Labs 02–04 |
| K5 | WA Q5 | Topic 3; Labs 05–06 |
| K6 | WA Q6 | Topic 4; Lab 07 |
| K7 | WA Q7 | Topic 5; Lab 09 |
| K8 | WA Q8 | Topics 4 and 6; Lab 10 |
| A1–A2 | PP Task 1 | Labs 01–02 |
| A3–A4 | PP Task 2 | Labs 03–04 |
| A5–A6 | PP Task 3 | Labs 05–06 |
| A7–A8 | PP Task 4 | Labs 07–08 |
| A9–A10 | PP Task 5 | Lab 09 |
| A11 | PP Task 6 | Lab 10 |

## C. Lesson Plan — PASS

- Cover, version-control record, TOC, footer, and current slide references render cleanly.
- Each day totals 480 minutes excluding lunch.
- Accredited totals reconcile exactly: 450 minutes classroom/facilitation, 360 minutes practical, and 150 minutes assessment.

## D. Learner Guide — PASS

- Cover, version-control record, TOC, footer, and 27 rendered pages are clean.
- Detailed procedures and acceptance tests exist for all ten labs.
- The Markdown mirror is generated from the same content source.

## E. Labs and alignment — PASS

- Ten individual self-contained lab folders exist.
- Every lab includes original Fusion/STL/JPEG assets, a generated preview JPEG, detailed Markdown and PDF instructions, editable CSV worksheets, a DOCX/PDF checklist, and sample PPTX/PDF evidence review.
- Course topics, deck lab slides, Learner Guide procedures, Lesson Plan schedule, and PP tasks share the same lab map.

## F. Files, versions, and distribution — PASS

- One current trainer deck version exists in `courseware/` with matching PDF.
- LG and LP exist as DOCX and PDF; the LG also has a Markdown mirror.
- `.env`, `assessment/`, `reference/`, build, QA, and archive paths are Git-ignored.
- Answer keys are excluded from the LMS and public GitHub release plan.

## Release verification — PASS

- Google Drive root: `11XKH12UJ8JmMwgNNqVr7OLwEZT9tdp1I`.
- Drive `Activities` retains its established folder ID and now contains ten live lab subfolders with 34 live `.f3d` files.
- Both v4.0 question papers have direct `anyoneWithLink` reader permissions and serve the DOCX anonymously.
- Both v4.0 answer keys have zero `anyone` permissions; anonymous download attempts return an access page rather than the DOCX.
- LMS-TMS readback serves the current v12.0 deck/PDF, current LG/LP PDFs, current v4.0 question papers, and the established Activities folder.
- Secure before/after verification confirms all non-target LMS fields and nested assessment records are unchanged.
- GitHub courseware content commit `7ab3c894a93873b412ec92c6db5c2c30ed4385a4` contains 34 `.f3d` files and no assessment, reference, build, QA-source, archive, `.env`, or answer-key paths.
