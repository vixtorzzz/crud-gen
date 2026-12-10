# ⚙️ CRUD Gen — User Management API

<p align="center">
  A RESTful API for user management, built with NestJS, TypeScript and MongoDB, implementing the core CRUD operations.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/NestJS-10-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-8-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
</p>

---

## Overview

**CRUD Gen** is a backend development project focused on implementing a RESTful API for user management.

Built with NestJS and MongoDB, the application provides a structured approach to handling user data through the four fundamental CRUD operations:

- **Create** — Register new users.
- **Read** — Retrieve user information.
- **Update** — Modify existing user records.
- **Delete** — Remove users from the database.

The project explores backend architecture, REST API development, database integration and the organization of server-side applications using TypeScript.

## Features

- **User Registration** — Create new user records.
- **User Listing** — Retrieve all registered users.
- **Individual Search** — Find users by their unique ID.
- **User Updates** — Modify existing user information.
- **User Deletion** — Remove specific records.
- **MongoDB Integration** — Database operations powered by Mongoose.
- **RESTful Architecture** — Structured HTTP endpoints.
- **Modular Architecture** — Organized application structure using NestJS modules.

## API Endpoints

Base endpoint: `/users`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/users` | Create a new user |
| `GET` | `/users` | Retrieve all users |
| `GET` | `/users/:id` | Retrieve a specific user |
| `PATCH` | `/users/:id` | Update a user |
| `DELETE` | `/users/:id` | Delete a user |

### Request Examples

**Create a user**

`POST /users`

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "your-password"
}
```

**Update a user**

`PATCH /users/:id`

```json
{
  "name": "Updated Name"
}
```

The update endpoint accepts partial user information.

## Tech Stack

| Technology | Purpose |
|---|---|
| NestJS 10 | Backend framework |
| TypeScript 5 | Strongly typed application development |
| Node.js | JavaScript runtime |
| MongoDB | NoSQL database |
| Mongoose 8 | MongoDB object modeling |
| Jest | Testing framework |
| ESLint | Code quality |
| Prettier | Code formatting |

## Project Structure

```text
crud-gen/
│
├── src/
│   ├── users/
│   │   ├── dto/
│   │   │   ├── create-user.dto.ts
│   │   │   └── update-user.dto.ts
│   │   │
│   │   ├── entities/
│   │   │   └── user.entity.ts
│   │   │
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── users.module.ts
│   │
│   ├── app.controller.ts
│   ├── app.service.ts
│   ├── app.module.ts
│   └── main.ts
│
├── test/
│
├── package.json
├── tsconfig.json
├── nest-cli.json
├── .eslintrc.js
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB instance

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/vixtorzzz/crud-gen.git
```

**2. Navigate to the project directory**

```bash
cd crud-gen
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure the database**

Configure your MongoDB connection using an environment variable named `MONGO_URI`.

The application must read this variable through `process.env.MONGO_URI` in `app.module.ts`, rather than storing database credentials directly in the source code.

**5. Start the development server**

```bash
npm run start:dev
```

The API will be available at:

`http://localhost:3000`

## Available Scripts

| Command | Description |
|---|---|
| `npm run start` | Starts the application |
| `npm run start:dev` | Starts in development mode with watch |
| `npm run start:debug` | Starts in debug mode |
| `npm run start:prod` | Runs the production build |
| `npm run build` | Compiles the application |
| `npm run test` | Runs unit tests |
| `npm run test:e2e` | Runs end-to-end tests |
| `npm run test:cov` | Generates test coverage |
| `npm run lint` | Runs ESLint |

## Development Focus

This project demonstrates practical backend development concepts:

- REST API design and HTTP methods.
- NestJS controllers, services and modules.
- Separation of application responsibilities.
- Data modeling with Mongoose.
- MongoDB database integration.
- Data Transfer Objects (DTOs).
- TypeScript and object-oriented programming.
- Automated testing with Jest.

## Author

**Victor Nunes**

Backend development project created as a practical exploration of RESTful APIs, NestJS architecture, TypeScript and NoSQL database integration.

<p align="center">
  <a href="https://github.com/vixtorzzz">GitHub Profile</a>
  &nbsp; • &nbsp;
  <a href="https://github.com/vixtorzzz/crud-gen">Repository</a>
</p>

---

<p align="center">
  Built with NestJS, TypeScript and ☕
</p>
