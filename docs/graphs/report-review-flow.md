# Report Review Flow

## Purpose

This graph defines the required review path before publishing a real transparency report.

## Mermaid Diagram

```mermaid
flowchart LR
    draft["Draft report<br/>private/not-public"]:::private
    dataReview["Data and privacy review"]:::workflow
    governanceReview["Foundation governance review"]:::workflow
    claimReview["Public claim review"]:::workflow
    publish["Public report<br/>released"]:::release
    correction["Correction path<br/>published"]:::public

    draft --> dataReview --> governanceReview --> claimReview --> publish --> correction

    classDef entity fill:#e7f0ff,stroke:#315a9f,color:#0f274d
    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Review proceeds from data/privacy to governance to public-claim control.
- Corrections remain part of the public report discipline.

## Boundary Notes

- Drafts are private until approved.
- No donor, student, volunteer, private operations, or security-sensitive detail can pass through unreviewed.

## Follow-Up Actions

- Maintain a review checklist per real report.
- Do not add a `released` status without review evidence.
