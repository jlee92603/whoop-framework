# Wearable Data Representation Benchmark: *All of Us* Wide Format vs. OMOP CDM & Open mHealth Long Format

## Project Overview & Purpose
Large-scale biomedical research programs increasingly integrate consumer wearable telemetry with electronic health records (EHRs), yet there is no universal consensus on how longitudinal wearable data should be structured in research repositories. For example, the NIH *All of Us* Research Program organizes wearable data into wide, participant-day summary tables modeled after Fitbit API exports. While immediately convenient for biostatistical modeling, vendor-specific wide schemas introduce structural `NULL` sparsity, require costly `ALTER TABLE` schema migrations when onboarding new sensor streams, and lack standardized clinical vocabularies needed to harmonize across device brands or join directly with EHR clinical tables.

The purpose of this project is to design, implement, and empirically benchmark two competing wearable data representations using synthetic WHOOP telemetry:
1. **Candidate A — *All of Us* / Fitbit-Style Wide Tables:** Domain-specific rectangular participant-day tables keyed by `(person_id, date)`.
2. **Candidate B — Standardized Long Format (OMOP CDM v5.4 + Open mHealth / IEEE P1752.1):** An Entity-Attribute-Value (EAV) relational measurement table paired with self-describing, clinically contextualized JSON payloads.

By running both architectures on identical underlying longitudinal cohort data, this repository quantifies the trade-offs between **analytical query readiness** and **multi-device repository scalability** across storage footprint (CSV vs. Snappy Parquet), structural null density, query latency, and schema extensibility.

---

## Repository Structure

```text
├── data/
│   ├── raw_whoop/                              # Synthetic raw WHOOP JSON exports (<user_id>/)
│   │   └── <user_id>/
│   │       ├── profile.json
│   │       ├── body_measurement.json
│   │       ├── cycles.json
│   │       ├── recovery.json
│   │       ├── sleep.json
│   │       └── workouts.json
│   └── processed_whoop/                        # Generated Wide, Long, and Benchmark outputs
│       ├── 1_demographics_body.csv             # Static baseline anthropometrics (height, weight, BMI)
│       ├── 2_activity_summary.csv              # Daily strain, kcal, HR, and workout intensity zones
│       ├── 3_sleep_summary.csv                 # Primary nocturnal sleep stages + daytime nap rollups
│       ├── 4_recovery_hr_summary.csv           # Recovery score, RHR, HRV (RMSSD), SpO2, skin temp
│       ├── 5_cohort_daily_wide.csv             # Master All of Us-style wide panel (person_id, date)
│       ├── 6_omop_measurement_long.csv         # OMOP CDM v5.4 MEASUREMENT long table
│       ├── 7_open_mhealth_observations.ndjson  # IEEE P1752.1 / Open mHealth JSON payloads
│       └── benchmark_results/
│           ├── benchmark_comparison_table.csv
│           └── fig3_wide_vs_long_benchmark.png
├── scripts/
│   ├── 01_data_generation.ipynb                # Generates synthetic multi-user WHOOP JSON cohorts
│   ├── 02_aou_widetable.ipynb                  # Builds All of Us-style modular & master wide CSVs
│   ├── 03_omop_longtable.ipynb                 # Maps metrics to OMOP CDM v5.4 & Open mHealth NDJSON
│   └── 04_data_structure_comparison.ipynb      # Runs storage, sparsity, latency & extensibility benchmarks
└── README.md
```
---

## Pipeline Workflow

### 1. Synthetic Cohort Generation (`scripts/01_data_generation.ipynb`)

Generates multi-participant longitudinal WHOOP telemetry stored in participant-partitioned directories (`data/raw_whoop/<user_id>/`), simulating realistic physiological rhythms, sleep stage distributions, workout heart-rate zones, and occasional sensor dropouts across six nested JSON endpoints (`profile`, `body_measurement`, `cycles`, `recovery`, `sleep`, and `workouts`).

### 2. *All of Us*-Style Wide Table Pipeline (`scripts/02_aou_widetable.ipynb`)

Crawls user directories, reconciles folder and `user_id` identifiers into a canonical `person_id`, separates static baseline attributes (`height_m`, `weight_kg`, derived `bmi`, `baseline_max_hr`), and harmonizes daily streams into rectangular tables (`1_demographics_body.csv` through `5_cohort_daily_wide.csv`):

* **Temporal Alignment:** Physiological cycles and workouts are anchored to their cycle `start` date; sleep episodes are anchored to their wake (`end`) date, isolating primary nocturnal sleep (`nap == False`) from rolled-up daytime naps (`nap_count`, `nap_minutes_asleep`).
* **Unit & Intensity Harmonization:** Energy is converted from kilojoules to kilocalories ($\text{kcal} = \text{kJ} \times 0.239006$), durations from milliseconds to minutes, and WHOOP heart-rate zones (`zone_1`–`zone_5`) are aggregated into Fitbit-equivalent intensity tiers (`lightly_active_min`, `fairly_active_min`, `very_active_min`).

