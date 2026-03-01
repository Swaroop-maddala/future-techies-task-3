🏥 MedicarePro — Hospital Management System
A fully functional, responsive Hospital Management System built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies, no backend required. Just open the file in any browser and it works.

🌐 Live Demo

Open hospital-management.html directly in your browser — no server needed.


✨ Features
🏠 Home Page

Elegant landing page with animated glassmorphism login cards
Three separate portals: Patient, Doctor, and Admin
Login and Registration forms with confirmation pop-ups


🧑‍⚕️ Patient Portal
FeatureDescriptionDashboardHealth score, upcoming appointments, daily health tipBook AppointmentSelect department, doctor, date & time slotMy AppointmentsView, track and cancel appointmentsHealth PrecautionsDropdown cards for 8 common illnesses with precautions & medicinesMy ProfilePersonal info, blood group, allergies, emergency contact

👨‍⚕️ Doctor Portal
FeatureDescriptionDashboardToday's patient schedule with live statusMy PatientsView full patient detail modal (conditions, prescriptions, allergies)ScheduleUpcoming appointments and surgeriesTrack RecordSurgery history, success rate, certifications & awardsMy ProfileProfessional credentials and contact info

🏥 Admin Panel

Demo Login: admin / admin123

FeatureDescriptionOverview8 live stat cards — patients, doctors, revenue, emergency casesAll PatientsFull registry with View (detail modal) and DeleteAll DoctorsDoctor cards with View Profile modal — full credentials, stats, awardsAppointmentsApprove, reschedule or review all appointmentsAdd DoctorRegister new doctor with all credentialsInventoryMedicine stock levels with low/critical alertsBillingTransaction history, revenue statsReportsMonthly admissions chart, occupancy bars

🩺 Health Precautions Section
Dropdown cards for these conditions, each with precautions + recommended medicines:

🤧 Common Cold
🤒 Fever
😮 Cough
🤢 Nausea / Vomiting
🤕 Headache
🤧 Sore Throat
🫃 Indigestion / Stomach Pain
🦟 Dengue / Viral Fever


📋 Patient Detail Modal
Clicking View on any patient shows:

Personal info (DOB, blood group, phone, address)
Assigned doctor & department
Allergy warnings (highlighted in red)
Medical conditions & current prescriptions
Insurance details & emergency contact


👨‍⚕️ Doctor Profile Modal
Clicking View Profile on any doctor shows:

Personal info (DOB, blood group, hospital, license)
Education & qualifications
Performance stats (surgeries, success rate, patients)
Surgery specializations
Awards & recognition


🖥️ Tech Stack
TechnologyUsageHTML5Structure and layoutCSS3Styling, animations, responsive gridVanilla JavaScriptAll logic, routing, modals, dataGoogle FontsPlayfair Display + DM Sans

Zero dependencies. Zero frameworks. Zero backend.


📱 Responsive Design

✅ Desktop (1024px+)
✅ Tablet (768px)
✅ Mobile (480px and below)
✅ Smart devices & touch screens


🚀 Getting Started
Option 1 — Open Directly
bash# Just double-click the file or open in browser
open hospital-management.html
Option 2 — Clone & Run
bashgit clone https://github.com/YOUR-USERNAME/medicare-pro.git
cd medicare-pro
open hospital-management.html

📁 Project Structure
medicare-pro/
│
├── hospital-management.html    # Complete app (HTML + CSS + JS)
└── README.md                   # This file

🔐 Demo Credentials
RoleUsername / EmailPasswordPatientany email (e.g. john@gmail.com)any passwordDoctorany email (e.g. doctor@gmail.com)any passwordAdminadminadmin123

🗂️ Pages & Navigation
Home (Login)
├── Patient Portal
│   ├── Dashboard
│   ├── Book Appointment
│   ├── My Appointments
│   ├── Health Precautions
│   └── My Profile
│
├── Doctor Portal
│   ├── Dashboard
│   ├── My Patients  ──► Patient Detail Modal
│   ├── Schedule
│   ├── Track Record
│   └── My Profile
│
└── Admin Panel
    ├── Overview
    ├── All Patients  ──► Patient Detail Modal
    ├── All Doctors   ──► Doctor Profile Modal
    ├── Appointments
    ├── Add Doctor
    ├── Inventory
    ├── Billing
    └── Reports

🎨 Design Highlights

Color Palette: Deep teal (#005f73) + warm coral (#ee9b00) + clean white
Typography: Playfair Display (headings) + DM Sans (body)
Glassmorphism login cards on the home page
Gradient banners throughout dashboards
Animated toast notifications for all actions
Confirmation pop-ups before every important action
Sticky navbar and collapsible mobile sidebar


🤝 Contributing

Fork the repository
Create a feature branch: git checkout -b feature/your-feature
Commit your changes: git commit -m "Add your feature"
Push to the branch: git push origin feature/your-feature
Open a Pull Request

👨‍💻 Author
Built with ❤️ using HTML, CSS & JavaScript.
Feel free to star ⭐ the repo if you found it useful!
