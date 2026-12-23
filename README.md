# Building with SAP LeanIX: Companion Files

Companion files for the book **Building with SAP LeanIX: One Transformation, End to End** by Sujit Kumar (first and second edition).

The book follows Velora Group, a fictional maker of compressors and pumps, through one year of building an enterprise architecture practice in SAP LeanIX. These files contain everything Velora imports and uses along the way, so you can build the same workspace yourself.

> All companies, people, systems, numbers, and identifiers in these files are fictional. Identifiers such as LEIs are invalid by design.

**Watch the free four-hour video course:** [SAP LeanIX Tutorial: Full LeanIX Training Course](https://www.youtube.com/watch?v=4m9KX1-Bvs4)
**Subscribe for updates:** [Skills Boost Lab on YouTube](https://www.youtube.com/channel/UC6jZt9hKrk8-iNoPh2D2M0g?sub_confirmation=1)

## How to download

Click the green **Code** button above and choose **Download ZIP**, then unpack the folder.

## How to use

1. Use a **sandbox or demo workspace** with the ADMIN role. Never import these files into a production workspace.
2. Work chapter by chapter. Each chapter of the book ends with a *Companion Files* box that lists the files it uses.
3. Import files in the order the chapter describes. For example, import the applications sheets `Level1`, then `Level2`, then `Discovered` (only if no discovery source is connected), then `Owners`.
4. Always copy the rows into a fresh export of your own workspace (**Inventory Tools > Export to Excel**), leave the `id` column empty, and run the test before the import. Column headers can differ between releases.
5. Owner emails use the reserved domain `velora.example`. Replace them with real users of your workspace before you import subscriptions.

File names keep the prefixes of the first edition (C01 to C20), so readers of both editions use the same download. The prefix identifies a file, not a chapter.

## Second edition (24 chapters): which files each chapter uses

| Chapter | Files |
|---|---|
| 1 The Velora Mandate | `C01_Project_Charter.docx`, `C01_Decision_Log.xlsx` |
| 3 What Counts as an Application? | `C02_Modeling_Guidelines.docx`, `C02_Classification_Exercise.xlsx` |
| 4 Standing Up the Workspace | `C03_Workspace_Setup_Checklist.xlsx` |
| 5 Configuring the Meta Model, Step by Step | `C05_Meta_Model_Runbook.xlsx` *(new in the second edition)* |
| 6 Organizations | `C04_Organizations.xlsx` |
| 7 Business Capabilities | `C04_Business_Capabilities.xlsx`, `C04_Organizations.xlsx` |
| 8 Your First Application, Then 612 Rows | `C05_APP_LIST_FINAL_v7.xlsx`, `C05_Applications_Import.xlsx`, `C05_VeloraConnect_Diagram.png` |
| 9 Ninety Owners, One Campaign | `C08_Campaign_Kit.xlsx` |
| 10 Reports That Answer One Question | `C09_Dashboard_Specification.xlsx` |
| 11 What Breaks When ECC Goes? | `C07_Interfaces_DataObjects.xlsx` |
| 12 Costs and TIME Decisions | `C10_Cost_Data.xlsx`, `C10_Calculations.md`, `C11_Rationalization.xlsx`, `C11_Session_Kit.docx` |
| 13 What Velora Runs On | `C06_IT_Components_Providers.xlsx` |
| 14 Four Months to the Audit | `C12_VeloraConnect_SBOM.json`, `C12_Manifest_Example.yaml`, `C12_Risk_Register.xlsx` |
| 15 Drawing the Road Ahead | `C13_Initiatives.xlsx` |
| 16 S/4HANA by Capability | `C14_S4HANA_Target.xlsx` |
| 17 Dashboards, KPIs, Presentations, and Automations | `C09_Dashboard_Specification.xlsx`, `C10_Automations.xlsx` |
| 18 Rules Everyone Can Find | `C17_Governance_Kit.xlsx`, `C01_Decision_Log.xlsx` |
| 19 Two Companies, One Landscape | `C15_Kestrel_Landscape.xlsx`, `C15_Acquisition_Kit.xlsx` |
| 20 The Register | `C16_DORA_ICT_Register.xlsx`, `C16_Resilience_Survey.xlsx` |
| 21 Asking the Architecture | `C18_MCP_Pilot_Log.xlsx`, `C18_Claude_Skill/` |
| 22 Seventy-One Agents | `C19_AI_Agents.xlsx`, `C19_Verification_Checklist.docx` |
| 23 Year One | `C20_Year_One_Metrics.xlsx`, `C01_Decision_Log.xlsx` |
| 24 Integrations | `C01_Decision_Log.xlsx` |

Chapter 2 and the appendices use no companion files.

## First edition (20 chapters)

In the first edition, the prefix matches the chapter: Chapter 1 uses the C01 files, Chapter 2 the C02 files, and so on up to C20 for Chapter 20. `C05_Meta_Model_Runbook.xlsx` belongs to the second edition only.

## What the files contain

| File | Contents |
|---|---|
| `C01_Project_Charter.docx` | EA practice charter |
| `C01_Decision_Log.xlsx` | Velora's decision log: second edition (DL-001 to DL-070 plus DL-013A/B) and first edition (DL-001 to DL-068) |
| `C02_Modeling_Guidelines.docx`, `C02_Classification_Exercise.xlsx` | Modeling rules; 20-row classification exercise with answers |
| `C03_Workspace_Setup_Checklist.xlsx` | Configuration checklist and change log |
| `C04_Business_Capabilities.xlsx`, `C04_Organizations.xlsx` | 130 capabilities (16 at level 1) and the 14-row Equipment Financing import; 20 organizations in import layout |
| `C05_Meta_Model_Runbook.xlsx` | The meta model runbook as a checklist, the permanent settings, a change record template |
| `C05_APP_LIST_FINAL_v7.xlsx` | The messy 612-row legacy list, with an Answers sheet |
| `C05_Applications_Import.xlsx` | 238 applications in import format (Level1, Level2, Discovered, Owners) |
| `C05_VeloraConnect_Diagram.png` | Diagram for the Inventory Builder exercise |
| `C06_IT_Components_Providers.xlsx` | 96 providers, 214 IT components, application relations |
| `C07_Interfaces_DataObjects.xlsx` | 30 data objects, 112 interfaces (61 touch SAP ECC) |
| `C08_Campaign_Kit.xlsx` | Survey questions, waves, email template |
| `C09_Dashboard_Specification.xlsx` | Saved reports, the CIO dashboard panels, and the definition of every KPI |
| `C10_Cost_Data.xlsx`, `C10_Automations.xlsx`, `C10_Calculations.md` | Run costs (EUR 35.1M mapped); automations with test cases; TCO and TIME logic |
| `C11_Rationalization.xlsx`, `C11_Session_Kit.docx` | TIME suggestion, TIME decision, and reason for 238 applications; owner session kit |
| `C12_Risk_Register.xlsx`, `C12_VeloraConnect_SBOM.json`, `C12_Manifest_Example.yaml` | Critical risks and standards; sample CycloneDX SBOM; microservice manifest |
| `C13_Initiatives.xlsx` | Objectives, initiatives, milestones, transformations |
| `C14_S4HANA_Target.xlsx` | SAP S/4HANA and its eight areas in import layout, wave scope, satellites, and dispositions for the 61 ECC interfaces |
| `C15_Kestrel_Landscape.xlsx`, `C15_Acquisition_Kit.xlsx` | Kestrel Hydraulics: 64 applications, 71 IT components, 29 providers, 41 interfaces, capability mapping, integration patterns; reusable acquisition kit |
| `C16_DORA_ICT_Register.xlsx`, `C16_Resilience_Survey.xlsx` | Velora Capital register: 26 ICT services, 23 providers, subcontractors, register views; resilience questions |
| `C17_Governance_Kit.xlsx` | Decision templates, the 31 living decisions migrated in Chapter 18, request process |
| `C18_MCP_Pilot_Log.xlsx`, `C18_Claude_Skill/` | MCP pilot log; the *Velora Impact Check* skill with a 20-question test set |
| `C19_AI_Agents.xlsx`, `C19_Verification_Checklist.docx` | 71 AI agents, 17 models, 9 MCP servers; verification checklist |
| `C20_Year_One_Metrics.xlsx` | Week 1 and Month 12 metrics with definitions |

Every workbook starts with a `README` sheet. Sheets named `T<chapter>.<number>` repeat the table of that number in the second edition of the book.

## A note on the product

SAP LeanIX changes often. Field names, import formats, and menu paths in these files follow the book as written in late 2026. Check the SAP LeanIX documentation for your release. Lifecycle dates of real products are illustrative; use the reference catalog in your workspace.

SAP, SAP LeanIX, SAP S/4HANA, and other SAP products are trademarks of SAP SE. This repository is an independent publication and is not affiliated with or endorsed by SAP SE.
