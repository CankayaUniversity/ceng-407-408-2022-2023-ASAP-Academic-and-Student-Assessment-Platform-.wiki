# 1. INTRODUCTION

## 1.1 PURPOSE OF THE DOCUMENT
This document contains all the information about the Academic and Student Assessment Platform. This document also provides the mathematical calculations of the datas, data reletionship between files, example & sample excel files to be developed and generated from the platform.

## 1.2 SCOPE OF THE PROJECT
With this project we aim to reduce time and effort needed to collect course data, compile & sort acquired data and represent it in desired format(s). This platform will be able to generate desired excel files with fixed & given inputs. Generated excel files will contain formulas and automated calculations based on certain conditions and requirements. User will be able to read & edit data provided in excel file and use its data , tables and graphs to use when needed.

## 1.3 GLOSSARY
| TERM| DEFINITION |
| --- | --- |
| Desktop Application | A software application developed particularly to run on desktop devices rather than smartphones or tablets , such as computers. |
| Microsoft-Excel | Spreadsheet program available for both Windows and Mac OS X platforms. |
| Python | Object- acquainted, illuminative, unitary( modular) and interactive high- position programming language. |
| Database | Environment where data is stored on a local computer or server. |
| Microsoft-Word | Word processing program+ |
| Software Requirement Specification (SRS) | A document describing what the software will do and how it can be anticipated to perform. |
| User interface | users interact with a computer program or system. |

## 1.4 Overview of the Document
The next chapter, the Overall Description section, of this document gives an overview of the functionality of the product. It describes the informal requirements and is used to establish a context for the technical requirements specification.

The third chapter, Requirements Specification section, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the product that includes its features, performance, requirements plans.

# 2. OVERALL DESCRIPTION

## 2.1 Product Perspective

The Academic and Student Assessment Platform provides a simple mechanism for teachers to keep students' data more securely and make it more reliable.
The following are the main features that are included in The Academic and Student Assessment Platform

* Cross platform support: Offers operating support for most of the known and commercial operating systems because of written in Python programming language.
* User account:  The platform allows the teacher to use their given accounts by the system admin and provide features of updating and viewing profiles.
* Excel Template: After you enter the desired data into the program, the program gives you an excel template and wants you to fill it out.
* Database: After the data received according to the Excel template are entered into the system, the system securely stores it on a local database.
* Uploading excel to system: In order for the data to be recorded in the system, the data in excel must be uploaded to the system.


### 2.1.1 Development Methodology
We thought about developing the project using the waterfall methodology. Waterfall methodology is a linear, sequential project management process. There are several basic principles of the waterfall method. The two principles that are the reason for choosing this methodology are as follows:
  1. Each stage must be completed before the other begins.
  2. The project requirements should be determined with the whole before the project starts to be developed.<br>
* These two reasons, which attach importance to the planned, error-free and disciplined development of the project, were a big factor in our selection.
## 2.2 User Characteristics
2.2.1 User
- User must be an active student or employee (janitor etc.) of Cankaya University.
- User can be registered by the system and then user can login.
- User must have internet and computer and know how to use it.

2.2.2 Admin
- Admin must be a lecturer of Cankaya University.
- Admin must have a Computer.
- Admin must have an Internet.

# 3.Requirements Specification
## 3.1 External Interface Requirements
### 3.1.1 User Interfaces
The user interface of the platform will be easy to use and understandable. Since it is designed for teachers and the general language of instruction at Çankaya University is English, the interface language is English. In addition, the user is expected to know how to use computers and the internet and to know how to use Microsoft Office Excel.
### 3.1.2 Hardware Interfaces
This application works on all devices based on Windows and Linux.
### 3.1.3 Software Interfaces
In our project,<br>
&nbsp;&nbsp;&nbsp;&nbsp;	We use Microsoft-Excel to collect data, perform necessary operations and obtain meaningful data .<br>
&nbsp;&nbsp;&nbsp;&nbsp;	We use Python to use the meaningful data obtained, process it and create our desktop application.	 		We use Database to store the obtained data. <br>
&nbsp;&nbsp;&nbsp;&nbsp;	Finally, we use Microsoft-Word to generate the desired result report. .





