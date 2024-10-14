# Vitality Software Architecture

## Overview

Vitality (v6y) is a web-based application developed by Ekino, designed to maintain and optimize the health and performance of codebases and applications. While it is primarily used for Ekino projects, it can also be generalized for use by the wider development community.

## Architecture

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

- **Frontend**: The Frontend (IHM) is responsible for the user interface that interacts directly with users, providing a rich and dynamic user experience. It fetches data from the BFF (Backend for Frontend) via GraphQL queries and displays it to the user. This module represents the client-side of an application, such as a dashboard or a content management system.
- **Frontend (BO) (Back Office)**: is designed to manage static data such as help messages, notifications, FAQs, and other administrative content.
- **BFF (R/W)**: serves as middleware between the frontend (both IHM and BO) and the backend (database/persistence layer). It optimizes data access by providing an abstraction layer, aggregating, and transforming data before sending it to the frontends via GraphQL.
- **BFB Main Analyzer**: acts as the central brain of the system, responsible for triggering and coordinating all code auditors such as Lighthouse (for performance), Lint (for code quality), and code duplication checks. It ensures that every application in the system adheres to predefined standards and best practices.
- **BFB Frontend Auditor**: focuses on ensuring frontend code quality, performance, accessibility, and security standards by running tools such as Lighthouse, Axe, and Dependabot.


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

## Getting Started

### Main used technologies

#### Frontend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [React](https://reactjs.org/)
- [Antd](https://ant.design/)
- [Next.js](https://nextjs.org/)
- [TanStack Query](https://tanstack.com/query/latest)

#### Frontend Back Office
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [React](https://reactjs.org/)
- [Antd](https://ant.design/)
- [Refine](https://refine.dev/)
- [Next.js](https://nextjs.org/)
- [TanStack Query](https://tanstack.com/query/latest)

#### Backend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [PSQL](https://www.postgresql.org/)
- [pgadmin 4](https://www.pgadmin.org/)
- [pm2](https://pm2.keymetrics.io/)
- [nodemon](https://www.npmjs.com/package/nodemon)
- [express](https://expressjs.com/)
- [GraphQL](https://graphql.org/) (using [Apollo](https://www.apollographql.com/))

### Installation

#### Prerequisite

1. Install `PSQL` for your OS.
2. Install `pgadmin 4`for your OS.
3. Install `Node.js`.

#### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/ekino/v6y.git
    ```

2. Navigate to the project directory:
    ```bash
    cd v6y
    ```

3. Install dependencies using PNPM:
    ```bash
    pnpm install
    ```

This will install the dependencies of the different mono-repo modules.

#### Running the Application

1. Start the PSQL database.
2. You can use the Dev database or create your own copy.
3. To create your own copy, you should start `v6y-front-bo` and `v6y-bff` to add your application to the list of applications. 

Then you should start `v6y-bfb-frontend-auditor` before `v6y-bfb-main-analyzer`. `v6y-bfb-main-analyzer` will launch `v6y-bfb-frontend-auditor` to start analysis and fill the database.

If the database is ready, you can stop `v6y-bfb-frontend-auditor` and `v6y-bfb-main-analyzer` and continues to next steps.  

4. To start the frontend you should launch `v6y-front`.

### Contribution Guide
For details on how to contribute, please refer to the [Contribution Guide](https://github.com/ekino/v6y/wiki/Contribution-Guide).

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact
For further assistance, please contact our support team or open an issue on GitHub.
