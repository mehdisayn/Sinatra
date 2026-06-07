# 5. System Analysis and Development Issues

## A. Software Development Methodology
**A1. Selected Methodology: Agile (Kanban/Iterative)**
**Justification:** Since Sinatra is a solo-developer project with dynamic features (like the experimental AI agent UI generation), rigid methodologies like Waterfall are unsuitable. An Agile approach, specifically Kanban, allows for continuous delivery. The core dashboard can be built as an MVP, followed by iterative development of individual tabs (Social Intel, Clients, Memory Vault).

## C. Feasibility Analysis
**C1. List of Expense Heads:**
- **Hardware:** Existing server / Raspberry Pi ($0 - reused)
- **Software/Hosting:** $0 (Localhost, no cloud fees)
- **API Access (Twitter/X, LLM APIs):** ~$10 - $15 / month

**C2. Possible Benefits:**
- **Time Savings:** Eliminates app-switching and data-gathering (Est. 15 hours saved / month).
- **Intangible Benefits:** Complete data privacy, improved morning focus, reduced cognitive load.

**C3. Net Present Value (NPV) Table (1-Year Projection):**
*(Assuming $20/hr value for time saved: 15 hrs * $20 = $300/mo)*

| Month | Expenses ($) | Expected Value Generated ($) | Net Cash Flow ($) |
| --- | --- | --- | --- |
| 0 (Setup) | 50.00 | 0.00 | -50.00 |
| 1 | 15.00 | 300.00 | +285.00 |
| 2 | 15.00 | 300.00 | +285.00 |
| 3 | 15.00 | 300.00 | +285.00 |

**C4. Return on Investment Diagram:**
```mermaid
xychart-beta
    title "Cumulative ROI over 3 Months"
    x-axis ["Setup (M0)", "Month 1", "Month 2", "Month 3"]
    y-axis "Cumulative Net Value ($)" -50 --> 850
    line [-50, 235, 520, 805]
```

## D. Requirement Discovery
**D1. Suitable Method with Justification:**
*Prototyping & Introspection.*
Justification: The user is the sole stakeholder and developer. Introspection (analyzing personal routines) combined with observing the previous "Harness" system provides the exact needs.

**D2. Plan for Selected Methods:**
1. Review Harness system logs to see which data is accessed most.
2. Draft wireframes based on morning routine needs.

**D3. Functional Requirements:**
1. System must load and display a daily summary dashboard upon launch.
2. System must allow the user to input and search text in the Memory Vault.
3. System must integrate an AI agent capable of parsing natural language to generate new tabs.
4. System must fetch data from external APIs (Google Calendar, Reddit, Twitter) on a schedule.
5. System must save all data locally in JSON or SQLite formats.

**D4. Non-Functional Requirements:**
1. **Performance:** Dashboard must load within 2-3 seconds.
2. **Security/Privacy:** Application must only be accessible via localhost/LAN.
3. **Reliability:** App must not crash if an external API fails (must display cached data).
4. **Extensibility:** Must support adding new modules without modifying core source code.
5. **Search Speed:** Memory Vault full-text search must return results in under 1 second.
