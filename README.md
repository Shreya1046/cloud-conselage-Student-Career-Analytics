# Student Career Analytics Project

## Data Cleaning Steps

### 1. Load Dataset
- using pandas library i analyse the given data

### 2. Missing Values Check
- find out misssing values in each column :
    - college name → 15 missing values
    - How did you come to know about this event? → 2216 missing values
    - Specify in "Others" (how did you come to know about this event) → 4805 missing values

### 3. Handle Missing Values
- drop column Specify in "Others" coz not so imp.
- fill out unknown for rest

### 4. Duplicate Check
- checking duplicates

### 5. Column Cleaning
- cleaning column name

### 6. Datatype Fixing
- checking and fixing datatype
- family income object to float

### 7. Text Data Inspection
- Inspect unique city/event values

### 8. Save Cleaned Dataset
- save cleaned dataset

---

# EDA
- by mistakely family income became 0 NaN while changing datatype in previous steps so fixing it by droping entire column fixing n then saving