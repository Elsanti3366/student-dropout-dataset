# Student Dropout Synthetic Dataset

## Description
This dataset was synthetically generated to simulate student dropout in a university context. The objective is to analyze which students are more likely to drop out during their first academic year.

## Number of records
The dataset contains 500 records.

## Variables

### Demographic
- Age: Integer (17–30)
- Gender: Male/Female
- Origin: Urban/Rural

### Academic
- HighSchoolGrade: Float (2.0–5.0)
- AdmissionTest: Float (0–100)
- FirstSemesterGrade: Float (0.0–5.0)

### Financial
- SocioeconomicLevel: Integer (1–5)
- Scholarship: Yes/No
- Loan: Yes/No

### Target Variable
- Dropout: Yes/No

## Null values
Some null values were introduced randomly in different columns to simulate incomplete real-world data.

## Outliers
Outliers were introduced by generating extreme values in variables such as grades and admission test scores.

## Purpose
This dataset is intended for practicing classification models in machine learning, specifically to predict student dropout.
