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
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/MATEOP~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/MATEOP~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{border:.5pt solid windowtext;}
.xl64
	{color:white;
	font-weight:700;
	border:.5pt solid windowtext;
	background:#2F75B5;
	mso-pattern:black none;}
.xl65
	{font-weight:700;
	text-align:center;
	border:.5pt solid windowtext;
	background:#BDD7EE;
	mso-pattern:black none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Ophthalmologist |   | Patient |   | User |   | Clinic |   | Exam
-- | -- | -- | -- | -- | -- | -- | -- | --
Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description
id_ophthalmologist | Integer | A consecutive number   to identify each ophthalmologist |   | id_patient | Integer | A consecutive number   to identify each patient |   | id_user | Integer | A consecutive number   to identify each user |   | id_clinic | Integer | A consecutive number   to identify each clinic |   | id_exam | Integer | A consecutive number   to identify each clinic
name | String | Ophthalmologist's   name |   | name | String | Patient's name |   | username | String | Username linked to   the user's account |   | name | String | Clinic's name |   | exam_date | Date | Date on which the   exam was performed
last_name | String | Ophthalmologist's   last name |   | last_name | String | Patient's last name |   | password | String | User's password. This   field is hashed |   | logo_path | String | Path to the clinic's   logo image |   | result_analysis | String | Text of the result   analysis written by the ophthalmologist
email | String | Ophthalmologist's   email address |   | identification | String | Patient's   identification number |   | user_type | String | Type of user, which   can be administrator or ophthalmologist |   | clinic_email | String | Clinic's email   address |   | is_analyzed | Boolean | A flag to determine   if an exam is analyzed or not
medical_license | String | Ophthalmologist's   medical license number |   | email | String | Patient's email   address |   |   |   |   |   | email_body | String | A text to add to   emails sent to patients. This text changes based on the clinic |   | analysis_date | Date | Date on which the   exam was analyzed
specialty | String | Ophthalmologist's   specialty or subespecialty |   | age | Integer | Patient's age |   |   |   |   |   |   |   |   |   | id_exam_type | Integer | Foreign key to the   Exam_type table
id_user | Integer | Foreign key to the   User table |   | date_of_birth | Date | Patient's date of   birth |   |   |   |   |   |   |   |   |   | id_device | Integer | Foreign key to the   Device table
id_clinic | Integer | Foreign key to the   Clinic table |   | gender | Character | A single character   ('M' or 'F') detailing the patient's gender |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   | health_insurance | String | Name of the patient's   health insurance |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Logs |   | Patient_to_phone |   | Phone |   | Patient_to_address |   | Address
Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description
id_logs | Integer | A consecutive number   to identify each log |   | id_patient_to_phone | Integer | A consecutive number   to identify each relationship patient-phone |   | id_contact | Integer | A consecutive number   to identify each phone |   | id_patient_to_address | Integer | A consecutive number   to identify each relationship patient-address |   | id_address | Integer | A consecutive number   to identify each address
date | Date | Date on which an   operation is performed |   | id_patient | Integer | Foreign key to the   Patient table |   | phone_number | String | Patient's phone   number |   | id_patient | Integer | Foreign key to the   Patient table |   | address | String | Patient's address
operation | String | Description of the   operation performed. This is used as an audit trail |   | id_contact | Integer | Foreign key to the   Phone table |   |   |   |   |   | id_address | Integer | Foreign key to the   Address table |   |   |   |  
id_user | Integer | Foreign key to the   User table |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Examination_process |   | Exam_to_file |   | File |   | Exam_type |   | Device
Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description |   | Variable | Type | Description
id_examination | Integer | A consecutive number   to identify each examination process |   | id_exam_file | Integer | A consecutive number   to identify each relationship exam-file |   | id_file | Integer | A consecutive number   to identify each exam file |   | id_exam_type | Integer | A consecutive number   to identify each exam type |   | id_device | Integer | A consecutive number   to identify each device
id_exam | Integer | Foreign key to the   Exam table |   | id_file | Integer | Foreign key to the   File table |   | file_name | String | Name of the exam's   file |   | exam_type | Integer | Type of exam (e.g.,   optic nerve, macula, and so on) |   | device_name | String | Name of the device   used to perform the exam
id_ophthalmologist | Integer | Foreign key to the   Ophthalmologist table |   | id_exam | Integer | Foreign key to the   Exam table |   |   |   |   |   |   |   |   |   |   |   |  
id_patient | Integer | Foreign key to the   Patient table |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  



</body>

</html>

# 2. Corporate Image

## Color Palette
![image](https://github.com/user-attachments/assets/97bc592b-42b8-473c-b077-07c9406bece0)

## Slogan

Automatización que mejora tu visión

## Logo
![image](https://github.com/user-attachments/assets/2eba7e6b-6d55-4743-a655-9e549fe0c42b)

## Screenshots

# 3. Video


