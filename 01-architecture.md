# LYFT — SOFTWARE ARCHITECTURE DRAFT

## 1. Proposed Architecture

The LYFT platform is proposed to adopt a **Three-Tier Architecture** with a **Modular Monolithic Backend**. The system will consist of a frontend for user interaction, a backend responsible for application logic and request processing, and a database for storing and managing application data.

### 1.1 Architecture Diagram

```mermaid
flowchart TD
    A["Rider Application"]
    B["Driver Application"]
    C["Admin Dashboard"]

    A --> D["Backend API"]
    B --> D
    C --> D

    D --> E["Authentication"]
    D --> F["Ride Management"]
    D --> G["Matching & Dispatch"]
    D --> H["Payments"]
    D --> I["Notifications"]
    D --> J["Location Services"]

    E --> K[("PostgreSQL")]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

*Figure 1: Proposed architecture of the LYFT platform.*

The proposed architecture separates user interfaces, backend processing and data storage. The backend will be structured into functional modules within a single application, allowing the development team to maintain individual functionalities without requiring separate deployments for each module.

### 1.2 Architectural Style

A Modular Monolithic architecture is proposed for the backend. This approach allows functionalities such as authentication, ride management, payments, notifications and ride matching to operate as distinct modules within one backend application.

```mermaid
flowchart TD
    A["LYFT Backend"]

    A --> B["Authentication"]
    A --> C["Users"]
    A --> D["Ride Requests"]
    A --> E["Matching & Dispatch"]
    A --> F["Fare Management"]
    A --> G["Payments"]
    A --> H["Location Tracking"]
    A --> I["Notifications"]
    A --> J["Ratings"]

    B --> K[("Shared Database")]
    C --> K
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

*Figure 2: Modular structure of the backend.*

This architectural style is proposed because it simplifies initial development and deployment while maintaining separation of responsibilities. It allows modules to be independently developed, tested and maintained within the backend, while avoiding the infrastructure and communication overhead associated with a microservices architecture at the initial stage.

---

## 2. Backend Components

The backend will serve as the central processing unit of the LYFT platform, handling application requests, business logic, data processing and communication between the frontend and the database.

### 2.1 Backend Component Diagram

```mermaid
flowchart TD
    A["Frontend Applications"] --> B["REST API"]

    B --> C["Controllers"]
    C --> D["Services"]

    D --> E["Authentication & Authorization"]
    D --> F["User Management"]
    D --> G["Ride Request Management"]
    D --> H["Ride Matching"]
    D --> I["Driver Dispatch"]
    D --> J["Fare Calculation"]
    D --> K["Payment Management"]
    D --> L["Ride Tracking"]
    D --> M["Notifications"]
    D --> N["Ratings & Reviews"]
    D --> O["Admin Management"]

    E --> P["Data Access"]
    F --> P
    G --> P
    H --> P
    I --> P
    J --> P
    K --> P
    L --> P
    M --> P
    N --> P
    O --> P

    P --> Q[("PostgreSQL")]
```

*Figure 3: Backend component structure.*

### 2.2 Backend Component Responsibilities

| Component | Responsibility |
|---|---|
| Authentication & Authorization | Handles authentication, identity verification and access permissions. |
| User Management | Manages rider and driver profiles and account information. |
| Ride Request Management | Processes ride requests, cancellations and request details. |
| Ride Matching | Identifies suitable drivers for ride requests based on proximity and availability. |
| Driver Dispatch | Coordinates driver assignment and ride acceptance. |
| Fare Management | Calculates ride fares based on applicable pricing rules, distance and duration. |
| Payment Management | Handles payment processing, transaction records and payment status. |
| Ride Tracking | Manages driver location updates and ride progress. |
| Notifications | Sends ride confirmations, driver arrival alerts and other ride updates. |
| Ratings & Reviews | Manages rider and driver feedback. |
| Admin Management | Supports platform administration, monitoring and reporting. |

### 2.3 Backend Request Processing

```mermaid
flowchart LR
    A["Frontend Request"] --> B["Route"]
    B --> C["Controller"]
    C --> D["Service"]
    D --> E["Repository"]
    E --> F[("Database")]

    F --> E
    E --> D
    D --> C
    C --> B
    B --> A
```

*Figure 4: Backend request-processing flow.*

The backend will adopt a structured request-processing approach. Routes will direct requests to controllers, controllers will handle incoming request data, services will execute business logic, and repositories will manage database operations.

---

## 3. Technology Selection and Justification

The technologies proposed for the LYFT platform were selected based on the system's requirements, development efficiency, maintainability, integration capabilities and suitability for building a ride-hailing application.

### 3.1 Proposed Technology Stack

```mermaid
flowchart TD
    A["Frontend"] --> B["React"]
    B --> C["Vite"]
    B --> D["Tailwind CSS"]

    E["Backend"] --> F["Node.js"]
    F --> G["Express.js"]

    H["Database"] --> I["PostgreSQL"]
    I --> J["Supabase"]

    K["Deployment"] --> L["Vercel"]
    K --> M["Render"]
```

*Figure 5: Proposed technology stack.*

### 3.2 Technology Rationale

