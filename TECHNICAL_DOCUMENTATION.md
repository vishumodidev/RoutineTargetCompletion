# RoutineTargetCompletion — Technical Documentation

**Repository:** `RoutineTargetCompletion` (`dailytracker` v0.0.0)  
**Architecture:** React + Vite SPA · React Context State · Google Apps Script Serverless API · Google Sheets Database  
**Last Updated:** 2026-12-01  

---

## 1. Technology Stack & Tooling

| Layer | Technology | Version / Notes |
|---|---|---|
| **Frontend Framework** | React + React DOM | `^19.2.6` |
| **Build Tool** | Vite (`@vitejs/plugin-react`) | `^8.0.12` (code-split lazy routes) |
| **Routing** | `react-router-dom` | `^7.16.0` |
| **Styling** | Tailwind CSS (`@tailwindcss/vite`) | `^4.3.0` |
| **Charts & Icons** | `recharts`, `lucide-react` | `^3.8.1`, `^1.17.0` |
| **Forms & Notifications** | `react-hook-form`, `react-hot-toast` | `^7.77.0`, `^2.6.0` |
| **HTTP Client & Auth** | `axios`, `firebase` | `^1.16.1`, `^12.14.0` (with offline Mock DB fallback) |
| **Backend Runtime** | Google Apps Script (`backend/Code.js`) | `doGet` / `doPost` REST-style action dispatcher |
| **Database** | Google Sheets | 15 normalized sheets (`google-sheets-schema.md`) |
| **Test Runner** | Node.js Native Test Runner (`node --test`) | 15 test files, 95 suites, 245 passing tests |

---

## 2. System Architecture

```mermaid
flowchart LR
    UI["React Pages (13 Lazy Routes)"] --> CTX["React Contexts (6 Providers)"]
    CTX --> SVC["Service Layer (src/services/*)"]
    SVC --> ENG["Deterministic Engines (src/utils/*)"]
    SVC --> API["api.js / mockDb.js"]
    API -->|Online| GAS["Google Apps Script (backend/Code.js)"]
    GAS --> GS["Google Sheets (15 Tables)"]
    API -->|Offline / Unconfigured| MOCK["In-Memory & LocalStorage MockDB"]
```

### Key Architectural Principles
1. **Dual-Mode Persistence:** Services route requests through `src/services/api.js` to Google Apps Script when `VITE_GOOGLE_APPS_SCRIPT_URL` is configured, and gracefully fall back to `src/utils/mockDb.js` for offline or unconfigured environments.
2. **Deterministic Core + Optional AI Layer:** Priority ranking, capacity planning, review aggregations, and financial forecasting are computed deterministically in `src/utils/`. AI features operate through sanitized context builders and deterministic fallbacks when no server-side LLM key is active.
3. **Human-in-the-Loop Automation:** Proposed agent actions are staged as drafts or `PENDING_APPROVAL` records and never execute restricted/external side effects automatically.

---

## 3. Frontend Routing & State Management

### 3.1 Context Provider Hierarchy (`src/App.jsx`)
1. `AuthProvider` (`src/context/AuthContext.jsx`) — User session, login/registration, and profile state.
2. `HabitProvider` (`src/context/HabitContext.jsx`) — Habit quests, daily check-ins, streaks, and XP updates.
3. `DashboardProvider` (`src/context/DashboardContext.jsx`) — Aggregated overview metrics.
4. `AchievementProvider` (`src/context/AchievementContext.jsx`) — Unlocked badges and milestone criteria.
5. `InvestmentProvider` (`src/context/InvestmentContext.jsx`) — Investment profile, SIP funds, monthly budgets, goals, and transactions.
6. `TaskProvider` (`src/context/TaskContext.jsx`) — Tasks, priority scores, and task CRUD state.

### 3.2 Application Routes (`src/App.jsx`)
- Public: `/login` → `src/pages/Login`
- Protected (`ProtectedRoute` + `MainLayout`):
  - `/dashboard` → `Dashboard`
  - `/ai-assistant` → `AIAssistant`
  - `/tasks` → `Tasks`
  - `/routine` → `Routine`
  - `/habits` → `Habits`
  - `/roadmap` → `Roadmap`
  - `/investments` → `Investments`
  - `/financial-goals` → `FinancialGoals`
  - `/analytics` → `Analytics`
  - `/calendar` → `Calendar`
  - `/achievements` → `Achievements`
  - `/profile` → `Profile`

