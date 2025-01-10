
# Vitality Project Documentation

This document provides a comprehensive guide to setting up, installing, and working on the **Vitality** project. Follow the instructions below to get started.

---

## Main Technologies Used

### Frontend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [React](https://reactjs.org/)
- [Ant Design (Antd)](https://ant.design/)
- [Next.js](https://nextjs.org/)
- [TanStack Query](https://tanstack.com/query/latest)

### Frontend Back Office (BO)
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [React](https://reactjs.org/)
- [Ant Design (Antd)](https://ant.design/)
- [Refine](https://refine.dev/)
- [Next.js](https://nextjs.org/)
- [TanStack Query](https://tanstack.com/query/latest)

### Backend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [PostgreSQL (PSQL)](https://www.postgresql.org/)
- [pgAdmin 4](https://www.pgadmin.org/)
- [PM2](https://pm2.keymetrics.io/)
- [Nodemon](https://www.npmjs.com/package/nodemon)
- [Express.js](https://expressjs.com/)
- [GraphQL](https://graphql.org/) (via [Apollo](https://www.apollographql.com/))

---

## Installation Guide

### Prerequisites
1. Install **PostgreSQL** for your [OS](https://postgresapp.com/downloads.html).
2. Install **pgAdmin 4** for your [OS](https://www.pgadmin.org/download/).
3. Install **Node.js** (minimum version **22.2.0**).

---

### Database Configuration

**1. Create a Role in PostgreSQL:**
- Open your terminal and type `psql`.
- Use `\du` to list existing roles.
- If `your_name` does not exist, create a role using the following command:
    ```sql
    CREATE ROLE "your_name" LOGIN PASSWORD 'your_password';
    ```

Example:
```sql
CREATE ROLE "john_dupon" LOGIN PASSWORD 'awesome_password';
```

🔴 **Note:** The `postgres` role should exist by default as a superuser.

---

**2. Set Up a New Connection in pgAdmin 4:**
- Open **pgAdmin 4** and create a new server connection.
- Use the following details:
    - **Name:** `v6y_database`
    - **Hostname:** `localhost`

**🔴 Common Error:**
- **`-bash: psql: command not found`**
- Add PostgreSQL to your system's PATH:
    ```bash
    export PATH=/path/to/PostgreSQL/bin:$PATH
    ```

**Connection Example:**

![Connection Example](https://github.com/user-attachments/assets/dc902200-46f9-48e1-8ca5-6e2aae2ec7e4)

---

### Project Installation

**1. Clone the Repository:**
   ```bash
   git clone https://github.com/ekino/v6y.git
   ```

**2. Navigate to the Project Directory:**
   ```bash
   cd v6y
   ```

**3. Install Dependencies with PNPM:**
   ```bash
   pnpm install
   ```

This installs dependencies for all monorepo modules.

**4. Configure Environment Variables:**
- In the different backend directories (bff and bfb-*), create a `.env` file with the following content:
    ```env
    PSQL_DB_HOST=127.0.0.1
    PSQL_DB_NAME=postgres
    PSQL_DB_USER=your_name
    PSQL_DB_PASSWORD=your_password
    PSQL_DB_PORT=5432

    JWT_SECRET=secret_token

    GITLAB_PRIVATE_TOKEN=gitlab_ekino_readonly_token
    GITHUB_PRIVATE_TOKEN=your_github_readonly_token
    ```

- For GitLab and GitHub tokens, refer to the respective documentation:
  - [GitLab Personal Access Tokens](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html)
  - [GitHub Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

---

### Running the Application

#### **Frontend Only**
To start the **Frontend** (`v6y-apps/front`) and **Backend for Frontend** (`v6y-apps/bff`):
```bash
cd v6y-apps/bff
pnpm start:dev
```
```bash
cd v6y-apps/front
pnpm start:dev
```

#### **Frontend Back Office (BO) Only**
To start the **Frontend-BO** (`v6y-front-bo`) and **Backend for Frontend** (`v6y-bff`):
```bash
cd v6y-apps/bff
pnpm start:dev
```
```bash
cd v6y-apps/front-bo
pnpm start:dev
```

#### **Backend Only**
To start:
1. **Static Code Auditor**:
   ```bash
   cd v6y-apps/bfb-static-code-auditor
   pnpm start:dev
   ```
2. **Main Analyzer**:
   ```bash
   cd v6y-apps/bfb-main-analyzer
   pnpm start:dev
   ```
3. **Backend for Frontend (BFF)**:
   ```bash
   cd v6y-apps/bff
   pnpm start:dev
   ```

🔵 **GraphQL Playground:**  
Access the playground at `http://localhost:4001/v6y/graphql` for testing queries and mutations.

---

### Initial Database Data

- To load initial data, import the [tar file](https://github.com/ekino/v6y/blob/main/database/v6y_database) into your PostgreSQL database.


- To use the Front, Front-BO, or query the BFF, you will need an account. You must first create a superadmin in the database. Once the superadmin is set up, you can create additional accounts through the Back Office:  
  **Note:** The password for the 'superadmin' account is hashed using bcrypt (salt rounds: 10). Use the following SQL command to insert the 
  superadmin account into the database:  

  ```sql
  INSERT INTO accounts (username, email, password, role, created_at, updated_at, applications)
  VALUES (
    'superadmin', 
    'superadmin@example.com', 
    '$2a$10$fSDUAlp4s8gJNc7HtZdMdeevQHAyRgCy6knbL1QQz3pHstXSbWm0W', 
    'SUPERADMIN', 
    NOW(), 
    NOW(), 
    ARRAY[]::integer[]
  );
  ```

- For each query sent to the BFF, you must include a Bearer token in the `Authorization` header. You can obtain this token by using the login query.  

---

## Contribution Guide

For details on contributing to the project, refer to the [Contribution Guide](https://github.com/ekino/v6y/wiki/Contribution-Guide).

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Contact

For further assistance, please contact our support team or open an issue on GitHub.
