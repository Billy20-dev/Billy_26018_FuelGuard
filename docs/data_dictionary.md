FuelGuard – Database Data Dictionary

Project: FuelGuard – Fuel Sales, Deliveries and Stock Monitoring System
Student: SHYAKA Billy
Student ID: 26018
Database: Oracle 21c
Schema: BILLY_ADMIN
Version: 1.0

1. Introduction

This data dictionary describes the structure of the FuelGuard database. It identifies the nine main database tables, their columns, data types, primary keys, foreign keys and constraints.

The database is designed to manage fuel observations, filling stations, fuel tanks, suppliers, stock movements and low-stock alerts.

2. REGION

Purpose: Stores geographical regions where fuel observations and filling stations are recorded.

Column	Data Type	Constraint	Description
REGION_ID	NUMBER	Primary Key	Unique region identifier
REGION_NAME	VARCHAR2(100)	UNIQUE, NOT NULL	Name of the region
REGION_CODE	VARCHAR2(20)	UNIQUE	Region identification code

3. FUEL_TYPE

Purpose: Stores the different fuel categories used in the system.

Column	Data Type	Constraint	Description
FUEL_TYPE_ID	NUMBER	Primary Key	Unique fuel type identifier
FUEL_NAME	VARCHAR2(50)	UNIQUE, NOT NULL	Fuel category name
IS_AGGREGATE	CHAR(1)	CHECK, NOT NULL	Identifies aggregate categories

Allowed values for IS_AGGREGATE: Y or N.

4. DATA_SOURCE

Purpose: Stores information about the external dataset used by FuelGuard.

Column	Data Type	Constraint	Description
SOURCE_ID	NUMBER	Primary Key	Unique source identifier
SOURCE_NAME	VARCHAR2(150)	NOT NULL	Name of the data provider
DATASET_TITLE	VARCHAR2(250)	NOT NULL	Dataset title
PUBLICATION_DATE	DATE		Dataset publication date
DATA_START_DATE	DATE		Beginning of dataset period
DATA_END_DATE	DATE		Ending of dataset period
LICENSE	VARCHAR2(150)		Dataset license information

5. FUEL_OBSERVATION

Purpose: Stores historical fuel sales, deliveries and stock-level observations imported from the Excel dataset.

Column	Data Type	Constraint	Description
OBSERVATION_ID	NUMBER	Primary Key	Unique observation identifier
OBSERVATION_DATE	DATE	NOT NULL	Date of observation
REGION_ID	NUMBER	Foreign Key	References REGION
FUEL_TYPE_ID	NUMBER	Foreign Key	References FUEL_TYPE
SOURCE_ID	NUMBER	Foreign Key	References DATA_SOURCE
AVG_SALES_LITRES	NUMBER(12,2)		Average fuel sales
AVG_DELIVERIES_LITRES	NUMBER(12,2)		Average fuel deliveries
AVG_STOCK_PERCENT	NUMBER(7,3)		Average stock level percentage

Additional constraint: The combination of OBSERVATION_DATE, REGION_ID and FUEL_TYPE_ID must be unique.

6. FUEL_STATION

Purpose: Stores information about individual fuel stations.

Column	Data Type	Constraint	Description
STATION_ID	NUMBER	Primary Key	Unique station identifier
STATION_CODE	VARCHAR2(30)	UNIQUE, NOT NULL	Station identification code
STATION_NAME	VARCHAR2(120)	NOT NULL	Name of the station
REGION_ID	NUMBER	Foreign Key	References REGION
ADDRESS	VARCHAR2(250)		Station physical address
STATUS	VARCHAR2(20)		Operational status

7. TANK

Purpose: Stores information about fuel storage tanks belonging to filling stations.

Column	Data Type	Constraint	Description
TANK_ID	NUMBER	Primary Key	Unique tank identifier
STATION_ID	NUMBER	Foreign Key	References FUEL_STATION
FUEL_TYPE_ID	NUMBER	Foreign Key	References FUEL_TYPE
CAPACITY_LITRES	NUMBER(12,2)	CHECK, NOT NULL	Maximum tank capacity
REORDER_LEVEL_LITRES	NUMBER(12,2)	CHECK, NOT NULL	Minimum stock threshold

Business rule: Tank capacity must be greater than zero, and the reorder level must be below tank capacity.

8. SUPPLIER

Purpose: Stores information about fuel suppliers.

Column	Data Type	Constraint	Description
SUPPLIER_ID	NUMBER	Primary Key	Unique supplier identifier
SUPPLIER_NAME	VARCHAR2(120)	NOT NULL	Supplier name
PHONE	VARCHAR2(25)		Supplier phone number
EMAIL	VARCHAR2(120)		Supplier email address
ADDRESS	VARCHAR2(250)		Supplier address

9. STOCK_MOVEMENT

Purpose: Records changes in fuel stock resulting from deliveries, sales and adjustments.

Column	Data Type	Constraint	Description
MOVEMENT_ID	NUMBER	Primary Key	Unique movement identifier
TANK_ID	NUMBER	Foreign Key	References TANK
SUPPLIER_ID	NUMBER	Nullable Foreign Key	References SUPPLIER
MOVEMENT_DATE	DATE	NOT NULL	Date of stock movement
MOVEMENT_TYPE	VARCHAR2(20)	CHECK, NOT NULL	Type of movement
QUANTITY_LITRES	NUMBER(12,2)	CHECK, NOT NULL	Quantity involved
REFERENCE_NO	VARCHAR2(50)		Movement reference number

Allowed movement types:

* DELIVERY
* SALE
* ADJUSTMENT

Supplier ID is optional because a sale does not necessarily involve a supplier.

10. LOW_STOCK_ALERT

Purpose: Stores notifications generated when fuel stock reaches or falls below the reorder threshold.

Column	Data Type	Constraint	Description
ALERT_ID	NUMBER	Primary Key	Unique alert identifier
TANK_ID	NUMBER	Foreign Key	References TANK
ALERT_DATE	DATE	NOT NULL	Date alert was generated
CURRENT_STOCK_LITRES	NUMBER(12,2)	CHECK, NOT NULL	Current available stock
THRESHOLD_LITRES	NUMBER(12,2)	CHECK, NOT NULL	Reorder threshold
SEVERITY	VARCHAR2(20)	CHECK	Alert severity
ALERT_STATUS	VARCHAR2(20)	CHECK	Alert processing status

11. Database Relationships

The FuelGuard database contains the following relationships:

1. REGION has a one-to-many relationship with FUEL_OBSERVATION.
2. FUEL_TYPE has a one-to-many relationship with FUEL_OBSERVATION.
3. DATA_SOURCE has a one-to-many relationship with FUEL_OBSERVATION.
4. REGION has a one-to-many relationship with FUEL_STATION.
5. FUEL_STATION has a one-to-many relationship with TANK.
6. FUEL_TYPE has a one-to-many relationship with TANK.
7. TANK has a one-to-many relationship with STOCK_MOVEMENT.
8. SUPPLIER has a one-to-many relationship with STOCK_MOVEMENT.
9. TANK has a one-to-many relationship with LOW_STOCK_ALERT.

12. Conclusion

The FuelGuard database structure provides an organized foundation for historical fuel data analysis and operational stock management. The relational design supports data integrity, reporting, stock monitoring and the development of low-stock prediction functionality.
