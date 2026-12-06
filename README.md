
# ClinicQ — Smart Appointment and Queue Management System

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Django](https://img.shields.io/badge/Django-5.2-green)
![Database](https://img.shields.io/badge/Database-SQLite-blue)
![Project](https://img.shields.io/badge/Course-CSE495-orange)
![Status](https://img.shields.io/badge/Status-Prototype_Completed-success)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

**Smart Appointments. Organized Queues. Connected Clinic Services.**

---

## Project Overview

ClinicQ is a web-based appointment and queue management system designed for small private specialist clinics.

The system aims to simplify appointment booking, organize patient queues, reduce dependency on manual records and improve coordination between patients, doctors, receptionists and clinic owners.

ClinicQ provides a centralized platform for managing appointments, visiting schedules, consultation reports, payments, email communication and clinic performance.

This project was developed as part of the CSE495 course at East West University, combining software development, IT project management, entrepreneurship and sustainability analysis.

---

## Project Objectives

- Simplify patient registration and appointment booking.
- Improve appointment scheduling and queue management.
- Reduce communication difficulties through email notifications.
- Prevent duplicate bookings and overbooking.
- Maintain organized patient and consultation records.
- Support clinic management through financial and performance analytics.
- Develop an affordable solution for small private clinics.

---

## System Features

| User Role | Major Features |
|---|---|
| Patient | Doctor search, appointment booking, cancellation, live queue tracking, consultation reports and feedback |
| Receptionist | Patient management, assisted booking, appointment approval, schedule management, queue operations and payment collection |
| Doctor | Daily appointments, patient history, schedule requests and consultation reports |
| Clinic Owner | Account management, financial summaries, appointment statistics, system monitoring and patient feedback |

### Additional Features

- Automatic role-based username generation.
- Automatic appointment serial assignment.
- Appointment capacity management.
- Gmail API integration.
- Payment recording and receipt generation.
- Role-based access control.
- Database integrity verification, backup and recovery testing.
- Responsive and user-friendly interface.

---

## System Workflow

Patient Registration → Doctor Selection → Appointment Request → Receptionist Approval → Serial Assignment → Live Queue Tracking → Consultation → Payment and Report → Patient Feedback

The clinic owner can monitor overall activities and performance through a dedicated management dashboard.

---

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python 3.11 |
| Backend Framework | Django 5.2 |
| Frontend | HTML5, CSS3, JavaScript |
| Database | SQLite3 |
| Architecture | Model-View-Template (MVT) |
| Email Service | Gmail API |
| Authorization | Google OAuth 2.0 |
| Testing | Django Test Framework |
| Project Management | WBS, Gantt Chart, PERT and CPM |
| Financial Analysis | Microsoft Excel |
| Development Environment | Visual Studio Code |
| Version Control | Git and GitHub |

---

## Repository Structure

This repository contains the software implementation and supporting academic submission materials.

| Directory | Description |
|---|---|
| [code](./code/) | Application source code and technical documentation |
| [report](./report/) | Final project report and calculation workbook |
| [slide](./slide/) | Final project presentation |

---

## Project Deliverables

### 1. Source Code

- [Download ClinicQ Source Code](./code/ClinicQ_Submission.zip)
- [Technical Documentation and Installation Instructions](./code/README.md)

The source-code package includes the Django application, database migrations, templates, static files, automated tests, dependency requirements and setup instructions.

### 2. Final Project Report

- [ClinicQ Final Project Report (PDF)](./report/ClinicQ_Final_Project_Report.pdf)

The report covers:

- Problem identification and stakeholder analysis.
- System architecture and technical alternatives.
- Business model and financial feasibility.
- Project scope, WBS and scheduling.
- PERT and critical path analysis.
- Budget and risk management.
- Sustainability and wider impacts.
- Ethical and professional responsibilities.
- Team contributions and final recommendation.

### 3. Calculation Workbook

- [ClinicQ Calculations (Excel)](./report/ClinicQ_Calculations.xlsx)

The workbook contains project scheduling, PERT calculations, budget estimation, cash-flow forecasts, break-even analysis, sensitivity analysis, sustainability calculations and individual contribution records.

### 4. Final Presentation

- [ClinicQ Final Presentation (PDF)](./slide/ClinicQ_Final_Presentation.pdf)

The presentation summarizes the project, implemented solution, technical decisions, financial feasibility, project management activities and final recommendation.

---

## Installation and Execution

1. Download and extract the ClinicQ source-code package.
2. Open the extracted project folder in Visual Studio Code.
3. Follow the instructions provided in `SETUP.txt`.
4. Create a Python virtual environment and install the required dependencies.
5. Initialize the database and create the required user accounts.
6. Run `.\start_clinicq.ps1` using PowerShell.

Once the application is running, open:

- **ClinicQ Website:** http://127.0.0.1:8000/
- **Django Administration:** http://127.0.0.1:8000/admin/

For detailed configuration, installation and troubleshooting instructions, refer to the [Technical README](./code/README.md).

---

## Security and Privacy

The academic submission edition is prepared without personal credentials, private patient records or original database backups.

- Django secret keys are configured separately.
- Personal Gmail credentials and OAuth tokens are not included.
- Live email communication is disabled by default.
- Gmail integration can be configured using the evaluator's own authorized account.
- Role-based access controls restrict unauthorized operations.

Only synthetic patient information should be used during demonstration and testing.

---

## Project Management and Financial Highlights

| Indicator | Estimated Result |
|---|---:|
| Planned Implementation Duration | 18 weeks |
| Proposed Pilot Duration | 4 weeks |
| Total Economic Budget | BDT 196,350 |
| Initial External Cash Cost | BDT 24,750 |
| Proposed Monthly Subscription | BDT 5,000 |
| Estimated Monthly Operating Cost | BDT 3,000 |
| Estimated Cash Payback Period | 13 months |
| Projected Three-Year Cash Surplus | BDT 47,250 |

These figures represent project planning estimates and financial forecasts, not actual expenditure or commercial earnings.

---

## Project Status

The local ClinicQ software prototype has been completed, including its four role-based portals, appointment management, queue operations, consultation reports, payment recording and supporting administrative features.

The project also includes financial models, project management analysis, software testing facilities and technical documentation.

Further customer validation, clinic approval and real-world pilot evaluation are required before commercial or clinical deployment.

---

## Project Team

| Name | Responsibility |
|---|---|
| **Nusrat Jahan** | **Project Manager — Overall planning, leadership, coordination and project integration** |
| Lamiya Akter | Technical Lead |
| Humayara Nahar Moumita | Customer and Stakeholder Lead |
| Sanjida Hossen Moly | Finance Lead |
| Sadia Mahbub | Sustainability Lead |

---

## Academic Information

**Course:** CSE495 — IT Project Management and Entrepreneurship

**Department:** Computer Science and Engineering

**University:** East West University

**Course Instructor:** Dr. Shamim H Ripon, Professor

**Year:** 2026

---

## Future Enhancements

- Multi-clinic support.
- SMS notifications and automated reminders.
- Online payment gateway integration.
- Advanced queue waiting-time prediction.
- Mobile application development.
- Bengali language support.
- Cloud deployment and enhanced security.

---

## Acknowledgement

We sincerely thank our respected course instructor, Dr. Shamim H Ripon, for his valuable guidance and support throughout the project.

This project has provided us with practical experience in software development, project planning, teamwork, financial analysis and entrepreneurship.

---
## License

The ClinicQ software source code is licensed under the MIT License.

Copyright (c) 2026 ClinicQ Project Team.

See the [LICENSE](./LICENSE) file for details.

The academic report, presentation, calculation workbook
and third-party materials are not covered by this
software license.

---
## Disclaimer

ClinicQ is developed for academic and demonstration purposes. It is not currently certified for production clinical use. Further security assessment, customer validation and operational testing are required before real-world deployment.

---

**ClinicQ | CSE495 | East West University | 2026**

*Smart Appointments. Organized Queues. Connected Clinic Services.*
