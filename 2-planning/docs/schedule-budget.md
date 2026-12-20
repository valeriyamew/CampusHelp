# Schedule, dependencies and budget

The brief plans 10 working days. Because of health-related absences the work was compressed into 14-15 December 2026 and done by one person.

| Task | Predecessor | Type | Hours | Cost (UZS) | Target |
|---|---|---|---|---|---|
| T01 Charter | none | - | 4 | 200,000 | 14 Dec |
| T02 Requirements | none | - | 4 | 200,000 | 14 Dec |
| T03 WBS | T01 | FS | 4 | 200,000 | 14 Dec |
| T04 Schedule and budget | T03 | FS | 4 | 200,000 | 14 Dec |
| T05 Wireframes | T02 | FS | 4 | 200,000 | 14 Dec |
| T06 Risk and quality plan | none | - | 4 | 200,000 | 14 Dec |
| T07 Student interface | T05 | FS | 4 | 200,000 | 14 Dec |
| T08 Admin dashboard | T05 | FS | 4 | 200,000 | 14 Dec |
| T09 Testing | T07, T08 | FS | 4 | 200,000 | 15 Dec |
| T10 Change request | none | - | 3 | 150,000 | 15 Dec |
| T11 Final verification | T09, T10 | FS | 3 | 150,000 | 15 Dec |
| T12 Final report | T11 | FS | 3 | 150,000 | 15 Dec |
| **Total** | | | **45** | **2,250,000** | |

```mermaid
flowchart LR
  T01-->T03-->T04
  T02-->T05-->T07-->T09
  T05-->T08-->T09
  T09-->T11-->T12
  T10-->T11
```

## Tasks most likely to delay the project
- **T05 Wireframes:** both interfaces wait for it.
- **T09 Testing:** needs both interfaces, and verification waits for it.
- **T11 Final verification:** the last gate before the report.

The 45 hours are the planning estimate for a three-person team, not time actually worked.
