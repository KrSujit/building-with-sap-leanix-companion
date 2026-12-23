# C10 Calculations: TCO and TIME

All companies, people, systems, numbers, and identifiers in this file are fictional and belong to the Velora Group story in "Building with SAP LeanIX".

This file documents the logic behind Velora's two calculated results in Chapter 12. The syntax is a simplified illustration: adapt it to the calculation editor and the technical reference of your release.

## 1. External run cost and total cost of ownership (TCO)

Every cost is recorded exactly once (DL-037):

- licensing, maintenance and support, and internal effort in the **application's own cost fields** (the TCO fields of the Application TCO extension, or the cost fields your workspace provides);
- shares of shared platforms on the **relations to IT components** (`relation.annualCost`), split with the allocation keys in **C10_Cost_Data.xlsx**.

Velora reports two totals (DL-038). Both are calculated; neither is ever typed.

```
// Velora run cost and TCO (simplified illustration, not release-specific syntax)
relationCosts    = sum of relation.annualCost over all relations to IT components
externalRunCost  = licensing + maintenanceAndSupport + relationCosts      // basis of Mandate M1
totalCostOfOwnership = externalRunCost + internalEffort
```

If you use the Application TCO extension, remember that its standard calculation doesn't include costs on IT component relations. Adjust it as described in Section 12.1, test it in the sandbox, and record the change.

### Test values (EUR thousand per year)

| Test application | Licensing | Maintenance and support | Relation costs | Internal effort | External run cost | TCO |
|---|---|---|---|---|---|---|
| WarrantyDesk | 8 | 15 | 72 (SQL Server 2014 18, Windows Server 2012 R2 12, Velora Data Center Düsseldorf 42) | 43 | **95** | **138** |
| PriceBook | 8 | 3 | 4 | (not collected) | 15 | 15 |

WarrantyDesk's values match Figures 12.3 and 12.4 in the book.

## 2. TIME suggestion

Velora doesn't write its own TIME logic. It activates SAP LeanIX's **Gartner TIME template**, which fills the standard field **TIME Classification** (section *Portfolio Strategy*) from functional fit and technical fit, with the mapping of Table 12.3 (DL-039). Velora calls this result the *TIME suggestion*.

```
// Gartner TIME template (simplified illustration)
goodFunctional = functionalFit in [Perfect, Appropriate]
goodTechnical  = technicalFit  in [Fully appropriate, Adequate]
if functionalFit is empty or technicalFit is empty: no result     // 12 applications at Month 4
if goodFunctional and goodTechnical:      "Invest"
if goodFunctional and not goodTechnical:  "Migrate"
if not goodFunctional and goodTechnical:  "Tolerate"
otherwise:                                "Eliminate"
```

Functional fit values: Unreasonable, Insufficient, Appropriate, Perfect. Technical fit values: Inappropriate, Unreasonable, Adequate, Fully appropriate.

Result at Month 4: Invest 113, Migrate 66, Tolerate 6, Eliminate 41, no suggestion 12 (Table 12.4).

| Functional fit | Technical fit | Expected TIME Classification |
|---|---|---|
| Perfect | Fully appropriate | Invest |
| Appropriate | Unreasonable | Migrate |
| Insufficient | Adequate | Tolerate |
| Unreasonable | Inappropriate | Eliminate |
| (empty) | Adequate | (empty) |

The suggestion is an input to the owner sessions, not a decision. The decision goes into the separate field *TIME Decision*, with a *TIME Reason* whenever it differs from the suggestion (DL-039, DL-041). Velora's decisions are in **C11_Rationalization.xlsx**.
