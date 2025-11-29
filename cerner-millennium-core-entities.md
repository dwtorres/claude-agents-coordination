# Cerner Millennium Data Model - Core Entities Documentation

**Date:** 2025-11-29
**Research Focus:** Core entities in the Cerner Millennium database schema

## Executive Summary

Cerner Millennium database is a relational OLTP database designed in 3rd normal form with a "person-centric" architecture. At its core are individuals (patients and personnel) and associated information that spans beyond single episodes or encounters of care. The database uses consistent naming conventions where primary keys typically follow the pattern `{entity}_id`, and the majority of tables have direct or indirect references to patient encounters using `encntr_id` as a foreign key.

---

## Core Entities Overview Table

| Entity | Primary Key | Purpose | Key Relationships | Critical Foreign Keys |
|--------|-------------|---------|-------------------|----------------------|
| **PERSON** | `person_id` | Patient demographics and core identity | Central hub linking to encounters, aliases, personnel relationships | Links to ENCOUNTER via `person_id` |
| **PRSNL** | `person_id` | Healthcare personnel/staff directory | Links staff to encounters and patients | Referenced by ENCOUNTER, ORDERS, CLINICAL_EVENT |
| **ENCOUNTER** | `encntr_id` | Patient visits and episodes of care | Links patients to clinical events, orders, diagnoses | `person_id` (to PERSON), `organization_id` |
| **CLINICAL_EVENT** | `event_id` | Individual clinical data points and observations | Stores results, vitals, labs, documents | `encntr_id`, `person_id`, `event_cd` (to CODE_VALUE) |
| **ORDERS** | `order_id` | Clinical orders management | Tracks all ordered procedures, medications, tests | `encntr_id`, `person_id` (ordering provider) |
| **DIAGNOSIS** | `diagnosis_id` | Diagnosis codes and billing diagnoses | Links ICD-10/SNOMED diagnoses to encounters | `encntr_id`, `person_id`, diagnosis code references |
| **PROCEDURE** | `procedure_id` | Procedure records and surgical events | Tracks procedures performed on patients | `encntr_id`, `person_id`, procedure code references |
| **ORGANIZATION** | `organization_id` | Healthcare facilities and organizations | Defines hospitals, practices, vendors, payers | Referenced by ENCOUNTER, PERSON |

---

## Detailed Entity Descriptions

### 1. PERSON Table

**Primary Key:** `person_id`

**Purpose:**
The PERSON table is the patient-centric core entity in Cerner Millennium. It stores demographic and identity information for all individuals in the system who are classified as patients. This table is designed to capture information broader than a single episode or encounter of care.

**Key Columns:**
- `person_id` - Primary key, unique identifier for each person
- Name fields (first, last, middle)
- Date of birth (`birth_dt_tm`)
- Gender code (`sex_cd`)
- Race and ethnicity codes
- Active indicator (`active_ind`)
- Effective date/time fields

**Key Foreign Keys:**
- None (this is a core/parent entity)

