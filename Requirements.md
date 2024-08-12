## Requirement list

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

## Structured Requirement Template

https://eafit-my.sharepoint.com/:x:/g/personal/ealvarezz_eafit_edu_co/ETvNT8RtWYdBi1mkfijJcHMBl2VzrsE90e_pmdYNvgYENg?e=gvZLee
