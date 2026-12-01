Student Data ETL Using Pentaho Data Integration
Aim:

To extract student data from a CSV file and load it into a MySQL database using Pentaho Data Integration (PDI).

Tools Used
Pentaho Data Integration (Spoon)
MySQL
Git and GitHub
Dataset
The input CSV file contains the following attributes:

Student ID
Student Name
Age
Department
Email
Database Details
Database: college
Table: students
Procedure
Create a CSV file containing student details.
Create a MySQL database named college.
Create a table named students.
Open Pentaho Data Integration (Spoon).
Add the CSV File Input step.
Add the Table Output step.
Connect CSV File Input to Table Output.
Configure the CSV input file and MySQL database connection.
Run the transformation.
Verify the inserted records using:
SELECT * FROM students;
Result
Student data was successfully extracted from the CSV file and loaded into the MySQL database using Pentaho Data Integration.
