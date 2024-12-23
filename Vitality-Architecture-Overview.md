# Vitality Architecture Overview

Vitality employs a modular architecture with distinct components working together to provide comprehensive code analysis:

```plaintext
┌──────────────────┐       ┌───────────────────────┐
│                  │       │                       │
│  BFB Main        │       │  BFB *Auditors        │
│  Analyzer        │──────▶│                       │
│                  │       │                       │
└──────────────────┘       └───────────────────────┘
       │                          │
       │                          │
       ▼                          ▼
┌────────────────────────────────────────┐
│                                        │
│              Persistence               │
│                                        │
└────────────────────────────────────────┘
       ▲                          ▲
       │                          │
       │                          │
┌──────┴──────────────────────────┴──────┐
│                                        │
│             BFF (R/W)                  │
│             (GraphQL, Node.js)         │
│                                        │
└────────────────────────────────────────┘
         ▲                  ▲
         │                  │
         │                  │
         ▼                  ▼
    ┌───────────────────┐  ┌──────────────────────────┐
    │                   │  │                          │
    │ Frontend (IHM)    │  │ Frontend (BO)            │
    │ (React, GraphQL)  │  │ (React, GraphQL, Refine) │
    │                   │  │                          │
    └───────────────────┘  └──────────────────────────┘
```

## Component Descriptions

* **Frontend (IHM)**: The main user interface where you interact with Vitality, view reports, and manage your projects. 
  - Built with React, Next.js, and GraphQL.
* **Frontend (BO)**: A back-office interface for managing static data and application settings. 
  - Built with React, Next.js, Refine, and GraphQL.
* **BFF (GraphQL, Node.js)**: The Backend for Frontend acts as an intermediary between the frontends and the backend (BFB), optimizing data access and communication using GraphQL.
* **Persistence (PSQL)**: The database used to store audit results and application data.
* **BFB Main Analyzer**: The central component that orchestrates the auditing process. It triggers the BFB *Auditors based on code changes and configuration.
* **BFB Auditors**: These modules focus on analyzing code (statically and dynamically) using a variety of tools:
  - **ESLint**: Checks for code style and quality issues.
  - **SonarQube**: Performs static code analysis to identify potential bugs and vulnerabilities.
  - **Lighthouse**: Audits website performance, accessibility, best practices, and SEO.
  - **Other Tools**: May include additional tools for security analysis, code duplication checks, and more.


## Interaction with Repositories

```
┌──────────────────┐       ┌──────────────────────────┐
│                  │       │                          │
│  GitHub          │       │  GitLab                  │
│  Repository      │       │  Repository              │
│                  │       │                          │
└──────────────────┘       └──────────────────────────┘
       ▲                          ▲
       │                          │
       │                          │
       └──────────────┬───────────┘
                      │
                      ▼
          ┌───────────────────────────┐
          │                           │
          │  BFB Main Analyzer        │
          │  (Triggers BFB            │
          │  auditors after interacting│
          │  with repositories)       │
          │                           │
          └───────────────────────────┘
                      │
                      ▼
          ┌───────────────────────────┐
          │                           │
          │  Launches BFB             │
          │  auditors for further     │
          │  analysis                 │
          │                           │
          └───────────────────────────┘
```

## Auditing Workflow

```
┌────────────────────────────┐
│                            │
│   BFB *Auditors            │
│   (Launched by Main        │
│   Analyzer)                │
│                            │
└───────────────┬────────────┘
                │
    ┌───────────┴─────────────┐
    ▼                         ▼
┌──────────────────┐    ┌────────────────────┐
│                  │    │                    │
│  ESLint          │    │  SonarQube         │
│  (Linting)       │    │  (Code Quality)    │
│                  │    │                    │
└──────────────────┘    └────────────────────┘
         │                         │
         ▼                         ▼
    ┌─────────────────────┐    ┌──────────────────┐
    │                     │    │                  │
    │  Lighthouse         │    │ Other Tools      │
    │  (Performance Audit)│    │ (Security, etc.) │
    │                     │    │                  │
    └─────────────────────┘    └──────────────────┘
                │
                ▼
        ┌─────────────────────────┐
        │                         │
        │  Generates Reports for  │
        │  Developers/Administrators │
        │                         │
        └─────────────────────────┘
```

## Reporting and Persistence

* Once the auditing tools have completed their checks, the BFB Auditors generate various reports summarizing the findings for further action.
* Reports are saved in the database and displayed through the frontend for developers and administrators.
