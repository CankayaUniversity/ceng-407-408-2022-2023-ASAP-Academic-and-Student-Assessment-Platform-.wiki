# 1. Introduction
## 1.1 Purpose of Project
## 1.2 Scope of Project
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
## 3.2 Activity Diagram
## 3.3 Sequence Diagram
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
## 4.3 Excel Pages