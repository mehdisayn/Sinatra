# PROJECT SINATRA
**Personal Intelligence Dashboard — Concept Document**  
*Drafted: June 2026 · Author: Sir Sayn De La Warr · Status: Concept / Pre-Build*

---

## 1. Project Overview

Project Sinatra is a self-hosted, localhost personal information dashboard system. It runs exclusively on a private server — the owner accesses it by connecting to the server and starting the local instance. It is not cloud-hosted and does not depend on any external deployment infrastructure.

The core philosophy is simple: wake up, open the dashboard, and immediately have everything that matters in one place — no tab-switching, no scrolling through apps, no friction.

| Field | Details |
| :--- | :--- |
| **Project Name** | Sinatra |
| **Type** | Self-hosted Localhost Web Application |
| **Access Model** | Server-local only — owner connects to server, starts the app, opens in browser |
| **Primary User** | Sir Sayn De La Warr |
| **Purpose** | Personal morning dashboard and centralized life information system |
| **Current Inspiration** | Harness (existing daily data-to-Telegram system), adapted into a visual interface |
| **Status** | Concept / Pre-Build |

---

## 2. Vision & Use Case

The primary use case is a morning routine. Sir Sayn De La Warr wakes up, connects to his server, launches Sinatra, and is greeted by a dashboard showing the information he has configured. No manual fetching, no app-switching — the system has already pulled, processed, and presented everything.

### The Morning Ritual Flow
1. Server is turned on (or already running).
2. User opens the Sinatra dashboard in a browser on the local network.
3. Dashboard loads with all data pre-fetched or live-fetched on open.
4. User reads what they need across the main dashboard and tabs.
5. User interacts with specific tabs (notes, clients, memory vault, etc.) as needed.

### Design Principles
- **Local-first**: no cloud dependency, no external hosting.
- **Data pulled in**: the system reaches out to APIs, calendars, feeds — not the other way around.
- **Minimal friction**: the dashboard is the destination, not a portal to other apps.
- **Extendable by agent**: new tabs and features are created by talking to an AI agent, not by manually writing code.

---

## 3. System Architecture

Sinatra is a localhost web application with a backend service layer that handles data fetching, and a frontend dashboard that presents information in a modular, tab-based layout.

### High-Level Components

| Component | Role |
| :--- | :--- |
| **Frontend (Dashboard UI)** | Tab-based browser interface. Widgets, cards, and data panels rendered per tab. |
| **Backend / API Server** | Node.js or Python service running on localhost. Fetches data from external APIs and serves it to the frontend. |
| **Data Connectors** | Modules for each data source (Google Calendar, Reddit, Twitter/X, newsletters, etc.). |
| **Agent Interface** | Conversational AI agent layer that interprets natural language commands and creates or modifies tabs/features. |
| **Local File Storage** | Stores persistent data: memory vault entries, book notes, custom tab configs. |
| **Scheduler** | Cron-style task runner that refreshes data at set intervals or on dashboard load. |

### Relationship to Harness
Harness is the existing system that sends daily data to Telegram. Sinatra does not replace Harness — it is a visual evolution of the same concept. Harness continues to run independently. Sinatra can reuse the same data connectors and scheduling logic that Harness already has, but renders the output as an interactive web dashboard instead of a Telegram message.

---

## 4. Dashboard Layout

The dashboard is the default view on load. It contains a set of fixed widgets in a card grid — these are always-visible pieces of information the user wants to see every morning without navigating anywhere.

### Dashboard Cards (Main View)
- **Date & Calendar Card** — Shows today's date, day of the week, and upcoming calendar events pulled from Google Calendar.
- **Book Notes Card** — Displays short, selected lines or quotes from books chosen by the user. Rotates on a schedule or is manually curated.
- **Newsletter + Reddit + Twitter Card** — A combined feed card showing the latest from subscribed newsletters, selected Reddit communities, and the user's Twitter/X feed. Clearly labeled by source.
- **Knowledge Card** — A single short piece of knowledge — nature, philosophy, sociology, research history — presented in a readable one-page format. Changes daily or on refresh.

---

## 5. Tab System

Beyond the main dashboard, Sinatra uses a tab navigation system. Each tab is a dedicated page for a specific domain of the user's life. Tabs are defined below.

### Tab 01 · Social Intel
**Description**
Content intelligence and social media analytics hub. Provides content ideas and tracks performance metrics across platforms.

**Features**
- Content idea generator (AI-assisted)
- Follower count tracking
- View / impression statistics
- Engagement rate overview
- Post performance history

**Integrations / Sources**
- Twitter / X API
- Instagram Graph API
- YouTube Analytics API (if applicable)
- AI generation layer for content ideas

### Tab 02 · Investment Stats
**Description**
Personal investment and financial market tracking tab. Monitors holdings, market performance, and relevant financial data.

**Features**
- Portfolio summary
- Asset price tracking
- Gain / loss indicators
- Watchlist with alerts
- Market news feed

**Integrations / Sources**
- Binance / crypto exchange API (if applicable)
- Stock market data API (e.g., Yahoo Finance, Alpha Vantage)
- Manual entry for non-API assets

### Tab 03 · Clients
**Description**
Freelance client management and project tracking. Keeps active and past client records, project statuses, and communication notes.

**Features**
- Client list with status (active / inactive / prospect)
- Project status per client
- Notes and communication log
- Invoice / payment tracking
- Deadline reminders

**Integrations / Sources**
- Local file storage (JSON / SQLite)
- Manual entry + agent-assisted updates
- Optional: Google Sheets sync

