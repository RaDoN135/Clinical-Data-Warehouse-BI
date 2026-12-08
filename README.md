<div align="center">

# Clinical Data Warehouse & Business Intelligence

**Healthcare Data Engineering · SQL ETL · Dimensional Modeling · MIMIC-IV**

A clinical data warehouse designed for the analytical study of acid–base and electrolyte disorders, integrating heterogeneous hospital data into a unified dimensional model.

![SQL](https://img.shields.io/badge/SQL-007F86?style=flat-square)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat-square&logo=dbeaver&logoColor=white)
![Kimball](https://img.shields.io/badge/Modeling-Kimball-334155?style=flat-square)
![MIMIC-IV](https://img.shields.io/badge/Clinical%20Data-MIMIC--IV-64748B?style=flat-square)

[Architecture](#data-architecture) · [Star schema](#dimensional-model) · [ETL](#etl-pipeline) · [Quality assurance](#data-quality-assurance) · [Setup](#getting-started) · [Contributors](#contributors)

</div>

---

## Project overview

This collaborative academic project implements a SQL-based clinical Data Warehouse (DWH) to support Business Intelligence (BI) and advanced healthcare analytics. The system consolidates MIMIC-IV clinical records into a Kimball-style dimensional architecture, providing an analytical foundation for exploring acid–base and electrolyte disorders in hospitalized patients.

<table>
<tr>
<td width="25%" align="center"><strong>3</strong><br>SQL pipeline scripts</td>
<td width="25%" align="center"><strong>6</strong><br>Dimension tables</td>
<td width="25%" align="center"><strong>1</strong><br>Central fact table</td>
<td width="25%" align="center"><strong>1</strong><br>Admission aggregate</td>
</tr>
</table>

## Data architecture

```mermaid
flowchart LR
    subgraph Source["MIMIC-IV"]
        A[Patients and admissions]
        B[Transfers]
        C[Lab events and diagnoses]
        D[OMR measurements]
    end
    A --> E[Staging area]
    B --> E
    C --> E
    D --> E
    E --> F[Dimensional warehouse]
    F --> G[Admission-level aggregation]
    E --> H[Quality assurance]
    F --> H
    G --> H
    G --> I[BI and clinical analytics]
```

| Layer | Database or component | Responsibilities |
| :--- | :--- | :--- |
| Source | `mimic4` | Clinical records and terminology |
| Staging | `stage_area` | Extraction, normalization, concept mapping and event integration |
| Warehouse | `dwh` | Fact and dimension tables, referential integrity and indexes |
| Aggregation | `agg_disorders_per_admission` | Precomputed event counts and diversity metrics |
| Quality assurance | `QA.sql` | Reconciliation, duplicate and orphan checks |

### Source data

| MIMIC-IV table | Information |
| :--- | :--- |
| `patients` | Demographic attributes |
| `admissions` | Hospitalization records |
| `transfers` | Care-unit movements and time intervals |
| `labevents`, `d_labitems` | Laboratory measurements and concepts |
| `diagnoses_icd`, `d_icd_diagnoses` | Diagnosis records and ICD terminology |
| `omr` | Online Medical Record measurements |

## Dimensional model

The warehouse uses a central clinical-event fact table connected to six dimensions. The fact grain is an individual integrated clinical event, rather than one row per admission. Admission identifiers may be absent for OMR events.

```mermaid
flowchart TD
    P[dim_patients] --- F[fact_disorder_events]
    A[dim_admissions] --- F
    R[dim_provider] --- F
    C[dim_concepts] --- F
    T[dim_date] --- F
    J[dim_junk_disorder_event] --- F
    F --> G[agg_disorders_per_admission]
```

| Table | Role | Contents |
| :--- | :--- | :--- |
| `dim_patients` | Dimension | Patient identifiers and demographic attributes |
| `dim_admissions` | Dimension | Admission type, timestamps and insurance |
| `dim_provider` | Dimension | Care-unit transfers and stay intervals |
| `dim_concepts` | Dimension | Unified laboratory and diagnosis concepts |
| `dim_date` | Dimension | Event timestamps and calendar attributes |
| `dim_junk_disorder_event` | Dimension | Source type, measurement unit and care unit |
| `fact_disorder_events` | Fact | Integrated laboratory, diagnosis and OMR events |
| `agg_disorders_per_admission` | Aggregate | Total events, distinct concepts and distinct sources per admission key |

## ETL pipeline

The pipeline is implemented in SQL using MariaDB and DBeaver.

| Stage | SQL implementation |
| :--- | :--- |
| Extract | Retrieve clinical records and terminology from MIMIC-IV |
| Transform | Standardize timestamps, map clinical concepts, parse numeric OMR values and assign unknown concepts |
| Integrate | Combine laboratory, diagnosis and OMR events; associate care units using time-based joins |
| Load | Populate the warehouse, complete date mappings and remove invalid references |
| Optimize | Create foreign keys, indexes and admission-level aggregates |
| Validate | Reconcile table counts and inspect consistency, orphans and duplicates |

## Repository guide

```text
Clinical-Data-Warehouse-BI/
├── Stage_area.sql   # Source integration and staging transformations
├── DWH.sql          # Dimensional warehouse and aggregation
├── QA.sql           # Data quality validation queries
└── README.md        # Architecture and project documentation
```

| Execution order | File | Purpose |
| :---: | :--- | :--- |
| 01 | [Stage_area.sql](Stage_area.sql) | Create the staging schema, extract and transform source records |
| 02 | [DWH.sql](DWH.sql) | Build the warehouse, enforce relationships and create aggregates |
| 03 | [QA.sql](QA.sql) | Run reconciliation and quality-control queries |

## Data quality assurance

The QA script implements checks for:

- Row-count differences between staging and warehouse tables.
- Consistency between total fact events and aggregate event totals.
- Missing dimension references in the fact table.
- Duplicate keys in selected dimension tables.

The warehouse build also performs orphan-record cleanup, completes missing date entries and enforces foreign-key relationships. Nullable references should be interpreted separately from invalid references when reviewing QA outputs.

## Business Intelligence applications

The warehouse provides a foundation for future analytical work:

| Application | Intended use |
| :--- | :--- |
| Clinical exploration | Investigate acid–base and electrolyte-related concepts |
| Hospital analytics | Compare events across admissions, care units and time periods |
| Reporting | Build admission-level summaries and operational KPIs |
| Predictive analytics | Prepare features for future risk prediction and machine learning |

The original project documentation also identifies Snowflake, Power BI and Excel as associated tools. This repository contains the SQL warehouse pipeline, not Snowflake deployments, BI dashboard files or trained machine learning models.

## Getting started

### Requirements

- MariaDB with support for the SQL features used in the scripts.
- DBeaver or another compatible SQL client.
- Authorized access to MIMIC-IV and a local source schema named `mimic4` with the expected source tables.
- Permission to create and modify the staging and warehouse schemas.

```bash
git clone https://github.com/RaDoN135/Clinical-Data-Warehouse-BI.git
cd Clinical-Data-Warehouse-BI
```

Run the SQL files in the execution order above, reviewing schema names and source mappings first.

> **Important:** The staging and warehouse scripts contain `DROP DATABASE IF EXISTS` statements and other destructive operations. Execute only in a dedicated development database where replacing these schemas is intentional.

## Data governance & limitations

MIMIC-IV is available through [PhysioNet](https://physionet.org/content/mimiciv/) subject to applicable access and data-use requirements. No patient-level datasets or database exports are included in this repository.

The clinical concept selection uses keyword-based mappings. Laboratory and diagnosis rows that do not match a selected concept can still be retained under the unknown concept. Disorder-specific cohorts therefore require explicit analytical filtering and validation. The SQL scripts and their QA outcomes have not been independently re-executed for this repository copy.

This is an academic data engineering project, not a clinically validated decision-support system.

## Future directions

Additional clinical variables, improved concept mapping, anomaly detection, BI dashboards and predictive modeling are potential extensions.

## Contributors

<table>
<tr>
<td align="center" width="50%">
<strong><a href="https://github.com/RaDoN135">Raz Dadon</a></strong><br>
Project collaborator
</td>
<td align="center" width="50%">
<strong><a href="https://github.com/Leemc7">Lee Menchel Cohen</a></strong><br>
Project collaborator
</td>
</tr>
</table>

This is a collaborative academic project. The original project repository is available at [Leemc7/Clinical-Data-Warehouse-BI](https://github.com/Leemc7/Clinical-Data-Warehouse-BI). The SQL files are preserved from the original project snapshot; the repository's README has been adapted for this portfolio.

## Rights

No explicit open-source license is included. Project materials remain subject to the rights of their respective contributors, and MIMIC-IV data are governed by their applicable access and reuse conditions.

<div align="center">

<sub>Clinical data engineering for better healthcare analytics.</sub>

</div>
