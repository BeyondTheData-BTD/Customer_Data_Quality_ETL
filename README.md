# Customer_Data_Quality_ETL
Customer Data Quality ETL Pipeline
An SSIS-based ETL project focused on data validation, transformation, error handling, and data quality management using SQL Server.

# Project Overview
Data quality is a critical part of any reliable data analytics and business intelligence solution. Inconsistent formats, missing values, invalid data types, and duplicate records can negatively affect reporting and decision-making.
# This project demonstrates how to build an ETL pipeline using SQL Server Integration Services (SSIS) to process raw customer data, identify data quality issues, separate valid and incomplete records, and redirect conversion errors into dedicated SQL Server tables.
The pipeline is designed to make data processing more reliable, transparent, and repeatable.
Project Objectives
The main objectives of this project were to:
Extract raw customer data from an Excel source.
Convert source columns into appropriate data types.
Detect invalid values and data conversion failures.
Identify records with missing or incomplete information.
Separate valid, incomplete, and erroneous records.
Load each category into its corresponding SQL Server table.
Prevent duplicate records when the package is executed multiple times.
Validate the final results using SQL queries.
Technologies & Tools

# Source Data
The pipeline uses a synthetic customer dataset containing 200 records.
The source data includes the following columns:

The dataset intentionally contains data quality issues to simulate real-world ETL challenges, including:
Invalid customer ID formats.
Values that cannot be converted into numeric data types.
Invalid date values and date formats.
Missing values in important customer attributes.
ETL Architecture & Workflow
The project follows a structured ETL process.
1. Data Extraction
An Excel Source component extracts raw customer records from the Customers_Raw worksheet.
The source data is passed into the SSIS Data Flow for transformation and validation.
2. Data Type Conversion
A Data Conversion component converts source columns into their intended data types:

This step ensures that the data is prepared for downstream processing and SQL Server storage.
3. Error Handling & Redirection
A key feature of this project is the implementation of error handling in the Data Conversion component.
Instead of allowing invalid values to interrupt the entire data flow, the error output is configured to Redirect Row.
Records that fail data type conversion are redirected to a separate error-handling path.
This makes it possible to preserve problematic records for further investigation while allowing the remaining records to continue through the pipeline.
4. Conditional Split & Data Quality Classification
After successful data conversion, a Conditional Split component classifies records into two categories:
Valid Customers
Records that meet the required completeness conditions are directed to the valid customer destination.
Incomplete Customers
Records with missing values in any of the following fields are classified as incomplete:
Email
City
MembershipLevel
These records are stored separately rather than being mixed with valid customer records.
5. Loading Data into SQL Server
The pipeline loads the classified records into three dedicated SQL Server tables:

This separation makes the output easier to analyze, maintain, and troubleshoot.
6. Control Flow & Repeatable Execution
To ensure that the package can be executed multiple times without accumulating duplicate records, an Execute SQL Task is added to the Control Flow.
Before the Data Flow Task starts, the Execute SQL Task clears the previous output tables using TRUNCATE TABLE statements:
TRUNCATE TABLE dbo.Error_Customers;
TRUNCATE TABLE dbo.incomplete_customers;
TRUNCATE TABLE dbo.Valid_Customers;
A success precedence constraint connects the SQL Task to the Data Flow Task.
This ensures that the data flow starts only after the cleanup task completes successfully.
As a result, each execution produces a fresh and consistent output based on the current source data.
Data Quality Validation
After executing the SSIS package, SQL queries were used to validate the results.
Final Processing Results
<details> <summary>Processing summary</summary>

</details>
The results confirm that all 200 source records were accounted for across the three output categories.
Validation Checks
The following checks were performed:
Verified the number of records loaded into each destination table.
Confirmed that valid customer records do not contain missing values in Email, City, or MembershipLevel.
Checked CustomerID uniqueness in the valid customer table.
Confirmed that the valid customer table contains 185 records and 185 distinct CustomerIDs.
Verified that no duplicate CustomerIDs exist in the valid output.
Examined the conversion error records.
Tested the package again to ensure that repeated executions do not accumulate duplicate output records.
Key Results & Skills Demonstrated
This project demonstrates practical experience in:
Building an end-to-end ETL pipeline with SSIS.
Extracting data from Excel and loading it into SQL Server.
Working with SSIS Data Flow and Control Flow.
Performing data type conversion.
Implementing error output redirection.
Using Conditional Split for data quality classification.
Handling incomplete and invalid records separately.
Writing T-SQL commands for data management.
Implementing repeatable ETL execution.
Validating data quality and uniqueness using SQL queries.
Designing a structured and maintainable data processing workflow.
Project Structure

Customer-Data-Quality-ETL/
│
├── Data/
│   └── Source customer dataset
│
├── CustomerDataQualityProject.sln
├── CustomerDataQualityProject.dtproj
├── CustomerDataQuality.dtsx
├── Project.params
│
└── README.md

The repository structure may be updated as additional project files and documentation are added.

How to Run the Project
Prerequisites
Microsoft SQL Server
SQL Server Integration Services
Visual Studio with the appropriate SSIS extension
Microsoft Excel (for the source dataset)
Setup Instructions
Clone or download this repository.
Open CustomerDataQualityProject.sln in Visual Studio.
Configure the Excel connection manager to point to the source dataset on your machine.
Configure the SQL Server connection manager with your local SQL Server instance.
Ensure that the target database CustomerDataQualityDB and the required destination tables exist.
Review the project parameters and connection settings.
Execute the SSIS package CustomerDataQuality.dtsx.
Run SQL validation queries to inspect the results.
Note: Connection managers may need to be configured for your local environment before execution. No local server configuration should be assumed.
Conclusion
This project goes beyond a basic data transfer process. It demonstrates how an ETL pipeline can be designed to handle imperfect source data, identify quality issues, preserve conversion failures, classify incomplete records, and produce validated outputs.
By implementing separate error-handling paths, data quality checks, and repeatable execution logic, the pipeline provides a more controlled and reliable approach to customer data processing.
The goal is not simply to move data from one system to another, but to make sure the data being loaded is usable, consistent, and trustworthy.

Project: Customer Data Quality ETL

Tools: SSIS | SQL Server | T-SQL | Visual Studio | Excel
Focus Areas: ETL Development | Data Quality | Data Validation | Error Handling | Data Transformation



## Project Execution & Results

The following screenshots demonstrate the successful execution of the SSIS package and the data flow results.

### 1. SSIS Package Execution

![SSIS Package Execution Result](./Files/Result%202026-12-05%20234219.png)

### 2. SSIS Data Flow Results

![SSIS Data Flow Result](./Files/Result.2026-12-05%20234112.png)
