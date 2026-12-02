# Target Architecture

This document describes the **proposed** architecture for the project. It is not a description of code that is already implemented.

## Processing pipeline

```text
Vehicle image
    |
    v
Input validation
    |
    v
Number-plate localization
    |
    v
Plate crop and image preprocessing
    |
    v
OCR / text extraction
    |
    v
Registration-format validation
    |
    v
Optional authorized reference-data check
    |
    v
Structured result + confidence + review status
```

## Suggested module responsibilities

| Component | Responsibility |
|---|---|
| Input validation | Check file type, size, and image readability |
| Plate localization | Locate the plate region in the vehicle image |
| Preprocessing | Prepare the crop for OCR without altering the original |
| OCR | Extract candidate registration text and confidence |
| Format validation | Check jurisdiction-specific syntax and normalization |
| Reference verification | Compare against a lawful, authorized source when available |
| Result reporting | Present the crop, extracted text, confidence, and review status |

## Important decision rules

- OCR output is a candidate transcription, not ground truth.
- A format mismatch does not establish that a plate is counterfeit.
- A reference-data match is meaningful only when the source is authoritative, current, and used with permission.
- Low-confidence or conflicting results should be marked for human review.
- Keep audit logs minimal and avoid retaining plate images or identifiers longer than necessary.

## Evaluation plan

Evaluate each stage separately:

1. Localization: precision, recall, and intersection-over-union (IoU).
2. OCR: character accuracy and exact full-plate accuracy.
3. Validation: precision, recall, and confusion matrix on a labelled test set.
4. Robustness: blur, glare, low light, occlusion, camera angle, and distance.
5. Operational behavior: latency, failed-image handling, and reproducibility.

Record the dataset source, licence/permission, train-validation-test split, and evaluation conditions. Do not report performance figures until tests have been run.

## Implementation status

The repository currently has empty Python source files and no declared dependencies. The architecture above is a development blueprint; components should be marked implemented only after code and tests are present.
