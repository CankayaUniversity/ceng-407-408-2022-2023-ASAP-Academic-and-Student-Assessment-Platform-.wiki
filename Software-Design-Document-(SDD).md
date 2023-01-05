# 1. Introduction
## 1.1 Purpose of Project
The purpose of this documentation is to explain ASAP (Academic and Student Assessment Platform) in detail with diagrams. In this document, there are excel files (as a link), User Interface (UI), activity diagrams and sequence diagrams. In short, the purpose of this document is to inform the reader about the system.
## 1.2 Scope of Project
The scope of this project is to implement a flexible platform that collects and stores data. ASAP (Academic And Student Assesment Platform) will create excel documents and transfer data using phyton libraries. These data will be saved in the database defined on the system, and when requested, it will receive the data with phyton and process it as the user wants, and then present it to the user.
## 1.3 Glossary
| TERM| DEFINITION |
| --- | --- |
| Activity Diagram | A flowchart showing how one activity leads to another activity. |
| Class Diagram | A graphical notation for building and visualizing object-oriented systems. |
| Database | A structured collection of information or data that is often saved electronically in a computer system. |
| Desktop Application | A software application developed particularly to run on desktop devices rather than smartphones or tablets , such as computers. |
| Pyhton | Object- acquainted, illuminative, unitary( modular) and interactive high- position programming language. |
| Sequence Diagram | Shows process interactions in the area of software engineering that are time-ordered. |
| Software Design Description | A description of software created to facilitate analysis, planning, implementation, and decision-making. |
| User interface | users interact with a computer program or system. |

# 2. System Overview
While designing our interfaces, we aimed to be generally understandable and user-friendly. When we try to access our desktop application, the application's login page is displayed first. On this login page, there are 2 different login options for users: admin, teacher. A teacher who does not have authorization can add a user account by talking to the admin. After logging in to the application, the panel page opens according to the user's competence. There is an admin and teacher panel. They can provide access to screens such as reports to be created, course contents, acquisition information entries, student information. <br> <br>
The required gain results can be obtained by entering the required inputs from the Excel application, and then the data can be transferred to the application and reports can be created. The database is used in the transfer and storage of this data.

