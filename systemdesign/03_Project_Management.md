# 5B. Project Management

## B1. Project Plan & Work Breakdown Structure (WBS)
The WBS is based on the **entire project**, divided into logical modules.
1. **Phase 1: Foundation & Setup**
   - 1.1 Repo creation & tech stack config
   - 1.2 Local database (SQLite) setup
2. **Phase 2: Backend & Integrations**
   - 2.1 Develop Scheduler & Cron tasks
   - 2.2 Implement API connectors (Google, Twitter)
3. **Phase 3: Frontend Dashboard**
   - 3.1 Build UI shell and Tab navigation
   - 3.2 Develop core widgets (Calendar, Knowledge Card)
4. **Phase 4: Advanced Features**
   - 4.1 Memory Vault module (CRUD & Search)
   - 4.2 AI Agent interface & dynamic tab generation

## B2. Activity List, Duration, Dependencies & Costing
| ID | Activity | Duration | Dependency | Resources | Costing ($) |
|---|---|---|---|---|---|
| A | Repo & Tech Config | 2 Days | None | Dev Laptop | $0 |
| B | DB Setup | 2 Days | A | SQLite | $0 |
| C | Backend Scheduler | 3 Days | A | Node/Python | $0 |
| D | API Connectors | 5 Days | C | Ext. APIs | $10 (API keys) |
| E | UI Shell & Routing | 4 Days | A | React/HTMX | $0 |
| F | Core Widgets | 5 Days | E, D | UI Libs | $0 |
| G | Memory Vault | 4 Days | B, E | Local File Sys | $0 |
| H | AI Agent Integration | 7 Days | E | Anthropic API | $5 (Tokens) |

## B3. Gantt Chart
```mermaid
gantt
    title Project Sinatra - Development Timeline
    dateFormat  YYYY-MM-DD
    section Foundation
    Repo & Config           :a1, 2026-06-08, 2d
    DB Setup                :a2, after a1, 2d
    section Backend
    Backend Scheduler       :b1, after a1, 3d
    API Connectors          :b2, after b1, 5d
    section Frontend
    UI Shell & Routing      :c1, after a1, 4d
    Core Widgets            :c2, after b2, 5d
    Memory Vault            :c3, after a2, 4d
    section AI
    AI Agent Integration    :d1, after c1, 7d
```

## B4. Network Diagram
```mermaid
flowchart LR
    A[A: Repo Config] --> B[B: DB Setup]
    A --> C[C: Backend Scheduler]
    A --> E[E: UI Shell]
    B --> G[G: Memory Vault]
    E --> G
    C --> D[D: API Connectors]
    D --> F[F: Core Widgets]
    E --> F
    E --> H[H: AI Agent Integration]
```
