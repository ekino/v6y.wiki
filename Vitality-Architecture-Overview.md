## Architecture Overview

Vitality employs a modular architecture with distinct components working together to provide comprehensive code analysis:

```js
┌──────────────────┐       ┌───────────────────────┐
│                  │       │                       │
│  BFB Main        │       │  BFB Frontend         │
│  Analyzer        │──────▶│  Auditor              │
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

````

* **Frontend (IHM)**: The main user interface where you interact with Vitality, view reports, and manage your projects. (Built with React, Next.js, and GraphQL)
* **Frontend (BO)**: A back-office interface for managing static data and application settings. (Built with React, Next.js, Refine, and GraphQL)
* **BFF (GraphQL, Node.js)**: The Backend for Frontend acts as an intermediary between the frontends and the backend, optimizing data access and communication using GraphQL.
* **Persistence (PSQL)**: The database used to store audit results and application data.
* **BFB Main Analyzer**: The central component that orchestrates the auditing process. It triggers the BFB Frontend Auditor and other auditors based on code changes and configuration.
* **BFB Frontend Auditor**: This module specifically focuses on analyzing frontend code using a variety of tools:
  * **ESLint**: Checks for code style and quality issues.
  * **SonarQube**: Performs static code analysis to identify potential bugs and vulnerabilities.
  * **Lighthouse**: Audits website performance, accessibility, best practices, and SEO.
  * **Other Tools**: May include additional tools for security analysis, code duplication checks, and more.


The BFB Main Analyzer interacts with code repositories (Github or Gitlab) to monitor code changes (such as commits, merges, or pull requests):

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
          │  (Triggers frontend       │
          │  auditor after interacting│
          │  with repositories)       │
          │                           │
          └───────────────────────────┘
                      │
                      ▼
          ┌───────────────────────────┐
          │                           │
          │  Launches BFB Frontend    │
          │  Auditor for further      │
          │  analysis                 │
          │                           │
          └───────────────────────────┘
```

It triggers different code auditors like **BFB Frontend Auditor** to perform deeper analysis and auditing of the frontend code.

The Frontend Auditor, after being launched by the BFB Main Analyzer, it runs various auditing tools to analyze the frontend code:

```
┌────────────────────────────┐
│                            │
│   BFB Frontend Auditor     │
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

Once the auditing tools have completed their checks, the BFB Frontend Auditor generates various reports for developers or administrators, summarizing the findings for further action. Reports are saved on database for further displaying by the frontend.


***