---

## 4. Core Engines & Service Layer

### 4.1 Deterministic Engines (`src/utils/`)
| Module | Responsibility |
|---|---|
| `priorityEngine.js` | 5-factor weighted priority scoring (`Urgency`, `Impact`, `Effort`, `Goal Alignment`, `Dependency Readiness`) normalized to `[0, 100]`, plus `+1000` override for `isHighPriority`. |
| `dailyPlanner.js` | Energy-based capacity scaling (`sick` 40%, `low` 60%, `moderate` 70%, `normal` 100%, `surge` 120%), calendar deduction, and Big 5 task selection. |
| `calendarMath.js` | Time interval parsing and overlapping interval merging for busy-time deduction. |
| `reviewAggregator.js` | Daily evening review metrics, standardized deferral categories, ISO week (`Monday–Sunday`) aggregations, and estimation variance. |
| `taskAnalytics.js` | Task completion analytics and throughput metrics. |
| `forecastEngine.js` | Opportunity pipeline weighted forecasting separated from actual bank/income balances. |
| `automationEngine.js` | Automation permission policy enforcement, restricted-action blocking, and deterministic workflow draft generation. |
| `aiPromptBuilders.js` | Context sanitization, secret redaction, text truncation, and `<untrusted_content>` delimiter wrapping. |
| `mentorEngine.js` | Business mentor heuristics, overdue follow-up detection, and proposal/communication draft generation (draft-only, zero auto-send). |
| `mockDb.js` | Deterministic in-memory/localStorage datastore mirroring all 15 Google Sheets tables with row-level `UserID` isolation. |

### 4.2 Services (`src/services/`)
- **Core Productivity:** `taskService.js`, `planService.js`, `reviewService.js`, `routineService.js`, `habitService.js`, `calendarService.js`
- **Google Integrations:** `googleAuthService.js`, `googleCalendarService.js`, `googleTasksService.js`
- **AI & Automation:** `aiService.js`, `automationService.js`, `mentorService.js`, `opportunityService.js`
- **Finance & Analytics:** `investmentService.js`, `analyticsService.js`, `dashboardService.js`, `achievementService.js`
- **Infrastructure & Auth:** `api.js`, `authService.js`, `firebase.js`

---

## 5. Backend API & Database Schema (`backend/Code.js`)

### 5.1 Google Sheets Schema (15 Sheets)
1. `Users` — User accounts, XP, Level, Streak, LongestStreak
2. `Habits` — Habit quests, category, XPReward, status
3. `HabitLogs` — Daily habit completion logs
4. `Achievements` — Unlocked badges per user
5. `RoutineLogs` — Daily routine activity completions
6. `InvestmentProfile` — Income range, savings, fund balances, monthly targets
7. `InvestmentFunds` — SIP funds, reference/active SIP, actuals, instructions
8. `MonthlyBudgets` — Monthly income, itemized expenses, savings allocations
9. `FinancialGoals` — Target amounts, down payments, balances, deadlines
10. `ContributionTransactions` — Contribution ledger entries
11. `Tasks` — Full task model including `LinkedGoalID`, `LinkedOpportunityID`, `Priority`, `EstimatedDuration`, `ActualDuration`, `ExternalID`
12. `DailyPlans` — Daily capacity, `DayType`, Big 5 `SelectedTaskIDs`, `TaskOrder`, `AcceptanceStatuses`, `DeferredTasksJSON`
13. `Reviews` — Daily/weekly reviews, `MetricsJSON`, `DeferralsJSON`, `NextStepsJSON`
14. `AutomationRuns` — `WorkflowType`, `IdempotencyKey`, `DraftOutputJSON`, `PendingActionsJSON`, `ExecutedActionsJSON`
15. `Opportunities` — Pipeline leads/prospects, `Stage`, `Value`, `Probability`, `ExpectedCloseDate`, `LinkedGoalID`