### 3.1.4 Comminication Interfaces
 System will have a database and it will communicate using phyton. 
## 3.2 Functional Requirements
### 3.2.1 Use Case Diagrams
![image](https://user-images.githubusercontent.com/92437764/208301118-0e0d723d-d892-4027-ad10-4029ff81b585.png)
![image](https://user-images.githubusercontent.com/92437764/210132747-0e31e285-af12-4284-a528-932e5e4ca257.png)
![image](https://user-images.githubusercontent.com/92437764/210132755-846678b4-3691-4ac8-a95f-6787d6123674.png)
![image](https://user-images.githubusercontent.com/92437764/210132758-2348a2aa-77b6-4fc5-a1e5-9514b20c7512.png)

### 3.2.2 Use Cases
| Use Case Name | Login
| --- | --- |
| Actor | User
| Description | If the user enters the login username and password correctly, system will allow to user enter the platform.
| Precondition | Username and password must be created by the system.
| Scenario | User enters her/his username and password in the login screen.
|	   | When the user enters her/his username and password correctly, system will send authentication.
|          | When the user authenticate correctly system will allow to enter the platform.		
| Postconditions | User will access the platform.
| Exceptions | If the user enters her/his username and password incorrect, system will trigger login warning and re allow to enter her/his username and password.

| Use Case Name | Forgot Password
| --- | --- |
| Actor | User
| Description | If user forgot his password, this function will be triggered and system sends the authentication to the user. When the user authenticate himself, system will allow to the user to change her/his password again.
| Precondition | User must be created by the system.
| Scenario | User is going to press forgot password button and enters her/his username.
|	   | System will going to send an authentication for the user.
|          | User will be authenticate himself to the system.	
|          | When the authentication will be successful system will allow to user change her/his password.
| Postconditions | User’s password will be changed and allow to enter the system.
| Exceptions | If the user will not authenticate himself system will not allow to change her/his password.

| Use Case Name | View Admin Panel
| --- | --- |
| Actor | User
| Description | If the user is and admin when login was successful system will allow to enter the admin panel.
| Precondition | User’s role must be an admin.
| Scenario | When login was successful system will be recognise him and will allow to enter the admin panel.
| Postconditions | User will be access to the admin panel.
| Exceptions | If the user was not an admin system will not allow to enter the admin panel.

| Use Case Name | View User Panel
| --- | --- |
| Actor | User
| Description | User will be enter the user panel which is the main screen for this platform.
| Precondition | User must be logged in.
| Scenario | When user successfully logged in to the system, system will allow to the user to access the user panel.
| Postconditions | User will be access to the user panel.
| Exceptions | If the user was not successfully logged in system will not allow to the user to view user panel.

| Use Case Name | Authentication
| --- | --- |
| Actor | IT Administrator
| Description | When user tries to enter to the platform system will be send an authentication himself to authenticate.
| Precondition | User must be created.
| Scenario | User tries to login and enter her/his username and password correctly.
|          | Authentication system will be trigger.
|          | System will send authentication to the user.
|          | User will authenticate.
| Postconditions | Authentication service will be successful.
| Exceptions | If the user can’t authenticate, authentication service will not be successful.

| Use Case Name | Input Data
| --- | --- |
| Actor | User
| Description | User inputs the data in excel into the system to perform the operation.
| Precondition | User must be authorized.
| Scenario | User runs Microsoft-excel
|          | User inputs enter the necessary data in empty lines in the Microsoft-excel interface.
| Postconditions | Data's successfully inputted the excel.
| Exceptions | If the entered data is not in the expected format, user receives a warning error.

| Use Case Name | Make Graph
| --- | --- |
| Actor | Microsoft Excel-System
| Description | Creating a graph of the input.
| Precondition | User must be inputted the data.
| Scenario | The entered data is processed.
|          | Outputs are obtained from the processed data.
|          | The graph is formed with the obtained outputs.
| Postconditions | Graph will successfully made.
| Exceptions | If the data is not entered in the desired format, the graph does not occur.

| Use Case Name | Calculate Data
| --- | --- |
| Actor | Excel-System
| Description | The operations required by the user are performed.
| Precondition | User must be inputted the data.
| Scenario | The entered data is processed.
|          | Mathematical calculation of the processed data is performed.
| Postconditions | Data calculation will made successfully.
| Exceptions | If the data is not entered in the desired format, error are taken from the calculations.

| Use Case Name | Generate Rules
| --- | --- |
| Actor | Excel-System
| Description | System will make rules for the excel.
| Precondition | User must be inputted the data
| Scenario | When user wants to excel file.
|          | System will make the excel file and the rules for given expressions.
| Postconditions | Excel file rules will make successfully.
| Exceptions | If the data is not entered in the desired format, error are taken from the rules.

| Use Case Name | Compile Data
| --- | --- |
| Actor | Excel-System
| Description | Inputted data are compiled in the desired format.
| Precondition | User must be inputted the data
| Scenario | The entered data is processed.
|          | Measurement of the data to be observed in line with the determined purposes.
|          | According to the variables of interest, determining and recording which styles it has.
| Postconditions | Data will be successfully compiled.
| Exceptions | If the data is not entered in the desired format, error are taken from the compiling data.

| Use Case Name | Add Course
| --- | --- |
| Actor | System, Admin
| Description | This use case allows admin to create course templates with their respective excel file. 
| Precondition | Admin must be logged on.
| Scenario | Admin will open the related page to add a course.
|          | Admin will select/ enter the related requirements. (Course lecturer, dç-pç table info)
|          | Based on admin’s inputs system will inform the user to fill the required data to generate a excel file.
| Postconditions | Admin will create a course structure to be filled by other user(s). Excel file will be created within chosen requirements.

| Use Case Name | Update Course
| --- | --- |
| Actor | System, Admin
| Description | This use case allows admin to update the excel files/ datas that are unavailable for the users. 
| Precondition | Admin must be logged on. Database must have required course to edit.
| Scenario | Admin will open the related page to update a course.
|          | Admin will select/enter a course name and year.
|          | Based on admins input system will search the related file/data.
|          | System will retrieve the data/file to the admin to edit.
|          | Admin will edit the data/file and save the changes.
|          | System will save the related changes and update the database.
| Postconditions | Admin will update the course and make the necessary changes.

| Use Case Name | Delete Course
| --- | --- |
| Actor | System, Admin
| Description | This use case allows admin to delete faulty/wrong data from the database and erase the excel file related to it. 
| Precondition | Admin must be logged on. Database must have required course to delete.
| Scenario | Admin will open the related page to delete a course.
|          | Admin will select/enter a course name and year.
|          | Based on admins input system will search the related file/data.
|          | System will ask a confirmation to delete the related file twice.
|          | Admin will confirm the confirmations.
|          | System will delete the data from the database.
| Postconditions | Admin will delete the course  and related excel file.

| Use Case Name | Review Course
| --- | --- |
| Actor | System, Admin
| Description | This use case allows admin to review the course info and their respective excel file.
| Precondition | Admin must be logged on. Database must have required course to review.
| Scenario | Admin will open the related page to review a course.
|          | Admin will select/enter a course name and year.
|          | Based on admins input system will search the related file/data.
|          | Admin will be able to see the related data and excel file.
| Postconditions | Admin will see the course  and related excel file information.

| Use Case Name | Create Report
| --- | --- |
| Actor | User
| Description | The use case diagram allows create report.
| Precondition | User must be logged on. Database must have required create report.
| Scenario | User will select/enter a create excel report.
|          | User will select/enter a create word report.
| Postconditions | User will be able to receive reports.

| Use Case Name | Generate Excel
| --- | --- |
| Actor | User
| Description | This use case diagram allows user to generate the excel info about their content.
| Precondition | User must be logged into the system. database should be available to request excel data.
| Scenario | User will open the generate excel what the user want.
| Postconditions | User will see generated excel files.

| Use Case Name | Edit Report
| --- | --- |
| Actor | User
| Description | This use case allows diagram allows edit the excel reports.
| Precondition | User must be logged on.
| Scenario | User will edit reports.
| Postconditions | User will have access to the type of excel reports they want.

| Use Case Name | Transfer Data
| --- | --- |
| Actor | User
| Description | This use case allows admin to review the course info and their respective excel file.
| Precondition | Admin must be logged on. Database must have required course to review.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | Based on admins input system will search the related file/data.
|          | Admin will be able to see the related data and excel file.
| Postconditions | Admin will see the course  and related excel file information.

| Use Case Name | Create Excel Report
| --- | --- |
| Actor | User
| Description | When user wants to create excel report, system will generate excel report.
| Precondition | User needs to want to generate excel report.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User create excel report.
| Postconditions | System will generate excel report on request.

| Use Case Name | Create Word Report
| --- | --- |
| Actor | User
| Description | When user wants to create word report, system will generate word report.
| Precondition | User needs to want to generate word report.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User create word report.
| Postconditions | System will generate word report on request..

| Use Case Name | Make Yearly Report
| --- | --- |
| Actor | User
| Description | When the user wants to create an annual report, the system will process the information from the database and create it.
| Precondition | There must be at least one database belonging to the desired year.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User requests the system for annual report.
|          | The system takes the information from the database and reports it to the user.
| Postconditions | User gets annual report in desired format.

| Use Case Name | Make Course Report
| --- | --- |
| Actor | User
| Description | When you want to create a user course, the system will process the information from the database and create it.
| Precondition | The specified file must exist in the system.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User create course report.
| Postconditions | The report will be created and delivered to the user.

| Use Case Name | Make Teacher Report
| --- | --- |
| Actor | User
| Description | When you want to create a user teacher report, the system will process the information from the database and create it.
| Precondition | The specified teacher must exist in the system.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User create teacher report.
| Postconditions | The report will be created and delivered to the user.

| Use Case Name | Make Student Report
| --- | --- |
| Actor | User
| Description | When you want to create a user student report, the system will process the information from the database and create it.
| Precondition | The specified student must exist in the system.
| Scenario | User will open the related page to review a course.
|          | User will select/enter a course name and year.
|          | User create student report.
| Postconditions | The report will be created and delivered to the user.

## 3.3 Performance Requirement
A computer based on Windows, Linux or IOS operating system.
## 3.4 Software System Attributes
### 3.4.1 Portability and Security
Since the system works on a local database within the school, it will be accessible and secure only to teachers and database administrators from within the school. However, since the system is designed for Çankaya University and as a student grading system, it is not expected to be used for a different purpose.
### 3.4.2 Performance
Since it is a python-based software, it will run smoothly on most operating systems. The system will basically process most of the data through the database, it will not need much ram.
### 3.4.3 Usabilitiy
With the ASAP(Academic-and-Student-Assessment-Platform) project, our teachers will be able to collect, compile, sort lesson data and perform mathematical calculations more easily. In addition, authorized persons will be able to read and edit this provided data and use its data, tables and graphs for use when necessary.
### 3.4.4 Adaptability
Since ASAP (Academic-and-Student-Assessment-Platform) uses phyton, it can easily adapt to the requirements. It is only necessary to define and set the database to be used so that it can perform the necessary operations.
### 3.4.5 Scalability
There is no scalability requirement.
## 3.5 Safety Requirement
The application was designed to be used by a student and teacher, on a computer only. It is not safe for the user if it is not entered from another computer or if it is entered by two different users from the same computer. The user can be blocked, and you can request a reset request from student affairs.


...
