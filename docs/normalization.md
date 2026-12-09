FuelGuard – Database Normalization

Project: FuelGuard – Fuel Sales, Deliveries and Stock Monitoring System
Student: SHYAKA Billy
Student ID: 26018
Database: Oracle 21c
Version: 1.0

1. Introduction

Database normalization is the process of organizing data into related tables to reduce unnecessary duplication, maintain data integrity and improve database efficiency.

FuelGuard uses database normalization up to Third Normal Form (3NF).

The normalization process is based on the historical fuel dataset and the additional operational requirements of the FuelGuard system.

2. Unnormalized Form (UNF)

Initially, the fuel dataset contains information about:

* Observation dates
* Weekdays
* Fuel types
* Geographical regions
* Average fuel sales
* Average fuel deliveries
* Average stock levels

When these details are maintained in one large table, descriptive information such as region names and fuel categories is repeated across multiple records.

This can lead to unnecessary duplication and make data maintenance difficult.

3. First Normal Form (1NF)

A table is in First Normal Form when:

* Each column contains atomic values.
* Each record can be uniquely identified.
* There are no repeating groups or multiple values in a single field.

In FuelGuard, each fuel observation represents one record for a particular observation date, region and fuel category.

The observation identifier (OBSERVATION_ID) uniquely identifies each record.

Therefore, the FUEL_OBSERVATION table is designed to satisfy 1NF.

4. Second Normal Form (2NF)

A table is in Second Normal Form when:

* It already satisfies 1NF.
* Every non-key attribute depends on the whole candidate key.

FuelGuard separates independent descriptive information into separate tables.

Examples include:

* REGION stores geographical information.
* FUEL_TYPE stores fuel category information.
* DATA_SOURCE stores dataset information.
* FUEL_STATION stores station information.

FUEL_OBSERVATION references these entities through foreign keys.

This reduces the repetition of descriptive information and supports independent management of the different entities.

5. Third Normal Form (3NF)

A table is in Third Normal Form when:

* It satisfies 2NF.
* Non-key attributes do not depend transitively on the primary key.

FuelGuard separates information according to its business purpose.

Examples:

* Supplier details are stored in SUPPLIER rather than repeated in every stock movement.
* Station details are stored in FUEL_STATION rather than repeated in every tank record.
* Fuel category descriptions are stored in FUEL_TYPE.
* Region details are stored in REGION.

The related tables use primary keys and foreign keys to maintain relationships.

This design reduces update, insertion and deletion anomalies.

6. Normalized Database Structure

The resulting database contains nine main tables:

1. REGION
2. FUEL_TYPE
3. DATA_SOURCE
4. FUEL_OBSERVATION
5. FUEL_STATION
6. TANK
7. SUPPLIER
8. STOCK_MOVEMENT
9. LOW_STOCK_ALERT

Each table represents a specific entity or business activity.

7. Benefits of Normalization

The normalization process provides several benefits:

1. Reduces unnecessary data duplication.
2. Improves data consistency.
3. Supports referential integrity.
4. Makes database maintenance easier.
5. Reduces insertion, update and deletion anomalies.
6. Supports efficient reporting and analysis.

8. Conclusion

FuelGuard uses a relational database design based on normalization principles up to Third Normal Form.

The design separates historical fuel observations from operational station and tank management.

This provides a structured foundation for fuel monitoring, stock management, reporting and low-stock prediction.
