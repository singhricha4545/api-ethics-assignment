#API Ethics Assignment

#Task 1 — Classification and Handling of PII Fields

| Field           | Type of PII    | Action       | Justification                              |
| --------------- | -------------- | ------------ | ------------------------------------------ |
| full_name       | Direct PII     | Drop         | Direct identifier, not needed for analysis |
| email           | Direct PII     | Drop         | Highly sensitive unique identifier         |
| date_of_birth   | Indirect PII   | Mask         | Convert to age or year only                |
| zip_code        | Indirect PII   | Mask         | Keep only first 3 digits                   |
| job_title       | Indirect PII   | Generalize   | Replace with broader category              |
| diagnosis_notes | Sensitive Data | Pseudonymize | Remove names and identifiers               |


#Task 2 — Ethical Issues & Fixes

#Violation 1: Hardcoded API Key

```python
import os
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")
```


#Violation 2: Excessive Data Collection

```python
import time
import requests
import os

API_URL = "https://healthstats-api.example.com/records"
API_KEY = os.getenv("API_KEY")

records = []
MAX_PAGES = 10

for page in range(1, MAX_PAGES + 1):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break

    data = response.json()
    records.extend(data["results"])
    
    time.sleep(1)

def anonymize_data(records):
    cleaned = []
    for r in records:
        cleaned.append({
            "age": 2026 - int(r["date_of_birth"][:4]),
            "zip_code": r["zip_code"][:3],
            "job_title": "Generalized Role",
            "diagnosis_notes": "REDACTED"
        })
    return cleaned

cleaned_records = anonymize_data(records)
```
