# PayFlow — Payroll & Attendance Management Platform

Full-stack MERN application: **MongoDB (Mongoose) + Express + React (Vite) + Node.js**.

## Features

- **Auth & Roles** — JWT authentication with `ADMIN`, `HR`, `EMPLOYEE` roles; role-based UI and API guards.
- **Employee Management** — HR/Admin CRUD for employees (linked user accounts, departments, allowances, status).
- **Attendance** — Employee self check-in/check-out with live clock; HR/Admin manual marking, filters, monthly summaries.
- **Leave Management** — Apply for Casual/Sick/Earned/Unpaid leave; HR/Admin approve/reject workflow.
- **Payroll** — One-click monthly payroll generation per employee (PF 12%, professional tax, unpaid-leave deduction, allowances), mark-as-paid, draft regeneration.
- **Payslips** — Detailed payslip view with printable layout (`window.print`).
- **Dashboard** — Role-aware stats: headcount, present-today, pending leaves, payroll totals, department breakdown.
- **Reports** — Attendance, leave, payroll and headcount reports with month/year filters.

## Project Structure

```text
├── backend/
│   ├── src/
│   │   ├── index.js
│   │   ├── config/db.js
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── seed.js
│   └── scripts/
│       ├── smoke-test.mjs
│       └── dev-memory.mjs
└── frontend/
    └── src/
        ├── api/axios.js
        ├── context/
        ├── components/
        └── pages/
```

## Technologies Used

- MongoDB
- Express.js
- React.js
- Node.js
- Vite
- Mongoose
- JSON Web Token (JWT)
- JavaScript
- CSS

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/bhumikakantimath-cmyk/Attendence-Management.git
cd Attendence-Management
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder.

Add your MongoDB connection string and JWT secret:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_secret
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

## Run the Application

### Start Backend

```bash
cd backend
npm run dev
```

### Start Frontend

```bash
cd frontend
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

## Demo Mode

The backend also supports an in-memory MongoDB demo mode:

```bash
cd backend
npm run dev:memory
```

Note: Demo data resets when the server restarts.

## Demo Login Credentials

- **Admin:** admin@payroll.com / admin123
- **HR:** hr@payroll.com / hr1234
- **Employees:** rahul@payroll.com, sneha@payroll.com, amit@payroll.com, kavita@payroll.com, vikram@payroll.com
- **Employee Password:** employee123

## API Overview

| Method | Route | Access |
|---|---|---|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET | `/api/auth/me` | Authenticated |
| CRUD | `/api/employees` | ADMIN, HR |
| POST | `/api/attendance/check-in` | Employee |
| POST | `/api/attendance/check-out` | Employee |
| POST | `/api/attendance/mark` | ADMIN, HR |
| POST/GET | `/api/leaves` | Role-based |
| PATCH | `/api/leaves/:id/approve` | ADMIN, HR |
| PATCH | `/api/leaves/:id/reject` | ADMIN, HR |
| POST | `/api/payroll/generate` | ADMIN, HR |
| PATCH | `/api/payroll/:id/pay` | ADMIN, HR |
| GET | `/api/dashboard/stats` | Authenticated |
| GET | `/api/reports/attendance` | ADMIN, HR |
| GET | `/api/reports/leave` | ADMIN, HR |
| GET | `/api/reports/payroll` | ADMIN, HR |
| GET | `/api/reports/headcount` | ADMIN, HR |

## Testing

Run backend tests:

```bash
cd backend
npm test
```

## Project Objective

The objective of PayFlow is to simplify payroll processing and employee attendance management through a centralized web application. It helps administrators and HR teams manage employee records, track attendance, process salaries, manage leave requests, and generate reports efficiently.

## Future Enhancements

- Email notifications
- Advanced payroll reports
- Improved dashboard analytics
- Cloud deployment
- Employee self-service features

---

**PayFlow — Payroll & Attendance Management Platform**