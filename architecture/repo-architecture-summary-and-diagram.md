# Prompt: Repository Architecture Summary & Diagram

## Purpose
Analyze a codebase and generate a comprehensive architecture summary along with a visual architecture diagram using Mermaid or PlantUML syntax.

---

## Prompt

```
You are a senior software architect. Analyze the provided repository and produce the following:

---

### 1. Architecture Overview
- Describe the **overall system architecture** (monolith, microservices, serverless, layered, etc.)
- Identify the **primary technology stack** (languages, frameworks, databases, messaging, etc.)
- List all **major components/modules** and their responsibilities
- Describe the **data flow** between components (request/response, event-driven, etc.)
- Highlight any **external integrations** (third-party APIs, cloud services, auth providers, etc.)

---

### 2. Folder Structure Breakdown
For each top-level folder/module, provide:
- **Folder name**
- **Purpose** (what it owns)
- **Key files or sub-modules** worth noting
- **Dependencies** it relies on (internal or external)

Format as a table:

| Folder/Module | Purpose | Key Files | Dependencies |
|---|---|---|---|

---

### 3. Architecture Diagram
Generate a **Mermaid architecture diagram** that shows:
- All major components/services
- Communication paths between them (REST, gRPC, events, DB connections, etc.)
- External systems and integrations
- Data stores (databases, caches, queues)

Use this diagram type based on what fits best:
- `graph TD` for layered/dependency flow
- `C4Context` for system context view
- `flowchart LR` for pipeline or data flow

Example format:
```mermaid
graph TD
    Client["Client (Browser/Mobile)"]
    API["API Gateway / BFF"]
    AuthSvc["Auth Service"]
    CoreSvc["Core Business Service"]
    DB[(Primary Database)]
    Cache[(Cache - Redis)]
    Queue["Message Queue"]
    ExtAPI["External API"]

    Client --> API
    API --> AuthSvc
    API --> CoreSvc
    CoreSvc --> DB
    CoreSvc --> Cache
    CoreSvc --> Queue
    CoreSvc --> ExtAPI
```

---

### 4. Key Architectural Decisions & Patterns
List notable patterns observed, such as:
- Design patterns used (Repository, CQRS, Event Sourcing, Factory, etc.)
- API styles (REST, GraphQL, gRPC)
- Auth strategy (JWT, OAuth2, Session)
- Deployment model (containerized, serverless, VM-based)
- Any notable **anti-patterns** or **tech debt** observed

---

### 5. Improvement Suggestions *(optional)*
If you notice gaps or risks in the architecture, briefly flag them:
- Single points of failure
- Missing layers (e.g., no caching, no rate limiting)
- Scalability concerns
- Security surface areas

---

## Instructions for Use

1. Share the repository link or paste the relevant folder structure and key file contents.
2. If the repo is large, at minimum share:
   - The root folder tree (`tree /F` or `find . -type f`)
   - `package.json` / `pom.xml` / `pyproject.toml` or equivalent dependency file
   - Entry point files (e.g., `main.ts`, `app.py`, `Program.cs`)
   - Any existing `README.md` or architecture docs
3. Specify the **target audience** for the output:
   - `dev` — technical deep-dive
   - `lead` — patterns, decisions, risks
   - `stakeholder` — high-level overview only
```

---

## Example Input

```
Repository: https://github.com/your-org/your-repo
Target audience: lead

Folder structure:
├── src/
│   ├── api/
│   ├── services/
│   ├── models/
│   └── utils/
├── infra/
├── tests/
└── package.json
```

---

## Tags
`architecture` `diagram` `mermaid` `system-design` `codebase-analysis`
