
# ClinicQ
## Smart Appointment and Queue Management System

## Academic Submission Edition

For installation and configuration, follow SETUP.txt.

Personal credentials and private database records have been
excluded from this version. Live Gmail communication is
disabled by default and can be configured using the
evaluator's own Google OAuth credentials.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Django](https://img.shields.io/badge/Django-5.2-green)
![Database](https://img.shields.io/badge/Database-SQLite-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-teal)
![Project](https://img.shields.io/badge/Project-CSE495-orange)

---

## 1. Project Overview

ClinicQ is a web-based appointment and queue management system
designed for small private specialist clinics.

The system digitalizes patient registration, appointment booking,
doctor scheduling, queue management, consultation reporting,
payment collection and clinic administration.

ClinicQ provides four dedicated user portals to coordinate clinic
operations through a centralized platform.

The system has been developed as an academic project for CSE495
at East West University.

---

## 2. Project Objectives

- Simplify patient appointment booking.
- Reduce dependency on manual appointment management.
- Improve patient queue organization.
- Reduce missed appointments through email notifications.
- Improve coordination between doctors and receptionists.
- Maintain centralized consultation and payment records.
- Support clinic management through performance analytics.
- Improve the overall patient experience.

These objectives represent intended benefits. Actual improvements
require evaluation through a real-world clinic pilot.

---

## 3. User Roles and Features

### 3.1 Patient

- Patient registration and authentication.
- Automatically generated usernames.
- Personal profile management.
- Doctor search by name and specialty.
- View doctor visiting schedules and charges.
- Request appointments.
- Receive appointment confirmation and serial numbers.
- Request appointment cancellation.
- Track live queue status.
- View published consultation reports.
- Submit service feedback.
- Receive email notifications.

### 3.2 Clinic Assistant / Receptionist

- Register and manage patient accounts.
- Search patients by name and phone number.
- Search and manage doctors.
- Create doctor accounts with owner authorization.
- Book appointments on behalf of patients.
- Approve or reject appointment requests.
- Assign appointment serial numbers automatically.
- Process appointment cancellation requests.
- Create and manage doctor visiting schedules.
- Review schedule modification and cancellation requests.
- Manage daily patient queues.
- Record patient arrival and absence.
- Complete consultation records.
- Record consultation payments.
- Generate and print payment receipts.
- View Gmail inbox and reply to emails.
- Monitor automated email notifications.

### 3.3 Doctor

- View professional profile.
- View daily appointments.
- Access assigned patient histories.
- View approved visiting schedules.
- Request new visiting sessions.
- Request schedule modifications.
- Request schedule cancellations.
- Manage consultation charges through approved requests.
- Prepare patient consultation reports.
- Save report drafts.
- Publish consultation reports.

### 3.4 Clinic Owner

- Manage receptionist accounts.
- Manage doctor accounts.
- Manage patient accounts.
- Grant or revoke doctor creation permissions.
- Monitor consultation fee collections.
- Analyze appointment statistics.
- Monitor doctor capacity utilization.
- Review queue performance.
- Monitor system activity.
- Analyze patient feedback and satisfaction.

### 3.5 System Administrator

- Access Django Administration.
- Manage database records.
- Manage system-level user accounts.
- Inspect application models.
- Perform administrative maintenance.

---

## 4. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.11 |
| Backend Framework | Django 5.2 |
| Frontend | HTML5, CSS3, JavaScript |
| Template Engine | Django Template Language |
| Database | SQLite3 |
| Authentication | Django Authentication |
| Database Access | Django ORM |
| Email Integration | Gmail API |
| Email Authorization | Google OAuth 2.0 |
| Testing | Django Test Framework |
| Development Environment | Visual Studio Code |
| Operating Environment | Windows |

---

## 5. System Architecture

ClinicQ follows Django's Model-View-Template (MVT)
architecture.

```text
Patient / Receptionist / Doctor / Owner
                  |
                  v
          Web Browser Interface
                  |
                  v
             Django URLs
                  |
                  v
            Django Views
                  |
                  v
      Business Logic and Validation
                  |
                  v
             Django ORM
                  |
                  v
            SQLite Database

        Django Application
                  |
                  v
              Gmail API
                  |
                  v
         Email Notifications
```

### Architecture Components

- Models: Define database structure and relationships.
- Views: Process requests and enforce business rules.
- Templates: Present role-specific user interfaces.
- Services: Handle appointment, queue and notification logic.
- Middleware: Provides additional response security.
- Database: Stores persistent application records.
- Gmail API: Supports email notifications and communication.

---

## 6. Project Directory Structure

```text
ClinicQ/
|
|-- accounts/
|   |-- models.py
|   |-- forms.py
|   |-- views.py
|   |-- staff_forms.py
|   |-- staff_views.py
|   |-- username_services.py
|   |-- booking_safeguards.py
|   |-- test_security.py
|
|-- appointments/
|   |-- models.py
|   |-- services.py
|   |-- assistant_booking_views.py
|   |-- cancellation_services.py
|
|-- clinicq/
|   |-- settings.py
|   |-- secure_settings.py
|   |-- security_middleware.py
|   |-- db_tools.py
|   |-- urls.py
|   |-- wsgi.py
|   |-- asgi.py
|
|-- communication/
|   |-- Gmail integration
|   |-- Email notification services
|   |-- Inbox management
|
|-- dashboard/
|   |-- views.py
|   |-- analytics.py
|   |-- owner_views.py
|
|-- doctors/
|   |-- models.py
|   |-- forms.py
|   |-- schedule_views.py
|   |-- review_views.py
|   |-- direct_schedule_views.py
|   |-- schedule_cancellation.py
|   |-- report_views.py
|
|-- patients/
|
|-- queue_management/
|
|-- finance/
|
|-- feedback/
|
|-- static/
|   |-- css/
|       |-- style.css
|       |-- clinicq-ui.css
|
|-- templates/
|   |-- base.html
|   |-- home.html
|   |-- dashboard.html
|   |-- accounts/
|   |-- assistants/
|   |-- doctors/
|   |-- patients/
|   |-- finance/
|   |-- feedback/
|   |-- owner/
|
|-- venv/
|-- db.sqlite3
|-- manage.py
|-- start_clinicq.ps1
|-- README.md
```

The directory listing shows the main application components.
Additional tests, migrations and supporting modules are included
in the actual project.

---

## 7. Application Modules

| Module | Responsibility |
|---|---|
| Accounts | Authentication and user management |
| Patients | Patient profiles and patient services |
| Doctors | Doctor profiles, schedules and reports |
| Appointments | Booking, approval and cancellation |
| Queue Management | Serial tracking and consultation progress |
| Finance | Payments, receipts and collection summaries |
| Communication | Gmail integration and notifications |
| Feedback | Patient ratings and comments |
| Dashboard | Role-based dashboards and analytics |
| ClinicQ Core | Configuration, routing and security |

---

## 8. Database Design

ClinicQ uses a relational SQLite database.

### Main Database Tables

| Table | Description |
|---|---|
| accounts_user | User accounts |
| doctors_specialty | Medical specialties |
| doctors_doctorprofile | Doctor information |
| doctors_doctorschedule | Approved visiting sessions |
| doctors_schedulerequest | Schedule requests |
| appointments_appointment | Appointment records |
| appointments_appointmentnotification | Email notifications |
| finance_payment | Consultation payments |
| doctors_patientreport | Consultation reports |
| feedback_patientfeedback | Patient feedback |

### Major Database Relationships

- One doctor belongs to one medical specialty.
- One doctor can have multiple visiting schedules.
- One visiting schedule can have multiple appointments.
- One patient can request multiple appointments.
- One appointment can have multiple notification types.
- One appointment can have at most one payment record.
- One appointment can have at most one consultation report.
- One completed appointment can have at most one feedback record.

Database constraints and application validation help maintain
data integrity and prevent conflicting records.

---

## 9. Important Business Rules

### 9.1 Automatic Username Generation

Usernames follow a role-specific numbering pattern.

| Role | Username Pattern |
|---|---|
| Patient | patient1, patient2, patient3 |
| Doctor | doctor1, doctor2, doctor3 |
| Receptionist | assistant1, assistant2, assistant3 |
| Owner | owner1, owner2, owner3 |

Patient, doctor and receptionist creation forms automatically
generate usernames.

The username field is visible but cannot be edited during creation.

The numbering service also supports owner usernames, although owner
accounts are currently managed through system administration.

Existing usernames are preserved.

### 9.2 Appointment Capacity

Each doctor can serve a maximum of six patients per hour.

The capacity is calculated using:

```text
Capacity = Floor(Visiting Duration in Minutes / 10)
```

Examples:

| Visiting Duration | Maximum Patients |
|---|---:|
| 30 minutes | 3 |
| 1 hour | 6 |
| 1.5 hours | 9 |
| 2 hours | 12 |
| 3 hours | 18 |

Pending requests do not reserve appointment capacity.
Capacity is checked again during approval.

### 9.3 Appointment Status

ClinicQ supports the following appointment statuses:

- PENDING
- CONFIRMED
- REJECTED
- CANCEL_REQUESTED
- CANCELLED
- COMPLETED
- ABSENT

Serial numbers are assigned when appointments are confirmed.

Duplicate active bookings for the same patient and visiting
session are prevented.

### 9.4 Doctor Scheduling

- Doctors may have multiple sessions on the same date.
- Visiting sessions cannot overlap.
- Doctors request schedule creation, modification or cancellation.
- Receptionists review and approve schedule requests.
- Started or past schedules cannot be modified or cancelled.
- Doctor schedule modifications and cancellations are blocked
  when protected appointments exist.
- Eligibility is checked again during request approval.
- Cancelled schedules become inactive rather than being deleted.

### 9.5 Payment Management

- Consultation charges are recorded with appointments.
- Payments are linked to individual appointments.
- Duplicate payments are prevented.
- Payment receipts can be generated and printed.

Supported payment methods:

- Cash
- bKash
- Nagad
- Card
- Bank Transfer

The system records payments. It does not directly process online
financial transactions through a payment gateway.

### 9.6 Consultation Reports

- Doctors prepare reports for completed consultations.
- Reports can be saved as drafts.
- Patients can access their own published reports.
- Unauthorized access to consultation reports is restricted.
- Email notifications do not contain detailed clinical information.

### 9.7 Patient Feedback

Patients can evaluate:

- Doctor service
- Receptionist service
- Waiting time
- Overall satisfaction

Each rating uses a five-point scale.

Feedback is linked to a completed appointment.

---

## 10. Installation and Setup

### Prerequisites

- Python 3.11
- Visual Studio Code
- Windows PowerShell
- Internet connection for Gmail integration
- Google Cloud OAuth credentials for Gmail API access

### Step 1: Open the Project

Open the ClinicQ directory in Visual Studio Code.

Example project location:

```powershell
cd E:\ClinicQ
```

### Step 2: Create a Virtual Environment

For a new installation:

```powershell
python -m venv venv
```

Activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

Skip environment creation if the project already has a
working virtual environment.

### Step 3: Install Dependencies

Install the project's dependencies using:

```powershell
pip install -r requirements.txt
```

The requirements.txt file should be generated from the
working ClinicQ environment before distributing the project.

To generate it:

```powershell
python -m pip freeze > requirements.txt
```

### Step 4: Apply Database Migrations

```powershell
python manage.py migrate
```

Do not delete an existing populated database.

Back up existing database records before applying migrations.

### Step 5: Create Administrator Account

For a fresh installation without an administrator:

```powershell
python manage.py createsuperuser
```

Follow the instructions to provide the required credentials.

Skip this step if an administrator already exists.

### Step 6: Check Django Configuration

```powershell
python manage.py check
```

---

## 11. Running ClinicQ

For the configured installation, ClinicQ provides a PowerShell
startup script that restores the Gmail and security settings.

```powershell
cd E:\ClinicQ
.\start_clinicq.ps1
```

If PowerShell blocks the startup script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\start_clinicq.ps1
```

### Application URLs

| Application | URL |
|---|---|
| ClinicQ Homepage | http://127.0.0.1:8000/ |
| Login | http://127.0.0.1:8000/login/ |
| Dashboard | http://127.0.0.1:8000/dashboard/ |
| Django Administration | http://127.0.0.1:8000/admin/ |

Keep the terminal running while using ClinicQ.

To stop the server:

```text
Ctrl + C
```

After restarting the computer, execute the startup script again.

---

## 12. Gmail API Integration

ClinicQ integrates Gmail API for:

- Appointment confirmation emails.
- Appointment rejection emails.
- Appointment cancellation emails.
- Consultation report availability notifications.
- Gmail inbox access.
- Replies and email composition.
- Notification status monitoring.

### Required Gmail API Configuration

1. Create a Google Cloud project.
2. Enable Gmail API.
3. Configure the OAuth consent screen.
4. Create Desktop Application OAuth credentials.
5. Store the downloaded OAuth credentials in the private
   ClinicQ Gmail configuration directory.
6. Authorize the Gmail account.

### Gmail Configuration Directory

```text
%LOCALAPPDATA%\ClinicQ\gmail\
```

The directory contains private authorization files:

```text
credentials.json
token.json
```

These files must not be shared or uploaded to a public repository.

### Authorize Gmail

```powershell
python manage.py authorize_gmail
```

### Test Gmail Delivery

```powershell
python manage.py test_gmail_api --to "$env:CLINICQ_EMAIL_USER" --live
```

Gmail authorization may need to be renewed if the OAuth token
expires or is revoked.

The startup script configures Gmail integration automatically
for the existing local installation.

Never retry synthetic demonstration notifications addressed to
invalid email accounts.

---

## 13. Security Features

ClinicQ includes the following security mechanisms:

- Django password hashing.
- Role-based access control.
- Authentication-protected pages.
- Cross-user record access restrictions.
- CSRF protection.
- POST-only sensitive operations.
- Session cookie protection.
- Clickjacking protection.
- Sensitive-response cache prevention.
- Account activation and deactivation.
- Database transaction management.
- Input validation.
- Secure local settings configuration.
- Environment-based secret key configuration.

### Secret Key

The configured local installation stores its secret key in:

```text
%LOCALAPPDATA%\ClinicQ\secret_key.txt
```

For a fresh installation, generate a private secret key:

```powershell
$dir = Join-Path $env:LOCALAPPDATA "ClinicQ"
New-Item -ItemType Directory -Path $dir -Force | Out-Null
$key = Join-Path $dir "secret_key.txt"

if (-not (Test-Path $key)) {
    python -c "import secrets; print(secrets.token_urlsafe(64))" |
        Set-Content -Path $key -Encoding ascii
}
```

Do not publish secret keys, passwords, OAuth credentials,
authorization tokens or private database backups.

### Deployment Security

The current system is configured for local academic demonstration.

Public deployment would require HTTPS, secure cookies, production
hosting, login rate limiting and further security assessment.

Django's development server must not be used for production hosting.

---

## 14. Database Management

### Check Database Integrity

```powershell
python -m clinicq.db_tools check
```

This command verifies:

- SQLite database integrity.
- Foreign-key relationships.
- Required database tables.
- Database record counts.

### Create Database Backup

```powershell
python -m clinicq.db_tools backup
```

Backups are stored in:

```text
%LOCALAPPDATA%\ClinicQ\backups\
```

### Test Database Recovery

```powershell
$backup = Get-ChildItem "$env:LOCALAPPDATA\ClinicQ\backups" -Filter "*.sqlite3" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1

python -m clinicq.db_tools restore-test "$($backup.FullName)"
```

The recovery test verifies the backup without replacing
the live database.

Keep additional private backups on a separate storage device.

---

## 15. Software Testing

ClinicQ uses Django's automated testing framework.

Testing covers:

- User registration and authentication.
- Automatic username generation.
- Role-based access control.
- Patient and doctor management.
- Appointment booking.
- Duplicate booking prevention.
- Appointment capacity validation.
- Appointment cancellation.
- Schedule creation and modification.
- Schedule cancellation.
- Queue management.
- Payment recording.
- Gmail notification handling.
- Consultation reports.
- Patient feedback.
- Owner analytics.
- Security and unauthorized access prevention.

### Run All Tests

Disable live email delivery before running automated tests:

```powershell
$env:CLINICQ_EMAIL_MODE = "console"
$env:CLINICQ_AUTO_SEND_CONFIRMATIONS = "false"
$env:CLINICQ_AUTO_SEND_OUTCOMES = "false"
$env:CLINICQ_AUTO_SEND_REPORT_NOTICES = "false"
$env:CLINICQ_GMAIL_INBOX_ENABLED = "false"

python manage.py test
```

### Run Security Tests

```powershell
python manage.py test accounts.test_security
```

### Run Username Generation Tests

```powershell
python manage.py test accounts.test_generated_usernames
```

### Run Assisted Booking Tests

```powershell
python manage.py test appointments.test_assistant_booking
```

### Run Schedule Cancellation Tests

```powershell
python manage.py test doctors.test_schedule_cancellation
```

Restart ClinicQ using start_clinicq.ps1 to restore live Gmail
configuration after testing.

Automated test results should be recorded separately as
project evaluation evidence.

---

## 16. Typical System Workflow

```text
Patient Registration
        |
        v
Doctor Search
        |
        v
Appointment Request
        |
        v
Receptionist Approval
        |
        v
Serial Number Assignment
        |
        v
Email Confirmation
        |
        v
Live Queue Tracking
        |
        v
Patient Arrival
        |
        v
Doctor Consultation
        |
        v
Consultation Completion
        |
        +------------------+
        |                  |
        v                  v
Payment Recording    Consultation Report
        |                  |
        v                  v
Payment Receipt      Patient Access
        |                  |
        +--------+---------+
                 |
                 v
          Patient Feedback
                 |
                 v
           Owner Analytics
```

---

## 17. User Interface

ClinicQ provides:

- Responsive homepage.
- Login and registration pages.
- Dedicated role-based dashboards.
- Searchable account management.
- Doctor schedule management.
- Live queue monitoring.
- Payment receipt printing.
- Consultation report viewing.
- Performance analytics.
- Feedback visualization.
- Status indicators.
- Form validation messages.
- Mobile-friendly layouts.

The interface uses a consistent teal-based healthcare theme
with locally embedded SVG icons.

---

## 18. Current Limitations

- Designed for single-clinic operation.
- SQLite is used for local database storage.
- Gmail integration requires internet access.
- Gmail OAuth authorization may require renewal.
- No SMS notification service is currently implemented.
- No integrated online payment gateway.
- Queue waiting times are estimates.
- No automated medical diagnosis.
- No dedicated mobile application.
- Not yet validated through a real-world clinical deployment.
- Additional security controls are required for public hosting.

---

## 19. Future Enhancements

Potential future improvements include:

- Multi-clinic support.
- PostgreSQL database integration.
- SMS and mobile notifications.
- Online payment gateway integration.
- Automated appointment reminders.
- Advanced queue prediction.
- Doctor performance visualization.
- Mobile application development.
- Bengali language support.
- Multi-factor authentication.
- Automated encrypted database backups.
- Cloud deployment.

These enhancements are outside the current implementation scope.

---

## 20. Project Status

ClinicQ's major functional modules have been implemented,
including all four user portals, Gmail integration, database
management and security-related features.

The project is undergoing final acceptance testing and
documentation for academic submission.

The database contains synthetic demonstration records for
evaluating the implemented functionality.

Synthetic records must not be interpreted as actual patient
information or evidence of real-world clinical effectiveness.

---

## 21. Academic Information

Project Title: ClinicQ - Smart Appointment and Queue Management System

Course: CSE495 - Project

Department: Computer Science and Engineering

University: East West University

Project Type: Academic Software Development Project

Version: 1.0.0

Year: 2026

---

## 22. Disclaimer

ClinicQ is developed for academic and software demonstration
purposes.

The application is not certified for production clinical use.
Consultation reports included in the demonstration database
are synthetic records and do not constitute medical advice.

Further testing, privacy assessment, security hardening and
clinical validation are required before real-world deployment.

---

## ClinicQ

Smart Appointments. Organized Queues. Connected Clinic Services.
