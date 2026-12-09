# HisabLoop

**Expenses in. Clarity out.**

HisabLoop is an expense management and reimbursement platform designed for small teams and the accountants who support them. It aims to make the expense process easier to follow—from submitting a claim and reviewing a receipt to approval, reimbursement tracking, and reporting.

> Product direction: chat-first expense capture for Indian teams, with a clear review and approval workflow.

## Why HisabLoop?

Small teams often manage employee expenses through scattered messages, paper receipts, and spreadsheets. HisabLoop brings the key steps into one workspace so employees, managers, and accountants can work from a shared view.

## Product workflow

1. **Submit** — an employee records an expense and attaches its receipt.
2. **Review** — the claim and receipt details can be checked before processing.
3. **Approve** — a manager reviews the claim and makes an approval decision.
4. **Track** — employees and finance teams can follow claim and reimbursement status.
5. **Report** — teams can use expense information for oversight and accounting workflows.

Receipt OCR and WhatsApp-based submission are part of the product direction. Availability depends on the configured provider and integration; the local backend currently supports a mock OCR provider for development.

## Application areas

The repository includes application areas for:

- Expense claims and receipt handling
- Approval workflows
- Reimbursements
- Team and policy management
- Accountant workspace
- Reports and exports
- Audit history
- Authentication and role-aware access

The exact capabilities available depend on the current application configuration and implementation.

## Technology stack

### Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- TanStack React Query
- React Hook Form and Zod
- Recharts

### Backend

- Java 21
- Spring Boot 3.5.6
- Spring Security
- Spring Data JPA / Hibernate
- Bean Validation
- JWT (JJWT)
- Spring Boot Actuator
- Apache POI for spreadsheet exports

### Database and tooling

- MySQL
- Flyway database migrations
- Maven
- Vitest and Testing Library
- JUnit / Spring Boot Test
- Testcontainers

## Repository structure

```text
HisabLoop/
├── backend/
│   ├── pom.xml
│   └── src/
│       └── main/
│           └── resources/
│               ├── application.yml
│               └── db/migration/
├── frontend/
│   ├── app/
│   ├── package.json
│   └── .env.example
└── .gitignore
```

## Run locally

### Prerequisites

- Java 21
- Maven
- Node.js (a current LTS release is recommended)
- npm
- MySQL

### 1. Clone the repository

```bash
git clone https://github.com/surajshinde87/HisabLoop.git
cd HisabLoop
```

### 2. Configure MySQL

Create a local database:

```sql
CREATE DATABASE hisabloop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

The backend's local defaults expect MySQL at `localhost:3306`, database `hisabloop`, username `root`, and password `root`. Set environment variables for your own local credentials rather than changing shared configuration.

### 3. Configure and start the backend

Set the required local environment values as appropriate for your machine:

| Variable | Purpose | Local default |
|---|---|---|
| `DB_URL` | JDBC connection URL | `jdbc:mysql://localhost:3306/hisabloop` |
| `DB_USERNAME` | Database username | `root` |
| `DB_PASSWORD` | Database password | `root` |
| `JWT_SECRET` | JWT signing secret (use a private secret of at least 32 bytes) | Development-only fallback |
| `PORT` | Backend HTTP port | `8082` |
| `APP_OCR_PROVIDER` | OCR provider: `mock` or `none` | `mock` in the dev profile |

From the repository root:

```bash
cd backend
./mvnw spring-boot:run
```

If the repository does not include the Maven wrapper, use:

```bash
mvn spring-boot:run
```

Flyway runs the database migrations during application startup. The backend uses port `8082` by default.

### 4. Configure and start the frontend

In a second terminal:

```bash
cd frontend
npm install
```

Copy the example environment file:

```bash
cp .env.example .env.local
```

Set `NEXT_PUBLIC_API_BASE_URL` to the backend API base URL for your local setup. The example file currently uses `http://localhost:8080/api/v1`; the backend configuration defaults to port `8082`, so make sure these values match your actual backend/API routing.

Then start the frontend:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Useful frontend commands

Run these from `frontend/`:

```bash
npm run dev       # Start the development server
npm run build     # Create a production build
npm run start     # Start the production server
npm run lint      # Run ESLint
npm run typecheck # Run TypeScript checks
npm test          # Run Vitest tests
```

## Backend tests

Run from `backend/`:

```bash
./mvnw test
```

Or use `mvn test` if Maven is installed and the wrapper is not present. Some integration tests use Testcontainers and require a working Docker environment.

## Configuration and security notes

- Never commit real passwords, JWT signing secrets, API keys, or production environment files.
- Replace development fallback credentials and secrets before deploying.
- Use HTTPS and secure cookie settings in production.
- Configure CORS with the exact frontend origin(s) required by your deployment.
- Keep OCR provider credentials and any future messaging-provider credentials on the server; do not expose them through public frontend variables.
- The frontend's `NEXT_PUBLIC_*` variables are exposed to the browser and must not contain secrets.

## Product direction

The longer-term product direction includes a smoother chat-first expense submission experience, receipt data extraction, manager approvals, and accountant-friendly expense visibility for Indian small businesses.

Planned integrations and capabilities should be treated as roadmap items until they are implemented and configured in a deployed environment.

## Contributing

This repository is under active development. For a change or bug report, open an issue with:

- A clear description of the problem or proposed improvement
- Steps to reproduce (for bugs)
- Expected and actual behaviour
- Relevant logs or screenshots, with private information removed

## About

HisabLoop is an independent product being built to make everyday expense management clearer for employees, managers, and accountants.

**Expenses in. Clarity out.**
