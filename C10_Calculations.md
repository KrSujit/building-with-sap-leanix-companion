# C10 Calculations: TCO and TIME

All companies, people, systems, numbers, and identifiers in this file are fictional and belong to the Velora Group story in "Building with SAP LeanIX".

These are the logic and test values behind Velora's two calculations (Chapter 12). Adapt the syntax to the calculation editor and technical reference of your release.

## 1. Total cost of ownership (TCO)

**Field:** `totalCostOfOwnership` (number, EUR per year, read-only)

```
TCO = sum(relApplicationToITComponent.costTotalAnnual)   // licenses, hosting, support
    + sum(allocated relation costs of shared platforms)    // see C10_Cost_Data.xlsx
```

| Test application | Licenses | Hosting | Support | Allocated | Expected TCO |
|---|---|---|---|---|---|
| WarrantyDesk | 116 | 52 | 42 | 0 | 210 |
| VeloraConnect | 1,045 | 475 | 380 | 420 | 2,320 |
| PriceBook | 8 | 4 | 3 | 0 | 15 |

## 2. TIME suggestion

**Field:** `timeSuggestion` (single select: Invest, Migrate, Tolerate, Eliminate)

```
if functionalFit is empty or technicalFit is empty -> empty   // 12 applications at Month 4
else if functionalFit >= appropriate and technicalFit >= appropriate -> Invest
else if functionalFit >= appropriate and technicalFit <  appropriate -> Migrate
else if functionalFit <  appropriate and technicalFit >= appropriate -> Tolerate
else -> Eliminate
```

Result at Month 4: Invest 113, Migrate 66, Tolerate 6, Eliminate 41, no suggestion 12 (Table 12.4). The suggestion is an input to the owner sessions in Chapter 12, not a decision.

| Functional fit | Technical fit | Expected suggestion |
|---|---|---|
| Perfect | Appropriate | Invest |
| Appropriate | Insufficient | Migrate |
| Insufficient | Appropriate | Tolerate |
| Unreasonable | Insufficient | Eliminate |
| (empty) | Appropriate | (empty) |
