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


***

### Installation

#### Prerequisite

1. Install `PSQL` for your [OS](https://postgresapp.com/downloads.html).
2. Install `pgadmin 4`for your [OS](https://www.pgadmin.org/download/).
3. Install `Node.js` (min version **22.2.0**).

#### Database configure

**1. Create role in PSQL:**
  - Open terminal and type `psql`.
  - type `\du` to see existant roles.
  - if `your_name` does not exist in role, create a role with `your_name`: `CREATE ROLE "your_name" LOGIN PASSWORD 'your_password';`

Example:

```js
CREATE ROLE "john_dupon" LOGIN PASSWORD 'awesome_password';
```

**🔴 Note:** `postgres` role should exist by default as super user.

**2. Open `pgadmin 4` and create new connection:**

<img width="469" alt="image" src="https://github.com/user-attachments/assets/2da81930-89ea-4e87-afcd-f8e94e1639af">

As name, you should use: `v6y_database`: 

<img width="712" alt="image" src="https://github.com/user-attachments/assets/dc902200-46f9-48e1-8ca5-6e2aae2ec7e4">

As hostname, you should use `localhost`:

<img width="709" alt="image" src="https://github.com/user-attachments/assets/b6ca59f7-df77-4cff-94bf-c9ab9b369a9a">

**🔴 Possible error:**

**[-bash: psql: command not found](https://stackoverflow.com/questions/36155219/psql-command-not-found-mac):**

You should add `psql`to your path:

```
export PATH=/xxx/PostgreSQL/xxx/bin:$PATH
```

📍 `/xxx/PostgreSQL/xxx/bin` is the path to PostgreSQL `bin`directory.

#### Project Installation

**1. Clone the repository:**
    ```bash
    git clone https://github.com/ekino/v6y.git
    ```

**2. Navigate to the project directory:**
    ```bash
    cd v6y
    ```

**3. Install dependencies using PNPM:**
    ```bash
    pnpm install
    ```

This will install the dependencies of the different mono-repo modules.

**4. In `v6y-commons` project, create `.env` file with these content:**

```
PSQL_DB_HOST=127.0.0.1
PSQL_DB_NAME=postgres
PSQL_DB_USER=your_name (create in the "Database configure" step)
PSQL_DB_PASSWORD=your_password (create in the "Database configure" step)
PSQL_DB_PORT=

JWT_SECRET=secret_token

GITLAB_PRIVATE_TOKEN=gitlab_ekino_readonly_token
GITHUB_PRIVATE_TOKEN=your_github_readonly_token
``` 

- [Gitlab Personal access tokens](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html).

<img width="1642" alt="image" src="https://github.com/user-attachments/assets/c951f9fa-1e00-4f4f-9472-f23f65eac048">

- [Github Personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens).

<img width="1415" alt="image" src="https://github.com/user-attachments/assets/88ddaa20-da5d-4f1d-9a90-02d08041ce36">

<img width="1206" alt="image" src="https://github.com/user-attachments/assets/da7679a9-cd9c-4a28-9363-fd0791d328e6">

#### Running the Application

##### If you'll work on the **Frontend part only**, you need to start `v6y-front` and `v6y-bff` only:

```
cd src/v6y-bff
pnpm start:dev
```

```
cd src/v6y-front
pnpm dev
```

##### If you'll work on the **Frontend-BO part only**, you need to start `v6y-front-bo` and `v6y-bff` only:

```
cd src/v6y-bff
pnpm start:dev
```

```
cd src/v6y-front-bo
pnpm dev
```

##### If you'll work on the **backend part only**, you need to start  `v6y-bfb-frontend-auditor` then `v6y-bfb-main-analyzer` then `v6y-bff` only:

```
cd src/v6y-bfb-frontend-auditor
pnpm start:dev
```

```
cd src/v6y-bfb-main-analyzer
pnpm start:dev
```

```
cd src/v6y-bff
pnpm start:dev
```

**🔵 To test your queries and mutations, you can use the `graphql` playground at `http://localhost:4001/v6y/graphql`.**

**⚫ You have the possibility to develop on the frontend part only, backend part only or both.**

##### To have initial data on the database, you can import this [tar file](https://github.com/ekino/v6y/blob/main/database/v6y_database) on your database:

<img width="502" alt="image" src="https://github.com/user-attachments/assets/bc2a7d22-bbb1-44a3-adaa-d6effcc971e1">

<img width="754" alt="image" src="https://github.com/user-attachments/assets/03322092-4162-4ee0-98d5-325701e86d2d">

***

## Contribution Guide
For details on how to contribute, please refer to the [Contribution Guide](https://github.com/ekino/v6y/wiki/Contribution-Guide).

***

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.


***

## Contact
For further assistance, please contact our support team or open an issue on GitHub.