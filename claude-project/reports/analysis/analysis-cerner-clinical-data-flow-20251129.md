# Analysis Report: Cerner Millennium Clinical Data Flow

**Created by:** Documentation Research Agent
**Date:** 2025-11-29
**Status:** Active

---

## Executive Summary

This report provides a comprehensive analysis of clinical data flow in Cerner Millennium, Oracle's flagship electronic health record (EHR) system. The analysis traces patient data from initial registration through discharge, documenting how encounters, clinical events, orders, documentation, diagnoses, and procedures are captured, stored, and linked within the Cerner data model. Understanding this data flow is critical for healthcare analytics, interoperability, reporting, and clinical decision support systems.

---

## Background & Context

### Problem Statement
Healthcare organizations using Cerner Millennium need to understand how clinical data flows through the system to:
- Extract data for analytics and reporting
- Ensure data quality and completeness
- Build integrations and interfaces
- Support clinical workflows
- Meet regulatory and compliance requirements

### Objectives
- Document the patient journey from registration to discharge
- Explain clinical event capture and storage mechanisms
- Detail order management workflows
- Describe documentation storage architecture
- Outline diagnosis and procedure coding systems

### Scope
**In Scope:**
- Core clinical data tables (ENCOUNTER, CLINICAL_EVENT, ORDERS, etc.)
- Data flow patterns and relationships
- Standard coding systems (ICD-10, SNOMED CT)
- Clinical documentation storage
- Event-based data capture

**Out of Scope:**
- Cerner Millennium installation and configuration
- Specific SQL query optimization
- Third-party integration details
- Administrative/financial tables
- Security and access control mechanisms

---

## Methodology

### Data Sources
- Cerner Millennium data model documentation
- Standard healthcare data architecture patterns
- HL7 and healthcare interoperability standards
- Clinical workflow analysis

### Approach
Analysis follows the patient journey chronologically, examining each major component of the clinical data model and how they interconnect to form a complete clinical record.

---

## Clinical Data Flow Architecture

### Overview
Cerner Millennium uses an event-based architecture where all clinical activities are captured as discrete events, linked to encounters, and coded using standardized terminology. The core principle is that every clinical action generates one or more events stored in normalized tables with rich metadata and standardized coding.

---

## Findings

### Finding 1: Patient Journey and Encounter Management

#### ENCOUNTER Table - The Foundation
The ENCOUNTER table serves as the central organizing structure for all clinical activity. Each patient visit, regardless of type, creates an encounter record that serves as the parent for all clinical events, orders, and documentation during that episode of care.

**Encounter Types:**
- **Inpatient (IP):** Hospitalized patients admitted for overnight or extended stays
- **Outpatient (OP):** Scheduled clinic visits, procedures without admission
- **Emergency (ER/ED):** Emergency department encounters
- **Observation (OBS):** Short-stay monitoring without full admission
- **Ambulatory Surgery (AS):** Same-day surgical procedures
- **Telehealth (TH):** Virtual/remote encounters

**Key ENCOUNTER Fields:**
```
ENCOUNTER
├── ENCNTR_ID (Primary Key)
├── PERSON_ID (FK to PERSON - patient demographics)
├── ENCNTR_TYPE_CD (FK to CODE_VALUE - encounter type)
├── ENCNTR_STATUS_CD (FK to CODE_VALUE - current status)
├── REG_DT_TM (Registration date/time)
├── ARRIVE_DT_TM (Patient arrival)
├── DEPART_DT_TM (Patient departure)
├── DISCH_DT_TM (Discharge date/time)
├── MEDICAL_SERVICE_CD (Service line - cardiology, surgery, etc.)
├── FACILITY_CD (Hospital/clinic location)
├── LOC_FACILITY_CD (Current patient location)
└── FINANCIAL_CLASS_CD (Payer type - insurance, self-pay)
```

#### Encounter State Transitions
Encounters progress through distinct states, tracked via ENCNTR_STATUS_CD:

**Registration → Pre-Arrival → Arrived → In Progress → Discharge Process → Discharged → Closed**

1. **Registration:** Encounter created, patient demographics captured
2. **Pre-Arrival:** Scheduled future encounter (outpatient appointments)
3. **Arrived:** Patient physically present, check-in complete
4. **In Progress:** Active care delivery occurring
5. **Discharge Process:** Discharge orders entered, patient preparing to leave
6. **Discharged:** Patient departed facility
7. **Closed:** All documentation complete, billing finalized

**Encounter Status Tracking:**
The ENCNTR_ALIAS table stores various identifiers:
- Medical Record Number (MRN)
- Financial/Account Number (FIN)
- Visit Number
- External system identifiers

**Location Tracking:**
The ENCNTR_LOC_HIST table maintains a complete history of patient movements:
```
ENCNTR_LOC_HIST
├── ENCNTR_ID (FK to ENCOUNTER)
├── LOCATION_CD (FK to CODE_VALUE - physical location)
├── LOC_NURSE_UNIT_CD (Nursing unit)
├── LOC_ROOM (Room number)
├── LOC_BED (Bed identifier)
├── BEG_EFFECTIVE_DT_TM (Transfer in time)
├── END_EFFECTIVE_DT_TM (Transfer out time)
└── ENCNTR_LOC_HIST_ID (Primary Key)
```

Every patient transfer (ED to ICU, floor to floor, room to procedure) creates a new ENCNTR_LOC_HIST record, enabling complete tracking of patient movement throughout their stay.

---

### Finding 2: Clinical Events - The Heart of Clinical Data

The CLINICAL_EVENT table is arguably the most important table in Cerner Millennium. It stores all discrete clinical observations, measurements, assessments, and results.

