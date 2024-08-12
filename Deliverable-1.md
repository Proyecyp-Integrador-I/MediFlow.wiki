# 1. Introduction

## 1.1 Purpose
The purpose of the MediFlow system is to streamline the process by which ophthalmologists review and analyze optical tomography examination results. 
In their medical practice, ophtalmologists carry out Optical Coherence Tomography Exams to diagnose various diseases and monitor eye health. 

These exams are taken using a specialized apparatus that outputs a file with the patients information. It is then the ophtalmologist´s job to analyze the results and determine the patient´s health condition. 
In the current system, the ophtalmologist receives the raw file and has to carry out a long and tedious process to analyze it and create an appropiate file with the results to be manually emailed to the patient. 

This is highly inefficient, limits the amount of patients that a single doctor can attend, causes delays in exam reception, and affects the clinical institution in general. The software is being developed to address these challenges, by enhancing the efficiency and accuracy of exam analysis, thereby reducing the time and effort required for an analysis to be obtained.

## 1.2 Scope
### a) Software Products
- **MediFlow Web Application**: The main software product is a web-based application designed for ophthalmologists that carry out OCT.

### b) Functionality
- The MediFlow web application will:
  - Facilitate the efficient analysis of OCT examinations.
  - Provide tools for automated data extraction, analysis, and process automation.
  - Offer features such as unified data presentation and advanced analytics to aid clinical decision-making.

### c) Application and Benefits
- **Application**: MediFlow will be used by ophthalmologists to process and analyze tomographic imaging data. It will serve as a centralized platform for reviewing and consolidating exam results.
- **Benefits**:
  - Reduces the time required for data review.
  - Minimizes manual data entry errors.
  - Provides a comprehensive view of patient information.
  - Enhances diagnostic accuracy and clinical workflow.
  - Contributes to better patient outcomes.

### d) Consistency with Higher-Level Specifications
- The scope described here is aligned with the high-level objectives outlined in the system requirements specification, focusing on optimizing ophthalmologists' workflows and improving the efficiency of data management and analysis.

## 1.3 Product Overview

### 1.3.1 Product Perspective
MediFlow is an integral part of a larger healthcare system aimed at improving the efficiency and accuracy of medical diagnostics. As a component within this system, it interacts with various other subsystems and software applications to ensure smooth and effective operation.

**a) System interfaces:**  
MediFlow interfaces with existing electronic health record (EHR) systems, allowing seamless data exchange between the tomographic exam results and patient medical histories.

**b) User interfaces:**  
The software will feature a user-friendly web interface tailored for ophthalmologists, with intuitive navigation, customizable dashboards, and detailed data visualization.

**c) Hardware interfaces:**  
MediFlow is compatible with standard medical imaging devices, particularly those used in ophthalmology. It will interface directly with tomographic machines to extract and process data.

**d) Software interfaces:**  
The software integrates with medical databases, image processing software, and other diagnostic tools, ensuring that all necessary data can be accessed and utilized within the MediFlow platform.

**e) Communications interfaces:**  
MediFlow supports secure communication protocols for transmitting sensitive medical data between the software, medical devices, and other healthcare systems.

**f) Memory:**  
The software is designed to operate efficiently within the memory constraints of modern server environments, ensuring quick access to large datasets typical of medical imaging.

**g) Operations:**  
MediFlow will be deployed in clinical environments with high reliability and uptime requirements. It will include features for routine maintenance, data backup, and recovery.

**h) Site adaptation requirements:**  
The software will be adaptable to different clinical settings, allowing customization based on the specific needs of each clinic or hospital, including language preferences, data formats, and integration with local healthcare systems.
### 1.3.2 Product Functions
MediFlow's primary functions include an integrated examination pipeline with analysis and visualization of exam data, automatic sending of exam analysis to patients in the appropiate format. It will also contain data extraction from tomographic machines and integration with patient records. The software is designed to support exam analysis in ophthalmology by providing a comprehensive toolset for managing and interpreting tomographic exam results.