**Relationships to Other Entities:**
- **One-to-Many** with ENCOUNTER (one person can have multiple encounters)
- **One-to-Many** with PERSON_ALIAS (stores SSN, MRN, driver's license, etc.)
- **One-to-Many** with PERSON_PRSNL_RELTN (links patients to their care providers like primary care physician)
- **One-to-Many** with PERSON_ADDRESS (patient addresses)
- **One-to-Many** with PERSON_PHONE (patient phone numbers)

**Important Notes:**
- Uses `active_ind` and `end_effective_dt_tm` columns to filter current/active rows
- Patient aliases (MRN, CMRN, SSN) are stored in `PERSON_ALIAS` table, joined by `person_id`
- All `_cd` suffix columns contain code values that must be looked up in `CODE_VALUE` table

---

### 2. PRSNL Table

**Primary Key:** `person_id`

**Purpose:**
The PRSNL table contains information about healthcare personnel and staff. It represents the subset of persons who are classified as personnel - doctors, nurses, technicians, administrators, etc. This table stores users who have permission to access applications and modify clinical information.

**Key Columns:**
- `person_id` - Primary key (note: same name as PERSON table but different entity)
- Name fields
- Position code (`position_cd`) - references CODE_VALUE for job role
- Physician indicator
- Active status (`active_ind`)
- Effective date/time fields

**Key Foreign Keys:**
- None (this is a core entity, though it conceptually relates to PERSON concept)

**Relationships to Other Entities:**
- **One-to-Many** with PRSNL_ALIAS (stores Provider NPI and other identifiers)
- **One-to-Many** with PERSON_PRSNL_RELTN (links personnel to patients they care for)
- **One-to-Many** with ENCNTR_PRSNL_RELTN (links providers to encounters - attending, admitting physicians)
- Referenced by ORDERS (ordering provider)
- Referenced by CLINICAL_EVENT (performing/documenting provider)
- **Many-to-Many** with PROCEDURE via personnel relation tables (surgeon, assistant roles)

**Important Notes:**
- Both PERSON and PRSNL entities use `person_id` as primary key name, which is considered suboptimal design
- PERSON refers to patients, PRSNL refers to staff/personnel
- Use `PRSNL_ALIAS` table to look up Provider NPI numbers
- `position_cd` references CODE_VALUE table for textual job descriptions

---

### 3. ENCOUNTER Table

**Primary Key:** `encntr_id`

**Purpose:**
The ENCOUNTER table is the starting point for most clinical analysis. It stores all patient encounters (visits) including registration, admission, transfers, discharges, and status updates. Each encounter represents a unique episode of care tied to a specific patient, organization, and time period.

**Key Columns:**
- `encntr_id` - Primary key, unique identifier for each encounter
- `person_id` - Foreign key to PERSON table
- `organization_id` - Foreign key to ORGANIZATION table
- `encntr_type_cd` - Encounter type (Inpatient, Outpatient, Emergency, etc.)
- `encntr_type_class_cd` - General classification (emergency, recurring outpatient)
- `reg_dt_tm` - Registration/admission date and time
- `disch_dt_tm` - Discharge date and time
- `active_ind` - Active status indicator (1 = active, 0 = inactive)
- Financial encounter number (FIN)
- Discharge disposition code

**Key Foreign Keys:**
- `person_id` - Links to PERSON table
- `organization_id` - Links to ORGANIZATION table
- `loc_facility_cd` - Location/facility code
- `encntr_type_cd` - References CODE_VALUE for encounter type
- `encntr_type_class_cd` - References CODE_VALUE for encounter classification

**Relationships to Other Entities:**
- **Many-to-One** with PERSON (many encounters belong to one person)
- **Many-to-One** with ORGANIZATION (many encounters at one organization)
- **One-to-Many** with CLINICAL_EVENT (one encounter has many clinical events)
- **One-to-Many** with ORDERS (one encounter has many orders)
- **One-to-Many** with DIAGNOSIS (one encounter has many diagnoses)
- **One-to-Many** with PROCEDURE (one encounter has many procedures)
- **One-to-Many** with ENCNTR_ALIAS (stores FIN numbers and other identifiers)
- **One-to-Many** with ENCNTR_PRSNL_RELTN (links encounters to attending/admitting physicians)
- **One-to-Many** with ENCNTR_LR_RELTN (encounter-level relationships, 1:M relationship)

**Important Notes:**
- The majority of Cerner tables have direct or indirect reference to ENCOUNTER using `encntr_id`
- Clinical staff typically use FIN (Financial Encounter Number) to identify specific visits
- FIN is stored in `ENCNTR_ALIAS` table
- Use `active_ind = 1` to filter for active encounters
- `_cd` columns reference CODE_VALUE table for textual descriptions
- `_dt_tm` columns contain date/time stamps
- Encounters are constantly updated with events like registration, admission, transfer, discharge

---

### 4. CLINICAL_EVENT Table

**Primary Key:** `event_id`

**Purpose:**
The CLINICAL_EVENT table stores individual clinical data points and observations. This is one of the largest and most critical tables, containing results, vital signs, laboratory values, documents, immunizations, and other clinical measurements. It serves as the primary repository for all clinical observations and measurements.

**Key Columns:**
- `event_id` - Primary key, unique identifier for each clinical event
- `encntr_id` - Foreign key to ENCOUNTER table
- `person_id` - Foreign key to PERSON table
- `event_cd` - Event code from CODE_VALUE (Code Set 72 - Clinical Event Codes)
- `event_class_cd` - Classification of the event
- `event_title_text` - Descriptive title of the event
- `result_val` - Numeric result value
- `result_units_cd` - Units of measurement
- `normal_low` / `normal_high` - Normal range values
- `performed_dt_tm` - When the event was performed
- `verified_dt_tm` - When the result was verified
- `valid_from_dt_tm` / `valid_until_dt_tm` - Validity period
- `storage_cd` - Storage type (references CODE_VALUE Code Set 25 with CDF meaning of OTG)

**Key Foreign Keys:**
- `encntr_id` - Links to ENCOUNTER table
- `person_id` - Links to PERSON table
- `event_cd` - References CODE_VALUE table (Code Set 72)
- `event_class_cd` - References CODE_VALUE table
- `result_units_cd` - References CODE_VALUE table
- `performed_prsnl_id` - Links to PRSNL (who performed the event)
- `verified_prsnl_id` - Links to PRSNL (who verified the result)

**Relationships to Other Entities:**
- **Many-to-One** with ENCOUNTER (many events per encounter)
- **Many-to-One** with PERSON (many events per person)
- **One-to-Many** with CE_BLOB_RESULT (for storing large text/binary results)
- **One-to-One** or **One-to-Many** with BLOB_REFERENCE (for document storage when storage_cd = OTG)
- Links to PRSNL for performing and verifying personnel
- Related to EVENT_CODE and EVENT_SET reference tables

**Important Notes:**
- Code Set 72 (Clinical Event Codes) is extremely large and highly customized by each customer
- Event codes define the most granular level of results (e.g., WBC, Temperature, Blood Pressure)
- Event codes are mapped to primitive event sets for display purposes
- Event sets create hierarchies: primitive event sets (WBC, Temperature) → grouper event sets (Hematology, Vital Signs)
- Multiple event codes can map to one primitive event set when results need unique posting but grouped display
- Once defined in production, event codes cannot be changed to ensure data integrity
- Large text or binary results are stored in CE_BLOB_RESULT and linked via BLOB_REFERENCE

---

### 5. ORDERS Table

**Primary Key:** `order_id`

**Purpose:**
The ORDERS table manages all clinical orders placed within the system. This includes medication orders, laboratory test orders, radiology orders, procedure orders, and other clinical requests. Orders represent one of the four common core transactions in Cerner Millennium (admissions, orders, results, discharges).

**Key Columns:**
- `order_id` - Primary key, unique identifier for each order (9-digit number, can be zero-padded)
- `encntr_id` - Foreign key to ENCOUNTER table
- `person_id` - Foreign key to PERSON table (patient)
- `order_mnemonic` - Textual code/shorthand for the ordered item
- `catalog_cd` - Reference to order catalog
- `ordered_dt_tm` - Date and time when order was placed
- `order_status_cd` - Current status of order (ordered, in progress, completed, cancelled)
- `ordered_by_prsnl_id` - Foreign key to PRSNL (ordering provider)
- `order_priority_cd` - Priority level (STAT, routine, urgent)
- `order_comments` - Comments associated with the order

**Key Foreign Keys:**
- `encntr_id` - Links to ENCOUNTER table
- `person_id` - Links to PERSON table (patient)
- `ordered_by_prsnl_id` - Links to PRSNL table (ordering provider)
- `catalog_cd` - References order catalog tables
- `order_status_cd` - References CODE_VALUE table
- `order_priority_cd` - References CODE_VALUE table

**Relationships to Other Entities:**
- **Many-to-One** with ENCOUNTER (many orders per encounter)
- **Many-to-One** with PERSON (many orders per patient)
- **Many-to-One** with PRSNL (many orders by one provider)
- **One-to-Many** with ORDER_DETAIL (detailed order specifications)
- **One-to-Many** with CLINICAL_EVENT (results linked to orders)
- Links to catalog and nomenclature tables for order definitions

**Important Notes:**
- `order_id` can be formatted to display as 9 digits with zero-padding
- Order mnemonics are facility-specific shorthand codes for ordered procedures
- System managers audit interface feeds using order_id and order mnemonics
- Orders are tracked through multiple status changes via `order_status_cd`
- Comments can be attached to orders for special instructions
- Orders link to results through CLINICAL_EVENT table

---

### 6. DIAGNOSIS Table

**Primary Key:** `diagnosis_id`

**Purpose:**
The DIAGNOSIS table stores diagnosis codes linked to patient encounters. In Cerner terminology, "Diagnosis" specifically refers to billing diagnoses - what the patient is being seen for on a particular visit. These are primarily ICD-10 codes used for billing and coding purposes, distinct from the chronic Problem List.

**Key Columns:**
- `diagnosis_id` - Primary key, unique identifier for each diagnosis record
- `encntr_id` - Foreign key to ENCOUNTER table
- `person_id` - Foreign key to PERSON table
- `diagnosis_cd` - Diagnosis code reference (links to nomenclature)
- `nomenclature_id` - Foreign key to nomenclature/vocabulary tables
- `diagnosis_type_cd` - Type of diagnosis (admitting, final, etc.)
- `diagnosis_priority` - Priority/ranking of diagnosis (primary, secondary)
- `confirmation_status_cd` - Status of diagnosis (confirmed, provisional)
- `classification_cd` - Classification code
- `vocab_axis_cd` - Vocabulary/coding system identifier (ICD-10, SNOMED)
- `present_on_admission_cd` - POA indicator
- `active_ind` - Active status indicator

**Key Foreign Keys:**
- `encntr_id` - Links to ENCOUNTER table
- `person_id` - Links to PERSON table
- `nomenclature_id` - Links to NOMENCLATURE table (ICD-10, SNOMED codes)
- `diagnosis_cd` - References CODE_VALUE table
- `diagnosis_type_cd` - References CODE_VALUE table
- `vocab_axis_cd` - References vocabulary/coding system tables

**Relationships to Other Entities:**
- **Many-to-One** with ENCOUNTER (many diagnoses per encounter)
- **Many-to-One** with PERSON (many diagnoses per patient)
- **Many-to-One** with NOMENCLATURE (standard code sets like ICD-10)
- Links to CODE_VALUE for various classification codes
- Related to PROBLEM (separate table for chronic/ongoing problems)

**Important Notes:**
- **Diagnosis (Billing Diagnosis):** What the patient is being seen for today; ICD-10 codes; used for billing/charges
- **Problem (Problem List):** Chronic problems recorded as part of medical history; SNOMED codes; may not be addressed in current visit
- Diagnosis and nomenclature tables link various classifications (ICD-10, ICD-9, CPT, SNOMED)
- Can filter by final coded diagnoses or present-on-admission only
- Cerner Millennium Terminology (CMT) package manages terminology integration
- CMT accommodates SNOMED CT International Release data and national extensions
- Third-party clinical encoding software can suggest ICD-10 codes from SNOMED CT diagnoses captured in Millennium
- Charges and billing are tied to encounters and diagnosis codes
- Use `active_ind` and effective date fields to get current diagnoses

---

### 7. PROCEDURE Table

**Primary Key:** `procedure_id`

**Purpose:**
The PROCEDURE table stores records of procedures performed on patients. This includes surgical procedures, diagnostic procedures, and therapeutic interventions. Procedures can use various coding systems including CPT, SNOMED CT, and facility-specific codes.

**Key Columns:**
- `procedure_id` - Primary key, unique identifier for each procedure record
- `encntr_id` - Foreign key to ENCOUNTER table
- `person_id` - Foreign key to PERSON table
- `procedure_cd` - Procedure code reference
- `nomenclature_id` - Foreign key to nomenclature/vocabulary tables
- `procedure_dt_tm` - Date and time procedure was performed
- `procedure_type_cd` - Type/classification of procedure
- `vocab_axis_cd` - Vocabulary/coding system identifier (CPT, SNOMED)
- `proc_minutes` - Duration of procedure in minutes
- `laterality_cd` - Body side/location code (left, right, bilateral)
- `body_site_cd` - Specific body site

**Key Foreign Keys:**
- `encntr_id` - Links to ENCOUNTER table
- `person_id` - Links to PERSON table
- `nomenclature_id` - Links to NOMENCLATURE table (CPT, SNOMED codes)
- `procedure_cd` - References CODE_VALUE table
- `laterality_cd` - References CODE_VALUE (Code Set 14045 for surgical area)
- `body_site_cd` - References CODE_VALUE (Code Set 1028 for body sites like Chest, Back, Eye)

**Relationships to Other Entities:**
- **Many-to-One** with ENCOUNTER (many procedures per encounter)
- **Many-to-One** with PERSON (many procedures per patient)
- **Many-to-One** with NOMENCLATURE (standard procedure code sets)
- **Many-to-Many** with PRSNL via PROCEDURE_PERSONNEL tables (links to surgeons, assistants)
  - Uses Code Set 388 for "Procedure Personnel Relation Type" (e.g., code 1209 = "Surgeon")
- Links to ORDERS (procedures may originate from orders)

**Important Notes:**
- Procedures can be coded using multiple vocabularies: CPT codes, SNOMED CT, or custom codes
- Cerner Millennium Terminology (CMT) manages SNOMED CT procedure concepts
- Code Set 388 defines personnel relationships to procedures (surgeon, assistant, anesthesiologist, etc.)
- Code Set 14045 defines laterality (left, right, bilateral for surgical procedures)
- Code Set 1028 defines body sites (Chest, Back, Eye, etc.)
- Third-party encoding software can process SNOMED CT procedures and suggest CPT/ICD codes for billing
- Procedures are linked to encounters by encounter key
- Check ERD diagrams for detailed table relationships

---

### 8. ORGANIZATION Table

**Primary Key:** `organization_id`

**Purpose:**
The ORGANIZATION table contains details about healthcare organizations, facilities, and related entities. This includes hospitals, outpatient practices, clinics, vendors, insurance payers, and other organizational units. Organizations define the facilities and business entities where care is delivered and services are provided.

**Key Columns:**
- `organization_id` - Primary key, unique identifier for each organization
- `org_name` - Organization name
- `org_type_cd` - Type of organization (hospital, clinic, vendor, payer)
- `active_ind` - Active status indicator
- Effective date fields
- Tax identification
- License information

**Key Foreign Keys:**
- Various classification codes that reference CODE_VALUE table
- Parent organization references (for organizational hierarchies)

**Relationships to Other Entities:**
- **One-to-Many** with ENCOUNTER (many encounters at one organization)
- **One-to-Many** with PERSON (patients may be associated with organizations)
- **One-to-Many** with ORGANIZATION_ADDRESS (organization addresses)
- **One-to-Many** with ORGANIZATION_PHONE (organization phone numbers)
- Self-referencing for organizational hierarchies (parent-child relationships)
- Referenced by many tables that need organizational context

**Important Notes:**
- Encounters are tied to specific organizations via `organization_id`
- FIN (Financial Encounter Number) is unique to a patient visit and organization combination
- Organizations can have hierarchical structures (hospital system → individual hospitals → departments)
- Use `active_ind` to filter current/active organizations
- Organization table stores diverse entity types: facilities, practices, vendors, payers
- Critical for understanding where care was delivered and billing contexts

---

## Supporting Tables and Concepts

### CODE_VALUE Table (Critical Lookup Table)

**Purpose:**
The CODE_VALUE table is fundamental to the Cerner Millennium data model. It stores textual descriptions for numeric code values used throughout the database, promoting 3rd normal form design. Code values are grouped into code sets for related concepts.

**Key Concepts:**
- **Code Values:** Numeric values stored in `_cd` columns (e.g., `encntr_type_cd`, `sex_cd`)
- **Code Sets:** Groupings of related code values (e.g., Code Set 72 = Clinical Event Codes)
- **Description Columns:**
  - `display` - Short caption shown to users in applications
  - `description` - Longer, more descriptive version
  - `definition` - Full definition text
  - `cdf_meaning` - Coded Definition Format meaning

**Common Code Sets:**
- Code Set 4: Identifier types (MRN, Driver's License, SSN)
- Code Set 25: Storage types for clinical events (OTG meaning)
- Code Set 34: Service types (Emergency Medicine, Neurology, Pediatrics)
- Code Set 72: Clinical Event Codes (vitals, labs, documents, immunizations) - extremely large, highly customized
- Code Set 388: Procedure Personnel Relation Type (Surgeon, Assistant)
- Code Set 1028: Body sites (Chest, Back, Eye)
- Code Set 14045: Surgical laterality (Left, Right, Bilateral)

**Related Tables:**
- **CODE_VALUE_SET:** Groups code values into related sets
- **CODE_VALUE_ALIAS:** Maps organization-specific codes to standardized code values (e.g., Male vs. M vs. 1)

**Usage Pattern:**
```sql
-- Look up description for a code value
SELECT cv.display, cv.description
FROM code_value cv
WHERE cv.code_value = {numeric_code}

-- Using UAR function in queries
UAR_GET_CODE_DISPLAY(position_cd)
```

---

### NOMENCLATURE Table

**Purpose:**
The NOMENCLATURE table stores standard medical coding systems and vocabularies, including ICD-10, ICD-9, CPT, SNOMED CT, and other classification systems. It provides the standardized medical terminology used for diagnoses, procedures, and other clinical concepts.

**Relationships:**
- Referenced by DIAGNOSIS table
- Referenced by PROCEDURE table
- Managed by Cerner Millennium Terminology (CMT) package
- Supports SNOMED CT International Release and national extensions

---

### Alias Tables Pattern

Multiple alias tables follow a consistent pattern for storing alternative identifiers:

- **PERSON_ALIAS:** Stores SSN, MRN (Medical Record Number), CMRN, Driver's License
- **ENCNTR_ALIAS:** Stores FIN (Financial Encounter Number) and other encounter identifiers
- **PRSNL_ALIAS:** Stores Provider NPI (National Provider Identifier) and other staff identifiers

**Usage:** Join to parent tables using respective `_id` columns to retrieve alternative identifiers commonly used by clinical and financial staff.

---

## Data Model Design Principles

### Naming Conventions

1. **Primary Keys:** Entity name + `_id` suffix (e.g., `person_id`, `encntr_id`, `order_id`)
2. **Foreign Keys:** Use same name as referenced primary key (e.g., `person_id` in ENCOUNTER references `person_id` in PERSON)
3. **Code Columns:** Column name + `_cd` suffix (e.g., `encntr_type_cd`, `sex_cd`) - stores numeric codes
4. **Date/Time Columns:** Column name + `_dt_tm` suffix (e.g., `reg_dt_tm`, `performed_dt_tm`)
5. **Indicator Columns:** Column name + `_ind` suffix (e.g., `active_ind`) - stores 1 (Yes) or 0 (No)

### Person-Centric Design

The database is designed around individuals (patients and personnel) rather than encounters, though in practice most queries join through encounters using `encntr_id`. This design allows capturing information that spans multiple episodes of care.

### Database Normalization

- **3rd Normal Form:** Most tables follow 3NF design principles
- **Code Value Normalization:** Descriptive text stored in CODE_VALUE table, referenced by numeric codes
- **Alias Pattern:** Alternative identifiers stored in separate alias tables

### Temporal Considerations

Many tables include temporal tracking:
- `active_ind` - Indicates current/active records (1 = active, 0 = inactive)
- `valid_from_dt_tm` / `valid_until_dt_tm` - Validity period
- `end_effective_dt_tm` - End of effectiveness
- `beg_effective_dt_tm` - Beginning of effectiveness

**Important:** These temporal filters are often required but not well-documented. Always check for these columns when querying historical data.

---

## Common Query Patterns

### Starting from Encounter

Most analytics start with the ENCOUNTER table as it's the hub connecting patients to clinical data:

```sql
-- Basic encounter with patient demographics
SELECT e.encntr_id,
       e.person_id,
       p.name_first,
       p.name_last,
       e.reg_dt_tm,
       cv.display as encounter_type
FROM encounter e
JOIN person p ON e.person_id = p.person_id
JOIN code_value cv ON e.encntr_type_cd = cv.code_value
WHERE e.active_ind = 1
```

### Linking Clinical Events

```sql
-- Clinical events for an encounter
SELECT e.encntr_id,
       ce.event_id,
       ce.event_title_text,
       ce.result_val,
       ce.performed_dt_tm
FROM encounter e
JOIN clinical_event ce ON e.encntr_id = ce.encntr_id
WHERE ce.valid_until_dt_tm > SYSDATE
```

### Finding Providers

```sql
-- Attending physician for encounters
SELECT e.encntr_id,
       epr.encntr_prsnl_reltn_id,
       pr.name_full_formatted,
       cv.display as provider_role
FROM encounter e
JOIN encntr_prsnl_reltn epr ON e.encntr_id = epr.encntr_id
JOIN prsnl pr ON epr.person_id = pr.person_id
JOIN code_value cv ON epr.encntr_prsnl_r_cd = cv.code_value
WHERE cv.display IN ('Attending Physician', 'Admitting Physician')
```

---

## Key Relationships Summary

```
ORGANIZATION
    ↓ (1:M)
ENCOUNTER ← (M:1) → PERSON
    ↓ (1:M)              ↑ (1:M)
    ├── CLINICAL_EVENT   │
    ├── ORDERS          PERSON_PRSNL_RELTN
    ├── DIAGNOSIS            ↑ (M:1)
    └── PROCEDURE           PRSNL
         ↓ (M:M)
    PROCEDURE_PERSONNEL

Legend:
1:M = One to Many
M:1 = Many to One
M:M = Many to Many
```

---

## Important Technical Notes

1. **Database Platform:** Cerner Millennium runs on Oracle database
2. **Architecture:** 3-Tier Architecture (Database - Middleware - Client)
3. **Transaction Focus:** Designed for high transaction concurrency (OLTP), not analytics
4. **Table Count:** 1000+ tables in full data model
5. **ODS:** Millennium Operational Data Store (ODS) contains 1217 files representing the domain
6. **Documentation Gaps:** Many implementation details are not well-documented by Cerner; institutional knowledge and ERD diagrams are critical

---

## Data Dictionary Resources

To explore the Cerner data model further:

1. **dm_tables_doc:** Query for table descriptions and metadata
2. **dm_columns_doc:** Query for column descriptions and metadata
3. **ERD PDFs:** Entity Relationship Diagrams showing visual table relationships
4. **Code Value Glossary:** Reference for code sets and their meanings
5. **Cerner uLearn Portal:** Official training and documentation platform
6. **Oracle Health Data Intelligence Documentation:** Millennium ODS schema documentation

---

## Security and PHI Considerations

Protected Health Information (PHI) is distributed across multiple tables:

- **PERSON table:** Core demographics
- **PERSON_ALIAS:** SSN, Driver's License
- **ENCNTR_ALIAS:** FIN numbers
- **PERSON_ADDRESS:** Home addresses
- **PERSON_PHONE:** Contact numbers

Always ensure proper access controls and audit logging when working with these tables in production environments.

---

## References and Sources

This documentation is based on web research of Cerner Millennium data model documentation, technical specifications, and healthcare informatics resources:

### Primary Sources:
- [Healthcare Analytics with Cerner: Part 2 - Cerner Millennium Data Model](https://boristyukin.com/healthcare-analytics-with-cerner-part-2-cerner-millennium-data-model/)
- [Millennium ODS Schema v1 - Oracle Health Data Intelligence](https://docs.healtheintent.com/feed_types/millennium-ods/v1/)
- [A Study of a Health Enterprise Information System (ERD Analysis)](http://www.bgladd.com/HEIS-study/Pt%204%20-%20ERD%20ANALYSIS%20-v5.pdf)
- [Cerner Millennium - uLearn](https://ulearn.cerner.com/content/uLearn/courses/DiscernExplorer_NewUI_1614295723933/content/contentPages/DVDev%20Participant%20Guide.html)
- [Visual representation of data tables extracted from Cerner Millennium EMR systems](https://www.researchgate.net/figure/Visual-representation-of-data-tables-extracted-from-Cerner-Millenium-EMR-systems-Cerner_fig2_349898616)

### Additional Resources:
- [12.2.7 Cerner - Data Analytics with SNOMED CT](https://confluence.ihtsdotools.org/display/DOCANLYT/12.2.7+Cerner)
- [Proprietary Codes and Systems - FHIR R4 API](https://fhir.cerner.com/millennium/r4/proprietary-codes-and-systems/)
- [Oracle Health Data Intelligence Proprietary Documentation](https://docs.oracle.com/en/industries/health/millennium-platform-apis/mfrap/proprietary.html)
- [CERNER MILLENNIUM Diagnoses and Problems](https://slideplayer.com/slide/13531162/)
- [Organization | R4 API](https://fhir.cerner.com/millennium/r4/base/entities/organization/)
- [Patient Population EHI Export Data Overview](https://www.oracle.com/a/ocom/docs/industries/healthcare/cerner-corp-patient-population-ehi-export-data-overview.pdf)

---

## Document Metadata

- **Created:** 2025-11-29
- **Research Method:** Web search and synthesis of Cerner Millennium technical documentation
- **Intended Audience:** Data analysts, healthcare informaticists, database developers, BI developers
- **Classification:** Technical Reference Documentation
- **Status:** Research-based documentation (verify with official Cerner documentation for production use)

---

**Note:** This documentation is based on publicly available information and web research. For authoritative and site-specific information, consult your organization's Cerner implementation team, official Cerner documentation through Oracle Health eService portal, and your facility's data dictionary. Table structures and code sets are often customized per implementation.