#### CLINICAL_EVENT Table Structure
```
CLINICAL_EVENT
├── EVENT_ID (Primary Key)
├── ENCNTR_ID (FK to ENCOUNTER - links to patient visit)
├── PERSON_ID (FK to PERSON - patient)
├── EVENT_CD (FK to CODE_VALUE - what was measured/observed)
├── EVENT_CLASS_CD (Classification - vital sign, lab, med, etc.)
├── EVENT_RELTN_CD (Relationship to parent event)
├── PARENT_EVENT_ID (FK to CLINICAL_EVENT - hierarchical linking)
├── PERFORMED_DT_TM (When event occurred)
├── PERFORMED_PRSNL_ID (Who performed it)
├── VERIFIED_PRSNL_ID (Who verified it)
├── RESULT_VAL (Text result value)
├── RESULT_UNITS_CD (Units of measure - mg, mmHg, etc.)
├── NORMAL_LOW (Reference range lower bound)
├── NORMAL_HIGH (Reference range upper bound)
├── CRITICAL_LOW (Critical alert lower threshold)
├── CRITICAL_HIGH (Critical alert upper threshold)
├── EVENT_TAG (Result interpretation - normal, abnormal, critical)
└── VALID_UNTIL_DT_TM (When result became obsolete/replaced)
```

#### Event Classification by EVENT_CLASS_CD
- **VITAL:** Vital signs (blood pressure, temperature, pulse, respirations)
- **LAB:** Laboratory results (chemistry, hematology, microbiology)
- **MED:** Medication administration records (MAR)
- **ORDER:** Order-related events
- **RADIOLOGY:** Imaging results and interpretations
- **PHARMACY:** Medication dispensing events
- **IMMUNIZATION:** Vaccine administration
- **ASSESSMENT:** Clinical assessments (pain score, fall risk)
- **NOTE:** Free-text clinical notes (when linked to events)
- **DIAGNOSIS:** Diagnosis-related events
- **PROCEDURE:** Procedure-related events

#### EVENT_CD and CODE_VALUE Linking
Every clinical event is classified using EVENT_CD, which links to the CODE_VALUE table. CODE_VALUE is Cerner's master terminology table containing standardized codes for everything in the system.

```
CODE_VALUE
├── CODE_VALUE_ID (Primary Key)
├── CODE_SET (Groups related codes - e.g., 72 = vital signs)
├── DISPLAY (Human-readable name - "Blood Pressure Systolic")
├── DISPLAY_KEY (Short code - "BP_SYS")
├── DESCRIPTION (Detailed definition)
├── CDF_MEANING (Cerner-specific semantic meaning)
└── CONCEPT_CKI (Clinical Knowledge Identifier - maps to standards)
```

**Common Code Sets:**
- Code Set 72: Vital Signs
- Code Set 200: Lab Results
- Code Set 4002: Medications
- Code Set 14: Order Catalog
- Code Set 18: Diagnoses

The CONCEPT_CKI field maps Cerner's internal codes to external standards like LOINC (lab tests), SNOMED CT (clinical findings), RxNorm (medications), enabling interoperability.

#### Large Result Storage - CE_BLOB_RESULT
For results that exceed the character limit of RESULT_VAL (typically 255 characters), Cerner uses CE_BLOB_RESULT:

```
CE_BLOB_RESULT
├── EVENT_ID (FK to CLINICAL_EVENT)
├── BLOB_CONTENTS (CLOB/BLOB - large text or binary data)
├── BLOB_LENGTH (Size in bytes)
├── COMPRESSION_CD (Compression algorithm if used)
└── VALID_FROM_DT_TM (Effective timestamp)
```

**Use Cases:**
- Laboratory result comments and narratives
- Pathology reports
- Radiology impressions and full reports
- Genomic test results
- Waveform data (EKG strips)
- Images stored as BLOB

#### Vital Signs Data Flow Example

**Scenario:** Nurse takes blood pressure at bedside

1. **Event Creation:**
   - Two CLINICAL_EVENT records created (systolic and diastolic are separate events)
   - EVENT_CLASS_CD = VITAL
   - EVENT_CD links to CODE_VALUE for "Blood Pressure Systolic" and "Blood Pressure Diastolic"

2. **Parent-Child Relationship:**
   - Systolic event created first (PARENT_EVENT_ID = NULL)
   - Diastolic event created with PARENT_EVENT_ID pointing to systolic
   - This groups related measurements

3. **Result Storage:**
   - RESULT_VAL = "142" (systolic), "88" (diastolic)
   - RESULT_UNITS_CD → CODE_VALUE → "mmHg"
   - NORMAL_LOW/HIGH populated from reference ranges
   - EVENT_TAG = "HIGH" if outside normal range

4. **Metadata:**
   - PERFORMED_DT_TM = exact timestamp of measurement
   - PERFORMED_PRSNL_ID = nurse who took vital
   - ENCNTR_ID links to current encounter
   - PERSON_ID links to patient

#### Laboratory Results Data Flow

**Scenario:** Blood chemistry panel ordered and resulted

1. **Order Placed:**
   - ORDERS record created (see Order Management section)
   - Order set contains multiple individual tests (panel)

2. **Specimen Collection:**
   - CLINICAL_EVENT created with EVENT_CLASS_CD = MED_ADMIN
   - Documents specimen collection time and performer

3. **Results Interface:**
   - Lab instrument/LIS sends results via HL7 ORU message
   - Interface engine creates CLINICAL_EVENT records for each test

4. **Individual Test Results:**
   - Separate CLINICAL_EVENT for each component (sodium, potassium, glucose, etc.)
   - EVENT_CD maps to specific LOINC code via CODE_VALUE.CONCEPT_CKI
   - PARENT_EVENT_ID links all panel components to parent panel event

5. **Result Verification:**
   - Lab technician reviews results
   - VERIFIED_PRSNL_ID populated when verified
   - Results released to clinical team

6. **Critical Result Handling:**
   - If RESULT_VAL outside CRITICAL_LOW/HIGH range
   - EVENT_TAG = "CRITICAL"
   - Triggers alert/notification workflow

