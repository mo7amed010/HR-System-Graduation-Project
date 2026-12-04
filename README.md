# HR Management System

A full-stack web application for managing employees, attendance, holidays and payroll. The user interface is in Arabic. Built as a graduation project.

## Features

- **Employee management:** add, edit, search and delete employee records.
- **Departments:** organize employees by department.
- **Attendance:** record check-in and check-out times, with late and overtime minutes.
- **Holidays:** manage official holidays and weekly days off.
- **Payroll:** monthly salary report per employee, including additions and deductions.
- **Employee summary:** monthly attendance statistics with a written performance summary in Arabic.
- **Administration:** manage supervisor accounts and general overtime and deduction settings.
- **Quick-report chatbot:** total employees, and who attended or was absent today.
- **Authentication:** JWT-based login.

## Tech Stack

| Layer    | Technologies |
|----------|--------------|
| Frontend | React 19, Vite, React Router, Axios, Bootstrap 5, SweetAlert2 |
| Backend  | Node.js, Express 5, Mongoose, JSON Web Tokens, bcrypt, Joi, Day.js |
| Database | MongoDB |

## Project Structure

```
.
├── Back/              # REST API (port 3003)
│   ├── Controllers/
│   ├── Middlewares/
│   ├── Models/
│   ├── Routers/
│   ├── Services/
│   ├── Utils/
│   ├── Validation/
│   ├── seed/          # Sample data script
│   └── main.js        # Entry point
└── Front/             # React single-page application
    └── src/
        ├── apis/      # Axios configuration
        ├── components/
        └── pages/
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20 or later (includes npm)
- [MongoDB Community Server](https://www.mongodb.com/try/download/community) running on `localhost:27017`
- [Git](https://git-scm.com/)

### 1. Clone the repository

```bash
git clone <repository-url>
cd HR-System-Graduation-Project
```

### 2. Set up the backend

```bash
cd Back
npm install
```

Create a file named `.env` inside `Back/`:

```env
SECRET_KEY=replace-with-a-long-random-string
```

The application connects to the database at `mongodb://localhost:27017/HR`.

### 3. Load sample data (optional)

From the `Back/` folder, with MongoDB running:

```bash
node seed/seedData.js
```

> **Warning:** this deletes existing departments, employees, attendance records, salary adjustments and official holidays in the `HR` database before inserting sample data. Run it on a fresh database only.

It creates this development login:

| Email               | Password   |
|---------------------|------------|
| `admin@example.com` | `123456FF` |

Do not use these credentials in production.

### 4. Start the backend

```bash
npm start
```

The API runs at `http://localhost:3003`.

### 5. Start the frontend

In a second terminal, from the project root:

```bash
cd Front
npm install
npm run dev
```

Open the URL printed by Vite (by default `http://localhost:5173`) and log in.

## Available Scripts

| Folder   | Command           | Description |
|----------|-------------------|-------------|
| `Back/`  | `npm start`       | Start the API with automatic reload |
| `Front/` | `npm run dev`     | Start the development server |
| `Front/` | `npm run build`   | Create a production build |
| `Front/` | `npm run preview` | Preview the production build |
| `Front/` | `npm run lint`    | Run ESLint |

## API Overview

Log in with `POST /login` (`email`, `password`), then send the returned token in the `authentication` request header.

| Base path                 | Purpose |
|---------------------------|---------|
| `/employee`               | Employee records |
| `/employees`              | Employee attendance summaries |
| `/admins`                 | Supervisor accounts |
| `/api/departments`        | Departments |
| `/api/attendance`         | Attendance records |
| `/api/holidays`           | Official holidays |
| `/api/salary-adjustments` | Salary additions and deductions |
| `/dynamicSalary`          | Monthly payroll report (`year`, `month`, `name`) |
| `/generalSetting`         | General settings |
| `/chatbot`                | Quick statistics |

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `Cannot find module '../Models/attendance'` or `'../Models/salaryAdjustments'` | These files are listed in `.gitignore` and are not in the repository. See [Known Issues](#known-issues). |
| MongoDB connection error | Make sure the MongoDB service is running on port `27017`. |
| Login fails with a server error | Check that `Back/.env` exists and defines `SECRET_KEY`. |

## Known Issues

- `Back/Models/attendance.js` and `Back/Models/salaryAdjustments.js` are excluded by `.gitignore`, so a fresh clone cannot start the backend or run the seed script until they are added.
- The chatbot's monthly salaries option calls an endpoint (`/chatbot/monthly-salaries`) that the backend does not provide.
