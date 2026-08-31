# 🏗️ Architecture & Data Modeling

The API was built in **Node.js** using the **NestJS** framework, adhering to strict dependency injection standards and domain-driven separation. The chosen database was **PostgreSQL**, managed via `Sequelize`.

## ⚙️ REST Flow & Layers

The architecture ensures security for every request. The payload passes through validators, authentication control (JWT), and authorization layers (`RolesGuard`) before reaching the Controllers and Services.

The NestJS application structure was divided into the following domain modules:

```text
src/
├── auth/                 # Authentication and JWT validation
├── contactInfoElement/   # Contact information management
├── discussionElements/   # Threads and nested comments (Tree Structure)
├── event/                # NGO events and action management
├── profile/              # User profiles
├── registeredUser/       # Main User entity (CRUD)
├── tags/                 # Dynamic categorization system
├── userpassword/         # Isolation and secure credential storage
├── app.controller.ts     
├── app.module.ts         # Root module
├── app.service.ts        
└── main.ts               # Application bootstrap

```

## 👤 Use Case Modeling

To map out interactions, permissions, and API business rules, a Use Case Diagram was created. It details the permitted action flows for the three main actors in the ecosystem: Guest, Volunteer, and Coordinator.

Through this modeling, we structured the system's access boundaries, ensuring that management features (such as approving new users, managing NGO information, or unrestricted thread deletion) remained isolated for Coordinators. Meanwhile, active event participation (RSVPing) and forum interaction were made available to registered Volunteers.

![Diagrama de Casos de Uso](./docs/imgs/AGENTES%20DA%20ALEGRIA%20APP%20-%20DIAGRAMA%20CASOS%20DE%20USO.png)

## 🗄️ Database Modeling (ERD)

The relational database was strategically modeled to avoid redundancy and prioritize performance for complex queries involving events, users, and forum interactions.

![Diagrama Entidade Relacionamento](./docs/imgs/AGENTES%20DA%20ALEGRIA%20-%20DIAGRAMA%20ENTIDADE%20RELACIONAMENTO.png)

### 📌 Key Architectural Decisions

* **Single Table Design for Permissions:**
Instead of splitting data into separate tables for "Volunteers" and "Coordinators", an `ENUM ('Volunteer', 'Coordinator')` variable was used in the `RegisteredUser` entity. Route permissions are tied directly to this value, optimizing processing and avoiding unnecessary *JOINs*.
* **Forum Polymorphism:**
To accommodate general community threads alongside event-specific threads without duplicating tables, a `Pool Referenced` logic was applied. This dynamically binds cross-references (`object id match`) between the Forum and Event entities.
* **Credential Isolation (Security):**
Passwords and security hashes (*salts*) are securely isolated in a dedicated table named `PASSWORD`. This separation (reflected in the `userpassword` domain folder) ensures that fetching public profile information (`Profile`) never exposes or intersects with sensitive authentication data.
---



⬅️ **[2. Conception & UX](./CONCEPTION.en.md)** | 🏠 **[Home](./README.en.md)** | **[4. API Endpoints ➡️](./API-ENDPOINTS.en.md)**