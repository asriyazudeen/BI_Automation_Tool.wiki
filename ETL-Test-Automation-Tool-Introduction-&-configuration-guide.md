## What is ETL Test Automation Tool?

This tool performs Data validation & Data Analysis by executing a large number of SQL blocks automatically and capturing the execution result, and analyzing the mismatched data. The  framework supports the following types of SQL queries & operations, 

1. Data validation 
2. Count validation
3. Duplicate & Null check
4. DB Link check & replacements
5. Captures sample mismatches
6. Highlights the mismatched fields

## Problem statement:

* As part of ETL testing, the tester must make sure the data from data sources are populated correctly in DataMart per the business logic. 

* Data validation can be done by preparing SQL script according to the business logic & executing the SQL blocks in the query analyzer tool.

* Manually executing the Query, analyzing & capturing samples consuming more time. 

## Solution description:

BI automation tool will automatically execute many of the SQL blocks and captures the execution result and analyze the mismatched data and report the result to the user.  

## Projected Benefits of BI Automation:
* Reduce Production Cost
* Improved Quality and Reliability
* More efficient 
* Increase in Productivity
* Better Quality Assurance
* Repeatability
* Auto Scheduling 
* Auto Mailing 

## Flow Diagram:
![Flow Diagram](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/Process_Flow.PNG)

## Features of the BI automating framework:

* Allows you to Input the maximum number of SQL Files or SQL Blocks
* Allows you to perform Data Validation, Duplicate validation, Null & Count Validation
* Easy to Define the Input and Output parameters
* Easy to Install the Automation framework in any machine without any licensed software
* Scripts developed with comments lines which easier to understand
* Allows you to create the Customizable reports
* Easy to change the DB links definitions
* Runs in Windows background without impacting any other programs
* Can also be used to Test the production Databases.
* Automatically send an email with Test results after each execution. 
* Easy to determine the results of each Test case
* It captures the Query Execution time 
* It calculates the number of SQL blocks in the file
* It will automatically create new folders with a current timestamp  for each test execution
* Captures easily understandable discrepancies result with both source and target query's along with sample mismatches IDs
* Capable of handling all types of SQL queries
* Automatically Captures the SQL Error or DB connectivity errors
* Option to define the no of sample mismatch records required
* Tool can skip the problem queries and move to the next query
* Option to Send the Test result through mail to an individual or a group
* Option to Set the Query Execution Time.

## Configuration - Step-by-Step Guide 
### Step1 - Setup ODBC Connection
Please provide your database username & password and ensure that you uncheck the' Enable Query Timeout' option to run the large SQL blocks.  

![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/ODBC_Screenshot.png)
### Step2 - Download Global.xlsx file & pass the parameters as needed.  

![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/Global_File_Screenshot.PNG)

### Step3: Create the Input folder as follows & place 'BI-Automation-v.3.15.a.vbs' & 'Global.xlsx' file on the same folder.

![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/Folders_screenshot.png)

### Step 4: SQL file format. 
All the input SQL files should be in the following format, and it is recommended to have primary Key columns at the beginning of each query. 

![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/SQL_format_screenshot.png)

## Output files Screenshots
### Execution Summary File
![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/Summary_screenshot.PNG)
### Test Result File
![](https://github.com/asriyazudeen/BI_Automation_Tool/blob/master/Test_results_Screenshot.PNG)

So that you know, you are all set now. Double-click the 'BI-Automation-v.3.15.a. VBS' file to start the execution, and It will create the output folder & the Summary file automatically. 

If you are facing any issues, please reach out to me at asriyazudeen@gmail.com

Thank you & Good Luck