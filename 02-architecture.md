# LYFT — ARCHITECTURAL DECISIONS

## 1. Shape-of-System Decision

**Decision:** Three-Tier Architecture with a Modular Monolithic Backend.

LYFT will adopt a Three-Tier Architecture consisting of a frontend, backend and database layer. The backend will follow a Modular Monolithic approach, where functionalities such as authentication, ride management, matching and dispatch, payments, location tracking and notifications are organized into separate modules within a single backend application.

**Reason:** This approach simplifies development, testing and deployment while maintaining separation of responsibilities. It allows the development team to independently manage and maintain individual modules without the infrastructure complexity and communication overhead associated with microservices at the initial stage.

---

## 2. Database Decision & Hosting

**Database:** PostgreSQL  
**Hosting:** Supabase

LYFT will use PostgreSQL as its primary database, hosted on Supabase.

**Reason:** LYFT requires a relational database to manage interconnected data such as riders, drivers, vehicles, ride requests, payments and ride records. PostgreSQL provides relational integrity, transaction support and efficient data management. Supabase will be used to host and manage the database, reducing the need to independently configure and maintain database infrastructure.

---

## 3. What to Buy vs. What to Build

### Build 

| Component | Purpose |
|---|---|
| Rider Interface | Allows riders to request rides, view ride progress and manage their accounts. |
| Driver Interface | Allows drivers to manage availability, accept rides and view ride details. |
| Admin Dashboard | Enables platform administration, user management and monitoring. |
| Backend API | Handles communication between frontend applications, business logic and the database. |
| Authentication & Authorization | Manages user authentication, roles and access permissions. |
| Ride Management | Handles ride requests, cancellations and ride status updates. |
| Matching & Dispatch | Matches riders with suitable drivers and coordinates ride assignment. |
| Fare Management | Calculates fares based on the platform's pricing rules. |
| Ride Tracking Logic | Manages ride progress and location-related data. |
| Ratings & Reviews | Manages rider and driver feedback. |
| Platform Business Logic | Implements LYFT-specific rules, workflows and functionalities. |

### Buy / Integrate

| Service | Purpose |
|---|---|
| Supabase | Provides managed PostgreSQL database hosting and management. |
| Vercel | Hosts and deploys the frontend applications. |
| Render | Hosts and deploys the backend application. |
| Payment Gateway | Handles payment processing and financial transactions. |
| Maps & Geolocation API | Provides mapping, geolocation and route-related services. |
| Notification Service | Supports delivery of notifications, emails or SMS. |
| Git & GitHub | Supports version control, collaboration and code management. |

**Decision Rationale:**

LYFT will build its core ride-hailing functionalities and platform-specific business logic in-house while integrating existing third-party services for infrastructure-dependent functionalities such as payment processing, mapping, database hosting and notification delivery.

This approach reduces development time, avoids reinventing established services and allows the team to focus on building the core functionalities of the platform.