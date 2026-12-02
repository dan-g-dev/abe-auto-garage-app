# Abe Auto Garage App

A full-stack garage management web application built to help an automotive service business manage customers, vehicles, employees, services, and service orders.

The application consists of a **React + Vite frontend**, an **Express.js backend**, and a **MySQL database**. It also includes employee authentication and role-based access control.

---

## Features

### Public Website

The application provides a public-facing website with:

- Home page
- About page
- Services page
- Contact page
- Customer order tracking
- Employee login

### Garage Management System

Authorized employees can manage garage operations through the administration area.

Main management features include:

- Dashboard
- Customer management
- Vehicle information
- Employee management
- Service management
- Order management
- Order status tracking
- Order editing
- Customer details
- Employee role management

### Authentication & Authorization

The application includes employee authentication using:

- Email and password login
- Password hashing with `bcrypt`
- JSON Web Tokens (JWT)
- Protected routes
- Role-based access control
- Active/inactive employee accounts

The system defines three company roles:

1. **Employee**
2. **Manager**
3. **Admin**

Different administrative pages require different permission levels.

---

## Technology Stack

### Frontend

- React 18
- Vite
- React Router
- React Bootstrap
- Bootstrap 5
- React Icons
- Font Awesome
- React Datepicker
- date-fns
- CSS

### Backend

- Node.js
- Express.js
- MySQL2
- JSON Web Token (JWT)
- bcrypt
- CORS
- dotenv
- sanitize

### Database

- MySQL
- Relational database structure
- Foreign-key relationships
- Connection pooling

---

## Project Structure

```text
abe-auto-garage-app-main/
│
├── backend/
│   ├── app.js
│   ├── create_admin.sql
│   ├── package.json
│   │
│   ├── config/
│   │   └── db.config.js
│   │
│   ├── controllers/
│   │   ├── customer.controller.js
│   │   ├── employee.controller.js
│   │   ├── install.controller.js
│   │   ├── login.controller.js
│   │   ├── order.controller.js
│   │   ├── service.controller.js
│   │   └── vehicle.controller.js
│   │
│   ├── middlewares/
│   │   └── auth.middleware.js
│   │
│   ├── routes/
│   │   ├── customer.routes.js
│   │   ├── employee.routes.js
│   │   ├── index.js
│   │   ├── install.routes.js
│   │   ├── login.routes.js
│   │   ├── order.routes.js
│   │   ├── service.routes.js
│   │   └── vehicle.routes.js
│   │
│   └── services/
│       ├── customer.service.js
│       ├── employee.service.js
│       ├── install.service.js
│       ├── login.service.js
│       ├── order.service.js
│       ├── service.service.js
│       ├── vehicle.service.js
│       └── sql/
│           └── initial-queries.sql
│
└── frontend/
    ├── package.json
    ├── index.html
    ├── .env
    ├── .env.production
    │
    ├── public/
    │
    └── src/
        ├── App.jsx
        ├── App.css
        │
        ├── assets/
        │   ├── images/
        │   ├── styles/
        │   └── template_assets/
        │
        └── markup/
            ├── components/
            └── pages/
```

---

# Database Structure

The application uses MySQL to store garage-related information.

The main database entities include:

### Customers

Customer information is separated into tables for identification and personal information.

- `customer_identifier`
- `customer_info`

Customer records include information such as:

- Email
- Phone number
- First name
- Last name
- Active status

### Vehicles

Vehicle information is stored in:

- `customer_vehicle_info`

Vehicle records include:

- Year
- Make
- Model
- Type
- Mileage
- Registration/tag
- Serial number
- Color

### Employees

Employee information is managed using:

- `employee`
- `employee_info`
- `employee_pass`
- `employee_role`

This separation allows employee account information, personal information, passwords, and roles to be managed independently.

### Company Roles

The `company_roles` table contains the application's predefined roles:

```text
Employee
Manager
Admin
```

### Services