# 3. Design Approach
## 3.1 Class Diagram
![image](https://user-images.githubusercontent.com/92437764/210841449-644244fa-7eda-485e-b705-ef8f3c29a7fe.png)

## 3.2 Activity Diagram
### 3.2.1 Login
![login activity diagram](https://user-images.githubusercontent.com/116161506/210836439-3e38c57c-1204-41a9-976d-cd961dc84b41.png)
### 3.2.2 ForgotPassword
![forgot password activity diagram](https://user-images.githubusercontent.com/116161506/210836454-2c2e3191-5e0e-409d-849d-c234a6ea69f8.png)
### 3.2.3 ViewUserPanel
![view user panel activity diagram](https://user-images.githubusercontent.com/116161506/210836488-b7ab3617-297e-458a-8532-4c9b6c432850.png)
### 3.2.4 ViewAdminPanel
![view admin panel activity diagram](https://user-images.githubusercontent.com/116161506/210836498-5b1e4c00-12ad-4ce0-a0a1-03f394cee19b.png)
### 3.2.5 Auhentication 
![auhentication activity diagram](https://user-images.githubusercontent.com/116161506/210836516-4a4ee58a-b841-4e83-8884-a4c0fcbe4e62.png)
### 3.2.6 InputData 
![image (2)](https://user-images.githubusercontent.com/116161506/210836939-89ea11e4-a9e5-44d5-9fb8-fd0a98c889fb.png)
### 3.2.7 CalculateData
![image (1)](https://user-images.githubusercontent.com/116161506/210836922-96d406a8-a491-414b-8e71-1723a24460a7.png)
### 3.2.8 GenerateRule
![image (3)](https://user-images.githubusercontent.com/116161506/210836945-495c93cd-2028-4ce4-9188-c1b028a38c78.png)
### 3.2.9 CompileData 
![image (4)](https://user-images.githubusercontent.com/116161506/210836959-c787ed96-ba6a-414b-8c5d-f4de683fda7c.png)
### 3.2.10 MakeGraph 
![image](https://user-images.githubusercontent.com/116161506/210836979-28f33038-ecf8-402a-b0a5-d7f24db90019.png)
###  3.2.11 AddCourse
![add course ac](https://user-images.githubusercontent.com/66706410/210850174-f729508f-1dd5-4e1c-8615-5599676ba9c7.PNG)
###  3.2.12 ReviewCourse
![Review Course ac](https://user-images.githubusercontent.com/66706410/210850289-12aef484-ec06-4403-986b-192fb50eebf0.PNG)
###  3.2.13 UpdateCourse
![update course ac](https://user-images.githubusercontent.com/66706410/210850390-59e214ae-e180-4e95-9212-31f7568d4cb3.PNG)
### 3.2.14 DeleteCourse
![Delete Course ac](https://user-images.githubusercontent.com/66706410/210850529-091910d4-f1e4-442d-8bcc-77a82667d697.PNG)
## 3.3 Sequence Diagram
### 3.3.1 Login
![login sequance](https://user-images.githubusercontent.com/116161506/210837383-9cfcdb01-15f9-475d-890e-6e256f6e0fe5.png)
### 3.3.2 ForgotPassword
![forgot password sequance](https://user-images.githubusercontent.com/116161506/210837403-4b8044d1-16c2-452c-b60c-05b21e303164.png)
### 3.3.3 ViewUserPanel
![view user panel sequance](https://user-images.githubusercontent.com/116161506/210837416-fe319c97-a9b7-4369-b0bb-a50a1dd1aaf3.png)
### 3.3.4 ViewAdminPanel
![view admin panel sequance](https://user-images.githubusercontent.com/116161506/210837427-56e614fe-587a-4c66-896a-200419044270.png)
### 3.3.5 InputData 
![image](https://user-images.githubusercontent.com/92437764/210837739-96654227-6f4e-4800-911c-50d7efdc1dcd.png)
### 3.2.6 MakeGraph 
![image2](https://user-images.githubusercontent.com/92437764/210837754-eb88d236-26cf-4bc4-972d-8c141a925795.png)
### 3.2.7 CompileData 
![image3](https://user-images.githubusercontent.com/92437764/210837762-0cdf72d1-4842-49b4-a003-24bea4361721.png)
### 3.3.8 CalculateData
![image4](https://user-images.githubusercontent.com/92437764/210838180-890a5733-d3d3-4658-a829-ad55dd90dee5.png)
### 3.2.9 GenerateRule
![image5](https://user-images.githubusercontent.com/92437764/210837788-4fef73d5-96db-4b9c-9db5-af17c0811ab6.png)
### 3.2.10 AddCourse
![add_course_seq](https://user-images.githubusercontent.com/92437764/210837816-1a226b28-a175-45a0-99a1-e0393d731024.PNG)
### 3.2.11 ReviewCourse
![Review_Course_seq](https://user-images.githubusercontent.com/92437764/210837832-e10ee125-d4f9-40fc-8c18-bb457ee4cb68.PNG)
### 3.2.12 UpdateCourse
![update_course_seq](https://user-images.githubusercontent.com/92437764/210837845-62ddc269-8ea6-4d6e-b225-7a55f7a1c57b.PNG)
### 3.2.13 DeleteCourse
![Delete_Course_seq](https://user-images.githubusercontent.com/92437764/210837864-7df99a1c-0024-4c03-b049-cfa35c311750.PNG)

# 4. User interface Design
## 4.1 Login Page
![login](https://user-images.githubusercontent.com/116161506/210835172-43429616-3d96-4638-a97b-06a03384cf38.png)
## 4.2 Panels Page
![main](https://user-images.githubusercontent.com/116161506/210835243-91e14747-ff6c-473b-a609-16a1e90f831e.png)
![user panel](https://user-images.githubusercontent.com/116161506/210835265-26cdf48d-3020-43a8-a487-8b40d0cd3591.png)
![admin panel](https://user-images.githubusercontent.com/116161506/210835286-d7d2b9ab-8c7e-4e6b-857b-8abec81e0392.png)
### 4.2.1 Admin Panel
![add course](https://user-images.githubusercontent.com/116161506/210835378-b51c0cba-8d86-4d8d-837d-55f78f748331.png)
![update course](https://user-images.githubusercontent.com/116161506/210835398-792c9426-7f75-4a13-a116-dc22424301b3.png)
![delete course](https://user-images.githubusercontent.com/116161506/210835420-fbbabdbc-6885-4e80-b49b-b66363526980.png)
### 4.2.2 User Panel
![generate excel](https://user-images.githubusercontent.com/116161506/210835561-66ffb357-968a-4c44-9ca1-00def7a20e6f.png)
![create report](https://user-images.githubusercontent.com/116161506/210835611-754dc398-11f8-448b-b772-0d2ff9a0c7fe.png)
![create yearly report](https://user-images.githubusercontent.com/116161506/210835644-34ac41d8-94e6-4bb1-9af1-27d75bd8ff5b.png)
![create course report](https://user-images.githubusercontent.com/116161506/210835674-1badf5b8-ba9e-4c5c-8182-2597999bb325.png)
![create instructor report](https://user-images.githubusercontent.com/116161506/210835694-a006d631-deb2-44af-9326-716cd3a24f49.png)
![create student report](https://user-images.githubusercontent.com/116161506/210835719-66a35fe9-5857-46d6-baa8-6ff636b2ae0f.png)
![edit report](https://user-images.githubusercontent.com/116161506/210835857-26eb7d5a-5400-47f2-97c5-5cc5f1eaa6ed.png)
![edit yearly report](https://user-images.githubusercontent.com/116161506/210835762-f6e8696f-33f2-44f6-9db0-295ecadb614b.png)
![edit course report](https://user-images.githubusercontent.com/116161506/210835783-d6962acb-943a-4f6b-ac15-910f0eea6d58.png)
![edit instructor report](https://user-images.githubusercontent.com/116161506/210835797-59f92be1-6ef1-409e-a01a-f1b7fa0fa805.png)
![edit student report](https://user-images.githubusercontent.com/116161506/210835816-501504d3-9ddf-45c0-ac1f-e0df0dbfd196.png)
![transfer data](https://user-images.githubusercontent.com/116161506/210836047-88e05c29-9237-4b97-8f65-56eac8b39181.png)
![review course](https://user-images.githubusercontent.com/116161506/210836060-2cc52df9-04fe-42da-a6c5-20db065d2671.png)
## 4.3 [Excel Pages](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/wiki/Excel-Templates)
### 4.3.1 General Table
![genel not tablosu](https://user-images.githubusercontent.com/116161506/210841606-edbba77b-96fe-424d-ab34-4c0f39945144.png)
### 4.3.2 General Graph
![graph](https://user-images.githubusercontent.com/116161506/210841891-9db8ba03-2276-4e40-804b-4ee2819efa32.png)
### 4.3.3 Midterm DÇ Table
![dc tablosu](https://user-images.githubusercontent.com/116161506/210841693-3ecbbc77-0eb2-415f-b43d-236e941af182.png)
### 4.3.4 DÇ-PÇ Table
![dc-pc iliski](https://user-images.githubusercontent.com/116161506/210841722-9072e121-3ec6-4280-bde1-0bf09f92c444.png)
### 4.3.5 Student Table
![ogrenci tablosu](https://user-images.githubusercontent.com/116161506/210841759-a92d3799-a030-4245-a70a-815ae0b1f11c.png)
### 4.3.6 Question DÇ Table
![ogrenci dc ve grafik](https://user-images.githubusercontent.com/116161506/210841946-350c47ba-da74-495a-95df-e57f93ed5519.png)
