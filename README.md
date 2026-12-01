# Sprout 🌱

A full-stack employee management application built to learn modern frontend development with React and TypeScript while leveraging Spring Boot on the backend.

## Overview

Sprout is a CRUD-based employee management system featuring:

* React + TypeScript frontend
* Spring Boot backend
* Microsoft SQL Server database persistence
* Material UI (MUI) components
* REST API architecture
* Search, Create, Read, Update, and Delete operations

The project serves as a practical learning journey from traditional Java web development toward modern full-stack application development.

---

## Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Material UI (MUI)

### Backend

* Spring Boot
* Spring Web
* Spring Data JPA
* Microsoft SQL Server 2022

### Development Tools

* IntelliJ IDEA
* Maven
* Node.js
* npm

---

## Features

### Employee Management

* View employees
* Search employees
* Add employees
* Edit employees
* Delete employees

### UI

* Responsive layout
* Dark theme
* Material UI components
* Modal-based editing workflow

### Persistence

* SQL Server database with a persistent Compose volume
* Data survives container recreation while the volume is retained

---

## Project Structure

```text
sprout/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── EmployeeForm.tsx
│   │   │   ├── EmployeeTable.tsx
│   │   │   ├── SproutAppBar.tsx
│   │   │   └── SproutFooter.tsx
│   │   │
│   │   ├── pages/
│   │   │   └── EmployeesPage.tsx
│   │   │
│   │   ├── services/
│   │   │   └── employeeService.ts
│   │   │
│   │   ├── theme/
│   │   │   └── theme.ts
│   │   │
│   │   ├── types/
│   │   │   └── Employee.ts
│   │   │
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   └── package.json
│
├── backend/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── entity/
│   └── config/
│
└── README.md
```

---

## Running the Application

### Container (SQL Server)

Set `MSSQL_SA_PASSWORD`, `JWT_SECRET`, and `NGINX_RESOLVER` in the root `.env`,
then run:

```sh
podman compose up -d --build
```

Compose waits for SQL Server to be healthy, then runs `db-init` to create the
`sprout` database if it does not exist. The backend starts only after
initialization succeeds. Existing databases and data in the `sqlserver-data`
volume is preserved. An exited `db-init` container with exit code 0 is expected

### Backend

```bash
cd backend

./mvnw spring-boot:run
```

Backend will start on:

```text
http://localhost:8490
```

---

### Frontend

```bash
cd frontend

npm install
npm run dev
```

Frontend will start on:

```text
http://localhost:5173
```

---

## Database

Sprout uses **Microsoft SQL Server 2022** with a database named `sprout`.
Compose exposes SQL Server at `localhost:1433` for host tools; the backend
container connects to `db:1433` to the Compose network.

Compose automatically creates the database through `db-init` before starting
the backend. Hibernate updates the application schema using
`spring.jpa.hibernate.ddl-auto=update`.

For a backend running directly on the host, configure these environment
variables before starting Spring Boot:

```text
SPRING_DATASOURCE_URL=jdbc:sqlserver://localhost:1433;databaseName=sprout;encrypt=true;trustServerCertificate=true
SPRING_DATASOURCE_USERNAME=sa
SPRING_DATASOURCE_PASSWORD=<your MSSQL_SA_PASSWORD value>
```

The `trustServerCertificate=true` setting in intended for local development.
The root `.env` supplies variables; when running Spring Boot directly,
set the environment variables in shell or IDE.

To start only SQL Server and initialize the database:

```sh
podman compose up -d db-init
```

Connect with SQL Server Management Studio or `sqlcmd`,
using server `localhost:1433`. database `sprout`, user `sa`, and the configured
`MSSQL_SA_PASSWORD`.

Database files are stored in the `sqlserver-data` named volume. Recreating
containers preserves the data; removing the volume (for example, with
`podman compose down -v`) deletes it.

---

## REST API

### Get Employees

```http
GET /api/employees
```

### Create Employee

```http
POST /api/employees
```

Request Body:

```json
{
  "name": "John Doe",
  "role": "Developer"
}
```

### Update Employee

```http
PUT /api/employees/{id}
```

### Delete Employee

```http
DELETE /api/employees/{id}
```

---

## Learning Goals

This project is intended to provide hands-on experience with:

* React fundamentals
* TypeScript
* Component architecture
* State management
* REST API integration
* Spring Boot backend development
* CRUD application design
* Material UI
* Full-stack application deployment

---

## Future Enhancements

* Extend backend Bean validation beyond authentication requests
* Snackbar notifications
* Confirmation dialogs
* Pagination
* Sorting
* Department management

---

## License

This project is intended for learning and experimentation.