The `common_services` table stores the services provided by the garage.

Each service can contain:

- Service name
- Service description

### Orders

Garage service orders are represented by:

- `orders`
- `order_info`
- `order_services`
- `order_status`

Orders connect employees, customers, vehicles, and services.

An order can contain:

- Customer
- Vehicle
- Assigned employee
- Order date
- Total price
- Estimated completion date
- Completion date
- Additional requests
- Internal notes
- Customer notes
- Services
- Completion status
- Order status

---

# Frontend Routes

The React application contains public and protected routes.

## Public Routes

```text
/
 /home
 /about
 /services
 /contact
 /login
 /my-order
 /unauthorized
```

## Administrative Routes

```text
/admin
/admin/orders
/admin/order
/admin/services
/admin/customers
/admin/customer-detail/:id
/admin/edit-customer/:id
/admin/add-customer
/admin/edit-order/:id
/admin/employees
/admin/add-employee
/admin/edit-employee/:id
```

Administrative routes are protected using the application's `PrivateAuthRoute` component.

---

# Role-Based Access

The application uses role-based authorization for administrative functions.

### Employee

Employees have access to general authorized garage operations, including areas such as:

- Dashboard
- Orders
- Services

### Manager

Managers have additional access to areas such as:

- Customers
- Customer details
- Customer creation/editing
- Orders
- Services

### Admin

Administrators have the highest level of access, including:

- Employee management
- Adding employees
- Editing employees
- Customer management
- Order management
- Service management
- Administrative dashboard

---

# Backend Architecture

The backend follows a layered structure.

```text
Request
   ↓
Route
   ↓
Controller
   ↓
Service
   ↓
Database
```

### Routes

Routes define the API endpoints and connect HTTP requests to controllers.

Examples include:

```text
/api/employee/login
```

and routes related to:

- Employees
- Customers
- Vehicles
- Services
- Orders
- Installation

### Controllers

Controllers handle incoming requests and prepare responses.

Examples:

```text
login.controller.js
customer.controller.js
employee.controller.js
vehicle.controller.js
service.controller.js
order.controller.js
```

### Services

The service layer contains the application's database and business logic.

Examples:

```text
customer.service.js
employee.service.js
login.service.js
vehicle.service.js
service.service.js
order.service.js
```

### Database Connection

The backend uses `mysql2/promise` and a connection pool.

The database configuration is read from environment variables.

---

# Authentication

Employee login is handled by the backend.

The login process is approximately:

```text
Employee
   ↓
Login Form
   ↓
POST /api/employee/login
   ↓
Login Controller
   ↓
Login Service
   ↓
MySQL
   ↓
Password Verification
   ↓
JWT Generation
   ↓
Frontend
```

After successful authentication, the backend creates a JWT containing employee information such as:

- Employee ID
- Employee email
- Employee role
- Employee first name
- Active employee status

The token expires after **24 hours**.

Protected frontend routes use the authenticated employee's role to determine whether access should be granted.

---

# Environment Variables

The frontend uses an environment variable for the backend API URL.

Example:

```env
VITE_API_URL=http://localhost:8000
```

The backend requires environment variables for items such as:

```env
PORT=
FRONTEND_URL=

DB_HOST=
DB_USER=
DB_PASS=
DB_NAME=

JWT_SECRET=
```

Do not commit sensitive production credentials or secrets to the repository.

---

# Installation

## Prerequisites

Before running the application, install:

- Node.js
- npm
- MySQL
- Git

---

## 1. Clone the Repository

```bash
git clone <repository-url>
cd abe-auto-garage-app-main
```

---

# 2. Configure the Database

Create a MySQL database for the application.

For example:

```sql
CREATE DATABASE abegaragemain;
```

Run the database initialization script:

```text
backend/services/sql/initial-queries.sql
```

This creates the required tables and inserts the predefined company roles.

---

# 3. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create/configure the backend environment variables.

Example:

