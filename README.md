# BookMyDoc

A full-stack **medical appointment booking and prescription management platform** built with **Spring Boot**, **Spring Security (JWT)**, **React 18**, and **MySQL**.

![Java](https://img.shields.io/badge/Java-1.8-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-2.2.2-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=flat-square&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

![BookMyDoc Landing Page](Landing%20page.png)

---

## Features

- **Role-Based Workflows** — Separate experiences and APIs for **Patients**, **Doctors**, and **Admins**
- **Authentication & Authorization** — Stateless **JWT** authentication filter (`JwtFilter`, `JwtUtil`) with Spring Security
- **Doctor Directory** — Browse registered doctors, filter by specialization, and view profiles & availability
- **Appointment Management** — Patients can book & update appointments; admins can assign doctors; doctors can update appointment status and prescriptions
- **Clean Error Handling** — Centralized global exception handling via `@ControllerAdvice` (`MyControllerAdvice`) and custom exceptions (`UserNotFoundException`, `AppointmentNotFoundException`)
- **Responsive UI** — React 18 frontend with React Router v6, Axios API integration, and Toast notifications

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java, Spring Boot, Spring Web, Spring Data JPA, Spring Security, JWT, Log4j2 |
| **Frontend** | React 18, React Router v6, Axios, React Toastify |
| **Database** | MySQL |
| **Build Tools** | Maven Wrapper (`mvnw`), npm |

---

## Architecture

```mermaid
flowchart LR
    Client["React 18 Frontend<br/>(Axios + Router v6)"] -->|HTTP / Bearer JWT| Filter["JwtFilter & Spring Security"]
    Filter --> Controllers["REST Controllers<br/>(User · Doctor · Patient · Appointment)"]
    Controllers --> Services["Service Layer<br/>(Business Logic)"]
    Services --> DAO["Spring Data JPA<br/>(UserDao · AppointmentDao)"]
    DAO --> DB[("MySQL<br/>book_my_doctor")]
    Controllers -.->|Exceptions| Advice["Global Exception Handler<br/>(@ControllerAdvice)"]
```

---

## Project Structure

```text
BookMyDoc/
├── Landing page.png
├── book-my-doctor-backend/
│   ├── pom.xml
│   └── src/main/java/com/bookmydoctor/
│       ├── advice/          # Global exception handler
│       ├── config/          # Application & Security configs
│       ├── controller/      # REST controllers (User, Doctor, Patient, Appointment)
│       ├── dao/             # Spring Data JPA repositories
│       ├── dto/             # Request/Response DTOs
│       ├── entity/          # JPA entities (User, Appointment)
│       ├── exception/       # Custom exceptions
│       ├── filter/          # JWT request filter
│       ├── interceptor/     # Request header interceptor
│       ├── service/         # Business logic & UserDetailsService
│       └── utility/         # Constants, Helper, JwtUtil
└── book-my-doctor-frontend/
    ├── package.json
    └── src/
        ├── AppointmentComponent/
        ├── NavbarComponent/
        ├── UserComponent/
        └── page/
```

---

## API Endpoints

### User (`api/user/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/user/roles` | List available user roles |
| `GET` | `/api/user/gender` | List gender options |
| `POST` | `/api/user/register` | Register a new user |
| `POST` | `/api/user/login` | Authenticate user and issue JWT |
| `GET` | `/api/user/id` | Fetch user by ID |
| `GET` | `/api/user/delete/id` | Delete user by ID |

### Doctor (`api/doctor/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/doctor/register` | Register a doctor |
| `GET` | `/api/doctor/all` | List all doctors |
| `GET` | `/api/doctor/specialist/all` | List doctor specializations |

### Patient (`api/patient/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/patient/all` | List all patients |
| `GET` | `/api/patient/bloodgroup/all` | List blood group options |

### Appointment (`api/appointment/`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/appointment/patient/add` | Create a patient appointment request |
| `GET` | `/api/appointment/all` | List all appointments |
| `GET` | `/api/appointment/id` | Fetch appointment by ID |
| `GET` | `/api/appointment/patient/id` | Fetch appointments for a patient |
| `GET` | `/api/appointment/doctor/id` | Fetch appointments for a doctor |
| `POST` | `/api/appointment/admin/assign/doctor` | Assign a doctor to an appointment |
| `POST` | `/api/appointment/doctor/update` | Update appointment details/status as doctor |
| `POST` | `/api/appointment/patient/update` | Update appointment details as patient |

---

## Local Setup

### Prerequisites
- Java 8+ (JDK)
- MySQL running on `localhost:3306`
- Node.js & npm

### 1. Configure & Run Backend
1. Navigate to the backend folder:
   ```bash
   cd book-my-doctor-backend
   ```
2. Set your MySQL credentials using environment variables (recommended) or override them locally in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/book_my_doctor?createDatabaseIfNotExist=true&useUnicode=true
   spring.datasource.username=${DB_USERNAME:root}
   spring.datasource.password=${DB_PASSWORD:}
   ```
   Example (PowerShell):
   ```powershell
   $env:DB_USERNAME="root"
   $env:DB_PASSWORD="your_mysql_password"
   ```
   Example (bash/zsh):
   ```bash
   export DB_USERNAME=root
   export DB_PASSWORD=your_mysql_password
   ```
3. Start the Spring Boot server:
   ```bash
   ./mvnw spring-boot:run
   ```
   *(On Windows, use `mvnw.cmd spring-boot:run`.)*

### 2. Run Frontend
1. Open a new terminal and navigate to the frontend folder:
   ```bash
   cd book-my-doctor-frontend
   ```
2. Install dependencies and start the dev server:
   ```bash
   npm install
   npm start
   ```

> **Note:** For production deployments, always supply `DB_USERNAME`, `DB_PASSWORD`, and JWT signing secrets via environment variables or a secret manager.