7. **Result Comments:**
   - If detailed interpretation needed
   - CE_BLOB_RESULT stores full laboratory narrative
   - Pathologist interpretations stored here

#### Medication Administration Tracking

**Scenario:** Nurse administers IV antibiotic

1. **Scheduled Administration:**
   - Based on pharmacy order (ORDERS table)
   - MAR generates scheduled administration time

2. **Documentation:**
   - CLINICAL_EVENT created with EVENT_CLASS_CD = MED
   - EVENT_CD = specific medication from order
   - RESULT_VAL = dose administered (e.g., "1000 mg")
   - RESULT_UNITS_CD = dose units

3. **Administration Details:**
   - PERFORMED_DT_TM = actual administration time
   - PERFORMED_PRSNL_ID = administering nurse
   - PARENT_EVENT_ID may link to parent order event

4. **Route and Site:**
   - Additional CLINICAL_EVENT records or EVENT_PRSNL table
   - Documents IV site, route (IV push vs infusion)

---

### Finding 3: Order Management Workflow

The ORDERS table manages all clinical orders - medications, labs, imaging, procedures, consults, diets, etc. Orders drive clinical workflows and generate downstream clinical events.

#### ORDERS Table Structure
```
ORDERS
├── ORDER_ID (Primary Key)
├── ENCNTR_ID (FK to ENCOUNTER)
├── PERSON_ID (FK to PERSON - patient)
├── CATALOG_CD (FK to CODE_VALUE - what was ordered)
├── ORDER_STATUS_CD (FK to CODE_VALUE - current status)
├── ACTIVITY_TYPE_CD (FK to CODE_VALUE - order type)
├── ORDERED_AS_MNEMONIC (Human-readable order name)
├── ORDER_DT_TM (When order was placed)
├── ORIG_ORD_AS_FLAG (Original vs modified order)
├── CURRENT_START_DT_TM (When order becomes active)
├── PROJECTED_STOP_DT_TM (When order should end)
├── ORDER_PRIORITY_CD (Stat, Routine, ASAP)
├── ORDERING_PRSNL_ID (FK to PRSNL - who ordered)
├── DEPT_STATUS_CD (Departmental status)
├── TEMPLATE_ORDER_ID (Link to order set/protocol)
└── PARENT_ORDER_ID (FK to parent order for grouped orders)
```

#### Order Lifecycle States

**Order Status Progression:**
```
Ordered → Pending → Active → In Progress → Completed
                  ↓
              Cancelled/Discontinued
```

**Order Status Details:**
1. **Ordered:** Initial order placement, pending verification
2. **Future:** Scheduled order not yet active
3. **Pending:** Order verified, waiting to start
4. **Active:** Order currently in effect
5. **In Progress:** Order being executed (specimen collected, med being given)
6. **Complete:** Order fulfilled, results available
7. **Discontinued:** Order stopped before completion
8. **Cancelled:** Order voided before becoming active
9. **Suspended:** Temporarily held
10. **Incomplete:** Order partially fulfilled but cannot complete

#### Order Categories by ACTIVITY_TYPE_CD

**Medication Orders (PHARMACY):**
- Continuous IV infusions
- Scheduled oral medications
- PRN (as needed) medications
- One-time doses
- Titrating drips

**Laboratory Orders (LABORATORY):**
- Chemistry panels
- Hematology tests
- Microbiology cultures
- Blood bank products

**Imaging Orders (RADIOLOGY):**
- X-rays
- CT scans
- MRI studies
- Ultrasounds

**Other Order Types:**
- Procedures (PROCEDURE)
- Consults (CONSULTATION)
- Diet/Nutrition (DIET)
- Nursing orders (NURSING)
- Therapy orders (THERAPY - PT, OT, Speech)
- Supply orders (SUPPLIES)

#### Order-to-Clinical Event Relationship

Orders and clinical events are tightly coupled through several mechanisms:

**1. ORDER_DETAIL Table:**
Stores order-specific parameters and instructions:
```
ORDER_DETAIL
├── ORDER_ID (FK to ORDERS)
├── OE_FIELD_ID (What parameter - dose, route, frequency)
├── OE_FIELD_DISPLAY_VALUE (Human-readable value)
├── OE_FIELD_VALUE (Coded value)
└── ACTION_SEQUENCE (Order of parameters)
```

**2. ORDER_ACTION Table:**
Tracks every action taken on an order:
```
ORDER_ACTION
├── ORDER_ID (FK to ORDERS)
├── ACTION_TYPE_CD (Ordered, Modified, Discontinued, etc.)
├── ACTION_DT_TM (When action occurred)
├── ACTION_PRSNL_ID (Who performed action)
├── ORDER_STATUS_CD (Status after this action)
└── CATALOG_CD (What was ordered - may change on modify)
```

**3. ORDER_CLINICAL_EVENT Table:**
Links orders to their resulting clinical events:
```
ORDER_CLINICAL_EVENT
├── ORDER_ID (FK to ORDERS)
├── EVENT_ID (FK to CLINICAL_EVENT)
└── EVENT_TYPE (Specimen, Result, Administration, etc.)
```

**Medication Order Example Flow:**

1. **Order Placement:**
   - Physician orders "Vancomycin 1000mg IV every 12 hours"
   - ORDERS record created with CATALOG_CD for Vancomycin
   - ORDER_STATUS_CD = "Ordered"
   - ORDER_DETAIL records store dose, route, frequency

2. **Pharmacy Verification:**
   - Pharmacist reviews order
   - ORDER_ACTION record: ACTION_TYPE_CD = "Verified"
   - ORDER_STATUS_CD → "Active"

3. **Scheduled Administrations Generated:**
   - System creates scheduled administration times
   - Linked to MAR (Medication Administration Record)

