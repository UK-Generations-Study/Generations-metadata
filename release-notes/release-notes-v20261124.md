# Data release `v20261124`

- **Release date:** 2026-11-24
- **Dictionary version:** Git tag `v20261124` of this repository

## Tables in this release

| Table | Source folder | Schema version | Data version | Rows |
|---|---|---|---|---|
| Administrative event years and Study ID codes (pseudonymised) | `administration/` | 1.2.0 | v20261124 | 113,766 |
| Shifted follow-up dates (v8) for cancer incidence in whole cohort | `administration/` | 1.2.0 | v20261124 | 113,766 |
| Cancer summary (pseudonymised) | `linkage/` | 1.2.0 | v20261124 | 40,004 |
| R0 Questionnaire table (pseudonymised) | `questionnaires/R0/` | 1.2.0 | v20261124 | 113,766 |
| R1 Questionnaire table (pseudonymised) | `questionnaires/R1/` | 1.2.0 | v20261124 | 112,114 |
| R2 Questionnaire table (pseudonymised) | `questionnaires/R2/` | 1.2.0 | v20261124 | 109,088 |

## Changes since the previous release

This is the first data release described in this repository. All tables and variables are new.

## New tables

- **Administrative event years and Study ID codes (pseudonymised)**: one row per participant, identified by `TCode`.
  Administrative events (16 variables) and pseudonymised ID codes (12 variables) side by side, joined on `TCode`.
  27 variables in total.

- **Shifted follow-up dates (v8) for cancer incidence in whole cohort**: one row per participant, identified by
  `TCode`. Shifted follow-up dates derived from flagging datasets. In England, the follow-up window covers cancers
  notified by whole-cohort flagging, so it does not rely on questionnaire return for linked participants. In Scotland,
  Wales and Northern Ireland, the end of follow-up uses questionnaire and partial flagging dates. 4 variables.

- **Cancer summary (pseudonymised)**: one row per tumour diagnosis episode, identified by `TUMOUR_KEY`; a participant
  (`TCode`) can have several rows. The study identifier is replaced by `TCode`, the tumour identifier is left out and
  the diagnosis date is shifted. 46 variables.

- **R0 Questionnaire table (pseudonymised)**: baseline questionnaire, one row per participant, identified by `TCode`.
  705 variables in 19 sections: general information; contraceptive and HRT; menstrual and menopause; fertility and
  pregnancies; birth details; physical development; physical activity; alcohol, smoking and diet; other lifestyle
  factors; jobs; breast disease; breast cancer; other breast surgery; mammograms; X-rays; cancer in the family;
  medical history (illnesses; cancers and benign tumours; drugs and supplements). Repeated answers, such as each
  pregnancy or each period of HRT use, are held as 57 lists inside the participant's row.

- **R1 Questionnaire table (pseudonymised)**: first follow-up questionnaire, one row per participant, identified
  by `TCode`. Includes three sections: general information, illnesses and relatives. Repeated responses are stored
  as nested arrays within each participant's row.

- **R2 Questionnaire table (pseudonymised)**: second follow-up questionnaire, one row per participant, identified
  by `TCode`. Includes alcohol consumption, smoking history and dietary habits. Repeated responses, where applicable,
  are stored as nested arrays within each participant's row.

## New variables

All variables are new in this release.

## Renamed or removed variables (may break existing code)

None. This is the first release.

### Changed codes or missing values

None compared with a previous release. Missing and special values use these codes in this release:

| Code | Meaning | Used in |
|---|---|---|
| `-999` | Missing or not recorded (number) | All tables |
| `"MISSING"` | Missing or not recorded (text) | Cancer summary, R0 |
| `9999-12-31T00:00:00Z` | Missing or not recorded (date) | Administrative events, follow-up dates |
| `-888` | Don't know | R0 |
| `-777` | Don't remember | R0 |
| `-666` | Not applicable | R0 |
| `-555` | Prefer not to answer | R0 |
| `-444` | Not sure | R0 |
| `-333` | None of these | R0 |


### Wording or documentation fixes

None. This is the first release.

