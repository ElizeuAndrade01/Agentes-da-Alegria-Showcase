# 📋 Requirements & Product Discovery

The app initiative emerged from the need to improve communication, organize social events, and boost volunteer engagement within the Agentes da Alegria NGO. The application was conceptualized following various stakeholder discussions and user interviews.

## 👥 Personas

Based on data gathered through surveys and interviews, we identified the following core user profiles:

* **Mariana (Inactive Member):** A working student. She needs a more flexible way to participate in the NGO due to her busy schedule.
* **Carlos (Inactive Member):** Has mobility challenges. He wants to contribute to the NGO and feel included without needing to commute frequently.
* **Júlia (Active Member):** Has been participating for over a year. She wants to strengthen the NGO's bonds and foster closer connections among members.

## 🎯 Key Functional Requirements

The system was structured into hierarchical access levels:

**General / Security**

* The system must securely store passwords and use UUIDs to protect transactions.

**Guest User**

* Can view upcoming events, public profiles, and the forum, but strictly in a read-only capacity.

**Volunteer User**

* Can create an account, RSVP (confirm/decline) to social events, and interact within the community (create threads, comments, and replies).

**Coordinator User**

* Possesses the same rights as a volunteer, plus the ability to add or delete events, approve new user registrations, and moderate (delete) rule-breaking threads and users.

## 📝 User Stories (Highlights)

To guide the back-end development, the following User Stories were prioritized:

> **As a** Coordinator, **I want to** add newly planned events **so that** volunteers have a dedicated section to RSVP.

> **As a** Volunteer, **I want to** create a discussion thread **so that** I can start a debate or clarify doubts about an upcoming event.

## Referenced Documentation

If you want to dive deeper into the full documentation and development process, the **"[docs/pdfs](./docs/pdfs/)"** folder contains all the files generated throughout the project. This includes everything from the initial briefs and pre-conception phases to requirements gathering, Use Case and ER diagrams, all the way to the partial general report submitted to the PROJECT course at UFC in partnership with the Agentes da Alegria NGO.

---

🏠 **[Back to Home](./README.en.md)** | **[2. Conception & UX ➡️](./CONCEPTION.en.md)**