### 1.3.3 User Characteristics

* **Ophthalmologist:** is the user that will interact the most with the system. Is a person with high educational level (graduate education). They have a lot of experience with the exams that are going to be analyzed. May require a short learning curve to use the system, but it should be easy enough to help this user with their daily tasks. No particular disabilities are expected from this type of user.

* **Admin user:** may be an ophthalmologist as well or someone from the Clinic's administrative staff. Usually will be a person with a high educational level (bachelor's degree or above). Should have a good experience using administrative technologies. May or may not have experience analyzing the exams, but should know the basics (e.g. what is it for, who may need this exam, etc.). No particular disabilities are expected from this type of user.

### 1.3.4 Limitations

**a) Regulatory policies:** in case our software requires approval from INVIMA it must comply with Resolution 2003 of 2014, which establishes guidelines for medical devices approval, including medical software. The ISO 13485 regulation is an international norm for quality assurance of medical devices. There are also some more general regulations that are not specific for medical devices, but our software might need to comply too, such as Law 9 of 1979 and Decree 4725 of 2005.

**b) Hardware limitations:** the user needs a device that can connect to the internet (since the product is a web page), keyboard and mouse to navigate and interact with the web page.

**c) Interfaces to other applications:** the system may need to communicate with other devices (such as the examination device and the Clinic's server). No graphical interface is needed for this since it should be performed on the back end.

**d) Parallel operation:** the system may need to be usable by many users at the same time, thus concurrency may be a limitation on the server in which the web page is stored.

**e) Audit functions:** the system may need to audit critical data to perform the data analytics requirements, specially patient information data and the exam data.

**f) Control functions:** the admin user should be able to control other users and data stored in the database.

**g) Signal handshake protocols:** our system will need a handshake protocol (HTTPS) to communicate with the database. It may need other protocols in case of connection with the Clinic's server or with other medical devices.

**h) Quality requirements:** the system must be secure, because it deals with sensitive data of patients. It must be reliable, to ensure no delays in medical attention. It should be available during the working hours of the ophthalmologists.

**i) Criticality of the application:** the application will save time to the implied parties but it should not be critical for the ophthalmologists work. In case of failure of the system there should be a contingent plan to carry out the exams' assessments.

**j) Safety and security considerations:** patients' sensitive data should be protected and be safely stored. The system should ensure adequate protocols for data handling (e.g. hashing and salting confidential data).

**k) Physical/mental considerations:** the user should be able to physically/mentally use a computer and navigate the web.

## 1.4 Definitions

* **Ophthalmology:** a branch of medical science dealing with the structure, functions, and diseases of the eye.

* **Ophthalmologist:** a physician who specializes in ophthalmology.

* **Optical Coherence Tomography (OCT):** A non-invasive imaging test. It uses light waves to take cross-section pictures of the eye. It is able to show the retina’s, optic nerve and other parts of the eye´s distinctive layers. This allows the ophthalmologist to map and measure their thickness, and detect irregularities.

* **Clinic:** a facility (as of a hospital) for diagnosis and treatment of outpatients.

* **Outpatient:** a patient who is not hospitalized overnight but who visits a hospital, clinic, or associated facility for diagnosis or treatment.

* **Patient:** an individual awaiting or under medical care and treatment.

* **Exam:** the act of looking at or considering something carefully in order to discover something, especially a medical examination of part of your body.

* **Admin:** short for administration: arrangements and tasks needed to control the operation of a plan, an organization, a person's activities, etc.

* **Log:** a record of performance, events, or day-to-day activities.

* **Interface:** the place at which independent and often unrelated systems meet and act on or communicate with each other.

# 2. References