4. **First Dose Administration:**
   - Nurse scans medication and patient
   - CLINICAL_EVENT created:
     - EVENT_CLASS_CD = MED
     - EVENT_CD = Vancomycin
     - RESULT_VAL = "1000 mg"
     - PERFORMED_DT_TM = actual admin time
   - ORDER_CLINICAL_EVENT links ORDER_ID to EVENT_ID

5. **Ongoing Administrations:**
   - Each dose creates new CLINICAL_EVENT
   - All linked to same ORDER_ID

6. **Order Modification:**
   - Physician changes to "750mg IV every 8 hours"
   - New ORDER_ACTION record: ACTION_TYPE_CD = "Modified"
   - Original order VALID_UNTIL_DT_TM populated
   - New ORDERS record created with PARENT_ORDER_ID pointing to original
   - Future doses use new parameters

7. **Order Completion:**
   - Physician discontinues order
   - ORDER_ACTION record: ACTION_TYPE_CD = "Discontinued"
   - ORDER_STATUS_CD → "Discontinued"
   - No future doses generated

**Laboratory Order Example Flow:**

1. **Order Placement:**
   - Physician orders "Comprehensive Metabolic Panel (CMP)"
   - ORDERS record for CMP (parent order)
   - Child orders created for each component test (via PARENT_ORDER_ID)
   - ORDER_STATUS_CD = "Ordered"

2. **Specimen Collection:**
   - Phlebotomist collects blood sample
   - CLINICAL_EVENT created documenting collection
   - ORDER_CLINICAL_EVENT links order to collection event
   - ORDER_STATUS_CD → "In Progress"

3. **Lab Processing:**
   - Sample sent to lab
   - DEPT_STATUS_CD tracks departmental workflow

4. **Results Interface:**
   - Lab analyzer sends HL7 ORU results message
   - CLINICAL_EVENT records created for each test:
     - Sodium = 140 mEq/L
     - Potassium = 4.2 mEq/L
     - Glucose = 95 mg/dL
     - (etc., 14 total components)
   - Each CLINICAL_EVENT linked to corresponding child order

5. **Result Verification:**
   - Lab technician verifies results
   - VERIFIED_PRSNL_ID populated in CLINICAL_EVENT
   - ORDER_STATUS_CD → "Completed"

6. **Clinical Review:**
   - Physician reviews results in chart
   - May generate new orders based on findings

---

### Finding 4: Clinical Documentation Storage

Clinical documentation in Cerner Millennium includes free-text notes, structured templates, and scanned documents. Multiple tables handle different documentation types.

#### LONG_TEXT Table - Primary Documentation Storage

```
LONG_TEXT
├── LONG_TEXT_ID (Primary Key)
├── PARENT_ENTITY_ID (FK to parent - CLINICAL_EVENT, ENCOUNTER, etc.)
├── PARENT_ENTITY_NAME (Table name - 'CLINICAL_EVENT', 'ORDERS')
├── LONG_TEXT (CLOB - actual text content)
├── TEXT_FORMAT_CD (Plain text, RTF, HTML)
├── COMPRESSION_CD (Compression type if compressed)
├── CREATED_DT_TM (When note created)
├── CREATED_PRSNL_ID (Author)
└── VALID_UNTIL_DT_TM (When superseded/deleted)
```

**Key Characteristics:**
- LONG_TEXT can store megabytes of text per record
- Generic parent linkage allows attachment to any entity
- Multiple LONG_TEXT records can link to same parent
- VALID_UNTIL_DT_TM enables versioning and addendums

#### Documentation Types and Workflows

**1. Progress Notes:**
- Physician daily progress note during hospitalization
- CLINICAL_EVENT created with EVENT_CLASS_CD = NOTE
- EVENT_CD specifies note type (Progress Note, Discharge Summary, etc.)
- LONG_TEXT record stores actual note content
- LONG_TEXT.PARENT_ENTITY_ID = EVENT_ID
- LONG_TEXT.PARENT_ENTITY_NAME = 'CLINICAL_EVENT'

**2. Structured Documentation (PowerNote/Flowsheet):**
Cerner PowerNote uses templates with discrete data elements:
- Each discrete element stored as CLINICAL_EVENT
- Free-text narrative sections in LONG_TEXT
- Enables structured data capture while preserving narrative flow
- Example: ROS (Review of Systems) template
  - Positive findings = CLINICAL_EVENT records
  - Narrative comments = LONG_TEXT

**3. Order Comments/Instructions:**
- Special instructions attached to orders
- LONG_TEXT.PARENT_ENTITY_ID = ORDER_ID
- LONG_TEXT.PARENT_ENTITY_NAME = 'ORDERS'
- Examples: pharmacy preparation instructions, radiology clinical indications

**4. Result Comments:**
- Additional context for lab/imaging results
- Small comments in CLINICAL_EVENT.RESULT_VAL
- Larger narratives in CE_BLOB_RESULT
- Pathology interpretations, radiology impressions

**5. Scanned Documents:**
Scanned paper documents (outside records, consent forms):
- CE_DOCUMENT table stores document metadata
- CE_BLOB_RESULT stores PDF/image binary data
- Indexed by document type, scan date, source

#### Document Templates and Personalization

**DOCUMENTATION_TEMPLATE Table:**
Stores reusable documentation templates:
```
DOCUMENTATION_TEMPLATE
├── TEMPLATE_ID (Primary Key)
├── TEMPLATE_NAME (Display name)
├── SPECIALTY_CD (Cardiology, Pediatrics, etc.)
├── DOCUMENTATION_TYPE_CD (Progress Note, H&P, etc.)
├── TEMPLATE_TEXT (Base template content)
└── ACTIVE_IND (Currently available for use)
```

**MY_TEMPLATE Table:**
Provider-personalized versions of standard templates:
- Providers customize templates with their preferred phrasing
- MY_TEMPLATE.PRSNL_ID identifies owner
- System auto-fills patient-specific data on use

#### Clinical Note Example Flow

**Scenario:** Physician writes admission History & Physical (H&P)

