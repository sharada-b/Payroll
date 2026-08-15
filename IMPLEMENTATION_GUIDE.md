# Run and implementation guide

## Run this prototype

1. Extract `payroll-management-system.zip`.
2. Open the extracted `payroll-management-system.html` in Chrome, Edge, Safari, or Firefox.
3. No server, database, installation, or login is required for this demo.

The app is a single-page interactive prototype. Navigation, employee search, add employee, payroll confirmation, and printable payslip are included. Use the browser print dialog on the payslip screen to save it as PDF.

## Implement it as a full Spring Boot application

### 1. Install prerequisites

- JDK 21 LTS
- Maven 3.9+
- MySQL 8+
- Node.js 20 LTS and npm

### 2. Create the backend

Create a Spring Boot project called `payroll-api` with: Spring Web, Spring Data JPA, Spring Security, Validation, MySQL Driver, Lombok, and a JWT library.

Recommended packages:

```text
com.paypilot
├── config/          # SecurityConfig, JwtFilter
├── controller/      # REST endpoints
├── dto/             # Request/response models
├── entity/          # JPA entities
├── exception/       # Global exception handler
├── repository/      # Spring Data repositories
├── service/         # Business and payroll calculation logic
└── util/            # JWT and PDF helpers
```

Set `application.yml` with your MySQL connection:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/paypilot
    username: root
    password: YOUR_PASSWORD
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true
server:
  port: 8080
```

Run the schema in `README.md`, then start the API:

```bash
mvn spring-boot:run
```

### 3. Implement the essential services

- **Authentication**: Register/log in users, BCrypt-hash passwords, create/validate JWTs, and apply role checks.
- **Employee/department services**: CRUD with DTO validation and pagination.
- **Payroll service**: Within one database transaction, load the salary structure, compute earnings and deductions, then insert the payroll record. The database unique key prevents duplicate payroll cycles.
- **Payslip service**: Render an HTML template or PDF library output using the saved payroll record, never recalculating in the browser.

Payroll calculation:

```text
gross = basic + hra + da + conveyance + medical + special + bonus + overtime
deductions = pf + professionalTax + incomeTax + insurance + loan + other
net = gross - deductions
```

### 4. Create the React client

```bash
npm create vite@latest payroll-web -- --template react
cd payroll-web
npm install axios react-router-dom
npm run dev
```

Move this prototype’s visual design into React components: `Sidebar`, `Topbar`, `Dashboard`, `Employees`, `Attendance`, `Leaves`, `PayrollRun`, `PayrollHistory`, and `Payslip`.

Use Axios with an interceptor that attaches `Authorization: Bearer <token>`. Keep the base API URL in `VITE_API_URL=http://localhost:8080/api`.

### 5. Test before deployment

- Unit-test payroll calculations, duplicate payroll handling, and salary totals.
- Integration-test API authorization: admins manage payroll, employees access only their own records.
- Confirm data validation and database migrations.
- Build React with `npm run build`; deploy its `dist` directory and the Spring Boot JAR separately.

## Important

This ZIP is an interactive UI prototype, not a deployable Java/MySQL application. The production steps above are required for real accounts, persistent data, secure authentication, and payroll processing.
