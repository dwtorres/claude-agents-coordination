# Cerner Millennium Data Model - Entity Relationship Diagram

**Date:** 2025-11-29
**Type:** Data Model Analysis
**Status:** Active

---

## Overview

This document provides a visual Entity Relationship Diagram (ERD) for the Cerner Millennium data model, showing the core entities and their relationships.

---

## Core Entity Relationship Diagram

```mermaid
erDiagram
    PERSON ||--o{ ENCOUNTER : "has"
    ENCOUNTER ||--o{ CLINICAL_EVENT : "contains"
    ENCOUNTER ||--o{ ORDERS : "contains"
    ENCOUNTER ||--o{ DIAGNOSIS : "has"
    ENCOUNTER ||--o{ PROCEDURE : "has"
    ORGANIZATION ||--o{ ENCOUNTER : "manages"

    CODE_VALUE ||--o{ PERSON : "classifies"
    CODE_VALUE ||--o{ ENCOUNTER : "classifies"
    CODE_VALUE ||--o{ CLINICAL_EVENT : "classifies"
    CODE_VALUE ||--o{ ORDERS : "classifies"
    CODE_VALUE ||--o{ DIAGNOSIS : "classifies"
    CODE_VALUE ||--o{ PROCEDURE : "classifies"
    CODE_VALUE ||--o{ PRSNL : "classifies"

    PRSNL ||--o{ ENCOUNTER : "attends"
    PRSNL ||--o{ CLINICAL_EVENT : "documents"
    PRSNL ||--o{ ORDERS : "orders"

    PERSON {
        number person_id PK "Unique person identifier"
        string name_full_formatted "Full formatted name"
        date birth_dt_tm "Date of birth"
        number sex_cd FK "Gender code"
        number race_cd FK "Race code"
        number marital_type_cd FK "Marital status code"
        number language_cd FK "Primary language code"
        string ssn "Social security number"
        date beg_effective_dt_tm "Record start date"
        date end_effective_dt_tm "Record end date"
        number active_ind "Active indicator"
    }

    ENCOUNTER {
        number encntr_id PK "Unique encounter identifier"
        number person_id FK "Patient person ID"
        number organization_id FK "Facility organization ID"
        number encntr_type_cd FK "Encounter type code"
        number encntr_status_cd FK "Encounter status code"
        number med_service_cd FK "Medical service code"
        number loc_facility_cd FK "Location facility code"
        number loc_nurse_unit_cd FK "Nursing unit code"
        date reg_dt_tm "Registration date/time"
        date admit_dt_tm "Admission date/time"
        date disch_dt_tm "Discharge date/time"
        number financial_class_cd FK "Financial class code"
        number admit_type_cd FK "Admission type code"
        number admit_src_cd FK "Admission source code"
        number disch_disposition_cd FK "Discharge disposition code"
        number attending_physician_id FK "Attending physician PRSNL ID"
    }

    CLINICAL_EVENT {
        number event_id PK "Unique event identifier"
        number encntr_id FK "Associated encounter ID"
        number person_id FK "Patient person ID"
        number event_cd FK "Event type code"
        number event_class_cd FK "Event classification code"
        number result_status_cd FK "Result status code"
        date event_start_dt_tm "Event start date/time"
        date event_end_dt_tm "Event end date/time"
        string result_val "Result value"
        number result_units_cd FK "Result units code"
        number normal_cy_low "Normal range low"
        number normal_cy_high "Normal range high"
        number performed_prsnl_id FK "Performing personnel ID"
        number verified_prsnl_id FK "Verifying personnel ID"
        number task_assay_cd FK "Task assay code"
        number contributor_system_cd FK "Source system code"
    }

    ORDERS {
        number order_id PK "Unique order identifier"
        number encntr_id FK "Associated encounter ID"
        number person_id FK "Patient person ID"
        number catalog_cd FK "Order catalog code"
        number activity_type_cd FK "Activity type code"
        number order_status_cd FK "Order status code"
        date orig_order_dt_tm "Original order date/time"
        date current_start_dt_tm "Current start date/time"
        date projected_stop_dt_tm "Projected stop date/time"
        number ordered_by_id FK "Ordering provider PRSNL ID"
        number dept_status_cd FK "Department status code"
        number order_priority_cd FK "Order priority code"
        string clinical_display_line "Clinical display text"
        number template_order_id FK "Template order reference"
    }

    DIAGNOSIS {
        number diagnosis_id PK "Unique diagnosis identifier"
        number encntr_id FK "Associated encounter ID"
        number person_id FK "Patient person ID"
        number diag_type_cd FK "Diagnosis type code"
        number nomenclature_id FK "Diagnosis code reference"
        number diag_priority "Diagnosis priority/sequence"
        number ranking_cd FK "Diagnosis ranking code"
        date diag_dt_tm "Diagnosis date/time"
        number confirmation_status_cd FK "Confirmation status code"
        number classification_cd FK "Classification code"
        number severity_cd FK "Severity code"
        string diag_ftdesc "Free text description"
        number active_ind "Active indicator"
    }

    PROCEDURE {
        number procedure_id PK "Unique procedure identifier"
        number encntr_id FK "Associated encounter ID"
        number person_id FK "Patient person ID"
        number nomenclature_id FK "Procedure code reference"
        number proc_type_cd FK "Procedure type code"
        date proc_dt_tm "Procedure date/time"
        number proc_priority "Procedure priority"
        number performed_prsnl_id FK "Performing personnel ID"
        number source_identifier_cd FK "Source identifier code"
        string proc_ftdesc "Free text description"
        number active_ind "Active indicator"
    }

    CODE_VALUE {
        number code_value PK "Unique code value"
        number code_set "Code set number"
        string display "Display text"
        string display_key "Display key"
        string description "Code description"
        string definition "Code definition"
        number cdf_meaning "CDF meaning"
        date beg_effective_dt_tm "Effective start date"
        date end_effective_dt_tm "Effective end date"
        number active_ind "Active indicator"
        string code_value_identifier "External identifier"
    }

    PRSNL {
        number person_id PK "Unique personnel identifier"
        string name_full_formatted "Full formatted name"
        number position_cd FK "Position/role code"
        number prsnl_type_cd FK "Personnel type code"
        number physician_ind "Physician indicator"
        string username "System username"
        date beg_effective_dt_tm "Record start date"
        date end_effective_dt_tm "Record end date"
        number active_ind "Active indicator"
        string npi "National Provider Identifier"
        string dea_num "DEA registration number"
    }

    ORGANIZATION {
        number organization_id PK "Unique organization identifier"
        string org_name "Organization name"
        number org_type_cd FK "Organization type code"
        number parent_organization_id FK "Parent org reference"
        date beg_effective_dt_tm "Record start date"
        date end_effective_dt_tm "Record end date"
        number active_ind "Active indicator"
        string npi "Organization NPI"
    }
```

