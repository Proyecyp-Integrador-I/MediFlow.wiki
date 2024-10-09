# 1. Arquitecture & Data

## 1.1 Deployment Diagram
![Add a subheading](https://github.com/user-attachments/assets/e34667e2-cc02-4799-973a-30ddf535d73a)
https://www.canva.com/design/DAGPQE_6iOI/mgeHkWq_kYnUOvQMxEIs5w/edit?utm_content=DAGPQE_6iOI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

**Changes:** the components and database sections was modify, now only showing the components and tables and not their relationships. Added the database technology (SQLite). A new node was created for the google mailing system. An updated list of libraries was also added.

## 1.2 Component Diagram
![Untitled](https://github.com/user-attachments/assets/b66ecbd0-abcd-4b67-8e3e-ae495721de1e)
https://online.visual-paradigm.com/share/book/untitled-1vydtcermr

No changes made to this diagram.

## 1.3 Data Model
### Model
![image (2)](https://github.com/user-attachments/assets/b217f3e4-762a-4443-a0d6-b4e813dcb9bf)

**Changes:** added an attribute to the Exam table (analysis_date).

### Data Dictionary
### **Ophthalmologist**

| **Variable**       | **Type**        | **Description**                                       |
|--------------------|-----------------|-------------------------------------------------------|
| id_ophthalmologist | Integer         | A consecutive number to identify each ophthalmologist |
| name               | String          | Ophthalmologist's name                                |
| last_name          | String          | Ophthalmologist's last name                           |
| email              | String          | Ophthalmologist's email address                       |
| medical_license    | String          | Ophthalmologist's medical license number              |
| specialty          | String          | Ophthalmologist's specialty or subespecialty          |
| id_user            | Integer         | Foreign key to the User table                         |
| id_clinic          | Integer         | Foreign key to the Clinic table                       |
### **Patient**
| **Variable**         | **Type**      | **Description**                                                    |
|------------------|-----------|----------------------------------------------------------------|
| id_patient       | Integer   | A consecutive number to identify each patient                  |
| name             | String    | Patient's name                                                 |
| last_name        | String    | Patient's last name                                            |
| identification   | String    | Patient's identification number                                |
| email            | String    | Patient's email address                                        |
| age              | Integer   | Patient's age                                                  |
| date_of_birth    | Date      | Patient's date of birth                                        |
| gender           | Character | A single character ('M' or 'F') detailing the patient's gender |
| health_insurance | String    | Name of the patient's health insurance                         |

# 2. Corporate Image

## Color Palette
![image](https://github.com/user-attachments/assets/97bc592b-42b8-473c-b077-07c9406bece0)

## Slogan

Automatización que mejora tu visión

## Logo
![image](https://github.com/user-attachments/assets/2eba7e6b-6d55-4743-a655-9e549fe0c42b)

## Screenshots

# 3. Video