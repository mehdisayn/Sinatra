# 6. Object-Oriented Modeling

## i. Data Flow Diagrams (DFD)

### Context Level DFD
```mermaid
flowchart TD
    User[User] -->|Requests Dashboard / Input| System((Sinatra System))
    System -->|Displays Data / Dashboard| User
    ExternalAPIs[External APIs] -->|JSON Data| System
    System -->|API Requests| ExternalAPIs
```

### System Level DFD (Level 0)
```mermaid
flowchart LR
    User[User] -->|Views/Interacts| P1((1. Render UI))
    P1 -->|Fetches state| DB[(Local DB)]
    P2((2. Schedule/Fetch)) -->|Updates| DB
    APIs[APIs] -->|Data| P2
    User -->|Prompts| P3((3. AI Agent))
    P3 -->|Reads/Writes config| DB
    User -->|Text Entry| P4((4. Memory Vault CRUD))
    P4 -->|Saves| DB
    User -->|Navigates| P5((5. Manage Tabs))
    P5 -->|Loads Tab Data| P1
```

## ii. Object-Oriented Design

### a. Use Case Diagram
#### Context Level
```mermaid
usecaseDiagram
    actor User
    usecase "View Dashboard" as UC1
    usecase "Interact with Agent" as UC2
    usecase "Manage Memory Vault" as UC3
    User --> UC1
    User --> UC2
    User --> UC3
```
*(Narrations: View Dashboard - User opens app and sees pre-fetched data. Interact with Agent - User asks AI to build a new tab. Manage Memory Vault - User adds/searches journal entries.)*

### b. Class Diagram
```mermaid
classDiagram
    class Dashboard {
        +List Tabs
        +loadDefaultView()
    }
    class Tab {
        +String name
        +String layout
        +render()
    }
    class Widget {
        +String dataSource
        +fetchData()
        +display()
    }
    class AIAgent {
        +processPrompt(String input)
        +generateTabConfig()
    }
    class MemoryEntry {
        +Date timestamp
        +String content
        +saveToLocal()
    }
    Dashboard "1" *-- "*" Tab
    Tab "1" *-- "*" Widget
```

### c. Sequence Diagram
```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Backend
    participant APIs
    User->>Frontend: Opens Dashboard
    Frontend->>Backend: Request Data
    Backend->>APIs: Fetch external data (if cache expired)
    APIs-->>Backend: Return JSON
    Backend-->>Frontend: Return formatted dashboard state
    Frontend-->>User: Display Widgets
```

### d. Activity Diagram (Creating a new tab)
```mermaid
stateDiagram-v2
    [*] --> PromptAgent
    PromptAgent --> ParseRequest
    ParseRequest --> GenerateConfig
    GenerateConfig --> SaveToLocal
    SaveToLocal --> RefreshUI
    RefreshUI --> [*]
```

### e. Deployment Diagram
```mermaid
graph TD
    subgraph Client [Client Device]
        Browser[Web Browser]
    end
    subgraph Server [Local Private Server]
        WebSrv[Node/Python Web Server]
        AgentSrv[AI Agent Service]
        DB[(SQLite / JSON Files)]
    end
    Browser <-->|HTTP/WS| WebSrv
    WebSrv <--> AgentSrv
    WebSrv <--> DB
```
