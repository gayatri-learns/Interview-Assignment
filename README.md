# Interview-Assignment
# AUTOCHECK 360 project

## Objective
Validate simulation output logs and identify **invalid or suspicious runs** using rule-based checks and simple machine learning.


## Approach
- Cleaned and preprocessed simulation log data
- Applied **hard fail** and **soft warning** rules from `validation_rules.md`
- Used **Isolation Forest** for anomaly detection to flag unusual runs
- ML results are used only for suspicion, not to override hard fail rules


## Output
Each simulation run is labeled as:
- `Hard Fail`
- `Soft Warning`
- `Valid`
- `Suspicious (ML)`


## Tools Used
Python, Pandas, NumPy, Scikit-learn, Jupyter Notebook
