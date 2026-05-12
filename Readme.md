# Mental Health & Wellness Marketplace - Backend

A Spring Boot application that powers a health practitioner wellness marketplace. This backend manages user authentication, practitioner verification, and therapy session scheduling.

## Features

### Authentication & Users
- **JWT-based Security**: Secure login and registration for Patients and Practitioners.
- **Role Management**: Distinguishes between Patients, Practitioners, and Admins.

### Practitioner Management (Task B-6)
- **Profile Creation**: Practitioners can set up profiles with license numbers and specializations.
- **Verification System**: Admin or automated processes can verify practitioner licenses (Pending/Verified/Rejected).
- **Verified Listings**: Optimized API endpoint (`/api/practitioner/verified`) to fetch only verified professionals for patients to browse.

### Therapy Sessions (Task DB-4)
- **Session Management**: Database schema and entity support for booking therapy appointments.
- **Status Tracking**: Sessions can be tracked as `booked`, `completed`, or `cancelled`.
- **Linked Records**: Direct relationships between Patients, Practitioners, and their Session history.

## Tech Stack

- **Java**: 21
- **Framework**: Spring Boot 3.3.0
- **Database**: MySQL (compatible with H2 for testing)
- **Build Tool**: Maven

## Getting Started

### Prerequisites
- JDK 21 or higher
- Maven 3.8+
- MySQL Server (optional, can obtain H2 in-memory DB configuration)

### Configuration
Update `src/main/resources/application.properties` with your database credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
```

### Running the Application
```bash
mvn spring-boot:run
```

The server will start on `http://localhost:8080`.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a new user (Patient/Practitioner) |
| POST | `/api/auth/login` | Login and receive JWT token |
| GET | `/api/practitioner/verified` | List all verified practitioners |
| POST | `/api/practitioner/profile` | Create or update practitioner profile |
| PUT | `/api/practitioner/{id}/verify` | Update verification status (Admin) |

## Database Schema
The database schema is defined in `src/main/resources/schema.sql`, featuring:
- `users`: Stores login credentials and roles.
- `practitioner_profile`: Stores professional details and verification status.
- `therapy_session`: Stores appointment records between patients and practitioners.
