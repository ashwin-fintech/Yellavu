# Exercise 1

Q1.
Why did the client contact Yellavu?

Answer:
The client approached Yellavu because their current Daily MIS reporting process is manual, time-consuming, and difficult to scale. They are looking for a way to improve efficiency, reduce manual effort, and ensure that leadership receives accurate reports before the daily decision-making meeting.

Problem

↓

Why 1

↓ The analyst do things manually, combining 5 files

Why 2

↓ Every department has different formats

Why 3

↓ No standard templates

Why 4

↓ Every department has its own reporting process

Why 5

↓ Nobody owns the data


Which three steps consume the most time?
my ans: manual cleaning, file formating, validation and consolidation

actual: 

Steps                Why it takes time
Manual Cleaning :     Everyone has different column names, formats and missing values
Data Validation:      Analysts manually verify totals, duplicates, and missing records beforetrusting the reports.
Consolidation:         Data from five different systems must be merged into one consistent dataset

Which steps are repetitive?
my ans: cleaning, validation and consolidation

actual: 

| Activity         | Type              |
| ---------------- | ----------------- |
| Cleaning         | Rule-based        |
| Formatting       | Rule-based        |
| Merging          | Rule-based        |
| Validation       | Mostly rule-based |
| Email generation | Rule-based        |


Which steps depend on humans making decisions?
my ans: for reviewing the file

actual: 

Humans make decisions when they ask questions like:
Is this variance acceptable?
Why did revenue drop?
Should we delay sending the report?
Is this missing data a real issue or a system issue?

Which steps depend on data quality?
my ans: data validations

actual: Potential issues include:
Missing rows
Wrong date formats
Duplicate invoices
Blank customer IDs
Negative revenue values
Renamed columns