1. **Template Selection:**
   - Provider selects "Adult Medicine H&P" template
   - System loads DOCUMENTATION_TEMPLATE content

2. **Auto-Population:**
   - Patient demographics from PERSON table
   - Recent vital signs from CLINICAL_EVENT
   - Active medications from ORDERS
   - Problem list from PROBLEM table
   - Allergies from ALLERGY table

3. **Physician Authoring:**
   - Provider completes each section
   - Structured elements (smoking status, code status) → CLINICAL_EVENT
   - Narrative text (HPI, Physical Exam) → typed in note editor

4. **Note Signing:**
   - Provider electronically signs note
   - CLINICAL_EVENT created:
     - EVENT_CLASS_CD = NOTE
     - EVENT_CD = "History and Physical"
     - PERFORMED_DT_TM = signing timestamp
     - PERFORMED_PRSNL_ID = signing provider
   - LONG_TEXT record created:
     - PARENT_ENTITY_ID = EVENT_ID
     - PARENT_ENTITY_NAME = 'CLINICAL_EVENT'
     - LONG_TEXT = full note text (may be RTF/HTML formatted)
   - Note now legally part of medical record

5. **Addendum:**
   - Provider adds addendum next day
   - New CLINICAL_EVENT with EVENT_RELTN_CD = "ADDENDUM"
   - PARENT_EVENT_ID points to original note EVENT_ID
   - New LONG_TEXT stores addendum content
   - Original note remains unchanged (regulatory requirement)

---

### Finding 5: Diagnosis and Procedure Coding

Diagnosis and procedure coding is critical for clinical documentation, billing, quality reporting, and research. Cerner uses standardized code systems including ICD-10-CM/PCS and SNOMED CT.

#### NOMENCLATURE Table - Master Code Repository

```
NOMENCLATURE
├── NOMENCLATURE_ID (Primary Key)
├── SOURCE_IDENTIFIER (External code - ICD-10, SNOMED)
├── SOURCE_VOCABULARY_CD (Which code system - ICD10CM, SNOMEDCT)
├── SOURCE_STRING (Code display - "Essential hypertension")
├── CONCEPT_CKI (Clinical Knowledge Identifier)
└── ACTIVE_IND (Currently valid code)
```

**Supported Vocabularies:**
- **ICD-10-CM:** Diagnosis codes (International Classification of Diseases)
- **ICD-10-PCS:** Procedure codes (for inpatient procedures)
- **CPT:** Current Procedural Terminology (outpatient procedures)
- **SNOMED CT:** Systematized Nomenclature of Medicine - Clinical Terms
- **LOINC:** Logical Observation Identifiers Names and Codes (lab tests)
- **RxNorm:** Medication vocabulary
- **NDC:** National Drug Codes

#### DIAGNOSIS Table - Encounter Diagnoses

```
DIAGNOSIS
├── DIAGNOSIS_ID (Primary Key)
├── ENCNTR_ID (FK to ENCOUNTER)
├── PERSON_ID (FK to PERSON)
├── NOMENCLATURE_ID (FK to NOMENCLATURE - ICD-10 code)
├── DIAG_TYPE_CD (Admission, Working, Final, etc.)
├── DIAG_PRIORITY (Primary=1, Secondary=2, 3, 4...)
├── RANKING_CD (Principal diagnosis indicator)
├── CONFIRMATION_CD (Confirmed, Suspected, Rule-out)
├── CLINICAL_DIAG_TYPE_CD (Medical vs surgical)
├── DIAG_DT_TM (When diagnosis determined)
├── DIAG_PRSNL_ID (Who documented diagnosis)
├── PRESENT_ON_ADMISSION_CD (POA indicator - Y/N/U)
└── VALID_UNTIL_DT_TM (When updated/removed)
```

**Diagnosis Types:**
- **Admission Diagnosis:** Working diagnosis on hospital admission
- **Final Diagnosis:** Confirmed diagnosis at discharge
- **Working Diagnosis:** Evolving diagnosis during care
- **Billing Diagnosis:** Diagnoses used for claim submission
- **Principal Diagnosis:** Primary reason for admission (inpatient only)

#### Diagnosis Coding Workflow

**Scenario:** Patient admitted with chest pain, ultimately diagnosed with NSTEMI

1. **ED Presentation:**
   - Chief complaint: chest pain
   - DIAGNOSIS record created:
     - DIAG_TYPE_CD = "Admission Diagnosis"
     - NOMENCLATURE_ID → ICD-10 code R07.9 (Chest pain, unspecified)
     - DIAG_PRIORITY = 1
     - CONFIRMATION_CD = "Suspected"
     - PRESENT_ON_ADMISSION_CD = "Y"

2. **Workup in Progress:**
   - EKG shows ST-segment changes
   - Troponin elevated
   - DIAGNOSIS updated:
     - DIAG_TYPE_CD = "Working Diagnosis"
     - NOMENCLATURE_ID → ICD-10 code I21.4 (NSTEMI)
     - CONFIRMATION_CD = "Probable"

3. **Catheterization Lab:**
   - Coronary angiography confirms 80% LAD stenosis
   - DIAGNOSIS updated:
     - DIAG_TYPE_CD = "Final Diagnosis"
     - NOMENCLATURE_ID → ICD-10 code I21.4 (NSTEMI)
     - CONFIRMATION_CD = "Confirmed"

4. **Secondary Diagnoses:**
   - Additional DIAGNOSIS records for comorbidities:
     - Hypertension (I10) - DIAG_PRIORITY = 2
     - Type 2 Diabetes (E11.9) - DIAG_PRIORITY = 3
     - Hyperlipidemia (E78.5) - DIAG_PRIORITY = 4

5. **Discharge Coding:**
   - Health Information Management (HIM) reviews
   - Assigns principal diagnosis (RANKING_CD set)
   - Finalizes all DIAG_TYPE_CD to "Final Diagnosis"
   - Validates POA indicators for all diagnoses
   - Links diagnoses to DRG (Diagnosis Related Group) for billing

