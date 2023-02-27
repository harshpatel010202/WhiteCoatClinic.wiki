## Document History 
| Version | When | Who | What |
| ------- | ---- | --- | ---- |
| 0.9 | 2023-01-25 | White Coat Clinic | Completed the initial draft |
| 1.0 | 2023-01-26 | White Coat Clinic | Edited and revised to complete the final version |

### Table of Contents
1.0 Product Overview <br>
2.0 Project Objectives <br>
3.0 Current System(s) <br>
4.0 Intended Users of the System <br>
5.0 Known interactions with systems within or outside the client organization <br>
6.0 Known constraints to development <br>
7.0 Project Schedule <br>
8.0 Project team <br>
9.0 Glossary of terms <br>

## 1.0 Product Overview
A number of improvements need to be made to our current electronic medical record (EMR) system, with the
following features being the most critical: <br><br>
● The current user interface displays a large number of components on the screen. <br>
● An excessive number of colours overwhelms the user visually. <br>
● The system has an unexploited high potential for automation. <br>
● The system lacks efficiency in some aspects like speed and redundant functionalities. <br>
The new system has to prioritize both the UI visual appeal and performance.

## 2.0 Project Objectives
This project focuses on improving the patient experience through the development of an online portal. The portal aims
to create new patient profiles, enhance the login user interface, and automate health record information. The
functionalities to be added or enhanced will include:<br><br>
● Creating new patient profiles.<br>
● Enhance the Login page UI.<br>
● Automated health record info updating.<br>
● Displaying upcoming tests/appointments.<br>
● Listing Schedule appointments.<br>
● Displaying prescriptions information and highlighting potential conflicts.<br>
● Supporting side notes functionalities.<br>
● Listing medical and family history.<br>
● Enhancing the patient health report functionality to support different formats for exporting.<br>

## 3.0 Current System(s)
OSCAR is the current EMR system that White Coat Clinic (WWC) uses. OSCAR is a Java Web application
first developed in 2001 for academic care clinics, and has since expanded into a widely used application
within the healthcare industry.<br><br>
OSCAR provides the following functionalities to WCC:<br>
● Cumulative Patient Profile (CPP)<br>
● Patient history<br>
● Progress notes<br>
● Forms<br>
● Documents<br>
● Consultations<br><br>
However, OSCAR also has the following known issues:<br>
● Cluttered, difficult-to-read interface<br>
● Buttons that don’t work or don’t carry out the intended action<br>
● Limited cloud functionality<br><br>
While OSCAR provides all functionalities required by WCC to operate, it is quickly becoming outdated and
unusable, which may endanger patient care.<br>

## 4.0 Intended users of the system
In the client organization or outside <br>
The primary intended users for the Electronic Health Record (EMR) system are as follows:<br>
1. Patients<br>
2. Doctors<br>
3. Laboratories<br>
4. Pharmacies<br><br>
The EMR system will be primarily utilized by patients as they will be able to manage their appointments and personal information via the web application, using their login credentials. Personal information will include but is not limited to, name, health number, phone number, email address, and occupation.<br>
Additionally, patients will have access to view their health reports, including blood reports, eye exam reports, vaccination reports, and many more.<br><br>
In addition, doctors will utilize the EMR system to promptly revise prescriptions and document crucial interactions with patients.<br><br>
Similarly, laboratories will employ the EMR system to swiftly update lab reports and meticulously document the complete medical health history of patients, including their family medical history. <br><br>
Likewise, pharmacies will take advantage of the EMR system to fulfill medication orders for patients based on the prescriptions provided by doctors.

## 5.0 Known interaction with systems within or outside the client organization

Although medical clinics stand independently from other medical facilities, the
information about the users is shared among the other health-oriented facilities. When
patients visit a doctor at a clinic, the doctor will look at their chart which may have
any current or old prescriptions, any lab test information, and past hospital visit
information. In order for the doctor to give the most informed consult, these pieces of
information are needed.<br><br>
If the system integrates with pharmacies, laboratories, and hospitals using the
patient’s unique identifier, their PHN, the information that they contain about every
patient can be automatically shared and updated within the EMR system even if the
other three systems may be completely separate. In order to make the process easier
for every person at the end of all of these four systems, the ideal approach would be
to have them all integrated with each other or at least just the EMR system.