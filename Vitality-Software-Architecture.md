# Vitality Software Architecture

## Overview
Vitality is a comprehensive software tool designed to analyze and optimize the health and performance of codebases and applications. This project is organized as a monorepo, managed by NX and PNPM, and consists of the following modules:

- **vitality-main-analyzer**: A Node.js module responsible for analyzing the main aspects of the codebase and storing the results in a MongoDB database.
- **vitality-frontend-analyzer**: A Node.js module focused on analyzing frontend code and storing the results in a MongoDB database.
- **vitality-bff**: A GraphQL backend-for-frontend (BFF) that aggregates data from the MongoDB database and serves it to the frontend. It is read-only from the database.
- **vitality-frontend**: A Next.js frontend application that communicates exclusively with the BFF for data.

## Architecture

```plaintext
┌──────────────────┐       ┌───────────────────────┐
│                  │       │                       │
│  vitality-       │       │  vitality-frontend-   │
│  main-analyzer   │──────▶│  analyzer             │
│                  │       │                       │
└──────────────────┘       └───────────────────────┘
       │                          │
       │                          │
       ▼                          ▼
┌────────────────────────────────────────┐
│                                        │
│              MongoDB                   │
│                                        │
└────────────────────────────────────────┘
       ▲                          ▲
       │                          │
       │                          │
┌──────┴──────────────────────────┴──────┐
│                                        │
│             vitality-bff               │
│               (GraphQL)                │
│                                        │
└────────────────────────────────────────┘
                    ▲
                    │
                    │
                    ▼
          ┌───────────────────┐
          │                   │
          │ vitality-frontend │
          │    (NextJS)       │
          │                   │
          └───────────────────┘
```

## Module Descriptions

### vitality-main-analyzer
This module is responsible for performing comprehensive analyses on the main codebase. It runs various checks and evaluations, and stores the results in a MongoDB database.

### vitality-frontend-analyzer
This module focuses on analyzing the frontend code. It runs checks specific to frontend technologies and frameworks, and stores the results in a MongoDB database.

### vitality-bff
The backend-for-frontend (BFF) is a GraphQL server that aggregates data from the MongoDB database and serves it to the frontend. It provides a read-only interface to the data, ensuring that all data retrieval is consistent and efficient.

### vitality-frontend
This Next.js application serves as the user interface for Vitality. It communicates exclusively with the BFF to retrieve data and display insights to users.

## Getting Started

### Prerequisites

#### Frontend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [React](https://reactjs.org/)
- [Chakra UI](https://chakra-ui.com/)
- [Next.js](https://nextjs.org/)
- [TanStack Query](https://tanstack.com/query/latest)

#### Backend
- [Node.js](https://nodejs.org/)
- [PNPM](https://pnpm.io/)
- [NX](https://nx.dev/)
- [MongoDB](https://www.mongodb.com/)
- [pm2](https://pm2.keymetrics.io/)
- [nodemon](https://www.npmjs.com/package/nodemon)
- [express](https://expressjs.com/)
- [GraphQL](https://graphql.org/) (using [Apollo](https://www.apollographql.com/))

### Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/vitality.git
    ```

2. Navigate to the project directory:
    ```bash
    cd vitality
    ```

3. Install dependencies using PNPM:
    ```bash
    pnpm install
    ```

### Running the Application

1. Start the MongoDB database.

2. Run the NX build for all modules:
    ```bash
    TODO
    ```

3. Start each module:
    ```bash
    TODO
    ```

### Contribution Guide
For details on how to contribute, please refer to the [Contribution Guide](https://github.com/ekino/v6y/wiki/Contribution-Guide).

## License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact
For further assistance, please contact our support team or open an issue on GitHub.