### Tab 04 · Research
**Description**
Personal research workspace. Organizes ongoing research topics, paper notes, links, and reading progress.

**Features**
- Research topic cards
- Paper / article notes
- Reference link storage
- Reading progress tracker
- Export to markdown / PDF

**Integrations / Sources**
- Local file storage
- Optional: Zotero API or similar reference manager
- Agent-assisted note organization

### Tab 05 · Academic Life
**Description**
University schedule, coursework, and academic calendar management.

**Features**
- Course schedule and timetable
- Assignment and deadline tracker
- Google Classroom integration
- Exam dates and reminders
- CGPA tracker

**Integrations / Sources**
- Google Calendar API
- Google Classroom API
- Manual entry for local university data

### Tab 06 · Memory Vault
**Description**
A private journal and memory store. The user types memories, thoughts, and entries which are saved locally and searchable.

**Features**
- Journal-style text entry interface
- Entries saved to local file (JSON / plain text)
- Full-text quick search
- Date-stamped entries
- Tag / category support
- View / browse past entries

**Integrations / Sources**
- Local file system (no cloud sync by default)
- Agent-assisted retrieval and query

---

## 6. Agent-Driven Tab Creation

One of the defining features of Sinatra is the ability to create new tabs and features by talking to an embedded AI agent — not by writing code or editing config files.

### How It Works
The user opens an agent interface (a chat panel or dedicated command input within Sinatra) and describes what they want in plain language. The agent interprets the request, scaffolds the new tab or widget, and integrates it into the dashboard.

### Example Interaction
**User says to agent:**
> "Make a new tab called Dopamine Detox. It's a book. Every day, give me one line from it."

**Agent does:**
- Creates a new tab: Dopamine Detox
- Prompts user to provide or link the book content
- Sets up a daily rotation: one line per day, cycling through the book
- Tab appears in the navigation immediately

### Agent Capabilities (Planned)
- Create a new tab with a name, description, and data source
- Add a widget to the main dashboard
- Set a data refresh schedule for any tab
- Connect a new API or data source
- Edit an existing tab's layout or content
- Search memory vault and surface relevant entries
- Generate content ideas for the Social Intel tab
- Summarize or extract lines from a provided book or document

---

## 7. Data Sources & Integrations

| Source | Used In | Method |
| :--- | :--- | :--- |
| **Google Calendar** | Dashboard card, Academic Life tab | Google Calendar API (OAuth) |
| **Google Classroom** | Academic Life tab | Google Classroom API (OAuth) |
| **Reddit** | Dashboard newsletter/feed card | Reddit API (OAuth or public) |
| **Twitter / X** | Dashboard feed card, Social Intel tab | Twitter API v2 |
| **Newsletters** | Dashboard feed card | Email parsing or RSS feeds |
| **Financial APIs** | Investment Stats tab | Alpha Vantage / Binance / CoinGecko |
| **AI (Claude / LLM)** | Knowledge card, agent interface, content ideas | Anthropic API or local LLM |
| **Local File System** | Memory Vault, Clients, Research tabs | Read/write JSON or SQLite on server |
| **Book Content** | Book Notes card, custom book tabs | User-provided text, parsed locally |

---

## 8. Non-Functional Requirements

### Privacy & Security
- Localhost-only access. No public exposure.
- All data stored on the private server. No third-party cloud sync.
- API keys stored in environment variables or a local secrets file, never hardcoded.

### Performance
- Dashboard should load within 2–3 seconds of opening.
- Data should be pre-fetched on a schedule so the user does not wait on load.
- Memory Vault search should return results in under one second.

### Reliability
- If a data source is unavailable (e.g., API down), the card shows the last cached data with a timestamp, not an error screen.
- System should survive server restarts gracefully.

### Extensibility
- New tabs must be addable without modifying core system code.
- Agent interface must be the primary entry point for feature creation.

---

## 9. Open Questions & Decisions Pending

| Question | Options / Notes |
| :--- | :--- |
| **What stack will Sinatra run on?** | Node.js + Express + React, or Python + Flask + HTMX, or other. TBD. |
| **Which server does it run on?** | Existing server used for Harness, or a dedicated machine (e.g., Raspberry Pi, ThinkPad headless). |
| **How is the AI agent accessed?** | Embedded chat UI in dashboard, or a separate agent CLI, or integrated with Claude API. |
| **How does book content get imported?** | User pastes text, uploads a text file, or provides a PDF. Agent parses it. |
| **What is the Twitter/X integration approach?** | Official API (rate-limited), or scraper, or third-party bridge. API access cost is a factor. |
| **Is there authentication?** | Basic password or no auth (localhost-only is already restricted). TBD. |
| **What database for Memory Vault?** | SQLite is the simplest self-hosted option. Could also use plain JSON files. |

---

## 10. Next Steps

- [ ] Decide on the tech stack (frontend framework, backend language, database).
- [ ] Set up the project repository and basic server scaffold.
- [ ] Build the main dashboard layout with placeholder cards.
- [ ] Integrate Google Calendar API as the first live data connection.
- [ ] Build the Memory Vault tab as the first fully functional tab (no external API needed).
- [ ] Implement the Knowledge card with a curated or AI-generated daily entry.
- [ ] Add the Newsletter/Reddit/Twitter feed card.
- [ ] Begin agent interface scaffolding for tab creation.
- [ ] Progressively add remaining tabs: Social Intel, Investment, Clients, Research, Academic.

---

*Project Sinatra — Concept Document*  
*Sir Sayn De La Warr · June 2026*