### 3. Standardized Long Table & Open mHealth Pipeline (`scripts/03_omop_longtable.ipynb`)

Melts the harmonized daily metrics into an Entity-Attribute-Value (EAV) long format governed by a centralized semantic dictionary (`OMOP_MHEALTH_REGISTRY`):

* **OMOP CDM v5.4 (`6_omop_measurement_long.csv`):**
* `measurement_concept_id`: Maps clinical vitals and sleep durations to standard LOINC and SNOMED CT concepts verified in OHDSI Athena (e.g., `3027018` for LOINC `8867-4` *Heart rate*, `3043849` for HRV RMSSD, `40762499` for $\text{SpO}_2$). Proprietary scores without clinical equivalents (`daily_strain`, `recovery_score`) are assigned `measurement_concept_id = 0` while preserving `measurement_source_value`.
* `unit_concept_id` & `unit_source_value`: Enforces Unified Code for Units of Measure (UCUM) standard concepts (`8541` `/min`, `8555` `ms`, `8554` `%`, `8653` `Cel`, `8550` `min`, `9123` `kcal`).
* `measurement_type_concept_id`: Tags every row with `32879` (*Patient-generated health data*) to distinguish wearable telemetry from inpatient clinical measurements.


* **Open mHealth / IEEE P1752.1 (`7_open_mhealth_observations.ndjson`):**
* Separates transport metadata (`header`, including `schema_id`, deterministic UUIDv5 identifiers, and `"sensed"` provenance) from clinically contextualized sensor payloads (`body`).
* Uses `omh_context` modifiers to prevent semantic conflation when distinct metrics share the same OMOP concept ID—attaching `"temporal_relationship_to_physical_activity": "at rest"` to `resting_heart_rate` versus `"descriptive_statistic": "mean"` to `daily_avg_hr`—and validates records against official `openmhealth/schemas` JSON Schema Draft-7 definitions.



### 4. Comparative Benchmark (`scripts/04_data_structure_comparison.ipynb`)

Filters the wide table to the exact 13 mapped metrics present in the OMOP long table (139 participant-days vs. 1,677 atomic rows) and evaluates both representations across 20 timed iterations:

| Evaluation Metric | Wide (*All of Us* Style) | Long (OMOP CDM v5.4) | Ratio (Long / Wide) |
| --- | --- | --- | --- |
| **Row Count** | 139 | 1,677 | 12.06x |
| **Column Count** | 15 | 11 | 0.73x |
| **In-Memory Footprint (KB)** | 24.4 | 544.8 | 22.31x |
| **Uncompressed CSV Size (KB)** | 17.9 | 161.4 | 9.01x |
| **Snappy Parquet Size (KB)** | 21.0 | 27.8 | 1.33x |
| **Structural Null Density (%)** | 6.24% | 0.00% | N/A (0% nulls in Long) |
| **Task A: Single-Metric Mean Query (ms)** | 0.417 ± 0.888 | 1.126 ± 1.224 | 2.70x |
| **Task B: Multi-Feature ML Matrix Build (ms)** | 3.538 ± 12.485 | 9.991 ± 1.637 | 2.82x |
| **Task C: New Sensor Onboarding Latency (ms)** | 1.954 | 1.450 | 0.74x |

---

## Key Conclusions

* **Analytical Readiness vs. Storage Efficiency:** For single-device statistical modeling, the *All of Us*-style wide format runs **2.70x–2.82x faster** on longitudinal queries and ML feature matrix construction by avoiding `.pivot_table()` transformations. However, serializing the OMOP long table in columnar **Snappy Parquet** compresses repetitive concept IDs by 83%, reducing the disk storage penalty from **9.01x (CSV) down to 1.33x (Parquet)**.
* **Zero Sparsity & Frictionless Extensibility:** Even in a clean single-device cohort, the wide table exhibits **6.24% structural null density**, whereas the long format maintains **0.00% structural nulls** and onboards new sensor modalities (Task C) **1.35x faster** via simple row appends without `ALTER TABLE` schema migrations.
* **Recommended Architecture:** Store canonical multi-device wearable repositories in **OMOP CDM / Open mHealth Long format (Parquet)** to eliminate null sparsity, enable cross-vendor onboarding, and preserve EHR joinability, while materializing ephemeral wide tables in memory for downstream biostatistical analysis.

---

## Setup & Execution

1. Install dependencies:
```bash
pip install pandas numpy matplotlib pyarrow jsonschema jupyter
```


2. Run the notebooks sequentially inside `scripts/`:
* `01_data_generation.ipynb`
* `02_aou_widetable.ipynb`
* `03_omop_longtable.ipynb`
* `04_data_structure_comparison.ipynb`
