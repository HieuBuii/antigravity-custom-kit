---
name: nestjs-api
description: NestJS REST API template principles. TypeScript, TypeORM, JWT.
---

# NestJS API Template

## Tech Stack

| Component     | Technology                          |
| ------------- | ----------------------------------- |
| Runtime       | Node.js 20+                         |
| Framework     | NestJS                              |
| Language      | TypeScript                          |
| Database      | MySQL + TypeORM                     |
| Queue         | BullMQ                              |
| Cache         | Redis                               |
| Documentation | Swagger / Scalar API                |
| Validation    | Class-validator + class-transformer |
| Auth          | JWT + Passport                      |

---

## Directory Structure

```
project-name/
├── db/                # TypeORM data source configuration and database migrations.
│   └── data-source.ts
├── tests/             # End-to-end (e2e) tests.
├── logs/              # Application logs.
├── src/
│   ├── bootstrap/     # Application bootstrap configurations
│   ├── docs/          # API Documentations
│   ├── libs/          # Custom libraries and workspace utilities
│   ├── public/        # Public static files
│   ├── public-api/    # Public facing API modules/routes
│   ├── shared/        # Shared resources (auth, db, utils, interceptors, etc.)
│   ├── modules/       # Feature modules (route handlers and business logic)
│   │   ├── feature-name/
│   │   │   ├── constant/             # Feature constants
│   │   │   ├── dtos/                 # Request validation DTOs
│   │   │   ├── entity/               # TypeORM entities
│   │   │   ├── enums/                # Feature enums
│   │   │   ├── responses/            # Response DTOs
│   │   │   ├── feature.controller.ts # Route handlers
│   │   │   ├── feature.module.ts     # Main module file
│   │   │   └── feature.service.ts    # Business logic
│   ├── app.module.ts  # Root application module
│   └── main.ts        # NestJS setup and entry point
└── package.json
```

---

## Middleware Stack

| Order | Component                     |
| ----- | ----------------------------- |
| 1     | Helmet (security)             |
| 2     | CORS                          |
| 3     | Winston/Morgan (logging)      |
| 4     | Guards (Authentication/Authz) |
| 5     | Global Validation Pipe        |
| 6     | Route Handlers (Controllers)  |
| 7     | Global Exception Filter       |

---

## API Response Format

| Type    | Structure                              |
| ------- | -------------------------------------- |
| Success | `{ success: true, data: {...} }`       |
| Error   | `{ error: "message", details: [...] }` |

---

## Setup Steps

1. Create project with Nest CLI: `nest new project-name`
2. Prepare dependencies: Install required NestJS packages, `@nestjs/typeorm`, `typeorm`, `mysql2`, `class-validator`, `class-transformer`
3. Configure TypeORM data source
4. Initialize the database by generating migrations: `npm run migration:generate`
5. Apply migrations: `npm run migration:run`
6. Start dev server: `npm run start:dev`

---

## Best Practices

- Modular architecture (`modules/` for features, `shared/` for cross-cutting concerns)
- Validate all route inputs using `class-validator` and `class-transformer` decorators
- Apply unified global exception filters for centralized error handling
- Use environment-based configuration via `@nestjs/config`
- Use `TypeORM` repositories and patterns for type-safe database access