Our software seeks to save time to ophthalmologist and patients, making a rather manual process more automatic. This will make the process of analyzing and sending OCT results to patients quicker and more organic, allowing to increase the productivity of the clinic as well.
Resources used to write this deliverable include:
* Ministerio de Salud y Protección Social. (2014). Resolución 2003 de 2014. Retrieved from https://www.minsalud.gov.co/Normatividad_Nuevo/Resoluci%C3%B3n%202003%20de%202014.pdf
* Congreso de Colombia. (1979). Ley 9 de 1979. Retrieved from https://www.minsalud.gov.co/Normatividad_Nuevo/LEY%200009%20DE%201979.pdf
* Ministerio de Salud y Protección Social. (2005). Decreto 4725 de 2005. Retrieved from https://www.minsalud.gov.co/sites/rid/Lists/BibliotecaDigital/RIDE/DE/DIJ/Decreto-4725-de-2005.pdf
* ICONTEC. (n.d.). Certificación ISO 13485: Sistema de gestión de calidad dispositivos médicos. Retrieved from https://www.icontec.org/eval_conformidad/certificacion-iso-13485-sistema-de-gestion-de-calidad-dispositivos-medicos/
* Turbert, D. (2023, 04-27) What Is Optical Coherence Tomography?. American Academy of Ophthalmology.
https://www.aao.org/eye-health/treatments/what-is-optical-coherence-tomography
* Merriam-Webster. (n.d.). Merriam-Webster dictionary. Retrieved from https://www.merriam-webster.com/
* https://simplicable.com/en/performance-requirements
* Alfie. (2024, July 9). Inputs and outputs in solutions (4.1.6): IB DP Computer Science notes. TutorChase. https://www.tutorchase.com/notes/ib/computer-science/4-1-6-inputs-and-outputs-in-solutions 

# 3. Specific Requirements

## 3.1 External Interfaces

## Inputs:
### Upload files

* **Description:** allow the ophthalmologist to upload medical exams, to be read by the doctor.

* **Source of input:** User(doctor/ophthalmologists) through user interface.

* **Relationships to other inputs/outputs:** Exam analysis and stores data.

* **Data formats:** PDF, image, text.

### Data field for exam interpretation:

* **Description:** allow the ophthalmologist to write an analysis or observations for each exam if it has not been analyzed. 

* **Source of input:** User(doctor/ophthalmologists) through user interface.

* **Relationships to other inputs/outputs:** creation of PDF and email sending. 

* Data formats: Text.

### User authentication:

* **Description:** validate the identity of the user before allowing use of the app. 

* **Source of input:** User 

* **Relationships to other inputs/outputs:** It is a necessary requisite to ensure proper security of the system, and prevent malicious actors from accessing critical patient data. 

* **Data formats:** Text.

### Add patients to be examined:

* **Description:** allow the ophthalmologist to add patients to the examination list. 

* **Source of input:** User(doctor/ophthalmologists) through user interface.

* **Relationships to other inputs/outputs:** Search functionality and exam analysis.

* **Data formats:** Text.

### Search patients:

* **Description: **allow the ophthalmologist to search for patients and their exam information, in a timely manner. 

* **Source of input:** User(doctor/ophthalmologists) through user interface.

* **Timing:** less than 3 seconds.

* **Relationships to other inputs/outputs:** patients list and data display.

* **Data formats:** Text.

## Outputs:
### Display exams on screen

* **Description:** Show the exams that have not been analyzed yet.

* **Source of output:** User interface.

* **Relationships to other inputs/outputs:** Upload files and analyze exams.

* **Data formats:** PDF, image, text.

### Create PDF with analyzed exam

* **Description:** generate a PDF with the exam results and interpretation.
* **Source of output:** downloadable file.
* **Relationships to other inputs/outputs:** upload files, exam analysis, and OCR.
* **Data formats:** PDF, image, text.

### Send results to patients via email

* **Description:** generate a PDF with the exam results and interpretation.
* **Source of output:** downloadable file.
* **Timing:** Within 10 seconds of receiving confirmation from the user.
* **Relationships to other inputs/outputs:** creation of PDF and user authentication.
* **Data formats:** email with attached file (PDF).