---

## Key Relationships Explained

### Primary Relationships (1:M - One to Many)

| Relationship | Description |
|-------------|-------------|
| **PERSON → ENCOUNTER** | One patient can have multiple encounters (visits) |
| **ENCOUNTER → CLINICAL_EVENT** | One encounter contains multiple clinical events (vitals, labs, etc.) |
| **ENCOUNTER → ORDERS** | One encounter contains multiple orders (medications, tests, procedures) |
| **ENCOUNTER → DIAGNOSIS** | One encounter has multiple diagnoses (primary, secondary, etc.) |
| **ENCOUNTER → PROCEDURE** | One encounter has multiple procedures performed |
| **ORGANIZATION → ENCOUNTER** | One organization (hospital) manages multiple encounters |

### Reference Relationships

| Relationship | Description |
|-------------|-------------|
| **CODE_VALUE → All Entities** | Referenced by all entities through `_cd` suffix columns |
| **NOMENCLATURE → DIAGNOSIS/PROCEDURE** | Links to standard coding systems (ICD-10, SNOMED CT, CPT) |

### Personnel Relationships

| Relationship | Description |
|-------------|-------------|
| **PRSNL → ENCOUNTER** | Personnel can be associated with multiple encounters (attending physician) |
| **PRSNL → CLINICAL_EVENT** | Personnel document multiple clinical events |
| **PRSNL → ORDERS** | Personnel can place multiple orders |

---

## Simplified Relationship View