### 5.2 Backend Action Endpoints (`backend/Code.js`)
- **`doGet` Read Actions (16):** `habits`, `dashboard`, `analytics`, `calendar`, `achievements`, `routineLogs`, `investmentOverview`, `monthlyBudget`, `financialGoals`, `tasks`, `dailyPlan`, `review`, `reviewsHistory`, `automationRuns`, `pendingActions`, `opportunities`.
- **`doPost` Write Actions (24):** `login`, `register`, `createHabit`, `updateHabit`, `deleteHabit`, `habitLog`, `logRoutine`, `updateInvestmentProfile`, `updateInvestmentFund`, `saveMonthlyBudget`, `saveFinancialGoal`, `deleteFinancialGoal`, `addContributionTransaction`, `saveTask`, `deleteTask`, `saveDailyPlan`, `saveReview`, `aiGenerate`, `executeAutomation`, `approveAction`, `rejectAction`, `saveOpportunity`, `updateOpportunity`, `deleteOpportunity`.

---

## 6. Security & Authorization Controls

1. **Tenant Isolation:** Both `backend/Code.js` and `src/utils/mockDb.js` scope reads by `UserID` and verify ownership (`existing.UserID == userId`) before mutating or deleting tasks, plans, reviews, automation actions, or opportunities.
2. **Restricted Automation Guard:** `automationEngine.js` and `backend/Code.js` (`approveAction`) reject restricted action types (such as external sending or destructive bulk operations) regardless of caller input.
3. **AI Context Boundaries:** Sensitive credentials/tokens are redacted before prompt construction, user text is length-bounded, and untrusted inputs are wrapped in `<untrusted_content>` tags with nested tag stripping.
4. **Financial Data Separation:** Pipeline opportunity values and probabilities are calculated independently and never merged into actual bank balances or realized income.

---

## 7. Automated Testing & Build Verification

### 7.1 Test Scripts (`package.json`)
- `npm test` — Runs all 15 test files via `node --test`
- `npm run test:ci` — Runs `node --test test/*.test.js`
- `npm run test:watch` — Runs tests in watch mode
- `npm run build` — Builds production Vite bundle (`dist/`)
- `npm run lint` — Runs ESLint

### 7.2 Test Suite Coverage (245 Tests / 95 Suites)
| Test File | Coverage Focus |
|---|---|
| `test/tasks.test.js` | Task validation, defaults, CRUD idempotency, completion timestamps, tenant checks |
| `test/priorityEngine.test.js` | 5-factor scoring, normalization, manual override |
| `test/dailyPlanner.test.js` | Capacity scaling, calendar deduction, Big 5 selection |
| `test/reviews.test.js` | Deferral categories, ISO week math, estimation variance |
| `test/googleIntegration.test.js` | ExternalID deduplication, calendar interval merging |
| `test/aiReasoning.test.js` | Context sanitization, schema validation, deterministic fallbacks |
| `test/automation.test.js` | 4 workflows, idempotency keys, approval lifecycle, restricted actions |
| `test/opportunities.test.js` | Stage transitions, weighted forecast, zero-conflation guarantee |
| `test/businessMentor.test.js` | Mentor context redaction, proposal drafts, zero auto-send |
| `test/financialAndHabits.test.js` | XP leveling, habit streaks, `formatINR`, emergency runway, budget math |
| `test/contextsAndServices.test.js` | Auth, habit, routine, investment, dashboard, analytics, achievement services |
| `test/backendAppsScript.test.js` | Direct execution of `backend/Code.js` in an in-memory `SpreadsheetApp` sandbox |
| `test/securityAndAdversarial.test.js` | Cross-tenant tamper resistance, prompt injection defense, restricted action blockage |
| `test/qaTesterSuite.test.js` | Boundary values, division-by-zero, date edges, empty payloads |
| `test/e2eRegression.test.js` | 12-step cross-module end-to-end lifecycle |

### 7.3 Audit Fixes Applied
- **`src/services/firebase.js`:** Guarded `import.meta.env` accesses for Node.js test compatibility.
- **`src/services/*.js`:** Normalized relative imports with explicit `.js` extensions for native Node.js ESM execution alongside Vite.