### Create a password for the PDF files

* **Description:** Protect PDF files with a password before emailing them to the patients.
* **Source of output:** PDF file.
* **Relationships to other inputs/outputs:** PDF file creation and email sending.
* **Data formats:** Text.

### Direct connection to the examination device

* **Description:** receive raw data from each patient’s exams directly from the device.
* **Source of output:** User interface.
* **Relationships to other inputs/outputs:** display exams on screen.
* **Data formats:** Exam data, PDF.

### Exam transcription

* **Description:** display exam transcription in an intuitive format to be checked by the doctor and sent to the patient.
* **Source of output:** Text file.
* **Relationships to other inputs/outputs:** upload files, exam analysis, and OCR.
* **Data formats:** Text.

### Automatically analyze exams with AI

* **Description:** analyze exams automatically with AI.
* **Source of output:** user interface and database.
* **Relationships to other inputs/outputs:** exam display and creation of PDF.
* **Data formats:** PDF files, graphs, text.

### Obtain analytics on utilization statistics

* **Description:** obtain usage analytics from the app and store them in a database to be used later.
* **Source of output:** user interface.
* **Relationships to other inputs/outputs:** all activities the user performs in the app.
* **Data formats:** graphs, text, tables.

### Automatically analyze exams with AI

* **Description:** analyze exams automatically with AI.
* **Source of output:** user interface and database.
* **Relationships to other inputs/outputs:** exam display and creation of PDF.
* **Data formats:** PDF files, graphs, text.

### Obtain analytics on utilization statistics

* **Description:** obtain usage analytics from the app and store them in a database to be used later.
* **Source of output:** user interface.
* **Relationships to other inputs/outputs:** all activities the user performs in the app.
* **Data formats:** graphs, text, tables.


## 3.2 Functions
* **FR-1**: After the Ophthalmologist logs in The MediFlow System shall display medical exams that have not been analyzed in high quality image format.

* **FR-2**: After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to write an analysis for each exam if the exam has not been analyzed, allowing the doctor to write observations on the exams. It must contain all features expected of a text editor such as bold, underline, etc.

* **FR-3**: After the Ophthalmologist logs in The MediFlow System shall provide the ophthalmologist with the ability to create a PDF file of the analyzed exam containing both the exam and the doctor’s analysis. The PDF must be created in less than 2 seconds and conform to the design guidelines set out by the client (clinic).

* **FR-4**: If the Ophthalmologist marks an exam as analyzed, The MediFlow System should send an email to the patient containing the previously generated PDF, within 10 seconds of receiving confirmation from the user.

* **FR-5**: The MediFlow System shall protect all emails that are sent to the patient with a password in a way that conforms to current Colombian regulations on personal medical data.

* **FR-22**: The MediFlow System could provide the ophthalmologist with the ability to search for patients and their exam information. Queries should take less than 3 seconds.

* **FR-7**: The MediFlow System must allow the ophthalmologist to upload medical exams in PDF or image format to be read by the doctor in the time and effort expected of a traditional file upload (three steps).

* **FR-8**: The MediFlow System should support user authentication that differentiates between roles with appropriate encryption.

* **FR-9**: The MediFlow System should support an admin user role that can create and delete new users.

* **FR-10**: The MediFlow System shall provide the ophthalmologist with the ability to add patients to the examination list.

* **FR-11**: The MediFlow System could allow the ophthalmologist to download files in a PDF or docx format to be saved and sent or modified, with a message indicating the task was completed successfully.

* **FR-12**: The MediFlow System shall obtain usage analytics in a database with adequate encryption.

* **FR-13**: The MediFlow System should display usage analytics in the interface in an organized and intuitive manner that clearly shows all relevant information at a glance.

* **FR-14**: The MediFlow System could be able to send and receive files from the clinic's server containing patient exams so that it has more direct access to the exams and processes that are done there. It should have an uptime of 80%.

