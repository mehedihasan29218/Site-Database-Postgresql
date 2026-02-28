# Site-Database-Postgresql
Overview
This project focuses on designing and creating a Site Database using PostgreSQL through pgAdmin 4.
The database is structured to store and manage tower/site-level information, supporting reporting, analytics, and integration with BI and automation solutions.

Business Purpose
•	Centralized storage of site-related data
•	Structured data model for analytics and reporting
•	Reliable backend for BI dashboards and automation workflows
•	Improved data consistency and integrity

Database Design Scope
•	Site master data
•	Location and region mapping
•	Status and operational attributes
•	Scalable structure for future extensions

Implementation Steps
1.	Database created using pgAdmin 4
2.	Tables designed with appropriate data types
3.	Primary and foreign keys applied
4.	Relationships defined for data integrity
5.	SQL queries used for data insertion and retrieval

Tools & Technologies
•	PostgreSQL
•	pgAdmin 4
•	SQL (DDL & DML)

Example Tables
•	site db
•	catagory
•	dictionary
•	site_status

Sample SQL Operations
•	CREATE TABLE statements
•	INSERT sample records
•	SELECT queries for reporting
•	JOIN queries across site-related tables

Repository Structure
site-database-postgresql/
│
├── README.md
├── schema/
│   └── site_db_schema.sql
│
├── queries/
│   ├── create_tables.sql
│   ├── insert_sample_data.sql
│   └── reporting_queries.sql
│
└── docs/
    └── database_design_explanation.md
