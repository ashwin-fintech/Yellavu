Who are ALL the users?
1. analyst
2. Manager
3. Regional Heads
4. sales head
5. CFO
6. COO
7. CEO

Where should data live?
database, cloud storeage


Input

What enters the system?

Our project:

SAP Export
CRM Export
Excel Files
Bank Statement
Budget File

Processing

What happens inside?

Examples:

Cleaning
Validation
Consolidation
KPI Calculation
AI Commentary

Output

What leaves the system?

Examples:

MIS Report
Dashboard
CEO Summary
Email
Power BI Dataset

Storage

Where do we keep data?

Examples:

Database
Excel
CSV
Cloud Storage

10 Functional Requirements

Write at least 10.
1. import SAP report
2. import CRM report
3. import bank statement
4. import sales data
5. import budget file
6. merging files
7. fomatting each file
8. check each files induvidually
9. consolidate each file
10. many iitration
11. sending email

The system shall import SAP data.
The system shall import CRM data.
The system shall import bank statements.
The system shall import regional sales files.
The system shall import the budget file.
The system shall generate a consolidated MIS report.
The system shall calculate KPIs.
The system shall generate management insights.
The system shall send the final report by email.
The system shall maintain historical reports.

10 Non-Functional Requirements

Write at least 10.
1. checking files
2. validating numbers
3. manager validation
4. CFO validation
5. CEO check
6. sending file on time
7. time consuming
8. multiple  checks for file consolidation
9. continous review of files

The report must be generated before 8:30 AM.
The system should complete processing within 15 minutes.
The system should be available on every business day.
The system should validate missing files automatically.
The system should log all processing activities.
Only authorized users should access reports.
The system should support future data sources.
The system should recover gracefully from file errors.
The system should maintain an audit trail.
The system should produce consistent output regardless of input order.


Modules

1. Files Module - Collecting files from all the sources
2. data validation module -  to do basic check if the data is vaild
3. data cleaning module - Cleaning the data
4. Formatting module - making the file in one format
5. Consolidate module-  brining all files to one file
6. Review Module - manager, CFO check
7. Correction module- if any corrections its updated here
8. Email module- making sure email is marked to CEO, COO, regional heads, sales head. 
9. Final Submission module- to send email by 8.30AM

Finance Reporting Platform

│

├── Authentication

├── User Management

├── File Ingestion

├── Scheduler

├── Validation Engine

├── Standardization Engine

├── Cleaning Engine

├── Consolidation Engine

├── KPI Engine

├── AI Insight Engine

├── Approval Workflow

├── Notification Service

├── Audit & Logging

├── Configuration

└── Dashboard
