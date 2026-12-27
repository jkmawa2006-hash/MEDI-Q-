# Q-MATE — Digital Queue & Token Pass System

Q-MATE is a clinic-focused digital queue and token management web application. It is designed to help patients book appointments and follow their queue status while clinic staff manage patients, doctors, appointments, and daily token flow.

> **Project type:** Academic demonstration / final-year project  
> **Application:** Single-page web application  
> **Data storage:** Browser LocalStorage (no Firebase or remote database configured)

## Features

### Public portal
- Clinic landing page
- Browse doctors and clinic departments
- Patient registration and sign-in
- Book an appointment by selecting a department, doctor, date, and available time slot
- Track a token using its tracking information
- Public live queue display for the clinic lobby

### Role-based portals
The application includes separate workspaces for:

- **Administrator:** clinic administration, staff and clinical data management, dashboards, analytics, and data backup/restore.
- **Receptionist:** patient and appointment handling, check-in, and token generation.
- **Doctor:** doctor-focused dashboard and queue/consultation workflow.
- **Patient:** patient dashboard, appointments, and token information.

Available pages and actions depend on the signed-in role.

### Queue and token management
- Generate digital queue tokens
- Manage token states such as waiting, called, serving, completed, and cancelled
- Prioritize priority tokens in the waiting queue
- Calculate queue position and estimated waiting time
- Display current queue information on a public TV screen
- Generate QR-coded token passes
- Download token passes as PDF

### Additional capabilities
- In-app notifications
- Dashboard charts and statistics
- Responsive layout for desktop, tablet, and mobile
- JSON database backup and restore
- Reset sample data to the original demonstration records

## Technology Stack

| Technology / Library | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Custom styling, layouts, and animations |
| JavaScript (Vanilla) | Application logic, routing, authentication demo, and queue operations |
| Bootstrap 5.3.3 | Responsive layout and UI components |
| Bootstrap Icons 1.11.3 | Interface icons |
| Chart.js 4.4.3 | Dashboard charts |
| QRCode.js | QR code generation for token passes |
| jsPDF 2.5.1 | PDF token pass generation |
| Browser LocalStorage | Local data persistence |
| Google Fonts | Inter and Space Grotesk typography |

External libraries are loaded through CDN links in `m-q.html`, so an internet connection is required for those resources to load.

## Getting Started

### Requirements
- A modern web browser (Chrome, Edge, Firefox, or Safari)
- Internet connection for CDN-hosted libraries
- The project HTML file

### Run locally
1. Download or clone this repository.
2. Open the project folder.
3. Open `m-q.html` in a modern browser.

You can also use the **Live Server** extension in Visual Studio Code:
1. Open the project folder in VS Code.
2. Install the Live Server extension if it is not already installed.
3. Right-click `m-q.html`.
4. Select **Open with Live Server**.

The application initializes demonstration data in the browser automatically on first launch.

## Demo Login Accounts

The application includes sample accounts for testing. Use the following credentials:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@qmate.clinic` | `password123` |
| Receptionist | `reception@qmate.clinic` | `password123` |
| Doctor | `doctor@qmate.clinic` | `password123` |
| Patient | `patient@qmate.clinic` | `password123` |

These are demonstration credentials defined in the client-side source code. **Do not use them for a real clinic or production deployment.**

## Data Storage and Important Limitations

Q-MATE currently uses the browser's **LocalStorage** as its data store.

- Data is saved in the browser on the device where the application is used.
- Different users or devices do not automatically share the same records.
- Clearing browser site data may erase the application's saved records.
- The included JSON backup and restore feature can be used to export and import application data.
- The current login mechanism is a front-end demonstration, not secure production authentication.
- Client-side LocalStorage is not suitable for storing real patient records or sensitive medical information.

**This repository does not currently use Firebase, a server-side API, or a centralized database.** A secure backend, proper authentication and authorization, server-side validation, encrypted transport, audit logging, and applicable privacy/security controls would be required before any real-world clinical use.

## Project Structure

The current implementation is provided as a single HTML file:

```text
Q-MATE/
├── m-q.html       # Complete application: markup, styles, and JavaScript
└── README.md      # Project documentation
```

The application code contains logical sections for storage, authentication, notifications, appointment handling, queue/token operations, routing, and user-interface views. These sections are organized within the single HTML file rather than separate source files.

## Basic Usage Flow

1. Open the public clinic website.
2. Browse the available doctors and departments.
3. Register as a patient or sign in with a demonstration account.
4. Book an appointment.
5. Use the receptionist workflow to check in a patient and generate a token.
6. View the token pass and QR code.
7. Track the token status or display the live queue on the lobby screen.
8. Use the administrator tools to review system activity and manage demonstration data.

## Screens and Modules

- Public Home
- Doctor Directory
- Department Directory
- Patient Registration and Login
- Appointment Booking
- Token Tracking
- Live Queue / TV Display
- Administrator Dashboard
- Receptionist Dashboard
- Doctor Dashboard
- Patient Dashboard
- Notifications
- Data Backup and Restore

## Resetting Demonstration Data

The administrator interface provides an option to restore the original sample data. This resets the application's LocalStorage data to the predefined demonstration records.

Export a JSON backup before resetting if you need to preserve your current test data.

## Future Improvements

Potential improvements for a production-oriented version include:

- Backend API and centralized database
- Secure authentication with hashed passwords and role-based server authorization
- Real-time queue synchronization across multiple devices
- SMS, email, or push notifications
- Appointment reminders and cancellation workflows
- Audit logs and more detailed reporting
- Automated testing and deployment pipeline
- Strong privacy and security controls for patient information

## Disclaimer

Q-MATE is an educational software demonstration. Sample names, clinic details, appointments, and login accounts are fictional demonstration data. The application is not a certified medical record system and must not be used to make clinical decisions or to store real patient information.

## License

No license has been specified yet. Add a `LICENSE` file before allowing others to reuse, modify, or distribute this project under a particular license.