* **FR-21**: After the Ophthalmologist logs in The MediFlow System won't have a tutorial that teaches the user how to use the web application, which should be easy enough to be completed in under 5 minutes, and 80% of users won't need to repeat the tutorial.

* **FR-16**: The MediFlow System won't be able to receive raw data from the examination device on each patient’s exam that is used for this specific exam (OCT) due to the difficulty in accessing that information.

* **FR-17**: The MediFlow System could display exam transcription in an intuitive format to be checked by the doctor and sent to the patient with all the correct information and interpretation of the exam.

* **FR-18**: The MediFlow System could carry out OCR (Optical Character Recognition) on a PDF file to allow the exam to be transcribed with all the correct information and interpretation of the exam.

* **FR-19**: The MediFlow System could store labeled data on exams to train an artificial intelligence system, ensuring the data is relevant and correct.

* **FR-20**: The MediFlow System won't automatically analyze exams with AI to a high accuracy. (It is not likely due to the difficulty of this and the extent of the project.)

## 3.3 Usability Requirements

* **UR-1**: Every feature that the user can carry out must be accessible in a maximum of five clicks after login.

* **UR-2**: The system must be easy to learn, so that more than 80% of users can figure out how to use it without outside help.

* **UR-3**: The system must be resilient to error, forcing users to confirm on all actions that will cause permanent change.

* **UR-4**: The system must rank as a better way to analyze Optical Coherence Tomographies than alternatives for more than 70% of ophthalmologists surveyed.

* **UR-5**: The system must enable ophthalmologists to increase the number of exams they are able to analyze per time period by 20%.


## 3.4 Performance Requirements

* **PR-1**: The MediFlow system must be able to carry out all features that require processing (creation of PDF file, sending emails, etc) in under 5 seconds.

* **PR-2**: The MediFlow system must be able to carry out all features relating to the user interface (navigation, loading the next exam, etc) in a way that is fluid and fast (less than 1.5 seconds after a click).

* **PR-3**: The MediFlow system must be able to concurrently handle usage by 50 ophthalmologists with 100 exams per user.

* **PR-4**: The MediFlow system must appropriately encrypt all sensitive data stored in the database, such as names, passwords, ID numbers, etc.

* **PR-5**: The failure rate for exam analysis in the MediFlow system must be less than 10%.

* **PR-6**: The system should be available 95% of the times it is needed.

## 3.5 Logical Database Requirements

1. The database should store information on the ophthalmologist, including id, name, email, hashed password and medical license, to be used for authentication purposes, and to determine the exams assigned to the ophthalmologist. The ophtalmologist id will be the primary key.

2. The database should store information on the patient, including id, first name, last name, email,  phone number, gender, date of birth, age, address, and health insurance data. This information shall be used to enable the analysis of the user´s exams. The patient id will be the primary key.

3. The database should include information on the different clinics where examinations take place, storing the name, address, and phone number. Each ophthalmologist should be related to one or more clinics where they work. The name and address shall be the primary keys.

4. The database should contain information on the exam data, such as exam id, date, a file with the exam results, and a file with the analyzed exam.  The exam should be related both to the patient it belongs to, and the doctor that is in charge of analyzing it. The exam id will be the primary key.

5. The database must comply with the 3rd normal form, to prevent redundancy in the data, and ensure integrity. All data must be retained for the time period specified by Colombian law.

## 3.6 Design Constraints

1. The MediFlow system shall conform to all Colombian regulations on medical personal data handling such as the Resolution 2003 of 2014, ISO 13485 and others such as the Law 9 of 1979 and Decree 4725 of 2005.

2. The MediFlow system must receive exams on PDF format, and create the analyzed exam document using the design determined by the clinic.

3. The MediFlow system must work with the data and limitations of the examination apparatus to generate automated conclusions. If the system connects to the examination apparatus, it is limited by the manufacturers on the data it can obtain.  

# 4. Video
https://youtu.be/LPeDl9Eg3Yw