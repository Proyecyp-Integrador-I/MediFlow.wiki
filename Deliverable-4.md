# 1. Project Requirements


| **Requirement Identifier**       | **Requirement**        | **Developed (Yes/No)**                         |
|--------------------|-----------------|-------------------------------------------------------|
| R-1 | After the Ophthalmologist logs in The MediFlow System shall display medical exams that have not been analyzed in high quality image format.        | Yes |
| R-2 | After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to write an analysis for each exam if the exam has not been analyzed, allowing the doctor to write observations on the exams. It must contain all features expected of a text editor such as bold, underline, etc.         | Yes |
| R-3 | After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to create a PDF file of the analyzed exam containing both the exam and the doctor’s analysis. The PDF must be created in less than 2 seconds and conform to the design guidelines set out by the client (clinic).

      | Yes |
| R-4 | If the Ophthalmologist marks an exam as analyzed, The MediFlow System should send an email to the patient containing the previously generated PDF, within 10 seconds of receiving confirmation from the user.     | Yes |
| R-5 | The MediFlow System shall protect all emails that are sent to the patient with a password in a way that conforms to current Colombian regulations on personal medical data.       | Yes |
| R-7 | The MediFlow System must allow the ophthalmologist to upload medical exams in PDF or image format to be read by the doctor in the time and effort expected of a traditional file upload (three steps).         | Yes |
| R-8 | Integer          | Yes |
| R-7 | Integer          | Yes |
| R-7 | Integer          | Yes |
| R-7 | Integer          | Yes |


# 2. Infographic

# 3. System Design
## 3.1 Deployment Diagram
![Add a subheading](https://github.com/user-attachments/assets/e34667e2-cc02-4799-973a-30ddf535d73a)
https://www.canva.com/design/DAGPQE_6iOI/mgeHkWq_kYnUOvQMxEIs5w/edit?utm_content=DAGPQE_6iOI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

**Changes:** .

## 3.2 Component Diagram
![Untitled](https://github.com/user-attachments/assets/b66ecbd0-abcd-4b67-8e3e-ae495721de1e)
https://online.visual-paradigm.com/share/book/untitled-1vydtcermr

**Changes:** .

## 3.3 Data Model
### Model
![image (2)](https://github.com/user-attachments/assets/b217f3e4-762a-4443-a0d6-b4e813dcb9bf)

**Changes:** .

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
| **Variable**         | **Type**      | **Description**                                        |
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

### **User**
| **Variable**         | **Type**      | **Description**                            |
|-----------|---------|-------------------------------------------------------------|
| id_user   | Integer | A consecutive number to identify each user                  |
| username  | String  | Username linked to the user's account                       |
| password  | String  | User's password. This field is hashed                       |
| user_type | String  | Type of user, which can be administrator or ophthalmologist |

### **Clinic**
| **Variable**         | **Type**      | **Description**                                                   |
|--------------|---------|---------------------------------------------------------------------------------|
| id_clinic    | Integer | A consecutive number to identify each clinic                                    |
| name         | String  | Clinic's name                                                                   |
| logo_path    | String  | Path to the clinic's logo image                                                 |
| clinic_email | String  | Clinic's email address                                                          |
| email_body   | String  | A text to add to emails sent to patients. This text changes based on the clinic |

### **Exam**
| **Variable**         | **Type**      | **Description**                                 |
|-----------------|---------|------------------------------------------------------------|
| id_exam         | Integer | A consecutive number to identify each clinic               |
| exam_date       | Date    | Date on which the exam was performed                       |
| result_analysis | String  | Text of the result analysis written by the ophthalmologist |
| is_analyzed     | Boolean | A flag to determine if an exam is analyzed or not          |
| analysis_date   | Date    | Date on which the exam was analyzed                        |
| id_exam_type    | Integer | Foreign key to the Exam_type table                         |
| id_device       | Integer | Foreign key to the Device table                            |

### **Logs**
| **Variable**         | **Type**      | **Description**                                       |
|-----------|---------|------------------------------------------------------------------------|
| id_logs   | Integer | A consecutive number to identify each log                              |
| date      | Date    | Date on which an operation is performed                                |
| operation | String  | Description of the operation performed. This is used as an audit trail |
| id_user   | Integer | Foreign key to the User table                                          |

### **Patient_to_phone**
| **Variable**         | **Type**      | **Description**                                           |
|---------------------|---------|------------------------------------------------------------------|
| id_patient_to_phone | Integer | A consecutive number to identify each relationship patient-phone |
| id_patient          | Integer | Foreign key to the Patient table                                 |
| id_contact          | Integer | Foreign key to the Phone table                                   |

### **Phone**
| **Variable**         | **Type**      | **Description**               |
|--------------|---------|---------------------------------------------|
| id_contact   | Integer | A consecutive number to identify each phone |
| phone_number | String  | Patient's phone number                      |

### **Patient_to_address**
| **Variable**         | **Type**      | **Description**                                               |
|-----------------------|---------|--------------------------------------------------------------------|
| id_patient_to_address | Integer | A consecutive number to identify each relationship patient-address |
| id_patient            | Integer | Foreign key to the Patient table                                   |
| id_address            | Integer | Foreign key to the Address table                                   |

### **Address**
| **Variable**         | **Type**      | **Description**               |
|------------|---------|-----------------------------------------------|
| id_address | Integer | A consecutive number to identify each address |
| address    | String  | Patient's address                             |

### **Examination_process**
| **Variable**         | **Type**      | **Description**                                   |
|--------------------|---------|-----------------------------------------------------------|
| id_examination     | Integer | A consecutive number to identify each examination process |
| id_exam            | Integer | Foreign key to the Exam table                             |
| id_ophthalmologist | Integer | Foreign key to the Ophthalmologist table                  |
| id_patient         | Integer | Foreign key to the Patient table                          |

### **Exam_to_file**
| **Variable**         | **Type**      | **Description**                                |
|--------------|---------|--------------------------------------------------------------|
| id_exam_file | Integer | A consecutive number to identify each relationship exam-file |
| id_file      | Integer | Foreign key to the File table                                |
| id_exam      | Integer | Foreign key to the Exam table                                |

### **File**
| **Variable**         | **Type**      | **Description**                |
|-----------|---------|-------------------------------------------------|
| id_file   | Integer | A consecutive number to identify each exam file |
| file_name | String  | Name of the exam's file                         |

### **Exam_type**
| **Variable**         | **Type**      | **Description**                       |
|--------------|---------|-----------------------------------------------------|
| id_exam_type | Integer | A consecutive number to identify each exam type     |
| exam_type    | Integer | Type of exam (e.g., optic nerve, macula, and so on) |

### **Device**
| **Variable**         | **Type**      | **Description**               |
|-------------|---------|----------------------------------------------|
| id_device   | Integer | A consecutive number to identify each device |
| device_name | String  | Name of the device used to perform the exam  |

# 4. Usability Analysis
| **Comment/Observation**         | **Possible Improvement Action**      | **Improvement Implementation (Yes/No)**               |
|-------------|---------|----------------------------------------------|
| Interface is not intuitive and feature names are very confusing   | Change the names to be more understandable and include an about page with tutorial | Yes |
| device_name | String  | Name of the device used to perform the exam  |

# 5. Future Work

# 6. Repository

# 7. Video