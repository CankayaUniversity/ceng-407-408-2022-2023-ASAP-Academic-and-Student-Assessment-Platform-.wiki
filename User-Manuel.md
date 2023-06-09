
# 1) System Requirements
Listed below are the system requirements required for this desktop application to work:

## Minimum Requirements
* Operating System: Windows 10, macOS 10.14 or newer, Ubuntu 18.04 or newer
* Processor: Intel Core i3 or equivalent
* Memory: 2GB RAM
* Storage: At least 1 GB of free disk space
## Recommended Requirements
Operating System: Windows 10, macOS 11.0 or newer, Ubuntu 20.04 or newer
Processor: Intel Core i5 or equivalent
Memory: 4 GB RAM or more
Storage: At least 2 GB of free disk space
## Additional Requirements
Internet Connection: Internet connection is required to enjoy the full functionality of the application.
Screen Resolution: A minimum resolution of 1280x768 is recommended.

# 2) Sign Up & Login Page
We have two types of user accounts. The first is accounts for admins, and the other is for teachers.
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/4ad0cd7d-e66e-426c-8e2d-0150ee884379)

User information will be previously processed into the system and account information will be given to teachers by the admin so that they can log in.

# 3) Main Page
After the user has successfully logged in, they will see such a window. From here, the user will see different options depending on the type of account logged in.
 
![Main Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/e9e75cf4-480a-436a-a3d0-d50c6abbd0a3)

## A)	User Panel (Teacher Panel)
When the user opens the user panel page, they will see the following page. Teachers who have successfully logged in can see this page. This panel can be examined under 6 headings. These are shown in the image below.
 
![User Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/f6e82438-733d-4b98-83f5-da1ec5471d4c)


###  A1) Generate Excel
When you click on this pane, you will be asked for the necessary information to extract a particular course record. These are "Select a Course", "Midterm Count", "Homework Count", "Lab Count", "Quiz Count", "Project Count", "DÇ Count".
 
![Generate Excel](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/571db8aa-136f-46fe-972f-b26cfc97dae1)

The courses in "Select a Course", which is one of this information, must be specified in the system by the Admin. If the relevant course is not in the system, ask the Admin to open this course. The rest of the information is the information that should be entered by the teachers. Many values ​​such as Midterm, Final, Homework contain the number of questions. For this reason, it is necessary to enter the number of questions of the relevant title into the system before creating an excel file. After the necessary information is entered into the system, you can create an excel file by pressing the "Generate" button at the bottom right.

###  A2) Create Report

![Create Report](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/104f28ab-3d00-4249-b9b1-780c4663eb76)

You can get a report created via "Generate excel" from your computer via this page and start generating the report. Please note that the requested information must be filled in completely. Select the excel file of the course via the "Select Excel File" option on this page. Press the “OK” button to generate the report of this excel file.
 
###  A3) Edit Report

If you made an error in the generate excel file or entered some data incorrectly before generating the report, you can correct this error here. For this, reload the "corrected excel file" you made from the computer to the system. In this way, a new excel file will be added instead of the excel file registered in the system.

###  A4) Transfer Data

<PLACEHOLDER TEXT>
 
### A5) Review Course
From this page, you can view the excel files you have uploaded to the system.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/4467aedc-de92-4ac2-8a2f-6a9a76d3e7e7)

In order for you to see these files, they must be made by the same user and uploaded to the system. (This does not apply to Admin.)
To be able to use the system, the year must first be selected. After the year is selected, you need to select the code of the relevant course. After selecting them, you will be able to see the data written in excel in the table below.

###  A6) Download Excel

You can download the excel file of the course you have chosen from this page.


## B) Admin Panel
You must be logged in as an admin to access this panel. In this panel, course registrations can be created, updated and deleted.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/11789355-7bd5-463c-8344-3718821ef368)

### B1) Add Course
Here, the lesson opens for teachers to fill out. "Course Name", "Course Year", "Student Count", "DÇ Count" information is entered for this opened course.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ASAP-Academic-and-Student-Assessment-Platform-/assets/66706410/58f812f0-afad-432b-8ee3-3a191948cb6a)

After the data is entered correctly, a table will be created. In this table, you can make the DÇ-PÇ relationship. Each tick in the boxes indicates that the relevant row and column are related. These values ​​will be used to calculate the data entered by the teachers. Therefore, make sure that this section is filled correctly. After completing the relevant process, press the "Ok" button.

### B2) Update Course

You can use this tab to change the dc-pc table of a course.

### B3) Delete Course

You can delete incorrect, missing or unwanted files written on the system here.

# 4)Excel Files

This pane contains general information about how to fill out excel files.

## a)Generate Excel Files

These files are created after the operations in the "Generate Excel". The specified fields in the files must be filled. If these values ​​are entered inconsistently, the system cannot score correctly while generating the report. For this reason, the information as shown in the figure must be entered completely and correctly.

After the relevant file is filled, it can be uploaded to the system to generate a report.

## b)Report Excel Files

There have been changes on these files. In addition to the data you entered, some calculations and final value tables have been added to the excel file. This data is ready for use where relevant. However, if you have made the previously mentioned errors, the file will not give the correct results. Before using the data in the file, make sure it is correct.
 
