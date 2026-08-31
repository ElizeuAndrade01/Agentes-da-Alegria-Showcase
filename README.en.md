**To read the Portuguese version, click here:** [SHOWCASE in Portuguese](./README.md)

# 🌟 Agentes da Alegria (Back-End Showcase)

> **Note:** This is a *Showcase* repository. The original source code is private, but this space documents the engineering, architecture, and product flow developed voluntarily for the NGO Agentes da Alegria.

The platform was created to help the NGO transition away from chaotic messaging groups, offering a structured solution for event management, volunteer engagement, and discussion forums.

## 🚀 Technologies Used

* **Backend:** NestJS, TypeScript, Node.js
* **Database:** PostgreSQL, Sequelize (ORM)
* **Architecture:** RESTful API, Single Table Design (Controlled via ENUM)
* **Infrastructure:** Docker, Docker Compose

## 📖 Project Documentation (Step-by-Step)

To demonstrate the complete development cycle, the documentation is divided into the following stages:

1. 🔗 [Requirements Gathering (Product Discovery)](./REQUIREMENTS.en.md)
Personas, User Stories, and Project Briefing.
2. 🔗 [Conception & UX (Ecosystem)](./CONCEPTION.en.md)
Interaction roles and the interface metaphor ("The Square").
3. 🔗 [Architecture & Data Engineering](./ARCHITECTURE.en.md)
ER Diagrams, NestJS Design Patterns, and the logic of Nested Comments (Tree/Matryoshka).
4. 🔗 [API Endpoints & Output (Postman)](./API-ENDPOINTS.en.md)
Examples of requests and database responses (JSON).

## ⚡ API Documentation (Swagger)

The map of the developed routes (such as user CRUD and the hierarchical payload for discussions) is available in our base Swagger.

* Access the file [`docs/swagger.json`](./docs/swagger.json).
* Paste the content into the [Swagger Editor](https://editor.swagger.io/) to view the interactive interface.

## 👨‍💻 Author

**Elizeu Andrade**
Back-End Developer | [LinkedIn](https://www.linkedin.com/in/elizeuandrade/) | [Portfolio](https://github.com/ElizeuAndrade01)