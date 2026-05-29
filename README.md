# Event Management System (QwikTix)

A **Spring Boot event booking and management platform**. Users can browse and book
events; administrators can create and manage events through a secured dashboard.
This repository captures the project's full evolution — from a basic CRUD app to a
feature-rich application with authentication, file storage and email.

## What it does

- Browse events and view event details
- User registration and login (Spring Security)
- Role-based access — separate **user** and **admin** experiences
- Admin dashboard to create and manage events
- Event booking / reservations
- (Later versions) image uploads to **AWS S3**, **email** notifications, and a
  polished **AdminLTE / Bootstrap** UI

## Versions in this repo

The application was rebuilt several times as new concepts were added. Each folder
is a self-contained Maven project:

| Module | Highlights |
|--------|------------|
| `EventManagement`  | Core app — Spring Security, roles, Thymeleaf UI, JPA/MySQL, a `DatabaseSeeder` |
| `EventManagement2` | Adds Thymeleaf Layout Dialect, AdminLTE/Bootstrap UI, reservations controller |
| `QwikTix` … `QwikTix5` | "QwikTix" branded iterations; the latest add validation, Spring Security, AWS S3 (`aws-java-sdk`), email (`spring-boot-starter-mail`) and JAXB |

**Recommended starting point:** the latest `QwikTix` iteration (most complete), or
`EventManagement` for the cleanest core example.

## Tech stack

- Java 17/21, Spring Boot 3.1–3.2
- Spring Security 6 + `thymeleaf-extras-springsecurity6`
- Spring Data JPA + MySQL
- Thymeleaf, AdminLTE, Bootstrap
- Bean Validation, AWS SDK (S3), JavaMail (later versions)

## Architecture (core module)

```
config/    WebSecurityConfig, EncoderConfig, DatabaseSeeder
controller/ EventController, UserController, ReservationController
service/   EventService, UserService
dao/       EventRepo, UserRepo (Spring Data JPA)
model/     Event, User, UserPrincipal
enums/     Role
templates/ home, login, registration, dashboard, admin-dashboard, events, eventDetails
```

## Running

```bash
cd EventManagement            # or a QwikTix* module
# configure MySQL (and AWS/SMTP for later versions) in src/main/resources
./mvnw spring-boot:run
```

Open `http://localhost:8080/`. A `DatabaseSeeder` bootstraps initial data on first
run. Configure AWS and mail credentials via environment variables — never commit
secrets.
