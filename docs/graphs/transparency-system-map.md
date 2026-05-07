# Transparency System Map

## Purpose

This graph shows how future transparency reports move from private inputs through review to public release.

## Mermaid Diagram

```mermaid
flowchart LR
    privateInputs["Private inputs<br/>private/not-public"]:::private
    templates["Report templates<br/>published / scaffolded"]:::public
    review["Foundation report review"]:::workflow
    publicReport["Approved transparency report<br/>released only after review"]:::release
    roadmap["Public roadmap<br/>status ledger"]:::public

    privateInputs --> review
    templates --> review
    review --> publicReport
    publicReport --> roadmap
    privateInputs -. raw records excluded .-> publicReport

    classDef entity fill:#e7f0ff,stroke:#315a9f,color:#0f274d
    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Templates can be public before real reports exist.
- Private inputs require review and aggregation before any public release.

## Boundary Notes

- Donor records, internal finance details, private incidents, and operational notes remain private/not-public.
- A public report requires explicit `released` status.

## Follow-Up Actions

- Add report IDs only after review.
- Link released reports to roadmap status entries.
