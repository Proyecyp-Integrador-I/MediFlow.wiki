# 1. Project Requirements


| **Requirement Identifier**       | **Requirement**        | **Developed (Yes/No)**                         |
|--------------------|-----------------|-------------------------------------------------------|
| R-1 | After the Ophthalmologist logs in The MediFlow System shall display medical exams that have not been analyzed in high quality image format.        | Yes |
| R-2 | After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to write an analysis for each exam if the exam has not been analyzed, allowing the doctor to write observations on the exams. It must contain all features expected of a text editor such as bold, underline, etc.         | Yes |
| R-3 | After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to create a PDF file of the analyzed exam containing both the exam and the doctor’s analysis. The PDF must be created in less than 2 seconds and conform to the design guidelines set out by the client (clinic).| Yes |
| R-4 | If the Ophthalmologist marks an exam as analyzed, The MediFlow System should send an email to the patient containing the previously generated PDF, within 10 seconds of receiving confirmation from the user.     | Yes |
| R-5 | The MediFlow System shall protect all emails that are sent to the patient with a password in a way that conforms to current Colombian regulations on personal medical data.       | Yes |
| R-7 | The MediFlow System must allow the ophthalmologist to upload medical exams in PDF or image format to be read by the doctor in the time and effort expected of a traditional file upload (three steps).         | Yes |
| R-8 |The MediFlow System should support user authentication that differentiates between roles with appropriate encryption. | Yes |
| R-9 | The MediFlow System should support an admin user role that can create and delete new users.      | Yes |
| R-10 | The MediFlow System shall provide the ophthalmologist with the ability to add patients to the examination list.          | Yes |
| R-11 |  The MediFlow System could allow the ophthalmologist to download files in a PDF or docx format to be saved and sent or modified, with a message indicating the task was completed successfully.         | Yes |
| R-12 | The MediFlow System shall obtain usage analytics in a database with adequate encryption.       | Yes |
| R-13 | The MediFlow System should display usage analytics in the interface in an organized and intuitive manner that clearly shows all relevant information at a glance.       | Yes |
| R-14 | The MediFlow System could be able to send and receive files from the clinic's server containing patient exams so that it has more direct access to the exams and processes that are done there. It should have an uptime of 80%.       | No |
| R-16 | The MediFlow System won't be able to receive raw data from the examination device on each patient’s exam that is used for this specific exam (OCT) due to the difficulty in accessing that information.         | No |
| R-17 | The MediFlow System could display exam transcription in an intuitive format to be checked by the doctor and sent to the patient with all the correct information and interpretation of the exam.        | Yes |
| R-18 | The MediFlow System could carry out OCR (Optical Character Recognition) on a PDF file to allow the exam to be transcribed with all the correct information and interpretation of the exam.        | Yes |
| R-19 | The MediFlow System could store labeled data on exams to train an artificial intelligence system, ensuring the data is relevant and correct.        | Yes |
| R-20 | The MediFlow System won't automatically analyze exams with AI to a high accuracy. (It is not likely due to the difficulty of this and the extent of the project.)        | No |
| R-21 | After the Ophthalmologist logs in The MediFlow System won't have a tutorial that teaches the user how to use the web application, which should be easy enough to be completed in under 5 minutes, and 80% of users won't need to repeat the tutorial.        |  |
| R-22 | The MediFlow System could provide the ophthalmologist with the ability to search for patients and their exam information. Queries should take less than 3 seconds.        | Yes |



# 2. Infographic
![Turquoise Green Illustrative Travel Recommendation Tips Infographic](https://github.com/user-attachments/assets/4d8055b7-517e-458d-a7ba-5c466f9ca8e7)

https://www.canva.com/design/DAGWZxcjwDk/dKq954P6660AhTC2xVfFAQ/edit?utm_content=DAGWZxcjwDk&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

# 3. System Design
## 3.1 Deployment Diagram
![Add a subheading](https://github.com/user-attachments/assets/e34667e2-cc02-4799-973a-30ddf535d73a)
https://www.canva.com/design/DAGPQE_6iOI/mgeHkWq_kYnUOvQMxEIs5w/edit?utm_content=DAGPQE_6iOI&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

**Changes:** No changes made since last deliverable.

## 3.2 Component Diagram
![Untitled](https://github.com/user-attachments/assets/b66ecbd0-abcd-4b67-8e3e-ae495721de1e)
https://online.visual-paradigm.com/share/book/untitled-1vydtcermr

**Changes:** No changes made since last deliverable.

## 3.3 Data Model
### Model
![image (2)](https://github.com/user-attachments/assets/b217f3e4-762a-4443-a0d6-b4e813dcb9bf)

**Changes:** No changes made since last deliverable.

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
| device_name | String  | Name of the device used to perform the exam  |

# 4. Usability Analysis
| **Comment/Observation**         | **Possible Improvement Action**      | **Improvement Implementation (Yes/No)**               |
|-------------|---------|----------------------------------------------|
| Interface is not intuitive and feature names are very confusing   | Change the names to be more understandable and include an about page with tutorial | Yes |
| Change logout to display under the user's name | Change the UI | Yes|
| The hamburger menu is too small / not intuitive | We got rid of the hamburguer menu and now the menu is a whole pannel | Yes |
| Make the logo bigger | Change the logo size | No (we think the size is good as it is) |
| Make the actions that a user can perform more intuitive | We overhauled the menu, it now contains icons for a better UX | Yes |
| In the patient visualization the user should be able to see if an exam is already analyzed | Add a new column to the table with this variable | Yes |
| Change the name of the button "View PDF" to "Analyze" | Change the button's name | Yes |
| There is a module that says create user and one that says add ophthalmologist. Both modules do the same thing: creates an ophthalmologist | We got rid of the extra module of create user | Yes |
| Ophthalmologist users should be able to edit a patient's information | Add the option to edit patients as an ophthalmologist | Yes |
| The "Download Analyzed Exam" button should only be available when the exam is already analyzed | Disable the button for exams that have not been analyzed | Yes |



# 5. Future Work

We have managed to create a minimum viable product that provides the user with a more streamlined examination experience, that saves them both time and energy. Even so, we find that there are many things lacking from our current approach, and many ways that it can be improved.

The system is currently only able to adequately process a limited amount of formats for the exams, and while they constitute the majority of exams analyzed, there are other formats that could be processed for similar efficiency gains. Additionally, the information that is extracted is currently being underutilized, and we envision being able to further integrate the data extracted into the program to enable a more seamless and efficient experience. 

We also consider very promising the ability to make use of the data extracted to automatically help diagnose the patient or alert the doctor about abormalities using either deterministic methods or artificial intelligence systems.

Another possible future direction, is ensuring that the system can conform to many different clients and specifications, as currently there is no functionality to implement the product for each clinic, and many things are set in stone for a specific client.

After solving these issues, there is the possibility of adapting the system to help other kinds of doctors analyze other types of exams.

Finally, we consider that more care needs to be taken in the cybersecurity and infrastructure sides of the project, providing the appropiate measures of protection such as HTTPS, as well as ensuring that there is the necessary infrastructure to succesfully grow the number of users and process the data generated.


# 6. Video
https://youtu.be/sND3EW8LdoY