| Technology | Purpose | Reason for Selection |
|---|---|---|
| React | Frontend development | Selected for its component-based architecture, which supports reusable UI components, maintainability and the development of interactive user interfaces. |
| Vite | Frontend tooling | Selected for its fast development server, efficient build process and improved development experience. |
| Tailwind CSS | Frontend styling | Selected to facilitate responsive interface development, maintain design consistency and reduce the need for extensive custom CSS. |
| Node.js | Backend runtime | Selected because it supports asynchronous processing, which is beneficial for handling concurrent application requests and operations such as location updates and ride requests. It also allows JavaScript to be used across the frontend and backend. |
| Express.js | Backend framework | Selected for its lightweight structure, flexibility, middleware support and ability to facilitate REST API development and backend modularization. |
| PostgreSQL | Database | Selected because the platform requires structured and relational data management. PostgreSQL supports relational integrity, transactions and complex queries, which are useful for managing users, rides, drivers and payment records. |
| Supabase | Database hosting and services | Selected to simplify PostgreSQL hosting, database management and access to supporting services, reducing the infrastructure setup required during development. |
| Vercel | Frontend hosting | Selected for its convenient frontend deployment, Git integration and support for deploying web applications. |
| Render | Backend hosting | Selected to provide a deployment environment for the Node.js backend and its API endpoints without requiring the team to manage a dedicated server infrastructure initially. |
| Git & GitHub | Version control | Selected to support collaborative development, code tracking, branching, code reviews and project management. |

---

## 4. Application Communication

The frontend applications will communicate with the backend through REST API endpoints. The backend will validate incoming requests, execute the appropriate business logic and interact with the database where necessary.

### 4.1 Request Flow

```mermaid
sequenceDiagram
    participant R as Rider Application
    participant API as Express API
    participant S as Ride Service
    participant DB as PostgreSQL

    R->>API: Submit Ride Request
    API->>API: Validate Request
    API->>S: Process Request
    S->>DB: Save Ride Request
    DB-->>S: Confirmation
    S-->>API: Request Result
    API-->>R: Response
```

*Figure 6: Ride request communication flow.*

---

## 5. Deployment Architecture

The platform is proposed to be deployed using separate hosting environments for the frontend, backend and database.

### 5.1 Deployment Diagram

```mermaid
flowchart TD
    A["Rider Application"]
    B["Driver Application"]
    C["Admin Dashboard"]

    A --> D["Vercel"]
    B --> D
    C --> D

    D -->|"HTTPS / REST API"| E["Render - Backend"]

    E --> F[("Supabase - PostgreSQL")]

    E --> G["External Services"]
```

*Figure 7: Proposed deployment architecture.*

| Component | Deployment | Purpose |
|---|---|---|
| Frontend | Vercel | Hosts the frontend applications. |
| Backend | Render | Hosts the backend application and API endpoints. |
| Database | Supabase | Provides hosted PostgreSQL database services. |
| Communication | HTTPS | Enables secure communication between the frontend and backend. |
| Version Control | GitHub | Stores source code and supports collaborative development. |

---

## 6. Summary of Architectural Decisions

| Architectural Decision | Proposed Solution |
|---|---|
| Architectural Pattern | Three-Tier Architecture |
| Backend Architecture | Modular Monolith |
| Frontend | React |
| Frontend Tooling | Vite |
| Styling | Tailwind CSS |
| Backend Runtime | Node.js |
| Backend Framework | Express.js |
| API Communication | REST API |
| Database | PostgreSQL |
| Database Hosting | Supabase |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |
| Version Control | Git & GitHub |

## 3. Explanation for Technology Selection

The technologies selected for the LYFT platform are based on the application's requirements, development efficiency, ease of integration, maintainability and future scalability.

| Technology | Reason for Selection |
|---|---|
| **React.js** |  It supports reusable components and interactive user interfaces. This makes it easier to develop and maintain separate interfaces for students, drivers and administrators. |
| **Vite** |  It provides a fast development environment, instant updates during coding and optimized production builds. |
| **Tailwind CSS** | It simplifies responsive interface development and maintain consistent styling across different screen sizes. |
| **Node.js** | Its asynchronous processing supports multiple requests efficiently. This is useful for handling ride requests and other simultaneous user activities. It also allows JavaScript to be used across the frontend and backend. |
| **Express.js** | It simplifies backend development, REST API creation, request routing and middleware integration. It also supports organizing backend functionalities into manageable modules. |
| **PostgreSQL** | LYFT requires a relational database to manage connected records such as students, drivers, vehicles, locations, ride requests and payments. It also provides data integrity and transaction support. |
| **Supabase** | It provides managed PostgreSQL hosting, reducing the need to configure and maintain database infrastructure independently. |
| **Vercel** | It simplifies frontend hosting and deployment, with convenient integration with GitHub. |
| **Vercel** | It simplifies frontend hosting and deployment, with convenient integration with GitHub. |
| **Render** | It provides a managed hosting environment for deploying the Node.js and Express backend without requiring a dedicated server. |
| **Git and GitHub** | To support version control, collaborative development, code tracking, branching and management of project changes. |

### Overall Explanation for Technology Selection

The selected technologies provide a practical foundation for developing LYFT as a mobile-friendly web application. They support the platform's major requirements, including user management, ride requests, driver dispatch, fare calculation and data management.

The combination also reduces development complexity by using widely supported technologies and managed hosting services. This makes the proposed architecture suitable for the initial implementation while allowing the application to accommodate future improvements.