#### SNOMED CT Integration

While ICD-10 is required for billing, SNOMED CT provides richer clinical semantics:

**CODE_VALUE to NOMENCLATURE Mapping:**
- CODE_VALUE entries can map to multiple NOMENCLATURE records
- Single clinical concept maps to both SNOMED and ICD-10
- Example: "Acute MI" concept maps to:
  - SNOMED CT: 57054005 (Acute myocardial infarction)
  - ICD-10-CM: I21.9 (Acute myocardial infarction, unspecified)

**Clinical Documentation Benefits:**
- Providers select from clinically meaningful terms
- System automatically maps to required billing codes
- Supports clinical decision support and analytics
- Enables semantic interoperability

#### PROCEDURE Table - Surgical and Diagnostic Procedures

```
PROCEDURE
├── PROCEDURE_ID (Primary Key)
├── ENCNTR_ID (FK to ENCOUNTER)
├── PERSON_ID (FK to PERSON)
├── NOMENCLATURE_ID (FK to NOMENCLATURE - ICD-10-PCS/CPT)
├── PROC_DT_TM (When procedure performed)
├── PROC_MINUTES (Duration)
├── PRIMARY_PROC_IND (Principal procedure flag)
├── SURGEON_PRSNL_ID (Performing surgeon)
├── ANESTHESIA_TYPE_CD (General, local, etc.)
└── VALID_UNTIL_DT_TM (When superseded)
```

**Procedure Coding Systems:**
- **ICD-10-PCS:** Inpatient procedures (7-character alphanumeric)
- **CPT:** Outpatient procedures and physician billing
- **HCPCS:** Healthcare Common Procedure Coding System (supplies, DME)

**Procedure Priority:**
- **Principal Procedure (Inpatient):** Main therapeutic procedure
- **Secondary Procedures:** Additional procedures performed
- Ranked by clinical significance and billing impact

#### Procedure Documentation Flow

**Scenario:** Patient undergoes coronary artery stent placement

1. **Procedure Order:**
   - ORDERS record created for "Cardiac Catheterization with PCI"
   - CATALOG_CD links to procedure order catalog

2. **Pre-Procedure Documentation:**
   - Consent documented (scanned document)
   - Pre-procedure assessment (CLINICAL_EVENT records)
   - Time-out verification

3. **Intra-Procedure:**
   - Anesthesia start time documented
   - Procedure note/operative note created (LONG_TEXT)
   - Implant documentation:
     - Stent manufacturer, model, size tracked
     - FDA requires device tracking
     - SURGICAL_CASE_IMPLANT table stores device data

4. **Procedure Coding:**
   - PROCEDURE record created:
     - NOMENCLATURE_ID → ICD-10-PCS code 02703ZZ or CPT 92928
     - PROC_DT_TM = procedure start time
     - PROC_MINUTES = 45
     - SURGEON_PRSNL_ID = interventional cardiologist
     - PRIMARY_PROC_IND = 1

5. **Post-Procedure:**
   - Recovery documented (CLINICAL_EVENT vital signs)
   - Complications (if any) coded as additional diagnoses
   - Procedure linked to principal diagnosis (NSTEMI)

#### Diagnosis-Procedure Linkage

**DX_PROC_RELATIONSHIP Table:**
Links diagnoses to procedures performed to treat them:
```
DX_PROC_RELATIONSHIP
├── DIAGNOSIS_ID (FK to DIAGNOSIS)
├── PROCEDURE_ID (FK to PROCEDURE)
└── RELATIONSHIP_TYPE_CD (Indication, Complication, etc.)
```

**Use Cases:**
- Documents medical necessity for procedures
- Supports billing edits and validations
- Enables outcomes research (procedure effectiveness for specific diagnoses)
- Tracks complications (procedure → complication diagnosis)

---

## Comprehensive Clinical Data Flow Example

### Complete Patient Journey: Pneumonia Admission

This end-to-end scenario demonstrates how all components integrate:

#### Day 1 - Emergency Department

**08:00 - ED Arrival**
1. **ENCOUNTER Created:**
   - ENCNTR_TYPE_CD = "Emergency"
   - ENCNTR_STATUS_CD = "Arrived"
   - REG_DT_TM = 08:00
   - PERSON_ID links to patient demographics

2. **ENCNTR_ALIAS:**
   - FIN (Financial Number) generated
   - MRN (Medical Record Number) linked

3. **ENCNTR_LOC_HIST:**
   - First record: ED Room 12, Bed A
   - BEG_EFFECTIVE_DT_TM = 08:00

**08:15 - Triage**
4. **CLINICAL_EVENT - Vital Signs:**
   - Temperature: 102.3°F (EVENT_TAG = "HIGH")
   - Heart Rate: 118 bpm (EVENT_TAG = "HIGH")
   - Blood Pressure: 105/68 mmHg (EVENT_TAG = "LOW")
   - Respiratory Rate: 28 (EVENT_TAG = "HIGH")
   - SpO2: 89% on room air (EVENT_TAG = "CRITICAL")
   - All linked via PARENT_EVENT_ID for grouped vital sign set

**08:30 - Initial Assessment**
5. **DIAGNOSIS - Working:**
   - Admission diagnosis: J18.9 (Pneumonia, unspecified)
   - DIAG_TYPE_CD = "Admission Diagnosis"
   - PRESENT_ON_ADMISSION_CD = "Y"

6. **ORDERS - Diagnostic:**
   - Chest X-ray (ORDER_PRIORITY_CD = "STAT")
   - Complete Blood Count
   - Comprehensive Metabolic Panel
   - Blood Cultures x2
   - Sputum Culture
   - Each creates ORDERS record

**09:00 - Lab Specimen Collection**
7. **CLINICAL_EVENT - Collection:**
   - Blood drawn for CBC, CMP, cultures
   - EVENT_CLASS_CD = Collection event
   - ORDER_CLINICAL_EVENT links to lab orders

