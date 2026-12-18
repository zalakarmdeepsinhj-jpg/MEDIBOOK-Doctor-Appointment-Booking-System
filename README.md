# MediBook - Doctor Appointment Booking System

A MERN stack (MongoDB, Express.js, React, Node.js) application built for the Fuerte Developers assignment.
Admins manage doctors. Patients search doctors, book appointments and track their visits.

## Features

**Authentication**
- Patient sign up and login (passwords hashed with bcrypt, JWT token)
- Admin login (admin account is created with a script)
- Role-based protected routes on both backend and frontend
- Automatic redirects: guests are sent to Login and returned to the page they wanted; admins go to the dashboard; patients cannot open admin pages (and the reverse)

**Admin (full CRUD for doctors)**
- Create: add doctor with specialization, clinic, fee, days and time slots
- Read: table of all doctors with name search and specialization filter
- Update: edit details, fee or availability
- Delete: remove a doctor with a confirmation popup

**Patient**
- Browse doctors, filter by name, specialization or clinic
- Book an appointment with a validated form (name, email, phone, date, time slot)
- View and cancel own appointments

**Admin dashboard**
- Separate admin area (no patient pages): totals plus a table of every appointment with doctor name, specialization, patient, contact, date and time, with search and specialization filter
- "Manage Doctors" page for add, edit and delete
- Checks: date not in the past, doctor works on that day, valid time slot, no double booking

All forms are validated on both the client and the server and show success or error messages.

## Tech stack

React 19 + Vite, React Router, Axios | Node.js, Express 5 | MongoDB + Mongoose | JWT, bcryptjs

## Folder structure

```
Doctor-Appointment-System
├── backend
│   ├── config/db.js
│   ├── controllers/      authController, doctorController, appointmentController
│   ├── middleware/auth.js
│   ├── models/           user, doctor, appointment
│   ├── routes/           authRoutes, doctorRoutes, appointmentRoutes
│   ├── scripts/          createAdmin.js, seedDoctors.js
│   └── server.js
└── frontend
    └── src
        ├── components/   Navbar, Footer, Layout, ProtectedRoute, DoctorCard, home sections
        ├── context/      AuthContext.jsx
        ├── pages/        Home, Login, Register, Doctors, BookAppointment,
        │                 MyAppointments, AdminDashboard, DoctorForm
        └── utils/        api.js, constants.js
```

## Setup

You need Node.js 18+ and MongoDB (local or MongoDB Atlas).

### 1. Backend

```bash
cd backend
npm install
```

Create a file named `.env` in the `backend` folder (see `.env.example`):

```
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/doctor-appointment
JWT_SECRET=any_long_random_text
ADMIN_NAME=Admin
ADMIN_EMAIL=admin@gmail.com
ADMIN_PASSWORD=admin0030
```

Then run:

```bash
npm run create-admin   # creates the admin account (one time)
npm run seed           # optional: adds 6 sample doctors
npm run dev            # starts the API on http://localhost:5000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev            # opens on http://localhost:5173
```

Optional: if your backend is not on port 5000, copy `frontend/.env.example` to `frontend/.env` and change `VITE_API_URL`.

## Environment variables (backend)

| Name | Meaning |
|---|---|
| PORT | Port for the API (default 5000) |
| MONGO_URI | MongoDB connection string |
| JWT_SECRET | Secret used to sign login tokens |
| ADMIN_NAME, ADMIN_EMAIL, ADMIN_PASSWORD | Used only by `npm run create-admin` |

## Login details

- Admin: the email and password you put in `.env` (default above)
- Patient: use the **Sign Up** page

## API endpoints

| Method | URL | Access |
|---|---|---|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| GET | /api/doctors?search=&specialization=&clinic= | Public |
| GET | /api/doctors/:id | Public |
| POST | /api/doctors | Admin |
| PUT | /api/doctors/:id | Admin |
| DELETE | /api/doctors/:id | Admin |
| GET | /api/appointments | Admin (all appointments) |
| POST | /api/appointments | Patient |
| GET | /api/appointments/my | Patient |
| DELETE | /api/appointments/:id | Patient (own only) |

## MongoDB collections

- **users**: name, email, password (hashed), role
- **doctors**: name, specialization, qualification, experience, clinic, address, consultationFee, availableDays, availableTimeSlots, profileImage
- **appointments**: doctorId, userId, patientName, email, phone, appointmentDate, timeSlot, bookedAt

## Screenshots

Add your screenshots in a `screenshots` folder and link them here:
Home, Login, Doctors list, Booking form, My Appointments, Admin dashboard, Add/Edit doctor.

## Features completed (short note)

Authentication with roles, full doctor CRUD for admin, doctor search and filters, appointment booking with
validation, personal appointments list with cancel, protected routes with redirects, and client + server validation.
