# Hospital Management System — Group 01

This is a CodeIgniter 3 and MySQL academic prototype built for the IT Project Management hospital case study.

## Main functions

- Role-based login: Administrator, Ward Staff, Doctor, Nurse, Patient and QA
- Patient admission with gender/type and live bed-capacity validation
- Ward transfer and discharge
- Doctor teams with consultant and Grade 1 junior validation
- Treatment interaction tracking restricted to the assigned medical team
- Staff duty roster with double-booking and maximum-hours validation
- Ward, team and monthly occupancy reports
- Patient portal for current ward/team, admission history and doctors who treated the patient
- Doctor portal for assigned patients, treatment recording and personal roster
- User account management and audit logging

## Setup with XAMPP

1. Copy the `hms` folder to `C:\xampp\htdocs\`.
2. Start **Apache** and **MySQL** in XAMPP.
3. Open phpMyAdmin at `http://localhost/phpmyadmin`.
4. Import `database/hms_full.sql`.
5. Confirm `application/config/database.php` uses:
   - database: `hms_db`
   - username: `root`
   - password: blank by default
6. Confirm `application/config/config.php` has:
   - `$config['base_url'] = 'http://localhost/hms/';`
7. Open `http://localhost/hms/`.

## Demo accounts

| Role | Username | Password |
|---|---|---|
| Administrator | admin | Admin@123 |
| Ward Staff | wardstaff | Ward@123 |
| Doctor | doctor1 | Doctor@123 |
| Nurse | nurse1 | Nurse@123 |
| Patient | patient1 | Patient@123 |
| QA | qa | Qa@123 |

## Important scope note

The application records **who treated a patient and when**, but it does not replace an Electronic Medical Record system. Discharged patients are removed from active operational lists, while a restricted historical record remains for demonstration, reporting and audit purposes.

## Submission note

Read and understand the code, test every workflow on your own machine, and replace the sample data with your own demonstration data before presenting or submitting.


## Branding

A custom Hospital Management System logo has been added to the login page, navigation bar and browser tab. The editable SVG files are located in `assets/img/hms-mark.svg` and `assets/img/hms-logo.svg`.

## Login interface update

The login page uses the custom Hospital Management System logo, a responsive two-panel layout, accessible form labels, password visibility control, collapsible demo credentials, and session-ID regeneration after successful authentication.