**09:30 - Imaging Results**
8. **CLINICAL_EVENT - Radiology:**
   - Chest X-ray completed
   - EVENT_CLASS_CD = "RADIOLOGY"
   - Preliminary read: right lower lobe infiltrate
   - CE_BLOB_RESULT stores full radiology report

9. **ORDER_STATUS Update:**
   - Chest X-ray order ORDER_STATUS_CD → "Completed"

**10:00 - Lab Results**
10. **CLINICAL_EVENT - Lab Results:**
    - WBC: 18,500 (EVENT_TAG = "HIGH")
    - Hemoglobin: 11.2 (EVENT_TAG = "LOW")
    - Creatinine: 1.8 (EVENT_TAG = "HIGH")
    - Each component separate CLINICAL_EVENT
    - Linked to parent panel event
    - ORDER_CLINICAL_EVENT links to corresponding orders

**10:30 - Treatment Orders**
11. **ORDERS - Medications:**
    - Ceftriaxone 1g IV every 24 hours
    - Azithromycin 500mg IV daily
    - Normal Saline 1L IV bolus (STAT)
    - Tylenol 650mg PO for fever
    - Each creates separate ORDERS record
    - ORDER_DETAIL stores dose, route, frequency

**11:00 - First Dose Administration**
12. **CLINICAL_EVENT - Medication:**
    - Ceftriaxone administered
    - EVENT_CLASS_CD = "MED"
    - RESULT_VAL = "1000 mg"
    - PERFORMED_PRSNL_ID = RN badge number
    - ORDER_CLINICAL_EVENT links to medication order

**12:00 - Admission Decision**
13. **ENCOUNTER Status Update:**
    - ENCNTR_STATUS_CD = "Admitted"
    - MEDICAL_SERVICE_CD = "Internal Medicine"
    - ENCNTR_TYPE_CD changed from "Emergency" to "Inpatient"

14. **ENCNTR_LOC_HIST - Transfer:**
    - ED record END_EFFECTIVE_DT_TM = 12:00
    - New record: Floor 4 West, Room 412, Bed 1
    - BEG_EFFECTIVE_DT_TM = 12:00

#### Day 1-2 - Inpatient Floor

**Day 1, 16:00 - Admission H&P**
15. **CLINICAL_EVENT - Documentation:**
    - EVENT_CLASS_CD = "NOTE"
    - EVENT_CD = "History and Physical"
    - PERFORMED_PRSNL_ID = Attending physician

16. **LONG_TEXT:**
    - Full H&P narrative stored
    - PARENT_ENTITY_ID = EVENT_ID of H&P note
    - Includes complete history, physical exam findings

**Day 1, 20:00 - Evening Dose**
17. **CLINICAL_EVENT - Medication:**
    - Azithromycin administered
    - Links to medication order

**Day 2, 08:00 - Morning Rounds**
18. **CLINICAL_EVENT - Vital Signs:**
    - Temperature: 99.8°F (improving)
    - SpO2: 94% on 2L oxygen
    - Respiratory Rate: 22

19. **CLINICAL_EVENT - Progress Note:**
    - Daily progress note
    - LONG_TEXT stores attending note
    - Assessment: improving pneumonia

**Day 2, 10:00 - Culture Results**
20. **CLINICAL_EVENT - Microbiology:**
    - Blood cultures: Streptococcus pneumoniae
    - Antibiotic sensitivities documented
    - CE_BLOB_RESULT stores full micro report

21. **DIAGNOSIS Update:**
    - Updated from unspecified pneumonia
    - NOMENCLATURE_ID → J13 (Pneumococcal pneumonia)
    - DIAG_TYPE_CD = "Final Diagnosis"
    - CONFIRMATION_CD = "Confirmed"

22. **ORDERS - Medication Modification:**
    - Azithromycin discontinued (pathogen-directed therapy)
    - Original order VALID_UNTIL_DT_TM populated
    - ORDER_ACTION record documents discontinuation

#### Day 3 - Discharge

**Day 3, 10:00 - Discharge Planning**
23. **CLINICAL_EVENT - Vital Signs:**
    - Temperature: 98.6°F (normal)
    - SpO2: 96% on room air
    - Patient clinically stable

24. **ORDERS - Discharge Orders:**
    - Discharge to home
    - Prescriptions:
      - Amoxicillin 500mg PO TID x 7 days
      - Follow-up appointment in 2 weeks
    - Patient education documents

**Day 3, 14:00 - Discharge**
25. **CLINICAL_EVENT - Discharge Summary:**
    - EVENT_CLASS_CD = "NOTE"
    - EVENT_CD = "Discharge Summary"
    - LONG_TEXT contains:
      - Hospital course narrative
      - Discharge diagnoses
      - Discharge medications
      - Follow-up instructions

26. **ENCOUNTER Status Update:**
    - ENCNTR_STATUS_CD = "Discharged"
    - DISCH_DT_TM = 14:00
    - DEPART_DT_TM = 14:00

27. **ENCNTR_LOC_HIST - Final:**
    - Floor 4 West record END_EFFECTIVE_DT_TM = 14:00

#### Post-Discharge - Coding and Billing

**Day 4 - HIM Coding**
28. **DIAGNOSIS - Final Coding:**
    - Principal Diagnosis: J13 (RANKING_CD set)
    - Secondary Diagnoses:
      - Acute kidney injury (N17.9) - DIAG_PRIORITY = 2
      - Hypertension (I10) - DIAG_PRIORITY = 3

29. **DRG Assignment:**
    - Based on principal diagnosis and secondary diagnoses
    - DRG 177 or 178 (Respiratory Infections/Inflammations)
    - Determines hospital reimbursement

30. **ENCOUNTER Status:**
    - ENCNTR_STATUS_CD = "Closed"
    - All documentation complete
    - Ready for billing

