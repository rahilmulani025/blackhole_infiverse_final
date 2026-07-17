# Architecture - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani
Test: 3 - Final Technical Evaluation

---

## What this is

A reusable dashboard engineering framework. Not a single dashboard. A capability stack that any future BHIV dashboard can be built from in hours rather than days.

The goal is that adding a new dashboard type (Government Command Center, HR Operations, Supply Chain) should require writing only the page layout and data wiring - not rebuilding primitives, widgets, charts, or the command system.

---

## Layer diagram

```
Application Layer
  BHIVDashboardKit (root app, context providers, routing)

Dashboard Pages (6 implemented)
  ExecutiveDashboard
  OperationsDashboard
  EngineeringDashboard
  SOCDashboard
  FinanceDashboard
  AnalyticsDashboard

Layout Components
  Sidebar - navigation between dashboard types
  Topbar  - system pulse, notifications, theme toggle
  CommandPanel - right drawer, history/pending/running tabs

Widget Components (single responsibility each)
  KpiCard, MetricCard, AlertCard, IncidentCard
  ApprovalCard, HealthCard, OpCard, TimelineCard
  ThreatCard, SystemPulseWidget, SituationBar

Chart Wrappers (Recharts)
  AreaChartCard, BarChartCard, LineChartCard, DonutChartCard

Primitive Components (no state, pure display)
  StatusDot, StatusBadge, StatusIcon, PriorityIcon
  Avatar, ProgressBar, MiniProgress, Sparkline
  Btn, Card, SectionHeader, MonoTooltip

Command System
  useCommand hook - state machine for every action
  CommandDialog   - reusable dialog for all command phases

State / Context Layer
  ThemeCtx  - theme + token object
  AuditCtx  - audit log + addAudit
  PanelCtx  - panel open state
  NotifCtx  - notifications + markRead

Service Layer
  MockService - Promise-based, maps to future REST endpoints

Design Tokens
  DS object - colors, fonts, spacing, radius, shadows
```

---

## Command lifecycle

Every action in the system (approve, reject, restart, pause, stop, escalate, silence, generate report) flows through one state machine:

```
IDLE
  |-- confirm(target)
CONFIRM
  |-- execute()
EXECUTING
  |-- success     --> SUCCESS --> optional rollback --> ROLLED_BACK
  |-- failure     --> FAILURE --> retry --> EXECUTING
```

One hook (useCommand), one dialog (CommandDialog). No command implements its own dialog or its own loading state. All audit entries are produced automatically on every state transition.

---

## How to add a new dashboard

1. Create a new page component in src/pages/dashboards/
2. Import widgets from src/components/widgets/
3. Import chart wrappers from src/components/charts/
4. Add the dashboard to the DASHBOARDS array in Sidebar
5. Add a route in the root App

That is the complete process. No new primitives, no new command infrastructure, no new design tokens.

---

## How to add a new command surface

1. Call useCommand with label, serviceCall, and onAudit callback
2. Wrap the trigger in CommandDialog
3. Add the corresponding method to MockService

The state machine, loading state, error handling, retry, rollback, and audit logging are all handled automatically.

---

## Service layer - future API mapping

Every MockService method is named and shaped to match its future REST endpoint.
Replacing mock with real requires changing only MockService.js.

```
MockService.approveRequest(id)    PUT  /api/v1/approvals/:id/approve
MockService.rejectRequest(id)     PUT  /api/v1/approvals/:id/reject
MockService.acknowledgeAlert(id)  PATCH /api/v1/alerts/:id/acknowledge
MockService.restartService(id)    POST  /api/v1/services/:id/restart
MockService.createIncident(data)  POST  /api/v1/incidents
MockService.generateReport(type)  POST  /api/v1/reports/generate
MockService.pauseOperation(id)    POST  /api/v1/operations/:id/pause
MockService.stopOperation(id)     POST  /api/v1/operations/:id/stop
MockService.escalateIncident(id)  POST  /api/v1/incidents/:id/escalate
MockService.rollbackCommand(id)   POST  /api/v1/audit/:id/rollback
MockService.silenceAlert(id)      POST  /api/v1/alerts/:id/silence
```

---

## State management approach

Four React contexts replace Zustand for this artifact delivery. The interface is identical to what a Zustand store would expose - the only difference is the implementation underneath. Migrating to Zustand requires:

1. Creating a store file per context (themeStore, auditStore, etc.)
2. Replacing useContext(ThemeCtx) calls with useThemeStore()
3. No changes to any component that consumes the store

TanStack Query would wrap the MockService calls:
- useQuery for read operations (fetch service health, fetch incidents)
- useMutation for write operations (approve, restart, escalate)
- Automatic refetch intervals would replace the current static mock data

---

## Chart library decisions

Recharts is used for all standard operational charts:
- Area charts (revenue trend, user growth, security events)
- Bar charts (deployment frequency, threats by category, team performance)
- Line charts (latency percentiles, conversion vs retention)
- Pie / donut charts (product mix, device split)

Recharts is chosen because its composable API matches React's component model exactly, and it handles the standard chart types with minimal configuration.

Apache ECharts would be added for:
- Heatmaps (security event density over time x day-of-week)
- Gauge charts (current utilization vs capacity threshold)
- Geographic maps (regional distribution, threat source countries)
- Large dataset visualization (100k+ event streams)

The two libraries are not competing - they cover different use cases.
