# 1. Project Goal and Objectives
**Goal:** Build a self-hosted, local-first personal information dashboard ("Sinatra") to centralize daily data without cloud dependency.
**Objectives:**
- Aggregate data from APIs (Google Calendar, Reddit, Twitter) and local storage.
- Provide a zero-friction morning routine dashboard.
- Enable dynamic, conversational creation of new dashboard tabs via an AI agent.
- Ensure 100% data privacy by keeping all operations strictly local.

# 2. History Leading to Project Request
The project evolved from an existing daily data-to-Telegram system called "Harness." While Harness successfully fetched data and sent it as messages, it lacked a visual, interactive interface. Sinatra was requested to adapt the backend logic of Harness into a fully interactive, web-based visual dashboard for richer data exploration (e.g., Memory Vault, Client tracking).

# 3. Identify Problem, Issues, Concerns, Opportunities
- **Problems:** Information fragmentation across multiple apps and tabs creates morning friction.
- **Issues/Concerns:** Third-party cloud sync compromises privacy; rate-limited APIs can break data flows; internet outages disrupt web-based workflows.
- **Opportunities:** Utilizing local LLMs/AI agents to not only summarize data but also act as a developer to scaffold new UI tabs on the fly.

# 4. Product/Solution Description
## a. Describe the Solution
Project Sinatra is a self-hosted localhost web application running on a private server. The user connects locally and is greeted by a pre-fetched dashboard of their life: calendar, book notes, social intel, and a memory vault.

## b. Product Stakeholders
- **Primary/End User:** Sir Sayn De La Warr (Owner)
- **System Administrator:** Sir Sayn De La Warr

## c. Rich Picture
```mermaid
graph TD
    User((User)) -->|Browser Access| LocalServer[Local Server]
    LocalServer -->|Reads/Writes| LocalFiles[(Local DB / SQLite)]
    LocalServer -->|Fetches| APIs[External APIs: Calendar, Twitter, etc.]
    LocalServer -->|Queries| AIAgent[AI Agent]
    AIAgent -->|Scaffolds UI| LocalServer
```

## d. Hardware & Software Details
| Component Type | Details |
| --- | --- |
| **Hardware** | Dedicated private server (e.g., Raspberry Pi, headless ThinkPad) |
| **Hardware** | Client device (Laptop, Smartphone) connected to Local LAN |
| **Software** | Backend: Node.js/Express or Python/Flask |
| **Software** | Frontend: React or HTMX + Vanilla JS |
| **Software** | Database: SQLite or local JSON files |

## e. Software Key Technical Features (Functional Requirements)
- **Automated Data Fetching:** Pre-fetches data via Cron-style scheduler.
- **AI Agent Interface:** Natural language prompt to dynamically create new dashboard tabs.
- **Memory Vault:** Local, private journaling system with full-text search.
- **Modular Widgets:** Extensible cards for social intel, investments, and academic life.
