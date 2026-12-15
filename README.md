# Building with SAP LeanIX: Companion Files

Companion files for the book **Building with SAP LeanIX: One Transformation, End to End**.

The book follows Velora Group, a fictional maker of compressors and pumps, through one year of building an enterprise architecture practice in SAP LeanIX. These files contain everything Velora imports and uses along the way, so you can build the same workspace yourself.

> All companies, people, systems, numbers, and identifiers in these files are fictional. Identifiers such as LEIs are invalid by design.

## How to use

1. Use a **sandbox or demo workspace** with the ADMIN role. Never import these files into a production workspace.
2. Work chapter by chapter. Each chapter of the book ends with a *Companion Files* box that lists the files it uses.
3. Import files in the order the chapter describes. For example, in Chapter 5 import `Level1`, then `Level2`, then `Owners`.

## Contents

| Chapter | Files | What they contain |
|---|---|---|
| 1 | `C01_Project_Charter.docx`, `C01_Decision_Log.xlsx` | EA practice charter; decision log DL-001 to DL-068 |
| 2 | `C02_Modeling_Guidelines.docx`, `C02_Classification_Exercise.xlsx` | Modeling rules; 20-row classification exercise with answers |
| 3 | `C03_Workspace_Setup_Checklist.xlsx` | Configuration checklist and change log |
| 4 | `C04_Business_Capabilities.xlsx`, `C04_Organizations.xlsx` | 128 capabilities (16 at level 1); legal entities, business units, regions, sites |
| 5 | `C05_APP_LIST_FINAL_v7.xlsx`, `C05_Applications_Import.xlsx`, `C05_VeloraConnect_Diagram.png` | The messy 612-row legacy list with answers; 238 applications in import format; diagram for the Inventory Builder |
| 6 | `C06_IT_Components_Providers.xlsx` | 96 providers, 214 IT components, application relations |
| 7 | `C07_Interfaces_DataObjects.xlsx` | 30 data objects, 112 interfaces (61 touch SAP ECC) |
| 8 | `C08_Campaign_Kit.xlsx` | Survey questions, waves, email template |
| 9 | `C09_Dashboard_Specification.xlsx` | Report and dashboard configuration, KPI definitions |
| 10 | `C10_Cost_Data.xlsx`, `C10_Automations.xlsx`, `C10_Calculations.md` | Run costs (EUR 35.1M mapped); four automations with test cases; TCO and TIME logic |
| 11 | `C11_Rationalization.xlsx`, `C11_Session_Kit.docx` | TIME decisions for 238 applications; owner session kit |
| 12 | `C12_Risk_Register.xlsx`, `C12_VeloraConnect_SBOM.json`, `C12_Manifest_Example.yaml` | 12 critical risks and standards; sample CycloneDX SBOM; microservice manifest |
| 13 | `C13_Initiatives.xlsx` | Objectives, initiatives, milestones, 126 transformations |
| 14 | `C14_S4HANA_Target.xlsx` | S/4HANA target and dispositions for 61 ECC interfaces |
| 15 | `C15_Kestrel_Landscape.xlsx`, `C15_Acquisition_Kit.xlsx` | Kestrel Hydraulics: 64 applications; reusable acquisition kit |
| 16 | `C16_DORA_ICT_Register.xlsx`, `C16_Resilience_Survey.xlsx` | Velora Capital register: 26 ICT services, 23 providers; resilience questions |
| 17 | `C17_Governance_Kit.xlsx` | Decision templates, 31 living decisions, request process |
| 18 | `C18_MCP_Pilot_Log.xlsx`, `C18_Claude_Skill/` | MCP pilot log; the *Velora Impact Check* skill with a 20-question test set |
| 19 | `C19_AI_Agents.xlsx`, `C19_Verification_Checklist.docx` | 71 AI agents, 17 models, 9 MCP servers; verification checklist |
| 20 | `C20_Year_One_Metrics.xlsx` | Week 1 and Month 12 metrics with definitions |

Every workbook starts with a `README` sheet. Sheets named `T<chapter>.<number>` repeat the tables of the same number in the book.

## A note on the product

SAP LeanIX changes often. Field names, import formats, and menu paths in these files follow the book as written in late 2026. Check the SAP LeanIX documentation for your release. Lifecycle dates of real products are illustrative; use the reference catalog in your workspace.

SAP, SAP LeanIX, SAP S/4HANA, and other SAP products are trademarks of SAP SE. This repository is an independent publication and is not affiliated with or endorsed by SAP SE.