```
                          ┌─────────────────┐
                          │   ORGANIZATION  │
                          │ (organization_id)│
                          └────────┬────────┘
                                   │ 1:M
                                   ▼
┌─────────────┐  1:M    ┌─────────────────┐
│   PERSON    │────────▶│    ENCOUNTER    │
│ (person_id) │         │  (encntr_id)    │
└─────────────┘         └────────┬────────┘
                                 │
            ┌────────────────────┼────────────────────┐
            │ 1:M                │ 1:M                │ 1:M
            ▼                    ▼                    ▼
  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
  │ CLINICAL_EVENT  │  │     ORDERS      │  │   DIAGNOSIS     │
  │   (event_id)    │  │   (order_id)    │  │ (diagnosis_id)  │
  └─────────────────┘  └─────────────────┘  └─────────────────┘
            │                    │                    │
            │                    │                    │
            └────────────────────┼────────────────────┘
                                 │
                    All reference CODE_VALUE
                                 │
                                 ▼
                       ┌─────────────────┐
                       │   CODE_VALUE    │
                       │  (code_value)   │
                       └─────────────────┘
```

---

## Naming Conventions

| Convention | Description | Example |
|-----------|-------------|---------|
| `_id` | Primary key or foreign key identifier | `person_id`, `encntr_id`, `order_id` |
| `_cd` | Code value - references CODE_VALUE table | `encntr_type_cd`, `sex_cd`, `order_status_cd` |
| `_dt_tm` | DateTime field | `reg_dt_tm`, `admit_dt_tm`, `performed_dt_tm` |
| `_ind` | Indicator (boolean: 1=Yes, 0=No) | `active_ind`, `physician_ind` |
| `_prsnl_id` | Personnel foreign key | `ordered_by_prsnl_id`, `performed_prsnl_id` |

---

## Entity Cardinality Summary

| From Entity | To Entity | Cardinality | Description |
|-------------|-----------|-------------|-------------|
| PERSON | ENCOUNTER | 1:M | Patient has many visits |
| ENCOUNTER | CLINICAL_EVENT | 1:M | Visit contains many events |
| ENCOUNTER | ORDERS | 1:M | Visit contains many orders |
| ENCOUNTER | DIAGNOSIS | 1:M | Visit has many diagnoses |
| ENCOUNTER | PROCEDURE | 1:M | Visit has many procedures |
| ORGANIZATION | ENCOUNTER | 1:M | Facility hosts many visits |
| PRSNL | ENCOUNTER | 1:M | Provider attends many visits |
| PRSNL | ORDERS | 1:M | Provider places many orders |
| PRSNL | CLINICAL_EVENT | 1:M | Provider documents many events |
| CODE_VALUE | All Entities | 1:M | Code referenced by many records |
| NOMENCLATURE | DIAGNOSIS | 1:M | Code used in many diagnoses |
| NOMENCLATURE | PROCEDURE | 1:M | Code used in many procedures |

---

## Important Design Notes

1. **PERSON vs PRSNL**: These are separate entities - PERSON represents patients, PRSNL represents healthcare workers/staff. Both confusingly use `person_id` as primary key name.

2. **Foreign Keys**: All `_id` fields are foreign keys; all `_cd` fields reference CODE_VALUE.

3. **Temporal Data**: Most entities include `beg_effective_dt_tm` and `end_effective_dt_tm` for temporal tracking.

4. **Active Indicators**: `active_ind` field tracks soft deletes across entities.

5. **Central Hub**: ENCOUNTER serves as the central hub connecting patients, events, orders, diagnoses, and procedures.

6. **Normalization**: The database follows 3rd Normal Form with CODE_VALUE providing lookup normalization.

---

## Sources

- [Healthcare Analytics with Cerner: Part 2](https://boristyukin.com/healthcare-analytics-with-cerner-part-2-cerner-millennium-data-model/)
- [Millennium ODS Schema v1 - Oracle Health Data Intelligence](https://docs.healtheintent.com/feed_types/millennium-ods/v1/)
- [A Study of a Health Enterprise Information System (ERD Analysis)](http://www.bgladd.com/HEIS-study/Pt%204%20-%20ERD%20ANALYSIS%20-v5.pdf)
- [FHIR R4 APIs for Oracle Health Millennium Platform](https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/proprietary.html)
