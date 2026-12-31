# Hi, I'm Ansh Sharma 👋

### Python Backend Developer | Backend, AI & Data Applications

Computer Science graduate focused on building backend services, workflow automation systems, and data-driven applications.

My primary backend stack is **Python, FastAPI, PostgreSQL, SQLAlchemy, and Docker**. I also build full-stack applications and integrate AI capabilities where they solve practical problems.

- 🎓 B.Tech in Computer Science — GLA University
- 💻 Primary language: Python
- 🔍 Interests: Backend Engineering, API Development, Data Engineering, and AI Applications

---

## 🚀 Featured Projects

### [Orchestrix](https://github.com/AnshSharma16/Orchestrix)
**Backend Workflow Automation Engine**

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy 2.0` `Pydantic v2` `AsyncIO`

- Built APIs for authentication, workspaces, workflows, nodes, and edges.
- Implemented directed workflow graph validation, conditional branching, and immutable published workflow snapshots.
- Developed a PostgreSQL-backed execution queue with a separate worker process.
- Used PostgreSQL row-level locking with `FOR UPDATE SKIP LOCKED` for job claiming.
- Implemented expired-job recovery, node-level retries with exponential backoff and jitter, and execution history.
- Integrated webhook and LLM adapters.

### [DispatchCore](https://github.com/AnshSharma16/DispatchCore)
**Asynchronous Email Notification Delivery Backend**

`Python` `FastAPI` `PostgreSQL` `SQLAlchemy 2.0` `Pydantic v2` `Alembic`

- Developed REST APIs to create and retrieve email notifications.
- Implemented asynchronous database operations and SMTP email delivery.
- Added delivery status and attempt tracking with a maximum of five attempts and exponential backoff.
- Implemented atomic notification claiming to prevent duplicate concurrent claims.
- Built a recovery worker to detect and re-queue stale processing records.
- Prepared a structured QA suite with 20 documented test cases, Postman requests, and database verification.

### [DataForge](https://github.com/AnshSharma16/DataForge)
**Modular Data Ingestion, Validation & ETL Pipeline**

`Python` `Pandas` `Pydantic` `SQLAlchemy` `PostgreSQL` `Pytest`

- Built a CSV ingestion and transformation pipeline for customer records.
- Cleaned and normalized input data, then validated records using Pydantic schemas.
- Separated valid and invalid records and generated row-level validation reports.
- Loaded valid records into PostgreSQL using conflict-aware upserts and transaction handling.
- Added pipeline metrics, structured logging, automated tests, and CI checks.

### [TaskPilot AI](https://github.com/AnshSharma16/taskpilot-ai)
**AI-Powered Task & Productivity Management Application**

`React` `Vite` `Node.js` `Express.js` `MongoDB` `JWT` `Zod` `Google Gemini`

- Built a full-stack task management application with task creation, updates, filtering, sorting, and progress tracking.
- Implemented user registration, login, password hashing, and JWT-protected routes.
- Added request validation with Zod and user-specific task access.
- Integrated Google Gemini to generate structured, sequential task breakdowns.
- Developed a responsive React dashboard with loading and error states.

---

## 🛠️ Technical Skills

| Category | Technologies |
|---|---|
| Languages | Python, SQL, JavaScript |
| Backend | FastAPI, Node.js, Express.js, REST APIs |
| Databases & ORM | PostgreSQL, MongoDB, SQLAlchemy, Mongoose, Alembic |
| Validation & Authentication | Pydantic, Zod, JWT, bcrypt |
| Data Engineering | Pandas, ETL, Data Validation, Data Quality |
| AI Integration | Google Gemini API, LLM API Integration |
| Testing & Quality | Pytest, pytest-asyncio, Postman, Ruff |
| DevOps & Tools | Docker, Git, GitHub, GitHub Actions |

---

## 📚 Current Focus

- Strengthening Python backend development and API design.
- Improving database design, SQL, and PostgreSQL performance.
- Practising testing strategies, debugging, and software engineering workflows.
- Building reliable services with clear separation of concerns.
- Improving deployment and CI/CD practices.

---

## 📫 Connect

- **GitHub:** [AnshSharma16](https://github.com/AnshSharma16)
- **LinkedIn:** [Ansh Sharma](https://www.linkedin.com/in/ansh-sharma-a9a689284/)

---

*Building, testing, and improving practical software systems.*
