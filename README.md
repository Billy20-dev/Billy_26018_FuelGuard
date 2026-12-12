FuelGuard

Fuel Station Stock Reconciliation and Loss Detection System

Project Title: Fuel Station Stock Reconciliation and Loss Detection System
Project Name: FuelGuard
Student: SHYAKA Billy
Student ID: 26018

⸻

1. Project Overview

FuelGuard is an Oracle Database-based system designed to manage fuel station inventory, monitor tank stock levels, generate low-stock alerts, and identify possible fuel losses through physical stock inspections and reconciliation.

The system uses SQL and PL/SQL procedures to record fuel deliveries and sales, calculate current stock balances, monitor inventory levels, and compare expected stock with physically inspected stock.

2. Problem Statement

Fuel stations need accurate inventory records to monitor fuel deliveries, sales, and remaining stock. Manual stock management can make it difficult to identify stock shortages, detect possible losses, and maintain accurate inventory records.

FuelGuard addresses this problem by providing a database system that records stock movements, monitors tank balances, generates alerts, and performs stock reconciliation.

3. Project Objectives

* Manage fuel stations, suppliers, fuel types, and storage tanks.
* Record fuel deliveries, sales, and stock adjustments.
* Calculate and monitor current tank stock balances.
* Generate alerts when fuel stock reaches or falls below reorder levels.
* Record physical tank inspections.
* Compare expected stock with physical stock.
* Identify possible fuel losses and excess stock.
* Provide reporting views for monitoring and decision-making.

4. Technologies Used

* Oracle Database
* Oracle SQL
* PL/SQL
* Oracle SQL Developer
* Microsoft Excel
* GitHub

5. Main System Features

Stock Movement Management

The system records fuel deliveries, sales, and adjustments using PL/SQL procedures.

Low Stock Monitoring

The system checks tank balances against reorder thresholds and generates low-stock or critical alerts.

Stock Inspection

Physical stock measurements can be recorded for individual tanks.

Stock Reconciliation

The system compares expected stock with physical stock and calculates the difference to identify possible losses or excess stock.

Reporting

Database views provide tank-level information, executive summaries, and reconciliation reports.

6. Database Structure

FuelGuard contains 12 tables, 4 reporting views, and 3 PL/SQL procedures.

Main Tables

* DATA_SOURCE
* FUEL_OBSERVATION
* FUEL_OBSERVATION_STG
* FUEL_STATION
* FUEL_TYPE
* LOW_STOCK_ALERT
* REGION
* STOCK_MOVEMENT
* SUPPLIER
* TANK
* STOCK_INSPECTION
* STOCK_RECONCILIATION

PL/SQL Procedures

* RECORD_STOCK_MOVEMENT
* CHECK_LOW_STOCK
* RECONCILE_FUEL_STOCK

Reporting Views

* VW_FUELGUARD_TANK_DASHBOARD
* VW_FUELGUARD_EXECUTIVE_SUMMARY
* VW_FUELGUARD_LOSS_SUMMARY
* VW_FUEL_RECONCILIATION

7. Data Source

The project uses historical fuel statistics published by the UK Department for Energy Security and Net Zero (DESNZ).

Dataset: Average road fuel sales, deliveries and stock levels
Publication date: 8 October 2026
Data period: 27 January 2020 – 27 September 2026
Records: 102,312 observations
License: UK Open Government Licence

The historical dataset is used as a benchmark for fuel data analysis. It is not a collection of actual fuel measurements from the example FuelGuard stations.

8. Testing and Results

The system was tested using operational sample records and simulated inspection scenarios.

Key results include:

* 10 fuel tanks configured.
* 25 stock movement records.
* 2 open low-stock alerts.
* 1 critical alert and 1 low alert.
* Successful rejection of a sale exceeding available stock.
* Successful recording of physical stock inspections.
* A simulated reconciliation identified a possible loss of 200 litres.
* A simulated inspection exceeding tank capacity was rejected during reconciliation.

Note: The 200-litre possible loss is a simulated test result, not a confirmed real-world fuel loss.

9. Repository Structure

Billy_26018_FuelGuard/
│
├── data/
│   └── raw/
│
├── docs/
│   ├── ERD
│   ├── Data Dictionary
│   └── Normalization
│
├── FuelGuard_Database_Schema.sql
├── FuelGuard_Procedures.sql
├── FuelGuard_Reporting_Views.sql
├── FuelGuard_Sample_Data_v2.sql
└── README.md

10. Installation and Execution

To recreate the database:

1. Create or connect to an Oracle database schema.
2. Execute FuelGuard_Database_Schema.sql to create the database tables and constraints.
3. Execute FuelGuard_Sample_Data_v2.sql to insert the operational sample records.
4. Execute FuelGuard_Procedures.sql to create the PL/SQL procedures.
5. Execute FuelGuard_Reporting_Views.sql to create the reporting views.
6. Query the reporting views to review stock levels, alerts, and reconciliation results.

The historical observation dataset is provided separately under data/raw/.

11. Conclusion

FuelGuard demonstrates how Oracle SQL and PL/SQL can be used to manage fuel inventory, monitor stock levels, generate alerts, and identify possible discrepancies between recorded and physical fuel stock.

The project provides a database foundation for improving fuel inventory monitoring and stock reconciliation.

## 12. Project Screenshots

The screenshots below demonstrate the implementation and testing of FuelGuard.

All screenshots are available in the [screenshots folder](screenshots/), including:

- Database setup and validation
- Stock movement operations
- Low-stock and critical alerts
- Physical stock inspections
- Fuel stock reconciliation
- Reporting views and executive summary

⸻

Developed by: SHYAKA Billy
Student ID: 26018
