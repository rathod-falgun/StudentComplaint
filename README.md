# StudentComplaint

A full-stack mobile and web **College Complaint Management System** built for **Sarvajanik College of Engineering & Technology (SCET)** to digitize student grievance submission, status tracking, and priority-based SLA monitoring.

*Centralized, transparent, and SLA-driven student grievance redressal across mobile and web.*

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Expo](https://img.shields.io/badge/Expo%20SDK-57-000020?style=flat-square&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.86.3-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Multi--Stage-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## Table of Contents

- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Objectives](#objectives)
- [Main Features](#main-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Application Setup and Installation](#application-setup-and-installation)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [Security](#security)
- [SLA and Complaint Management](#sla-and-complaint-management)
- [Screenshots and Application Preview](#screenshots-and-application-preview)
- [Future Improvements](#future-improvements)
- [Team Contributions](#team-contributions)
- [Conclusion](#conclusion)
- [License](#license)

---

## Introduction

**StudentComplaint** (`com.project.collegecomplaintapp` / `ComplaintApp`) is a cross-platform mobile and web application developed for **Sarvajanik College of Engineering & Technology (SCET)**. It provides students with a dedicated portal to submit complaints with photographic proof and follow their resolution status, while giving college administrators a centralized workspace to review, filter, progress, and resolve grievances within working-hour service-level agreements (SLAs).

Compared to paper forms, physical suggestion boxes, or ad-hoc email threads, the application records every grievance in a relational database, enforces structured lifecycle states, stores media attachments in cloud object storage, and dispatches automated email notifications at key milestones.

---

## Problem Statement

Traditional college grievance handling relies on manual paper submissions, physical complaint boxes, or scattered email communication. This creates several operational challenges:

- **Manual complaint submission:** Students must submit physical forms or unstructured emails without standardized categorization or priority.
- **Difficulty tracking complaint progress:** Students have no real-time visibility into whether a grievance has been assigned, is under review, or has been resolved.
- **Lack of transparency:** Status updates and administrative decisions are not consistently recorded or communicated back to the complainant.
- **Delayed complaint resolution:** Without defined deadlines aligned with college working hours, urgent issues can sit unaddressed without automated escalation alerts.
- **Difficulty managing complaints across departments:** Administrators lack a unified, searchable, and filterable view across categories, priorities, and lifecycle statuses.

---

## Objectives

- **Centralized Complaint Management:** Provide a single mobile (Android/iOS) and web platform for lodging, reviewing, and resolving student complaints.
- **Secure Institutional Access:** Restrict student registration and password recovery to verified college accounts via 6-digit email OTPs, BCrypt password hashing, and stateless JWT authentication.
- **Transparent Status Tracking:** Track complaints through a defined lifecycle (`SUBMITTED` -> `ASSIGNED` -> `IN_PROGRESS` -> `RESOLVED` / `REJECTED`) with administrator remarks and email updates.
- **Administrative Control & Anonymity:** Give administrators cross-department filtering, pagination, and status transition controls while anonymizing student identities in admin complaint responses.
- **Working-Hours SLA Monitoring:** Automatically calculate complaint deadlines in Indian Standard Time (IST) based on college working hours and notify students via email if a deadline is breached.

---

## Main Features

### Student Module

- **Institutional Email Registration & OTP Verification:** Students register using their `@scet.ac.in` email address verified via a 6-digit OTP valid for 5 minutes (sent via email and verified before account creation).
- **Secure Login & Password Reset:** Stateless JWT authentication (`24-hour` token validity) with self-service OTP-based password recovery (`forgotPassword.tsx`).
- **Animated Launch & Session Guard:** Animated splash screen (`index.tsx`) that validates existing local credentials and routes users to the Student or Admin portal.
- **Student Dashboard:** Displays personal complaint counts (**Total Complaints**, **Pending Triage**, **In Progress**, **Resolved**), quick navigation actions, and recent complaint cards (`dashboard.tsx`).
- **Complaint Submission:** Multi-field submission form (`addComplaint.tsx`) with dynamic category selection fetched from the backend, priority selection (`LOW`, `MEDIUM`, `HIGH`), field validation, and camera photo capture uploaded to Supabase Storage.
- **Complaint History & Details:** Personal complaint list (`myComplaints.tsx`) ordered by creation date and status priority, with IST timestamps, inline image preview toggle, and official administrator remarks display.
- **Profile Management:** View academic details (`name`, `email`, `department`, `division`, enrollment date) and update profile photos using either the device camera or photo gallery (`profile.tsx`).
- **Light & Dark Theme Support:** App-wide theme toggle (`ThemeContext.tsx`) persisted via `AsyncStorage` on mobile and `localStorage` on web.

### Admin Module

- **Role-Based Admin Access:** Protected routes (`ROLE_ADMIN`) enforced on the backend via Spring Security (`SecurityConfig.java`).
- **Admin Dashboard & Statistics:** Overview metrics (**Total**, **Submitted**, **Assigned**, **In Progress**, **Resolved**) and a feed of the 5 most recent complaints (`admin/dashboard.tsx`). Note: `rejectedComplaints` is returned by `/api/admin/dashboard` in `AdminDashboardResponse`, though the dashboard UI currently displays cards for the first five counts.
- **Cross-Department Complaint Listing, Search & Pagination:** Master complaint list (`admin/complaints.tsx`) with search (by title or category), filtering (by status, priority, and category), and client-side pagination (5 items per page).
- **Anonymized Student Context:** `ComplaintResponse.fromEntityForAdmin` masks student identity (`userId: null`, `studentName: "Anonymous Student"`, `studentEmail: null`, `studentDivision: null`) while retaining department and complaint details for unbiased review.
- **Complaint Details & SLA Breach Indicator:** Displays full description, IST submission/update timestamps, attached image viewer, and **SLA Deadline** with a red `(Breached)` indicator when overdue (`admin/complaintDetails.tsx`).
- **Lifecycle Management & Mandatory Rejection Remarks:** Step-by-step state transitions (`SUBMITTED` -> `ASSIGNED` -> `IN_PROGRESS` -> `RESOLVED`) or `REJECTED` from any active state. Rejecting a complaint requires written `adminRemarks` (enforced on both frontend and backend). Every status change triggers an email update to the student.
- **Automated SLA Monitoring & Alerts:** Background scheduler (`ComplaintDeadlineScheduler`) checks overdue unresolved complaints every 60 seconds and dispatches SLA breach emails.

### Notes on Discrepancies Between `Project_Analysis_Report.pdf` and Current Source Code

Inspection of the repository against `Project_Analysis_Report.pdf` identified the following differences (all descriptions above reflect the verified source code):

1. **Initial Complaint Status:** Workflow 2 in `Project_Analysis_Report.pdf` states new complaints are saved as `ASSIGNED`. In `ComplaintService.java` and `Complaint.java`, new complaints are persisted with status `SUBMITTED`.
2. **Complaint Photo Attachment Mode:** The PDF states `addComplaint.tsx` supports both camera and gallery selection. In the actual `addComplaint.tsx` implementation, complaint evidence uses **camera-only capture** (`ImagePicker.launchCameraAsync`), whereas `register.tsx` and `profile.tsx` support both camera and gallery (`launchImageLibraryAsync`).
3. **Allowed Registration Domains:** The PDF states registration is restricted strictly to `@scet.ac.in`. Frontend screens (`register.tsx`, `forgotPassword.tsx`) enforce `@scet.ac.in`, and `AuthService.java` defaults to `scet.ac.in`, **but `backend/src/main/resources/application.yml` currently configures `app.college.allowed-email-domain: scet.ac.in,gmail.com`**.
4. **Student SLA Breach Badges:** The PDF states `myComplaints.tsx` displays SLA breach badges. While `deadline`, `isOverdue`, and `slaHours` exist in the `Complaint` TypeScript type and backend DTO, they are currently rendered in the UI only on `admin/complaintDetails.tsx` (and sent via breach alert emails), not on `myComplaints.tsx` cards.
5. **`.gitignore` Coverage:** The PDF recommends adding `.env` to `.gitignore`; both root `.gitignore` and `frontend/.gitignore` already ignore `.env`, `backend/.env`, and `frontend/.env` (confirmed untracked via `git ls-files`).
6. **IST Timezone Enforcement:** Recent updates in the repository enforce `Asia/Kolkata` (IST) across `ComplaintAppApplication.java`, `application.yml`, entity lifecycle hooks, `WorkingHoursDeadlineService.java`, `ComplaintDeadlineScheduler.java`, and `frontend/utils/dateUtils.ts`, which is not reflected in the earlier PDF snapshot.

---

## Technology Stack

### Frontend

| Technology | Version / Details | Purpose |
|---|---|---|
| React | `19.2.3` | UI component library |
| React Native | `0.86.3` | Cross-platform mobile runtime (with `react-native-web` `~0.21.0`) |
| Expo SDK | `~57.0.30` | Managed workflow, native APIs, and build tooling |
| Expo Router | `~57.0.28` | File-based stack navigation |
| TypeScript | `~6.0.3` | Static type checking |
| `expo-image-picker` & `expo-image` | `~57.0.20` / `~57.0.5` | Camera/gallery media capture and optimized image rendering |
| `expo-secure-store` & `AsyncStorage` | `~57.0.4` / `2.2.0` | Platform-adaptive JWT and theme persistence |
| `react-native-reanimated` & `react-native-svg` | `4.5.1` / `15.15.4` | Splash animations and vector graphics |
| `react-native-element-dropdown` | `^2.12.4` | Department and division dropdown pickers |
| `@expo/vector-icons` | `^15.0.3` | Ionicons UI iconography |

### Backend

| Technology | Version / Details | Purpose |
|---|---|---|
| Java | `21` | Backend language |
| Spring Boot | `4.1.0` | Application framework (`spring-boot-starter-parent`) |
| Spring WebMVC | `spring-boot-starter-webmvc` | REST controllers and multipart handling |
| Spring Data JPA | `spring-boot-starter-data-jpa` | Hibernate ORM, repositories, and JPQL queries |
| Spring Security | `spring-boot-starter-security` | Stateless filter chain and role-based authorization |
| Spring Validation | `spring-boot-starter-validation` | Request validation support |
| Spring Mail | `spring-boot-starter-mail` | Jakarta Mail SMTP fallback |
| JJWT | `0.12.5` (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) | JWT creation and HMAC-SHA256 verification |
| Lombok | `optional` dependency | Entity and DTO boilerplate reduction |
| Apache Maven | Wrapper `3.9.16` (`mvnw` / `mvnw.cmd`) | Dependency management and builds |

### Database and Cloud Storage

| Technology | Details | Purpose |
|---|---|---|
| MySQL | `8.x` (`mysql-connector-j`) | Relational persistence (`users`, `complaints`, `categories`, `email_otps`) |
| Aiven Cloud | Managed MySQL over SSL | Cloud database hosting (`sslmode=required&serverTimezone=Asia/Kolkata`) |
| Supabase Storage | REST API via Spring `RestClient` | Object storage for `profiles` and `complaints` image buckets |

### Email Services

| Provider | Mechanism | Priority |
|---|---|---|
| Brevo | HTTPS REST API (`https://api.brevo.com/v3/smtp/email`) | Primary |
| Resend | HTTPS REST API (`https://api.resend.com/emails`) | Secondary |
| Jakarta Mail / SMTP | SMTP (`spring.mail.*`) | Local/fallback |

### Deployment and Build Tools

| Tool | Configuration | Purpose |
|---|---|---|
| Docker | `backend/DockerFile` (multi-stage `eclipse-temurin:21-jdk` -> `21-jre`) | Containerized backend packaging |
| Render | Cloud Web Service | Backend API hosting (CORS/HTTPS note in `EmailService.java`) |
| Expo EAS Build | `frontend/eas.json` (`development`, `preview` APK, `production` App Bundle) | Mobile application builds |

---

## System Architecture

### Request & Data Flow

1. **Client Tier:** Students and Admins interact with the Expo React Native app on Android, iOS, or Web.
2. **API Communication (`constants/api.ts`):** The centralized `apiFetch` wrapper reads the JWT from `authStorage.ts` (`expo-secure-store` on native, `localStorage`/`AsyncStorage` on web), attaches the `Authorization: Bearer <token>` header, handles `FormData` vs JSON headers, and redirects to `/login` on HTTP `401`.
3. **Security & Controller Layer:** Spring Security (`SecurityConfig.java`) applies `JwtAuthenticationFilter` to validate tokens, checks `ROLE_ADMIN` on `/api/admin/**`, and delegates horizontal ownership checks to `AuthorizationUtil.checkUserAccess(userId)` before executing controller logic.
4. **Business & SLA Layer:** Services handle OTP verification, BCrypt hashing, complaint creation, working-hours SLA calculation (`WorkingHoursDeadlineService`), and state transitions (`AdminService`). A `@Scheduled` daemon (`ComplaintDeadlineScheduler`) runs every 60 seconds to detect breached deadlines.
5. **Persistence & Storage:** Entities are stored in Aiven-hosted MySQL via Spring Data JPA; profile and complaint images are uploaded to Supabase Storage buckets via `SupabaseStorageService`.
6. **Notifications:** `EmailService` dispatches OTPs, status transition updates, and SLA breach alerts asynchronously through Brevo -> Resend -> SMTP failover.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Client Tier (Expo React Native + TypeScript)"]
        Mobile["Mobile App (Android / iOS)"]
        Web["Web Portal (React Native Web)"]
        ApiClient["apiFetch Wrapper & authStorage"]
        Mobile --> ApiClient
        Web --> ApiClient
    end

    subgraph Backend["Spring Boot 4.1.0 Backend (Java 21)"]
        Sec["SecurityConfig & JwtAuthenticationFilter"]
        AuthZ["AuthorizationUtil (Role & User ID Checks)"]
        Controllers["Controllers: Auth, Complaint, User, Admin, Health"]
        Services["Services: Auth, Complaint, Admin, WorkingHoursDeadline"]
        Scheduler["ComplaintDeadlineScheduler (60s fixedDelay)"]
        StorageSvc["SupabaseStorageService"]
        EmailSvc["EmailService (Brevo -> Resend -> SMTP)"]

        Sec --> AuthZ --> Controllers --> Services
        Services --> StorageSvc
        Services --> EmailSvc
        Scheduler --> Services
        Scheduler --> EmailSvc
    end

    subgraph External["External Services & Persistence"]
        MySQL[("Aiven MySQL 8.x (SSL + IST)")]
        Supabase[("Supabase Storage (profiles, complaints)")]
        EmailAPI["Brevo / Resend REST APIs / SMTP"]
    end

    ApiClient -- "HTTPS / HTTP + Bearer JWT" --> Sec
    Services -- "Spring Data JPA" --> MySQL
    StorageSvc -- "REST API" --> Supabase
    EmailSvc -- "HTTPS / SMTP" --> EmailAPI
```

### Complaint Lifecycle Workflow

Implemented state transitions enforced in `AdminService.java` and `ComplaintStatus.java`:

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Student submits complaint
    SUBMITTED --> ASSIGNED : Admin assigns
    ASSIGNED --> IN_PROGRESS : Admin starts work
    IN_PROGRESS --> RESOLVED : Admin resolves

    SUBMITTED --> REJECTED : Admin rejects (remarks required)
    ASSIGNED --> REJECTED : Admin rejects (remarks required)
    IN_PROGRESS --> REJECTED : Admin rejects (remarks required)

    RESOLVED --> [*]
    REJECTED --> [*]
```

---

## Project Structure

```text
StudentComplaint/
├── .gitignore
├── Project_Analysis_Report.pdf
├── uploads/                                   # Root upload folder (legacy local artifacts)
├── backend/
│   ├── DockerFile                             # Multi-stage JDK 21 -> JRE 21 container build
│   ├── HELP.md
│   ├── mvnw / mvnw.cmd                        # Maven Wrapper scripts
│   ├── pom.xml                                # Spring Boot 4.1.0, Java 21, JJWT, MySQL, Lombok
│   ├── run-local.ps1                          # Windows helper to load .env and start Spring Boot
│   ├── uploads/                               # Legacy local upload subdirectories
│   └── src/
│       ├── main/
│       │   ├── java/com/project/ComplaintApp/
│       │   │   ├── ComplaintAppApplication.java   # Entry point, .env loader, IST timezone setup
│       │   │   ├── Enums/
│       │   │   │   ├── ComplaintPriority.java     # LOW, MEDIUM, HIGH
│       │   │   │   ├── ComplaintStatus.java       # SUBMITTED, ASSIGNED, IN_PROGRESS, RESOLVED, REJECTED
│       │   │   │   └── Role.java                  # STUDENT, ADMIN
│       │   │   ├── config/
│       │   │   │   ├── AuthorizationUtil.java     # User ID ownership verification
│       │   │   │   ├── DatabaseMigrationRunner.java
│       │   │   │   ├── GlobalExceptionHandler.java
│       │   │   │   ├── JwtAuthenticationFilter.java
│       │   │   │   ├── JwtUtil.java
│       │   │   │   ├── SecurityConfig.java
│       │   │   │   ├── SupabaseStorageProperties.java
│       │   │   │   └── WebConfig.java
│       │   │   ├── controller/
│       │   │   │   ├── AdminController.java
│       │   │   │   ├── AuthController.java
│       │   │   │   ├── ComplaintController.java
│       │   │   │   ├── UserContoller.java
│       │   │   │   └── controller.java            # Root health check controller
│       │   │   ├── dto/
│       │   │   │   ├── AdminDashboardResponse.java
│       │   │   │   ├── ComplaintRequest.java
│       │   │   │   ├── ComplaintResponse.java
│       │   │   │   ├── LoginRequest.java
│       │   │   │   ├── RegisterRequest.java
│       │   │   │   ├── ResetPasswordRequest.java
│       │   │   │   ├── StatusUpdateRequest.java
│       │   │   │   └── UserResponse.java
│       │   │   ├── entities/
│       │   │   │   ├── Category.java
│       │   │   │   ├── Complaint.java
│       │   │   │   ├── EmailOtp.java
│       │   │   │   └── User.java
│       │   │   ├── repository/
│       │   │   │   ├── CategoryRepository.java
│       │   │   │   ├── ComplaintRepository.java
│       │   │   │   ├── EmailOtpRepository.java
│       │   │   │   └── UserRepository.java
│       │   │   └── services/
│       │   │       ├── AdminService.java
│       │   │       ├── AuthService.java
│       │   │       ├── ComplaintDeadlineScheduler.java
│       │   │       ├── ComplaintService.java
│       │   │       ├── EmailService.java
│       │   │       ├── SupabaseStorageService.java
│       │   │       └── WorkingHoursDeadlineService.java
│       │   └── resources/
│       │       ├── application.yml
│       │       └── META-INF/additional-spring-configuration-metadata.json
│       └── test/java/com/project/ComplaintApp/
│           ├── ComplaintAppApplicationTests.java
│           └── services/
│               ├── AuthServiceTest.java
│               └── WorkingHoursDeadlineServiceTest.java
└── frontend/
    ├── .gitignore
    ├── app.json                               # Expo app config
    ├── eas.json                               # EAS build profiles (development, preview, production)
    ├── package.json                           # Expo SDK 57, React Native 0.86.3, TypeScript
    ├── tsconfig.json
    ├── app/
    │   ├── _layout.tsx                        # Root Stack & ThemeProvider
    │   ├── index.tsx                          # Animated splash & session check
    │   ├── login.tsx                          # Login screen
    │   ├── register.tsx                       # Student OTP registration
    │   ├── forgotPassword.tsx                 # OTP password reset
    │   ├── dashboard.tsx                      # Student dashboard
    │   ├── addComplaint.tsx                   # Complaint submission (camera capture)
    │   ├── myComplaints.tsx                   # Student complaint history
    │   ├── profile.tsx                        # Student profile & avatar management
    │   ├── modal.tsx                          # Starter template modal (unused)
    │   ├── (tabs)/                            # Starter template tabs (unused)
    │   └── admin/
    │       ├── dashboard.tsx                  # Admin dashboard
    │       ├── complaints.tsx                 # Admin search, filter & paginated list
    │       └── complaintDetails.tsx           # Admin complaint details & status updates
    ├── assets/images/                         # App icons and splash assets
    ├── components/                            # ThemeToggle and Expo starter UI components
    ├── constants/
    │   ├── api.ts                             # apiFetch wrapper & base URL resolution
    │   ├── responsive.ts                      # Mobile / Tablet / Desktop breakpoint hook
    │   └── theme.ts                           # Light and dark color tokens
    ├── context/
    │   └── ThemeContext.tsx                   # Persistent theme state
    ├── hooks/                                 # useAppTheme and color-scheme hooks
    └── utils/
        ├── authStorage.ts                     # SecureStore (native) / localStorage (web)
        └── dateUtils.ts                       # IST (Asia/Kolkata) parsing & formatting
```

---

## Application Setup and Installation

### Prerequisites

- **Java Development Kit (JDK):** Java 21 (`pom.xml` specifies `<java.version>21</java.version>`).
- **Maven:** Included via the Maven Wrapper (`backend/mvnw.cmd` on Windows, `backend/mvnw` on Unix), or Maven 3.9+.
- **Node.js & npm:** LTS Node.js and npm for Expo SDK 57.
- **Database:** MySQL 8.x instance (configured for Aiven Cloud MySQL with SSL in `application.yml`).
- **Cloud Storage:** A Supabase project with public storage buckets named `profiles` and `complaints`.
- **Expo Client / Emulator:** Expo Go app on Android/iOS, Android Studio Emulator, or a modern web browser.

### Backend Setup

1. Navigate to the `backend` directory:

   ```powershell
   cd backend
   ```

2. Create a `backend/.env` file with your own credentials (see [Environment Variables](#environment-variables)). `ComplaintAppApplication.java` automatically loads `.env` from `.env`, `backend/.env`, or `../backend/.env` at startup.

3. Build and verify dependencies using the Maven Wrapper:

   ```powershell
   .\mvnw.cmd clean compile
   ```

4. Run the Spring Boot server:

   ```powershell
   .\mvnw.cmd spring-boot:run
   ```

   Alternatively, use the included PowerShell helper script which loads `backend/.env` into the process environment and runs the wrapper:

   ```powershell
   .\run-local.ps1
   ```

   By default, `application.yml` binds to `0.0.0.0` on port `10000` (configurable via `SERVER_PORT`).

   **Optional Docker Build** (note the file is named `backend/DockerFile`, which exposes port `8080` while `application.yml` defaults `SERVER_PORT` to `10000`):

   ```powershell
   cd backend
   docker build -f DockerFile -t student-complaint-backend .
   docker run -p 10000:10000 --env-file .env student-complaint-backend
   ```

### Frontend Setup

1. Navigate to the `frontend` directory:

   ```powershell
   cd frontend
   ```

2. Install npm dependencies:

   ```powershell
   npm install
   ```

3. Create a `frontend/.env` file and set the backend API URL:

   ```env
   EXPO_PUBLIC_API_BASE=http://localhost:10000
   ```

   > When testing on a physical Android/iOS device on the same LAN, replace `localhost` with your machine's local IPv4 address (e.g., `http://192.168.x.x:10000`) or your deployed HTTPS backend URL.

4. Start the Expo development server:

   ```powershell
   npx expo start
   ```

   Or run platform-specific scripts defined in `frontend/package.json`:

   ```powershell
   # Run on Web
   npm run web

   # Run on Android
   npm run android

   # Run on iOS (macOS)
   npm run ios
   ```

---

## Environment Variables

Configure these variables locally using `.env` files (never commit real secrets). Users must supply their own credentials.

### Backend (`backend/.env`)

| Category | Variable | Placeholder Example | Description |
|---|---|---|---|
| **Database** | `AIVEN_HOST` | `your_mysql_host.aivencloud.com` | MySQL database hostname |
| **Database** | `AIVEN_PORT` | `12345` | MySQL database port |
| **Database** | `AIVEN_DB` | `your_database_name` | Target MySQL schema name |
| **Database** | `AIVEN_USERNAME` | `your_db_username` | MySQL username |
| **Database** | `AIVEN_PASSWORD` | `your_db_password` | MySQL password |
| **Object Storage** | `SUPABASE_URL` | `https://your-project.supabase.co` | Supabase project base URL |
| **Object Storage** | `SUPABASE_SERVICE_ROLE_KEY` | `your_supabase_service_role_key` | Supabase service role key for bucket uploads/deletions |
| **JWT** | `JWT_SECRET_KEY` | `your_256_bit_jwt_secret_key` | Secret key (>= 32 bytes) for HMAC-SHA256 JWT signing |
| **Email (Primary)** | `BREVO_API_KEY` | `your_brevo_api_key` | Brevo v3 REST API key (HTTPS port 443) |
| **Email (Primary)** | `BREVO_FROM_EMAIL` | `noreply@yourdomain.edu` | Sender email for Brevo (falls back to `EMAIL_USERNAME`) |
| **Email (Secondary)** | `RESEND_API_KEY` | `your_resend_api_key` | Resend REST API key (HTTPS port 443) |
| **Email (Secondary)** | `RESEND_FROM_EMAIL` | `onboarding@resend.dev` | Sender address for Resend |
| **Email (SMTP)** | `MAIL_HOST` | `smtp.gmail.com` | SMTP server host (default: `smtp.gmail.com`) |
| **Email (SMTP)** | `MAIL_PORT` | `587` | SMTP server port (default: `587`) |
| **Email (SMTP)** | `EMAIL_USERNAME` | `your_smtp_email@gmail.com` | SMTP username |
| **Email (SMTP)** | `EMAIL_PASSWORD` | `your_smtp_app_password` | SMTP password / app password |
| **Server** | `SERVER_PORT` | `10000` | HTTP server port (default: `10000`) |

### Frontend (`frontend/.env`)

| Variable | Placeholder Example | Description |
|---|---|---|
| `EXPO_PUBLIC_API_BASE` | `http://localhost:10000` | Base URL of the Spring Boot backend API |

> **Security Note:** In Expo, any environment variable prefixed with `EXPO_PUBLIC_` is embedded directly into the compiled JavaScript bundle and is readable by anyone inspecting the app or web bundle. **Never** store API keys, database passwords, or JWT secrets in `frontend/.env` or with an `EXPO_PUBLIC_` prefix.

---

## API Documentation

All endpoints verified against the Spring Boot controllers (`controller.java`, `AuthController.java`, `ComplaintController.java`, `UserContoller.java`, `AdminController.java`) and `SecurityConfig.java`:

| Method | Endpoint | Purpose | Authentication / Access |
|---|---|---|---|
| `GET` | `/` | Root backend health check | Public |
| `POST` | `/api/auth/register` | Register a student with OTP validation (`multipart/form-data`, optional `profilePhotoFile`) | Public |
| `POST` | `/api/auth/send-otp` | Generate and email a 6-digit registration OTP (5-min expiry) | Public |
| `POST` | `/api/auth/login` | Authenticate credentials and return JWT + user metadata | Public |
| `POST` | `/api/auth/forgot-password/send-otp` | Send a 6-digit password reset OTP to a registered email | Public |
| `POST` | `/api/auth/forgot-password/reset` | Verify reset OTP and update password | Public |
| `GET` | `/api/auth/test` | Authentication route connectivity check | Public |
| `POST` | `/api/complaints/{userId}` | Submit a complaint (`multipart/form-data`, optional `imageFile`) with auto-calculated SLA deadline | Authenticated (`STUDENT` / owner `userId`) |
| `GET` | `/api/complaints/getMyComplaint/{userId}` | Fetch all complaints submitted by `{userId}`, sorted by date and status | Authenticated (`STUDENT` / owner `userId`) |
| `GET` | `/api/complaints/categories` | Fetch all available complaint categories | Authenticated |
| `GET` | `/api/users/getProfile/{userId}` | Fetch user profile details | Authenticated (owner `userId`) |
| `POST` | `/api/users/{userId}/photo` | Upload or replace profile photo in Supabase Storage (also mapped to `/api/users/updatePhoto/{userId}`) | Authenticated (owner `userId`) |
| `GET` | `/api/admin/dashboard` | Fetch complaint summary counts and 5 most recent complaints | Authenticated (`ROLE_ADMIN`) |
| `GET` | `/api/admin/complaints` | Fetch paginated complaints (default `size=5`, sorted by `createdAt` DESC) | Authenticated (`ROLE_ADMIN`) |
| `GET` | `/api/admin/Allcomplaints` | Fetch all complaints across departments | Authenticated (`ROLE_ADMIN`) |
| `GET` | `/api/admin/complaints/{id}` | Fetch detailed view of a single complaint (with anonymized student identity) | Authenticated (`ROLE_ADMIN`) |
| `PUT` | `/api/admin/complaints/{id}/status` | Advance complaint status or reject with mandatory `adminRemarks`; sends student email notification | Authenticated (`ROLE_ADMIN`) |

---

## Security

### Implemented Security Mechanisms

- **Stateless JWT Authentication:** `SecurityConfig.java` disables sessions (`SessionCreationPolicy.STATELESS`) and validates `Authorization: Bearer <token>` headers on every request via `JwtAuthenticationFilter.java`.
- **HMAC-SHA256 Signing:** `JwtUtil.java` signs and verifies tokens using `Keys.hmacShaKeyFor(...)` with a 24-hour (`86,400,000 ms`) expiration window.
- **Role-Based Access Control (RBAC):** `/api/admin/**` requires `ROLE_ADMIN`; `/api/complaints/**` and `/api/users/**` require an authenticated user.
- **Horizontal Authorization (IDOR Protection):** `AuthorizationUtil.checkUserAccess(userId)` verifies that the `userId` path parameter matches the authenticated user ID extracted from the JWT claims.
- **Password Hashing & Serialization Safety:** `AuthService.java` hashes passwords with `BCryptPasswordEncoder`, and `User.java` annotates the `password` field with `@JsonIgnore` (in addition to mapping responses through `UserResponse`).
- **Institutional Email Validation:** `AuthService.java`, `register.tsx`, and `forgotPassword.tsx` validate email formatting and institutional domain rules before issuing OTPs or accounts.
- **Secure Mobile Token Storage:** `frontend/utils/authStorage.ts` stores JWTs and user metadata in hardware-backed `expo-secure-store` on iOS/Android (and `localStorage` / `AsyncStorage` on web).
- **Parameterized Queries:** Repositories (`ComplaintRepository`, `EmailOtpRepository`, `UserRepository`) use Spring Data JPA derived queries and parameterized JPQL (`@Param`) to prevent SQL injection.
- **Admin View Anonymization:** `ComplaintResponse.fromEntityForAdmin` strips student `userId`, `studentEmail`, `studentDivision`, and replaces `studentName` with `"Anonymous Student"`.

### Security Considerations (Verified in Current Source Code)

- **Permissive CORS Configuration (High Priority):** `SecurityConfig.java` currently configures `allowedOrigins(List.of("*"))` and `allowedHeaders(List.of("*"))`. In production, restrict allowed origins to the specific deployed frontend domain(s).
- **Email API Key in Local `frontend/.env` (High Priority):** Although `.env` files are excluded from Git by `.gitignore` and `RESEND_API_KEY` does not have the `EXPO_PUBLIC_` prefix, a `RESEND_API_KEY` entry is currently present in the local `frontend/.env` file. Email provider keys belong exclusively in `backend/.env` and should be removed from `frontend/.env` and rotated if ever shared.
- **Allowed Domain Configuration in `application.yml`:** `application.yml` currently sets `app.college.allowed-email-domain: scet.ac.in,gmail.com`, permitting `@gmail.com` in addition to `@scet.ac.in` on the backend. Remove `gmail.com` before production deployment if only `@scet.ac.in` emails should be accepted.
- **Plain HTTP Fallback URL (`frontend/constants/api.ts`):** When `EXPO_PUBLIC_API_BASE` is unset and the app runs outside Web, `api.ts` falls back to `http://10.118.31.1:10000` over unencrypted HTTP. Always configure an HTTPS URL via `EXPO_PUBLIC_API_BASE` for production builds.
- **Verbose Stdout Logging:** `EmailService.java` logs 6-digit registration and password-reset OTP codes to stdout (`System.out.println`), and `AuthController.java` / `AuthorizationUtil.java` log user emails, user IDs, and Spring Security `Authentication` objects to stdout. Replace these with structured logging at appropriate levels and remove OTP stdout printing in production.

---

## SLA and Complaint Management

The backend enforces working-hour Service-Level Agreements (SLAs) rather than raw elapsed clock hours via `WorkingHoursDeadlineService.java` and `ComplaintDeadlineScheduler.java`, operating strictly in **Indian Standard Time (`Asia/Kolkata`, UTC+05:30)**:

| Priority | SLA Duration | Equivalent Working Days (8h/day) |
|---|---|---|
| `HIGH` | `12` working hours | 1.5 working days |
| `MEDIUM` | `24` working hours | 3 working days |
| `LOW` | `48` working hours | 6 working days |

### How Working-Hours Calculation Works

- **Active College Window:** **Monday to Friday, 09:00 AM – 05:00 PM IST** (8 working hours per day). *(Note: A Javadoc comment in `WorkingHoursDeadlineService.java` mentions "Monday through Saturday", whereas the implemented `WORK_DAYS` `EnumSet` is `MONDAY` through `FRIDAY`.)*
- **Non-Working Hours Handling:**
  - Complaints submitted before `09:00 AM` start counting from `09:00 AM` the same working day.
  - Complaints submitted at or after `05:00 PM` start counting at `09:00 AM` on the next working day.
  - Complaints submitted on Saturday or Sunday are adjusted to `09:00 AM` on Monday.
- **SLA Breach Detection:** `ComplaintDeadlineScheduler` runs every **60 seconds** (`fixedDelay = 60000`, `initialDelay = 15000`), queries `ComplaintRepository.findOverdueUnresolvedComplaints` for non-`RESOLVED` and non-`REJECTED` complaints whose `deadline <= now` (IST) and `deadlineMissedEmailSent` is false/null, dispatches an SLA breach alert email via `EmailService.sendDeadlineMissedEmail`, and marks `deadlineMissedEmailSent = true` to avoid duplicate alerts.

---

## Screenshots and Application Preview

Application UI screenshots are **not currently included** in this repository (`frontend/assets/images/` contains app icons and splash assets only).

*Optional Placeholder — Add verified screenshots here (for example under `docs/screenshots/`) once captured:*

```markdown
<!--
| Student Dashboard | Submit Complaint | Admin Dashboard |
| :---: | :---: | :---: |
| ![Student Dashboard](docs/screenshots/student-dashboard.png) | ![Submit Complaint](docs/screenshots/add-complaint.png) | ![Admin Dashboard](docs/screenshots/admin-dashboard.png) |
-->
```

---

## Future Improvements

The following items are **not currently implemented** and represent planned or recommended enhancements:

- **Student Feedback & Reopen Workflow:** Allow students to rate resolution satisfaction or reopen a `RESOLVED`/`REJECTED` complaint within a defined time window.
- **Student UI SLA Badges:** Display `deadline`, `isOverdue`, and `slaHours` visually on complaint cards in `frontend/app/myComplaints.tsx` (currently these fields are returned by the API and rendered on `admin/complaintDetails.tsx`, while students receive email alerts on SLA breaches).
- **Bulk Admin Actions & Audit Exports:** Add multi-select status updates and CSV/PDF export capabilities on the admin portal.
- **Expanded Automated Testing:** Add controller integration tests (`@WebMvcTest`) and React Native/Jest component tests (the backend currently includes `ComplaintAppApplicationTests`, `AuthServiceTest`, and `WorkingHoursDeadlineServiceTest`).
- **Structured Logging & Log Hygiene:** Replace `System.out.println` statements with SLF4J (`@Slf4j`) and suppress OTP/user-detail console output in production.
- **Starter Template & Legacy Cleanup:** Remove unused Expo starter files (`frontend/app/(tabs)/` and `frontend/app/modal.tsx`) and remove legacy local `/uploads/**` static resource handlers in `WebConfig.java` and `SecurityConfig.java` since media is stored on Supabase Storage.
- **Gallery Attachment Option for Complaints:** Optionally allow gallery selection alongside camera capture in `addComplaint.tsx` if non-live photo attachments are desired.

---

## Team Contributions

Git commit history in this repository reflects commits authored under a single Git contributor account, and separate individual task logs are not present in the repository. Based on the logical module separation documented in `Project_Analysis_Report.pdf`, development responsibilities span four core areas:

- **Frontend UI/UX & Responsive Design:** Design tokens (`theme.ts`), light/dark `ThemeContext`, responsive breakpoints (`responsive.ts`), animated splash screen (`index.tsx`), and screen layouts.
- **Frontend Logic & API Integration:** Centralized `apiFetch` interceptor (`api.ts`), platform-aware credential storage (`authStorage.ts`), IST date utilities (`dateUtils.ts`), OTP countdowns, camera/gallery integration, and admin search/filter/pagination.
- **Backend APIs, Security & SLA Engine:** REST controllers, Spring Security JWT filter chain, IDOR guards (`AuthorizationUtil`), `AdminService` status state machine, `WorkingHoursDeadlineService`, and `ComplaintDeadlineScheduler`.
- **Database, Cloud Storage, Email & Deployment:** JPA entities and JPQL repositories, `DatabaseMigrationRunner`, Supabase Storage REST integration, Brevo/Resend/SMTP multi-tier email delivery, and multi-stage `DockerFile` configuration.

---

## Conclusion

**StudentComplaint** provides Sarvajanik College of Engineering & Technology (SCET) with a structured, cross-platform grievance redressal system combining an Expo React Native frontend with a Spring Boot 4.1.0 REST API, Aiven MySQL persistence, Supabase cloud image storage, multi-provider email notifications, and working-hour SLA monitoring in Indian Standard Time.

---

## License

No `LICENSE` file is currently present in this repository. All rights and usage terms remain unspecified until a license file is added by the repository owner.
