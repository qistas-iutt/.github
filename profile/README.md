# Qistas | قسطاس

**Intelligent Inheritance and Estate Distribution System**

نظام ذكي لحساب المواريث وتقسيم التركات العينية والمناسخات وفق الشريعة الإسلامية وقانون الأحوال الشخصية اليمني.

![Status](https://img.shields.io/badge/Status-Planning-blue)
![Academic%20Year](https://img.shields.io/badge/Academic%20Year-2026%2F2027-lightgrey)
![Department](https://img.shields.io/badge/Department-BIT-lightgrey)

## About the project

Qistas is a graduation project designed to simplify complex inheritance and estate distribution cases in Yemen. The proposed system combines a deterministic rule-based calculation engine with AI-assisted data entry, supporting both mobile and web platforms without requiring a permanent internet connection.

## Problem statement

Traditional inheritance calculators often focus on simple monetary cases. Complex successive deaths (Munasakhat), mandatory wills, in-kind assets, local land measurement units and Yemeni personal status law require more comprehensive treatment.

## Core scope

| Module | Proposed functionality |
| --- | --- |
| Inheritance engine | Exact fractional shares, applicable inheritance rules and successive inheritance cases |
| Mandatory wills | Support for applicable mandatory-will rules |
| AI-assisted input | Convert family trees or natural-language descriptions into structured case data for user review |
| Estate accounting | Settle debts and wills and account for assets in multiple currencies |
| Asset distribution | Propose fair allocations of real estate and land, including local measurement units and balancing payments |
| Reporting | Generate traceable draft reports with legal and religious reasoning for heirs and qualified legal professionals |
| Offline operation | Support core calculations without a permanent internet connection |

## نظرة عامة بالعربية

يهدف قسطاس إلى معالجة قصور الحاسبات التقليدية للمواريث في دعم الحالات المركبة وتداخل الوفيات، وتفاصيل قانون الأحوال الشخصية اليمني، وتقسيم الأصول العينية والتأصيل الشرعي.

- حساب الأنصبة والمناسخات والوصية الواجبة بالكسور الدقيقة.
- تسهيل إدخال البيانات بواسطة شجرة عائلية أو وصف نصي.
- تصفية الديون والوصايا بعملات متعددة.
- اقتراح توزيع للعقارات والأراضي بالوحدات المحلية، مثل اللبنة والمتر، مع حساب فروقات التخارج.
- إنتاج تقرير موثق بالتعليل الشرعي والقانوني كمسودة أولية للمراجعة.

## Proposed architecture

```mermaid
flowchart TD
    A[Mobile application] --> C[Case management]
    B[Web application] --> C
    D[AI-assisted input] --> C
    C --> E[Validated case data]
    E --> F[Deterministic inheritance engine]
    F --> G[Estate allocation]
    G --> H[Draft report]
    C <--> I[Local data storage]
```

AI is proposed as an input assistant, not as the final authority for inheritance shares. The calculation engine should be deterministic, auditable and independently tested. Offline availability of AI features will depend on the selected implementation.

## Project repositories

| Repository | Responsibility |
| --- | --- |
| `.github` | Public organization profile and shared documentation |
| `.github-private` | Internal organization profile and team resources |
| `qistas-core` | Rule-based calculation engine and test cases |
| `qistas-mobile` | Mobile application |
| `qistas-web` | Web application |
| `qistas-ai` | AI-assisted data processing |
| `qistas-docs` | Requirements, architecture, legal references and academic documentation |

The listed project repositories have been initialized. Implementation is in the planning stage. The application and documentation repositories are private.

## Development roadmap

- [ ] Requirements analysis and legal rule validation
- [ ] Domain model and system architecture
- [ ] Inheritance engine and automated test cases
- [ ] Estate accounting and in-kind asset allocation
- [ ] Mobile and web interfaces
- [ ] AI-assisted data entry
- [ ] Report generation and offline workflows
- [ ] Integration testing and academic evaluation

## Academic information

| Field | Details |
| --- | --- |
| University | International University of Technology Twintech (IUTT) |
| Department | Business Information Technology (BIT) |
| Academic year | 2026/2027 |
| Semester | Sixth |
| Project status | Planning and requirements analysis |

## Accuracy, privacy and legal notice

Qistas is an academic project under development. Its outputs are intended as draft decision-support material, not binding legal or religious rulings. The underlying rules and results must be reviewed by qualified specialists. Personal family and financial data should be protected, and real case records must not be committed to public repositories.

---

**Qistas — قسطاس** · BIT Graduation Project · 2026/2027
