# AuraVenture — AI Startup Strategy & Business Intelligence Platform

**Turn startup ideas into structured, data-driven business strategies.**

AuraVenture is a full-stack, AI-powered startup strategy and business intelligence platform designed to help entrepreneurs evaluate, validate, and develop startup ideas. It combines multi-agent AI orchestration, market research, competitor analysis, customer persona modeling, financial forecasting, risk assessment, and professional investor report generation in one integrated workspace.

The platform uses a modular architecture with an independent React frontend, Node.js and Express backend, shared TypeScript contracts, and a dedicated database and infrastructure layer.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [AI Multi-Agent Architecture](#ai-multi-agent-architecture)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Available Commands](#available-commands)
- [API Overview](#api-overview)
- [Data Storage](#data-storage)
- [Testing and Validation](#testing-and-validation)
- [Documentation](#documentation)
- [Security Considerations](#security-considerations)
- [Future Enhancements](#future-enhancements)

---

## Overview

Starting a business involves more than having a good idea. Entrepreneurs need to understand market opportunities, validate customer needs, evaluate competitors, calculate financial feasibility, identify risks, and communicate their strategy to investors.

AuraVenture brings these activities together through an AI-assisted startup analysis workflow.

Users can:

1. Create a startup or venture profile.
2. Provide information about the business idea, industry, problem, solution, and target customers.
3. Answer AI-generated clarification questions.
4. Run a coordinated multi-agent startup analysis.
5. Explore market opportunities and competitor positioning.
6. Review customer personas and product recommendations.
7. Evaluate financial assumptions and projections.
8. Examine business risks and strategic recommendations.
9. Generate executive reports and investor presentation materials.
10. Review previous strategies and export reports.

The platform combines AI-generated insights with deterministic business and financial calculations to support more structured decision-making.

---

## Key Features

### 1. Startup Strategy Builder

Create and manage startup strategy blueprints using structured business information.

- Startup name and business idea.
- Industry and business domain.
- Geographic market.
- Target customer segments.
- Customer problem and proposed solution.
- Business model and pricing assumptions.
- Startup development stage.
- AI-powered clarification questions for missing information.

### 2. AI-Powered Market Research

Evaluate the market opportunity surrounding a startup idea.

- Market research and opportunity analysis.
- TAM, SAM, and SOM market sizing.
- Industry and domain analysis.
- Market positioning insights.
- Supporting research evidence and citations where available.

### 3. Competitor Intelligence

Understand the competitive environment.

- Competitor identification and analysis.
- Competitor comparison matrix.
- Competitive positioning.
- Differentiation opportunities.
- Strategic recommendations.

### 4. Customer Persona Modeling

Explore potential customer segments and their needs.

- Customer persona generation.
- Target audience analysis.
- Customer pain points.
- Buying motivations.
- Product-market alignment insights.

### 5. Financial Intelligence

Evaluate the financial feasibility of a startup.

- Revenue and cost assumptions.
- Unit economics.
- Financial projections.
- Profitability analysis.
- Financial metrics and dashboards.
- Scenario-oriented financial evaluation.

Financial calculations are supported by deterministic financial engines rather than relying exclusively on AI-generated numerical estimates.

### 6. Risk Assessment

Identify potential challenges before they become major business problems.

- Business risk identification.
- Risk categorization.
- Risk matrix visualization.
- Risk evaluation.
- Mitigation recommendations.

### 7. AI Strategy Copilot

Interact with the startup strategy through an AI-assisted conversation interface.

- Ask questions about the business blueprint.
- Request strategic recommendations.
- Explore business decisions.
- Delegate analysis-related tasks.
- Apply supported updates to the startup blueprint.

### 8. Professional Reports and Exports

Generate presentation-ready business strategy materials.

- Executive strategy reports.
- Professional PDF exports.
- PowerPoint presentation generation.
- Investor pitch deck viewer.
- Product roadmap.
- Financial reports.
- Risk analysis reports.
- Export center.

### 9. Strategy History and Dashboard

Manage startup strategies through a centralized workspace.

- Strategy dashboard.
- Opportunity score visualization.
- Strategy history.
- Previous venture records.
- Analysis progress tracking.
- Agent execution status.
- Theme customization.

---

## AI Multi-Agent Architecture

AuraVenture uses a multi-agent architecture to divide startup evaluation into specialized areas of analysis.

Each agent focuses on a particular business domain, while a manager agent coordinates the overall workflow.

| Agent | Responsibility |
|---|---|
| Manager Agent | Coordinates the multi-agent workflow |
| Questioning Agent | Identifies missing startup information and generates clarification questions |
| Market Research Agent | Evaluates market opportunities and research insights |
| Competitor Agent | Analyzes competitors and competitive positioning |
| Persona Agent | Develops customer personas and audience insights |
| Business Agent | Evaluates business model and strategic direction |
| Financial Agent | Analyzes financial assumptions and projections |
| Product Agent | Evaluates product direction and recommendations |
| Risk Agent | Identifies business risks and mitigation strategies |
| Pitch Agent | Helps prepare investor-oriented presentation content |

### Agent Execution Workflow

```text
            Startup Idea
                 |
                 v
        Startup Input Validation
                 |
                 v
       Questioning and Clarification
                 |
                 v
          Manager Agent
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Market   Competitor  Persona
    Research   Analysis   Analysis
       |         |         |
       +---------+---------+
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Business  Financial   Product
    Analysis  Analysis   Strategy
       |         |         |
       +---------+---------+
                 |
                 v
             Risk Agent
                 |
                 v
             Pitch Agent
                 |
                 v
       Strategy Blueprint
                 |
                 v
       Reports and Exports
```

The workflow combines AI-assisted analysis with deterministic domain, opportunity, and financial engines.

**AI integration:** Google Gemini is integrated through the backend. When a Gemini API key is not configured or the AI service is unavailable, supported workflows can use deterministic domain rules and fallback logic.

---

## Technology Stack

### Frontend

- React 19
- TypeScript
- Vite 6
- Tailwind CSS 4
- Lucide React
- Recharts
- Motion
- jsPDF
- PptxGenJS

### Backend

- Node.js
- Express 4
- TypeScript
- Google Gemini SDK (`@google/genai`)
- dotenv
- esbuild
- tsx

### Shared Architecture

- Shared TypeScript interfaces
- Shared API contracts
- Shared startup schemas
- Financial utility functions
- Domain utility functions
- Shared agent constants

### Infrastructure and Database

- Docker
- Docker Compose
- Nginx
- SQL schema definitions
- Database migrations
- Sample venture seed data

---

## Project Architecture

AuraVenture follows a modular monorepo structure.

```text
AuraVenture/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── agents/
│   │   │   ├── common/
│   │   │   ├── dashboard/
│   │   │   ├── export/
│   │   │   ├── financial/
│   │   │   ├── layout/
│   │   │   ├── reports/
│   │   │   ├── research/
│   │   │   ├── strategy/
│   │   │   └── ...
│   │   │
│   │   ├── pages/
│   │   │   ├── Dashboard/
│   │   │   ├── Exports/
│   │   │   ├── Home/
│   │   │   ├── Reports/
│   │   │   ├── Settings/
│   │   │   └── Strategies/
│   │   │
│   │   ├── hooks/
│   │   ├── services/
│   │   │   └── api/
│   │   ├── styles/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   └── main.tsx
│   │
│   ├── index.html
│   ├── vite.config.ts
│   ├── package.json
│   └── tsconfig.json
│
├── backend/
│   ├── src/
│   │   ├── agents/
│   │   ├── config/
│   │   ├── engines/
│   │   ├── integrations/
│   │   │   └── gemini/
│   │   ├── middleware/
│   │   ├── modules/
│   │   │   ├── agents/
│   │   │   ├── ai/
│   │   │   ├── financial/
│   │   │   ├── reports/
│   │   │   └── startup/
│   │   ├── storage/
│   │   ├── utils/
│   │   ├── app.ts
│   │   └── server.ts
│   │
│   ├── tests/
│   ├── package.json
│   └── tsconfig.json
│
├── shared/
│   ├── constants/
│   ├── schemas/
│   ├── types/
│   └── utils/
│
├── database/
│   ├── migrations/
│   ├── schemas/
│   └── seeds/
│
├── infrastructure/
│   ├── deployment/
│   └── docker/
│
├── docs/
│   ├── AI_AGENTS.md
│   ├── API_DOCUMENTATION.md
│   ├── ARCHITECTURE.md
│   ├── BACKEND_GUIDE.md
│   ├── DATABASE.md
│   ├── FRONTEND_GUIDE.md
│   └── SETUP_GUIDE.md
│
├── scripts/
│   ├── dev.mjs
│   └── start.mjs
│
├── tests/
│   └── integration/
│
├── .env.example
├── package.json
├── package-lock.json
├── tsconfig.base.json
└── README.md
```

### Architecture Responsibilities

| Directory | Responsibility |
|---|---|
| `frontend/` | React user interface and client-side functionality |
| `backend/` | REST API, AI orchestration, business logic, and server-side processing |
| `shared/` | Shared types, schemas, constants, and utility functions |
| `database/` | SQL schemas, migrations, and sample data |
| `infrastructure/` | Docker configuration and Nginx deployment configuration |
| `docs/` | Technical documentation and developer guides |
| `scripts/` | Development and production startup orchestration |
| `tests/` | Backend and integration tests |

---

## Getting Started

### Prerequisites

Install the following before running the application:

- Node.js 20 or later.
- npm 10 or later.
- Google Gemini API key (optional, for live Gemini AI integration).

Verify your installation:

```bash
node --version
npm --version
```

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd AuraVenture
```

Replace `<YOUR_REPOSITORY_URL>` with your actual repository URL.

### 2. Install Dependencies

Run this command from the project root:

```bash
npm install
```

The project uses npm workspaces to manage frontend and backend dependencies.

### 3. Configure Environment Variables

Create your environment file using the provided example:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the environment variables as described below.

### 4. Start the Development Servers

```bash
npm run dev
```

The frontend and backend are started together.

Open the application:

- Frontend: http://localhost:5173
- Backend: http://localhost:3000
- Health check: http://localhost:3000/api/health

---

## Environment Configuration

The root `.env.example` documents the application's environment configuration.

| Variable | Description | Default |
|---|---|---|
| `PORT` | Backend server port | `3000` |
| `NODE_ENV` | Application environment | `development` |
| `GEMINI_API_KEY` | Google Gemini API key | Optional |
| `APP_URL` | Backend application URL | `http://localhost:3000` |
| `CORS_ORIGIN` | Allowed frontend origin | `http://localhost:5173` |
| `VITE_API_BASE_URL` | Frontend API base URL | `/api` |

### Gemini API Configuration

To enable live Gemini AI generation, configure:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The Gemini key must remain on the backend. Do not expose it through frontend environment variables or commit real credentials to source control.

If the key is omitted, supported AI workflows can fall back to deterministic domain logic.

### Frontend Configuration

The frontend environment example is located at:

```text
frontend/.env.example
```

Default configuration:

```env
VITE_API_BASE_URL=/api
```

### Backend Configuration

The backend environment example is located at:

```text
backend/.env.example
```

Default configuration:

```env
PORT=3000
NODE_ENV=development
GEMINI_API_KEY=your_gemini_api_key
CORS_ORIGIN=http://localhost:5173
APP_URL=http://localhost:3000
```

---

## Running the Application

### Development Mode

Run both applications:

```bash
npm run dev
```

Run only the frontend:

```bash
npm run dev:frontend
```

Run only the backend:

```bash
npm run dev:backend
```

### Production Build

Build the frontend and backend:

```bash
npm run build
```

Build only the frontend:

```bash
npm run build:frontend
```

Build only the backend:

```bash
npm run build:backend
```

### Production Start

After building:

```bash
npm run start
```

The production startup script launches the backend server.

The frontend production assets are generated in:

```text
frontend/dist/
```

The backend production bundle is generated in:

```text
backend/dist/
```

For deployment, configure a web server or reverse proxy to serve the frontend assets and route API requests to the backend.

---

## Available Commands

Run commands from the project root.

| Command | Description |
|---|---|
| `npm install` | Install workspace dependencies |
| `npm run dev` | Start frontend and backend |
| `npm run dev:frontend` | Start frontend only |
| `npm run dev:backend` | Start backend only |
| `npm run build` | Build frontend and backend |
| `npm run build:frontend` | Build frontend |
| `npm run build:backend` | Build backend |
| `npm run start` | Start production backend |
| `npm run typecheck` | Run TypeScript checks |
| `npm run lint` | Run configured TypeScript checks |
| `npm run test` | Run backend and integration tests |

---

## API Overview

The backend exposes REST API endpoints under:

```text
/api
```

During development, Vite proxies frontend API requests to the Express backend.

### Health Check

```http
GET /api/health
```

Checks backend availability.

### Startup Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/startups` | Create a startup blueprint |
| GET | `/api/startups/:id` | Retrieve a startup blueprint |
| POST | `/api/startups/:id/answers` | Submit clarification answers |
| POST | `/api/startups/:id/run` | Start the multi-agent workflow |
| POST | `/api/startups/:id/financials` | Update financial inputs |
| POST | `/api/startups/:id/chat` | Interact with the strategy copilot |
| GET | `/api/startups/:id/pdf` | Retrieve a printable HTML strategy report |

### Multi-Agent Workflow

The workflow endpoint starts the analysis process:

```http
POST /api/startups/:id/run
```

The backend executes the multi-agent pipeline asynchronously.

The frontend can retrieve updated workflow status by polling:

```http
GET /api/startups/:id
```

The blueprint tracks the execution state, allowing the frontend to display analysis progress.

For request bodies, response structures, and additional implementation details, see:

[API Documentation](docs/API_DOCUMENTATION.md)

---

## Data Storage

AuraVenture currently uses two distinct storage approaches.

### Backend Storage

The backend contains a `BlueprintRepository` abstraction with an in-memory implementation.

This supports startup blueprint sessions during backend execution.

**Important:** In-memory backend data is not durable across server restarts. The SQL schemas and migrations in `database/` provide a foundation for future persistent database integration; their presence does not mean that a production database is already connected.

### Frontend Storage

Frontend history utilities use browser local storage for client-side history and related records.

Relevant implementation:

```text
frontend/src/utils/historyStorage.ts
frontend/src/hooks/useHistoryStorage.ts
```

---

## Testing and Validation

Run the complete configured test workflow:

```bash
npm run test
```

Run TypeScript validation:

```bash
npm run typecheck
```

Run lint checks:

```bash
npm run lint
```

Build the project:

```bash
npm run build
```

### Existing Test Coverage

Backend tests include:

- API tests.
- Domain engine tests.
- Financial engine tests.
- Opportunity engine tests.

Integration tests include:

- Startup workflow integration testing.

Test directories:

```text
backend/tests/
tests/integration/
```

---

## Documentation

Additional technical documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | System architecture and design decisions |
| [Setup Guide](docs/SETUP_GUIDE.md) | Installation and local development |
| [API Documentation](docs/API_DOCUMENTATION.md) | REST API endpoints and behavior |
| [Frontend Guide](docs/FRONTEND_GUIDE.md) | Frontend organization and development |
| [Backend Guide](docs/BACKEND_GUIDE.md) | Backend modules and implementation |
| [AI Agents Guide](docs/AI_AGENTS.md) | Multi-agent system and responsibilities |
| [Database Guide](docs/DATABASE.md) | Database schemas and migration structure |

---

## Security Considerations

- Keep Gemini API credentials exclusively on the backend.
- Never commit `.env` files containing real credentials.
- Use `.env.example` to document required configuration.
- Configure CORS appropriately for the deployment environment.
- Validate API inputs before processing.
- Avoid exposing internal errors or sensitive configuration to frontend clients.
- Use persistent, access-controlled storage before deploying workflows that require durable user data.

---

## Future Enhancements

Potential areas for future development include:

- PostgreSQL or SQLite integration for persistent startup blueprints.
- User authentication and role-based access control.
- Multi-user workspaces and team collaboration.
- More advanced market research data integrations.
- Historical financial scenario comparisons.
- Background job processing for long-running AI workflows.
- Production monitoring and structured observability.
- Automated deployment pipelines.
- Expanded end-to-end testing.

These are potential enhancements, not claims that the functionality is already implemented.

---

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Run the available validation commands.
5. Submit a pull request with a clear description of the changes.

---

## License

No license has been specified in the current project files. Add a `LICENSE` file before distributing the project under an open-source license.

---

**AuraVenture — From Startup Idea to Business Strategy.**
