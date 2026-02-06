# Architecture Document

## System Overview

### High-Level Description
[2-3 sentences describing what this system does and how it works at a high level]

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT                               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Browser   │    │   Mobile    │    │  Extension  │      │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘      │
└─────────┼──────────────────┼──────────────────┼─────────────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             │ HTTPS
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                        API LAYER                             │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                    API Routes                        │    │
│  │   /api/endpoint1    /api/endpoint2    /api/...      │    │
│  └──────────────────────────┬──────────────────────────┘    │
└─────────────────────────────┼───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      DATA LAYER                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │  Database   │    │    Cache    │    │   Storage   │      │
│  └─────────────┘    └─────────────┘    └─────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

### Frontend
| Technology | Purpose | Version |
|------------|---------|---------|
| [e.g., Next.js] | [e.g., React framework] | [e.g., 14.x] |
| [e.g., Tailwind] | [e.g., Styling] | [e.g., 3.x] |

### Backend
| Technology | Purpose | Version |
|------------|---------|---------|
| [e.g., Node.js] | [e.g., Runtime] | [e.g., 20.x] |
| [e.g., Express] | [e.g., API framework] | [e.g., 4.x] |

### Database & Storage
| Technology | Purpose | Version |
|------------|---------|---------|
| [e.g., PostgreSQL] | [e.g., Primary database] | [e.g., 15] |
| [e.g., Redis] | [e.g., Caching] | [e.g., 7.x] |

### External Services
| Service | Purpose | Notes |
|---------|---------|-------|
| [e.g., OpenAI API] | [e.g., LLM responses] | [e.g., Using GPT-4] |
| [e.g., Stripe] | [e.g., Payments] | [e.g., Test mode] |

---

## Project Structure

```
/
├── docs/                    # Documentation
│   ├── PRD.md              # Product requirements
│   ├── ARCHITECTURE.md     # This file
│   └── BUILD_PLAN.md       # Build checklist
│
├── src/                     # Source code
│   ├── app/                # [Framework-specific, e.g., Next.js app router]
│   │   ├── api/            # API routes
│   │   ├── components/     # React components
│   │   └── lib/            # Utility functions
│   │
│   ├── config/             # Configuration files
│   ├── services/           # External service integrations
│   └── types/              # TypeScript type definitions
│
├── tests/                   # Test files
├── public/                  # Static assets
├── .env.example            # Environment variables template
├── .env.local              # Local environment variables (gitignored)
└── CLAUDE.md               # AI assistant rules
```

---

## Core Components

### Component 1: [Name]
- **Location:** `/src/[path]`
- **Purpose:** [What it does]
- **Dependencies:** [What it depends on]
- **Used by:** [What uses it]

### Component 2: [Name]
- **Location:** `/src/[path]`
- **Purpose:** [What it does]
- **Dependencies:** [What it depends on]
- **Used by:** [What uses it]

---

## API Endpoints

### Authentication
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/login` | [Description] | No |
| POST | `/api/auth/logout` | [Description] | Yes |

### Core Features
| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/[resource]` | [Description] | [Yes/No] |
| POST | `/api/[resource]` | [Description] | [Yes/No] |
| PUT | `/api/[resource]/:id` | [Description] | [Yes/No] |
| DELETE | `/api/[resource]/:id` | [Description] | [Yes/No] |

---

## Data Models

### Model 1: [Name]
```typescript
interface [ModelName] {
  id: string;
  createdAt: Date;
  updatedAt: Date;
  // [other fields]
}
```

### Model 2: [Name]
```typescript
interface [ModelName] {
  id: string;
  // [other fields]
}
```

### Relationships
```
[Model A] 1 ──── * [Model B]    (One to Many)
[Model B] * ──── * [Model C]    (Many to Many)
```

---

## Data Flow

### Flow 1: [Name, e.g., "User submits form"]
```
1. User fills form in [Component]
2. Form data validated client-side
3. POST request to /api/[endpoint]
4. Server validates data
5. Data saved to [Database/Table]
6. Response returned to client
7. UI updated with [result]
```

### Flow 2: [Name]
```
1. [Step 1]
2. [Step 2]
3. [Step 3]
```

---

## Environment Variables

### Required Variables
| Variable | Description | Example |
|----------|-------------|---------|
| `DATABASE_URL` | Database connection string | `postgresql://...` |
| `API_KEY` | [Service] API key | `sk-...` |

### Optional Variables
| Variable | Description | Default |
|----------|-------------|---------|
| `LOG_LEVEL` | Logging verbosity | `info` |

---

## Deployment

### Environments
| Environment | URL | Branch | Notes |
|-------------|-----|--------|-------|
| Development | `localhost:3000` | `main` | Local development |
| Staging | `[staging-url]` | `staging` | Testing |
| Production | `[prod-url]` | `main` | Live |

### Deployment Process
1. [Step 1, e.g., "Push to main branch"]
2. [Step 2, e.g., "Vercel auto-deploys"]
3. [Step 3, e.g., "Run migrations if needed"]

---

## Security Considerations

- [ ] [Security measure 1, e.g., "All API routes require authentication except /auth/*"]
- [ ] [Security measure 2, e.g., "User input sanitized before database queries"]
- [ ] [Security measure 3, e.g., "Rate limiting on authentication endpoints"]

---

## Performance Considerations

- [ ] [Performance measure 1, e.g., "Database queries indexed on frequently queried fields"]
- [ ] [Performance measure 2, e.g., "API responses cached for X minutes"]
- [ ] [Performance measure 3, e.g., "Images optimized and served via CDN"]

---

## Known Technical Debt

| Issue | Impact | Priority | Notes |
|-------|--------|----------|-------|
| [e.g., No test coverage for X] | Medium | Low | [Context] |
| [e.g., Hardcoded value in Y] | Low | Low | [Context] |

---

## Changelog

| Date | Change | Author |
|------|--------|--------|
| [Date] | Initial architecture documented | [Name] |