```env
PORT=8000

FRONTEND_URL=http://localhost:5173

DB_HOST=localhost
DB_USER=root
DB_PASS=your_password
DB_NAME=abegaragemain

JWT_SECRET=your_jwt_secret
```

Use your actual MySQL credentials and a secure JWT secret.

---

# 4. Create an Admin Account

After the database tables have been created, the project includes:

```text
backend/create_admin.sql
```

This SQL script creates the initial administrator account.

Run it against the application database.

The supplied project script contains the initial credentials:

```text
Email: admin@admin.com
Password: 123456
```

**For a production deployment, change the initial password immediately and do not expose default credentials publicly.**

---

# 5. Start the Backend

From the `backend` directory:

```bash
npm install
```

Then start the server:

```bash
node app.js
```

The backend uses the port configured in the `PORT` environment variable.

With the example configuration:

```text
http://localhost:8000
```

---

# 6. Configure the Frontend

Open another terminal and navigate to:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Configure:

```env
VITE_API_URL=http://localhost:8000
```

---

# 7. Start the Frontend

Run:

```bash
npm run dev
```

Vite will provide a local development address, normally:

```text
http://localhost:5173
```

Open the displayed address in your browser.

---

# Production Build

To create a production frontend build:

```bash
cd frontend
npm run build
```

The production files are generated by Vite.

To preview the production build locally:

```bash
npm run preview
```

---

# Available Frontend Scripts

From the `frontend` directory:

### Development

```bash
npm run dev
```

Starts the Vite development server.

### Production Build

```bash
npm run build
```

Creates the production build.

### Lint

```bash
npm run lint
```

Runs ESLint against the frontend code.

### Preview

```bash
npm run preview
```

Previews the production build locally.

---

# API Areas

The backend organizes its API functionality into several areas:

```text
Employee
Customer
Vehicle
Service
Order
Login
Installation
```

The main route modules are:

```text
employee.routes.js
customer.routes.js
vehicle.routes.js
service.routes.js
order.routes.js
login.routes.js
install.routes.js
```

---

# Security

The project includes several security-related mechanisms:

- JWT-based authentication
- Password hashing using bcrypt
- Protected frontend routes
- Role-based authorization
- CORS configuration
- Request sanitization
- Environment variables for sensitive configuration
- MySQL parameterized queries through the database service

Sensitive information such as database credentials and JWT secrets should remain in environment variables and should not be committed to source control.

---

# Application Workflow

A typical garage workflow is:

```text
Customer
   ↓
Vehicle Information
   ↓
Service Selection
   ↓
Create Order
   ↓
Assign/Manage Order
   ↓
Update Order Status
   ↓
Complete Service
   ↓
Customer Tracks Order
```

Employees can manage the information associated with each stage through the administrative interface.

---

# Main Application Pages

The frontend contains the following major pages.

### Public

```text
Home
About
Services
Contact
Login
Track Order
Unauthorized
```

### Administration

```text
Admin Dashboard
Orders
Add Order
Edit Order
Customers
Add Customer
Customer Details
Edit Customer
Employees
Add Employee
Edit Employee
Services
```

---

# Development Notes

The project is separated into two independent applications:

```text
Frontend
React + Vite
```

and

```text
Backend
Node.js + Express + MySQL
```

The frontend communicates with the backend through HTTP API requests.

This separation makes it possible to develop, test, and deploy the frontend and backend independently.

---

# Future Improvements

Potential improvements include:

- Add automated backend tests
- Add automated frontend tests
- Improve API error handling
- Add stronger password policies
- Add password reset functionality
- Add pagination for large customer/order lists
- Add search and filtering
- Add more detailed order status history
- Add reporting and analytics
- Add database migration management
- Improve production logging
- Add API documentation
- Add stronger production security configuration

---

# License

This project currently uses the license specified in the backend package configuration.

```text
ISC
```

---

# Author

**Abe Auto Garage App**

A full-stack garage management system built with React, Express.js, and MySQL.
