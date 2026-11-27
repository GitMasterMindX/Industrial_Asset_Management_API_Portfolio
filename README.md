# Industrial Asset Management API

**Python Backend Engineering | REST API | SQL | Automated Testing | GitHub Actions**

An industrial asset management backend designed to demonstrate practical Python software engineering, relational data persistence, automated testing, and reproducible CI qualification.

## Project Highlights

| Engineering Metric | Qualified Result |
|---|---:|
| REST API operations | 10 |
| Automated pytest cases | 80/80 PASS |
| Live HTTP integration checks | 20/20 PASS |
| Local regression | 100/100 PASS |
| GitHub Actions regression | 100/100 PASS |
| Hash-locked dependencies | 23 |
| Qualified source and configuration files | 21 |
| Verified release archive entries | 32/32 |

## Project Overview

The application provides a REST API for managing industrial equipment and associated fault records.

The project combines industrial engineering domain knowledge with modern Python backend development, focusing on data integrity, validation, persistent storage, repeatable testing, and controlled software delivery.

Representative industrial use cases include:

- Industrial equipment registration and lifecycle management.
- Motor, drive, and machine asset tracking.
- Equipment fault history and severity classification.
- Maintenance-oriented data retrieval.
- Persistent relational data management.

## Technology Stack

| Technology | Application |
|---|---|
| Python 3.12 | Backend development |
| FastAPI | REST API and dependency injection |
| Pydantic | Request and response validation |
| SQL / SQLite | Relational persistence and transactions |
| Uvicorn | ASGI application server |
| Pytest | Automated functional and integration testing |
| HTTPX | HTTP API testing |
| OpenAPI | API contract documentation |
| Git | Source version control |
| GitHub Actions | Continuous integration |
| PowerShell | Engineering automation |
| SHA-256 | Dependency and release integrity verification |

## System Architecture

```mermaid
flowchart TD
    A[API Client] --> B[FastAPI REST Interface]
    B --> C[Pydantic Validation]
    C --> D[Repository Layer]
    D --> E[SQLite Transaction Layer]
    E --> F[(Industrial Assets)]
    E --> G[(Fault Records)]
    H[Automated Qualification] -.-> B
    H -.-> D
    H -.-> E
```

The application separates HTTP routing, data validation, repository operations, and relational persistence.

## REST API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Application health |
| GET | `/assets` | List industrial assets |
| POST | `/assets` | Register an asset |
| GET | `/assets/{asset_id}` | Retrieve an asset |
| PUT | `/assets/{asset_id}` | Update an asset |
| DELETE | `/assets/{asset_id}` | Delete an asset |
| POST | `/assets/{asset_id}/faults` | Register a fault |
| GET | `/assets/{asset_id}/faults` | Retrieve asset fault history |
| GET | `/faults` | List and filter fault records |
| GET | `/faults/{fault_id}` | Retrieve a fault record |

The API supports structured validation, pagination, severity filtering, HTTP error handling, and relational integrity protection.

## Relational Data Model

```mermaid
erDiagram
    ASSETS ||--o{ FAULT_RECORDS : has
    ASSETS {
        integer id PK
        string name
        string asset_type
        string manufacturer
        string model
        string location
        float power_kw
        string status
    }
    FAULT_RECORDS {
        integer id PK
        integer asset_id FK
        string fault_code
        string description
        string severity
        datetime occurred_at
    }
```

Database engineering features include:

- Primary and foreign key constraints.
- Parameterized SQL queries.
- Transaction commit and rollback.
- Referential integrity enforcement.
- Persistent data across application restarts.
- UTC-normalized fault timestamps.
- Database integrity verification.

## Automated Testing

| Qualification Area | Passed |
|---|---:|
| Asset REST API | 30/30 |
| SQLite repository | 15/15 |
| Persistent REST API | 15/15 |
| Relational REST API | 20/20 |
| Live HTTP and process lifecycle | 20/20 |
| **Total** | **100/100** |

Testing covers CRUD operations, invalid input handling, SQL injection resistance for tested inputs, transaction rollback, relational conflicts, database isolation, API contracts, and persistence across server restarts.

Live HTTP qualification uses actual Uvicorn server processes and loopback TCP connections, complementing in-process API testing.

## Continuous Integration

```mermaid
flowchart TD
    A[Qualified Git Commit] --> B[GitHub Actions]
    B --> C[Isolated Python Environment]
    C --> D[Hash-Locked Dependency Installation]
    D --> E[Runtime Verification]
    E --> F[80 Pytest Cases]
    F --> G[20 Live HTTP Checks]
    G --> H[100/100 Quality Gate]
```

The first GitHub Actions workflow completed successfully in 47 seconds.

The same 100-case regression suite passed both locally and in the GitHub-hosted Windows environment.

## Reproducibility and Engineering Integrity

The development workflow incorporates:

- Isolated Python virtual environments.
- Explicit dependency version pinning.
- SHA-256 dependency verification.
- Controlled offline dependency installation.
- Runtime inventory verification.
- Explicit execution time budgets.
- Fail-closed qualification gates.
- Git commit and source integrity verification.
- Release manifests and verified evidence archives.

## Release Status

**Application version:** 0.3.0  
**Qualified engineering baseline:** v1.0  
**Local qualification:** PASS  
**Cloud CI qualification:** PASS  
**Evidence freeze:** PASS

This is a qualified engineering portfolio backend, not a production-certified service.

Known limitations include the absence of application authentication and authorization, production-scale load testing, and comprehensive penetration testing. One known Starlette/HTTPX dependency deprecation warning remains documented.

## Source Code Policy

This repository contains public engineering documentation only.

The application implementation, automated test source code, CI configuration, and detailed qualification evidence are maintained in a separate private repository.

Published metrics are derived from completed engineering qualification runs.

## Author

**GitMasterMindX**

Industrial Automation & Robotics Engineer | Python Software Engineering | Industrial AI | Software Quality Engineering

[GitHub Engineering Portfolio](https://github.com/GitMasterMindX)
