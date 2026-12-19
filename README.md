# Patient Admissions Data Cleaning

Data cleaning project on a hospital patient admissions dataset.

- **Source:** Workora-Data Analytics healthcare/​pharmacy
- **Tools:** Microsoft Excel 

## Dataset overview

The raw file holds 1,220 admission records across 23 columns from three hospital sites (Pune, Nagpur, Nashik), with admissions from January 2025 to June 2026. Columns cover demographics, diagnosis (ICD-10), primary medication and dosage, vitals, length of stay, outcome, discharge disposition, and 30-day readmission.

## Problems found and how I fixed them

| Area | Problem in the raw data | Fix | Count |
|---|---|---|---|
| Duplicates | Repeated PatientIDs: 14 exact copies and 6 near-copies that differ in one vital sign | Removed; for near-copies I kept the later record | 20 rows |
| Date of birth | Three formats mixed: `YYYY-MM-DD` (789), `DD/MM/YYYY` (282), `5 Jun 1971` (122); 7 missing | Standardized to `YYYY-MM-DD` | 404 reformatted |
| DOB validation | Missing or impossible dates of birth | Added `DateOfBirthValidation`: 1,192 Valid, 7 Check Dates (missing), 1 Invalid (DOB in 2031) | 8 flagged |
| Sex | Case and spacing variants, `M`/`F` abbreviations, `Unknown` | Standardized to Male / Female; `Unknown` left blank | 32 entries |
| Diagnosis | Abbreviations and case variants (`T2DM`, `CHF`, `HTN`, `CVA`, `copd`) | Mapped to the 8 standard diagnosis names | 24 entries |
| FollowUpBooked | `yes`, `YES`, `Y` alongside `Yes` | Standardized to Yes / No | 7 entries |
| Dosage | No space between number and unit (`40mg`); some doses in grams | Reformatted to `40 mg`; grams converted to mg (1 g → 1000 mg) | 291 reformatted, 53 converted |
| Blood pressure | Text field, 300 values carry an `mmHg` suffix; 3 impossible readings (`12/63`, `111/6`, `940/63`) | Added numeric `Systolic` and `Diastolic` columns; impossible readings set blank | 3 blanked |
| Height | Recorded in metres (e.g. `1.74`) | Converted to cm | 10 |
| HbA1c | Recorded in mmol/mol (`67`, `68`) | Converted to % (8.3, 8.4) | 2 |
| Age | Impossible values (`999`, `0`, `-4`, `212`) | Replaced with plausible values | 4 |
| Length of stay | Negative values and values that do not match the dates; 2 records had admission and discharge dates swapped | Swapped the dates back and recalculated; length of stay now matches discharge minus admission on all rows | 8 |
| Vitals | Impossible heart rate (`0`, `8`, `720`) and weight (`0`, `650`) | Set blank | 3 heart rate, 2 weight |

## Result

| | Rows | Columns | Unique PatientIDs |
|---|---|---|---|
| Raw | 1,220 | 23 | 1,200 |
| Cleaned | 1,200 | 26 | 1,200 |

Columns added: `DateOfBirthValidation`, `Systolic`, `Diastolic`.

## Notes on missing data

`HbA1c` is blank for 1,014 of 1,200 rows. This is expected: it is recorded almost only for Type 2 Diabetes patients (185 of 203 diabetes records have a value). I did not impute any values.

## Known limitations

I checked the cleaned file against the raw file and found issues I have not fixed yet:

- **Text standardization is incomplete.** 19 `Sex` entries, 6 `Diagnosis` entries and 4 `FollowUpBooked` entries still differ in case or have stray spaces. 34 `Dosage` entries still use uppercase units (`40 MG`).
- **Day/month ambiguity in dates of birth.** Of the 282 `DD/MM/YYYY` dates, 104 have both parts at 12 or below, and all 104 were read as `MM/DD`. The recorded `Age` matches the `DD/MM` reading for 102 of them and the `MM/DD` reading for 74, so roughly 28 dates of birth likely have day and month swapped.
- **One `Sex` value lost.** `WKP-10118` was `M` in the raw file and is blank in the cleaned file.
- **One malformed date.** `WKP-10191` had the DOB `1988-13-04` in the raw file, which became `1989-01-04`.
- **Replacement ages are not derived from the dates.** 3 of the 4 replaced ages are off by one year against the date of birth and admission date.

## What the cleaned data allows

- Length of stay by diagnosis and hospital site
- 30-day readmission rates by diagnosis, site and discharge disposition
- Treatment outcome by medication and comorbidity count
- Vitals (systolic, diastolic, heart rate, HbA1c) by diagnosis

## Files

- `data/raw/Patients_admissions_raw.csv`: original data with all problems intact
- `data/cleaned/Patients_admissions_Cleaned_Data.xlsx`: cleaned data
