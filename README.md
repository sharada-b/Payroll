# PayPilot — Payroll Management System

A complete functional front-end prototype for a modern payroll workspace. Open `payroll-management-system.html` in a browser; no installation is needed.

## Included workflows

- Admin dashboard with employee, cost, leave, and department analytics
- Employee directory with live search and add-employee flow
- Department, attendance, and leave management views
- Monthly payroll processing with duplicate-protection messaging
- Payroll history and printable employee payslip

## Production architecture

The requested production stack is Spring Boot + React + MySQL. The implementation should follow `Controller → Service → Repository → MySQL`, with JWT authentication and role-based authorization (`ADMIN`, `EMPLOYEE`). Critical server-side rules:

- Store BCrypt password hashes only.
- Use a unique key `(employee_id, pay_month, pay_year)` on payroll records.
- Calculate gross pay, deductions, and net pay in a transactional payroll service.
- Restrict employees to their own profile, salary, payroll, and PDF payslips.

## Core database schema

```sql
CREATE TABLE departments (id BIGINT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100) NOT NULL UNIQUE, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
CREATE TABLE users (id BIGINT PRIMARY KEY AUTO_INCREMENT, email VARCHAR(150) NOT NULL UNIQUE, password_hash VARCHAR(255) NOT NULL, role ENUM('ADMIN','EMPLOYEE') NOT NULL, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP);
CREATE TABLE employees (id BIGINT PRIMARY KEY AUTO_INCREMENT, employee_code VARCHAR(30) NOT NULL UNIQUE, user_id BIGINT UNIQUE, department_id BIGINT NOT NULL, full_name VARCHAR(120) NOT NULL, designation VARCHAR(100), basic_salary DECIMAL(12,2) NOT NULL, status ENUM('ACTIVE','INACTIVE') DEFAULT 'ACTIVE', FOREIGN KEY(user_id) REFERENCES users(id), FOREIGN KEY(department_id) REFERENCES departments(id));
CREATE TABLE payroll (id BIGINT PRIMARY KEY AUTO_INCREMENT, employee_id BIGINT NOT NULL, pay_month TINYINT NOT NULL, pay_year SMALLINT NOT NULL, gross_salary DECIMAL(12,2) NOT NULL, total_deductions DECIMAL(12,2) NOT NULL, net_salary DECIMAL(12,2) NOT NULL, status ENUM('DRAFT','PAID') DEFAULT 'DRAFT', processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, UNIQUE KEY uq_payroll_period(employee_id,pay_month,pay_year), FOREIGN KEY(employee_id) REFERENCES employees(id));
CREATE TABLE attendance (id BIGINT PRIMARY KEY AUTO_INCREMENT, employee_id BIGINT NOT NULL, attendance_date DATE NOT NULL, check_in TIME, check_out TIME, status ENUM('PRESENT','ABSENT','HALF_DAY','LEAVE') NOT NULL, UNIQUE KEY uq_attendance(employee_id,attendance_date), FOREIGN KEY(employee_id) REFERENCES employees(id));
CREATE TABLE leave_requests (id BIGINT PRIMARY KEY AUTO_INCREMENT, employee_id BIGINT NOT NULL, leave_type VARCHAR(40), from_date DATE NOT NULL, to_date DATE NOT NULL, status ENUM('PENDING','APPROVED','REJECTED') DEFAULT 'PENDING', FOREIGN KEY(employee_id) REFERENCES employees(id));
```

## REST API surface

`POST /api/auth/login`, `POST /api/auth/register`, `GET|POST|PUT|DELETE /api/employees`, `GET|POST|PUT|DELETE /api/departments`, `GET|POST /api/attendance`, `GET|POST /api/leaves`, `PUT /api/leaves/{id}/approve`, `POST /api/payroll/process`, `GET /api/payroll`, and `GET /api/payslips/{payrollId}/pdf`.

## Next implementation step

Bootstrap Spring Initializr with Web, Validation, Security, JPA, MySQL, Lombok, and PDF generation dependencies; then split the prototype screens into React routes and connect them to the API.
