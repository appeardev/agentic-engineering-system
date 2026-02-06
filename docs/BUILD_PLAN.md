# Build Plan

## Overview

**Project:** [Project name]
**Goal:** [What we're building in one sentence]
**Estimated Duration:** [e.g., 2 weeks]
**Started:** [Date]
**Last Updated:** [Date]

---

## Pre-Development Checklist

Before writing any code, ensure these are complete:

- [ ] PRD.md is complete and reviewed
- [ ] ARCHITECTURE.md is complete and reviewed
- [ ] CLAUDE.md is configured with project context
- [ ] Tech stack decisions are finalized
- [ ] Development environment is set up
- [ ] Repository is created and configured
- [ ] Environment variables are documented in .env.example

---

## Phase 1: Project Setup

**Goal:** Get the basic project structure running locally

### Tasks

- [ ] **1.1 Initialize project**
  - Create project with [framework CLI, e.g., `npx create-next-app`]
  - Configure TypeScript (if applicable)
  - Set up linting and formatting

- [ ] **1.2 Set up folder structure**
  - Create `/docs` folder with PRD, ARCHITECTURE, BUILD_PLAN
  - Create `/src` structure per ARCHITECTURE.md
  - Add CLAUDE.md to project root

- [ ] **1.3 Configure environment**
  - Create `.env.example` with all required variables
  - Create `.env.local` with development values
  - Verify environment variables load correctly

- [ ] **1.4 Set up database** (if applicable)
  - Create database instance
  - Configure connection
  - Create initial schema/migrations
  - Test connection

- [ ] **1.5 Verify local setup**
  - Run project locally
  - Confirm no errors
  - Test basic route/page loads

### Phase 1 Completion Criteria
- [ ] Project runs locally without errors
- [ ] All folders and files are in place
- [ ] Database connects successfully
- [ ] Ready to start building features

---

## Phase 2: Core Backend

**Goal:** Build the essential API and data layer

### Tasks

- [ ] **2.1 Set up authentication** (if applicable)
  - Implement auth provider/system
  - Create login/logout endpoints
  - Add session management
  - Test auth flow

- [ ] **2.2 Create data models**
  - Define [Model 1] schema
  - Define [Model 2] schema
  - Set up relationships
  - Run migrations

- [ ] **2.3 Build core API endpoints**
  - [ ] `GET /api/[resource]` — List/fetch
  - [ ] `POST /api/[resource]` — Create
  - [ ] `PUT /api/[resource]/:id` — Update
  - [ ] `DELETE /api/[resource]/:id` — Delete

- [ ] **2.4 Integrate external services** (if applicable)
  - Set up [Service 1, e.g., OpenAI] client
  - Set up [Service 2, e.g., Stripe] client
  - Test integrations independently

- [ ] **2.5 Add error handling**
  - Implement consistent error responses
  - Add logging
  - Handle edge cases

### Phase 2 Completion Criteria
- [ ] All API endpoints return expected responses
- [ ] Data persists correctly in database
- [ ] External services integrate without errors
- [ ] Error handling works as expected

---

## Phase 3: Core Frontend

**Goal:** Build the user interface for core functionality

### Tasks

- [ ] **3.1 Set up layout and navigation**
  - Create main layout component
  - Add navigation/header
  - Set up routing

- [ ] **3.2 Build [Screen/Page 1]**
  - Create page component
  - Add UI elements
  - Connect to API
  - Handle loading/error states

- [ ] **3.3 Build [Screen/Page 2]**
  - Create page component
  - Add UI elements
  - Connect to API
  - Handle loading/error states

- [ ] **3.4 Build [Screen/Page 3]**
  - Create page component
  - Add UI elements
  - Connect to API
  - Handle loading/error states

- [ ] **3.5 Add forms and validation**
  - Implement [Form 1]
  - Implement [Form 2]
  - Add client-side validation
  - Handle submission states

- [ ] **3.6 Style and polish**
  - Apply consistent styling
  - Add responsive design
  - Implement loading indicators
  - Add success/error feedback

### Phase 3 Completion Criteria
- [ ] All screens render correctly
- [ ] Forms submit and validate properly
- [ ] Data flows from API to UI correctly
- [ ] UI is responsive and polished

---

## Phase 4: Integration & Features

**Goal:** Connect everything and add remaining features

### Tasks

- [ ] **4.1 Complete user flows**
  - Test [Flow 1] end-to-end
  - Test [Flow 2] end-to-end
  - Fix any broken connections

- [ ] **4.2 Add [Feature 1]**
  - [Sub-task 1]
  - [Sub-task 2]
  - [Sub-task 3]

- [ ] **4.3 Add [Feature 2]**
  - [Sub-task 1]
  - [Sub-task 2]
  - [Sub-task 3]

- [ ] **4.4 Add [Feature 3]** (if applicable)
  - [Sub-task 1]
  - [Sub-task 2]

### Phase 4 Completion Criteria
- [ ] All user flows work end-to-end
- [ ] All MVP features are implemented
- [ ] No broken functionality

---

## Phase 5: Testing & QA

**Goal:** Ensure everything works reliably

### Tasks

- [ ] **5.1 Manual testing**
  - Test all user flows
  - Test edge cases
  - Test on different browsers/devices
  - Document any bugs found

- [ ] **5.2 Fix bugs**
  - [Bug 1]
  - [Bug 2]
  - [Bug 3]

- [ ] **5.3 Add automated tests** (if applicable)
  - Unit tests for critical functions
  - Integration tests for API
  - E2E tests for main flows

- [ ] **5.4 Performance check**
  - Check page load times
  - Optimize slow queries
  - Optimize large assets

- [ ] **5.5 Security review**
  - Review authentication
  - Check for exposed secrets
  - Validate user inputs

### Phase 5 Completion Criteria
- [ ] All known bugs are fixed
- [ ] App performs acceptably
- [ ] No security vulnerabilities identified

---

## Phase 6: Deployment

**Goal:** Get the app live and accessible

### Tasks

- [ ] **6.1 Prepare for deployment**
  - Set up production environment
  - Configure production environment variables
  - Set up production database

- [ ] **6.2 Deploy**
  - Deploy to [platform, e.g., Vercel]
  - Run production migrations
  - Verify deployment succeeded

- [ ] **6.3 Post-deployment verification**
  - Test all flows in production
  - Monitor for errors
  - Verify external services work

- [ ] **6.4 Set up monitoring** (if applicable)
  - Error tracking
  - Analytics
  - Uptime monitoring

### Phase 6 Completion Criteria
- [ ] App is live and accessible
- [ ] All features work in production
- [ ] Monitoring is in place

---

## Post-Launch

### Immediate Tasks
- [ ] Monitor for bugs/issues
- [ ] Gather initial user feedback
- [ ] Fix critical issues quickly

### Future Improvements (Backlog)
- [ ] [Improvement 1]
- [ ] [Improvement 2]
- [ ] [Nice-to-have feature 1]
- [ ] [Nice-to-have feature 2]

---

## Progress Log

| Date | Phase | What was completed | Notes |
|------|-------|-------------------|-------|
| [Date] | 1 | Project initialized | [Any notes] |
| [Date] | 1 | Database set up | [Any notes] |

---

## Blockers & Issues

| Issue | Status | Resolution |
|-------|--------|------------|
| [Issue description] | [Open/Resolved] | [How it was resolved] |

---

## Notes

[Space for any additional notes, decisions, or context that comes up during the build]