# Test Record & Project Reflection

## Test Cases (Task 33)

| Test ID | Scenario | Sample Inputs | Observed Output |
| :--- | :--- | :--- | :--- |
| **TC-01** | Normal passing student & eligible attendance | ID: `S101`, Name: `  aarav sharma `, Course: `Data Science`, Marks: `90, 85, 95`, Attendance: `88` | Name formatted as `Aarav Sharma`, Total `270.00 / 300`, Percentage `90.00%`, Grade `A`, Status `Pass`, Attendance `88.0% (Eligible for final assessment)` |
| **TC-02** | Fails one subject (< 40) | ID: `S102`, Name: `Priya Nair`, Marks: `75, 35, 80`, Attendance: `82` | Total `190.00 / 300`, Percentage `63.33%`, Grade `D`, Status `Fail (Below 40 in: SQL)` |
| **TC-03** | Zero marks edge case | ID: `S103`, Name: `Rohan Verma`, Marks: `0, 0, 0`, Attendance: `75` | Total `0.00 / 300`, Percentage `0.00%`, Grade `Needs Improvement`, Status `Fail (Below 40 in: Python, SQL, Statistics)` |
| **TC-04** | Invalid text & out-of-range marks | Marks: `"abc"`, `-10`, `120`, then `78` | Displays invalid input/range messages and re-prompts until `78` is entered |
| **TC-05** | Attendance below 75% | ID: `S104`, Name: `Ananya Das`, Marks: `80, 82, 78`, Attendance: `65` | Status `Pass`, Attendance `65.0% (Not eligible — below 75%)` |
| **TC-06** | Search by ID & append report to file | Search `S102`, then choose Save report to file twice | Displays `S102` report and appends records to `student_reports.txt` without overwriting prior entries |

## Project Reflection (Task 34)
- **Functions:** Input cleaning (`clean_name`), validation (`is_valid_percentage`, `prompt_float_0_to_100`), ID search (`find_student_by_id`), menu actions, and file saving are separated into focused functions so logic is clean and reusable.
- **Classes & Objects:** The `Student` class groups student attributes (`student_id`, `name`, `course`, `marks`) with calculation, grading, pass/fail, mark-update, and formatting methods, letting multiple student records be stored as objects in a list.
- **Inheritance:** `PerformanceStudent` inherits from `Student` via `super().__init__(...)` and adds `attendance`, `is_eligible()`, and an updated `format_report()` method to check final assessment eligibility.
- **Input Validation:** Checking data types, `0–100` ranges, non-empty inputs, and duplicate IDs prevents runtime crashes and keeps grades, summaries, and saved reports accurate.
