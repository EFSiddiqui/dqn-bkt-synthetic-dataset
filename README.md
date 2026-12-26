# DQN-BKT Synthetic Dataset

A synthetic dataset of 45 learners in an adaptive learning setting, combining Bayesian Knowledge Tracing (BKT) mastery estimates with Deep Q-Network (DQN) values. It includes learner profiles, practice responses, mastery trajectories and phase transitions.

## Contents

| Table | Rows | Columns | Description |
|---|---:|---:|---|
| [`Learner_Profiles`](data/csv/Learner_Profiles.csv) | 45 | 13 | One row per learner: group, background, test scores and starting mastery. |
| [`Practice_Responses`](data/csv/Practice_Responses.csv) | 9,900 | 9 | One row per practice response: 45 learners × 220 responses. |
| [`Mastery_Trajectories`](data/csv/Mastery_Trajectories.csv) | 2,250 | 7 | One row per learner per timepoint: 45 learners × 50 timepoints. |
| [`Phase_Transitions`](data/csv/Phase_Transitions.csv) | 450 | 6 | One row per learner per session: 45 learners × 10 sessions. |
| [`Data_Dictionary`](data/csv/Data_Dictionary.csv) | 7 | 2 | Short variable list from the original workbook. |

There are no missing values in any table.

## Files

- `data/DQN_BKT_Synthetic_Dataset.xlsx`: original Excel workbook with all sheets
- `data/csv/`: the same sheets as CSV files, one per sheet

## Quick start

Run from the repository folder (`pip install pandas`):

```python
import pandas as pd

profiles = pd.read_csv('data/csv/Learner_Profiles.csv')
responses = pd.read_csv('data/csv/Practice_Responses.csv', parse_dates=['Timestamp'])

df = responses.merge(profiles, on='Learner_ID')
print(df.groupby('Group')['Correct'].mean())
```

## Read before use

- All data are synthetic. No real learners are represented.
- The source file does not define the phase codes RP, GP, IT and SR.
- `Practice_Responses` covers sessions 1–8, while `Phase_Transitions` covers sessions 1–10. Check this before joining on `Session`.
- In `Phase_Transitions`, `Recommended` and `Executed` differ in 5 rows and `Override` is 1 in 6 rows.
- All simulated practice timestamps fall on one day, 2026-01-05, and every learner has the same timestamps.

## Data dictionary

### Learner_Profiles

| Column | Type | Values | Description |
|---|---|---|---|
| `Learner_ID` | text | 45 distinct values | Unique synthetic learner ID |
| `Group` | text | Control, Experimental | Experimental or Control |
| `L1` | text | Arabic, Chinese, Pashto | First language |
| `Age` | integer | 18 to 24 | Age in years |
| `Gender` | text | F, M | F or M |
| `Pretest` | decimal | 10.67 to 25.33 | Score before practice (maximum score not stated in the source) |
| `Posttest` | decimal | 19.93 to 36.08 | Score after practice |
| `Low_Prof` | boolean | True, False | Low-proficiency flag; in the data, True for every pretest score of 18.93 or below |
| `KC1_init … KC5_init` | decimal | 0.121 to 0.783 | Initial mastery of each knowledge component |

### Practice_Responses

| Column | Type | Values | Description |
|---|---|---|---|
| `Learner_ID` | text | 45 distinct values | Links to Learner_Profiles |
| `Timestamp` | datetime | 2026-01-05 09:00:00 to 2026-01-05 19:57:00 | Simulated time of the response |
| `Session` | integer | 1 to 8 | Session number |
| `KC` | text | KC1, KC2, KC3, KC4, KC5 | Knowledge component practised |
| `Phase` | text | GP, IT, RP, SR | Learning phase code (RP, GP, IT, SR) |
| `Correct` | integer | 0 to 1 | Binary response: 1 correct, 0 incorrect |
| `Mastery` | decimal | 0.05 to 0.99 | Knowledge component mastery at this response |
| `Q_Value` | decimal | -0.397 to 1.88 | Estimated DQN Q value |
| `Latency_ms` | integer | 20 to 95 | Decision latency in milliseconds |

### Mastery_Trajectories

| Column | Type | Values | Description |
|---|---|---|---|
| `Learner_ID` | text | 45 distinct values | Links to Learner_Profiles |
| `Timepoint` | integer | 1 to 50 | Timepoint number |
| `KC1 … KC5` | decimal | 0.123 to 0.99 | Mastery of each knowledge component |

### Phase_Transitions

| Column | Type | Values | Description |
|---|---|---|---|
| `Learner_ID` | text | 45 distinct values | Links to Learner_Profiles |
| `Session` | integer | 1 to 10 | Session number |
| `Recommended` | text | GP, IT, RP, SR | Phase recommended |
| `Executed` | text | GP, IT, RP, SR | Phase carried out |
| `Override` | integer | 0 to 1 | Teacher override flag: 1 yes, 0 no |
| `Duration_min` | decimal | 0.9 to 15 | Duration in minutes |

### Data_Dictionary

| Column | Type | Values | Description |
|---|---|---|---|
| `Variable` | text | 7 distinct values | Variable name |
| `Description` | text | 7 distinct values | Meaning |

## Citation

YOUR-FIRST-NAME YOUR-LAST-NAME (2026). *DQN-BKT Synthetic Dataset* (Version 1.0.0) [Data set]. GitHub. https://github.com/YOUR-USERNAME/dqn-bkt-synthetic-dataset

## License

Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