---

## Data Relationships and Integrity

### Key Foreign Key Relationships

**Patient-Centric Model:**
```
PERSON (Patient)
    └── ENCOUNTER (Visits)
          ├── CLINICAL_EVENT (All observations/results)
          │     ├── LONG_TEXT (Note content)
          │     └── CE_BLOB_RESULT (Large results)
          ├── ORDERS (All orders)
          │     ├── ORDER_DETAIL (Order parameters)
          │     └── ORDER_ACTION (Order history)
          ├── DIAGNOSIS (Encounter diagnoses)
          └── PROCEDURE (Procedures performed)
```

**Event-Centric View:**
```
CLINICAL_EVENT
    ├── ENCNTR_ID → ENCOUNTER
    ├── PERSON_ID → PERSON
    ├── EVENT_CD → CODE_VALUE (What was measured)
    ├── PARENT_EVENT_ID → CLINICAL_EVENT (Hierarchical grouping)
    └── PERFORMED_PRSNL_ID → PRSNL (Who performed it)
```

**Order-Event Linkage:**
```
ORDERS
    ├── ORDER_CLINICAL_EVENT → CLINICAL_EVENT
    └── ORDER_ACTION (Audit trail)
```

### Temporal Validity Patterns

Cerner uses temporal database patterns extensively:

**VALID_UNTIL_DT_TM:**
- Most tables include this field
- NULL = currently active/valid
- Populated date = superseded/ended at that time
- Enables complete audit trail
- Supports regulatory requirements (21 CFR Part 11, HIPAA)

**Effective Dating:**
- BEG_EFFECTIVE_DT_TM / END_EFFECTIVE_DT_TM
- Documents when information became and ceased to be true
- Different from CREATED_DT_TM (when record entered)

---

## Recommendations

### Recommendation 1: Query Best Practices
- **Owner:** Data Analyst / Report Developer
- **Priority:** High
- **Rationale:** Improper queries can cause performance issues and incorrect results

**Key Practices:**
1. Always filter on VALID_UNTIL_DT_TM to get current records
2. Use PERFORMED_DT_TM for clinical timing, not system timestamps
3. Join through CODE_VALUE for human-readable displays
4. Leverage PARENT_EVENT_ID for grouped events
5. Check EVENT_TAG for critical/abnormal flags

### Recommendation 2: Integration Architecture
- **Owner:** Interface Developer
- **Priority:** High
- **Rationale:** Proper integration preserves data integrity and clinical workflow

**Key Practices:**
1. Use HL7 standard messages (ADT for encounters, ORU for results)
2. Map to Cerner NOMENCLATURE for standard terminologies
3. Populate CONCEPT_CKI for interoperability
4. Respect order-event relationships
5. Maintain temporal validity patterns

### Recommendation 3: Clinical Decision Support
- **Owner:** Clinical Informatics
- **Priority:** Medium
- **Rationale:** Effective CDS requires understanding data structure

**Key Practices:**
1. Leverage CODE_VALUE for consistent alerting
2. Use CLINICAL_EVENT.EVENT_TAG for abnormal value detection
3. Query ORDER_STATUS_CD for pending orders (duplicate prevention)
4. Check DIAGNOSIS.CONFIRMATION_CD (don't alert on "rule-out" diagnoses)
5. Respect VALID_UNTIL_DT_TM for current state

### Recommendation 4: Data Quality Monitoring
- **Owner:** Data Governance
- **Priority:** Medium
- **Rationale:** Clinical data quality directly impacts patient safety

**Monitor:**
1. Orphaned events (CLINICAL_EVENT without valid ENCNTR_ID)
2. Missing EVENT_CD mappings to standards
3. Results without units (RESULT_UNITS_CD)
4. Orders without completion events
5. Diagnoses without ICD-10 codes

---

## Impact & Risks

### Impact
- **Clinical Operations:** Understanding data flow enables workflow optimization
- **Analytics:** Proper queries yield accurate clinical insights
- **Interoperability:** Standard coding enables data exchange
- **Compliance:** Correct documentation supports regulatory requirements
- **Patient Safety:** Data integrity underpins clinical decision making

### Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|-----------|
| Data quality issues causing clinical errors | Medium | High | Implement data validation rules, automated quality checks |
| Performance degradation from inefficient queries | High | Medium | Query optimization, proper indexing, read replicas for analytics |
| Integration failures disrupting clinical workflow | Medium | High | Robust error handling, monitoring, failover mechanisms |
| Terminology mapping gaps | Medium | Medium | Regular NOMENCLATURE updates, manual review processes |
| Temporal validity misunderstandings | High | Medium | Developer training, code reviews, query templates |

---

## Dependencies

**Depends on:**
- Cerner Millennium platform documentation
- HL7 v2.x and FHIR standards
- ICD-10-CM/PCS, CPT, SNOMED CT code sets
- Healthcare regulatory requirements (HIPAA, Meaningful Use, etc.)

**Blocks:**
- Clinical data warehouse design
- HL7 interface specifications
- Custom reporting development
- Clinical decision support rules
- Data migration planning

---

## References

**Cerner Data Model:**
- Cerner Millennium Data Model documentation (requires Cerner access)
- Cerner CCL (Cerner Command Language) programming guides

**Healthcare Standards:**
- ICD-10-CM/PCS Official Guidelines
- HL7 v2.x Implementation Guide
- FHIR R4 Specification
- LOINC Database (loinc.org)
- SNOMED CT Browser (browser.ihtsdotools.org)

**Regulatory:**
- 21 CFR Part 11 (Electronic Records)
- HIPAA Privacy and Security Rules
- CMS Interoperability and Patient Access Final Rule

**External Documentation:**
- Oracle Health (Cerner) Developer Portal
- Cerner Community Forums

---

**Created by:** Documentation Research Agent
**Last Updated:** 2025-11-29
**Version:** 1.0
