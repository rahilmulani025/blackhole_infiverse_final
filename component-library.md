# Component Library - BHIV Dashboard Design System

---

## Component Hierarchy

```
Primitives (no state, pure display)
  - StatusDot
  - StatusBadge
  - StatusChip
  - PriorityIcon
  - Avatar
  - ProgressBar
  - MiniProgress
  - Sparkline

Widgets (self-contained, may have local state)
  - KpiCard
  - MetricCard
  - AlertCard
  - IncidentCard
  - ApprovalCard
  - ServiceCard
  - OpCard
  - TimelineCard
  - TelemetryCard
  - HealthCard
  - ExecutiveMetricCard
  - ReplayCard
  - MapCard
  - WorkflowCard
  - SystemPulse
  - SituationBar

Charts (data visualization wrappers)
  - AreaChartCard
  - BarChartCard
  - LineChartCard
  - DonutChartCard
  - SparklineChart
  - HeatmapChart (ECharts)
  - GaugeChart (ECharts)
  - RadarChart (ECharts)

Layouts (page structure)
  - DashboardShell (sidebar + topbar + main)
  - SidebarNav
  - Topbar
  - CommandPanel
  - CommandSearch
  - SectionHeader

Commands (stateful interactions)
  - CommandDialog
  - useCommand hook
```

---

## Every Component Contract

Each component in the library satisfies this contract:

### Props interface
- `variant`: visual variant (default, compact, ghost, danger, etc.)
- `loading`: boolean - shows skeleton loading state
- `empty`: boolean or renders EmptyState when no data
- `error`: string or Error - shows error state
- Standard HTML props passthrough via `...rest`

### States
1. Default: normal data display
2. Loading: skeleton animation
3. Empty: empty state with icon and message
4. Error: error state with message and optional retry

### Documentation
- Purpose: one sentence describing what this component answers
- Props table: name, type, default, description
- Variants: visual examples of each variant
- Usage example: minimal code example

---

## Naming Conventions

- Component files: PascalCase (KpiCard.jsx)
- Props: camelCase
- CSS class names: kebab-case (not used - we use inline styles / design tokens)
- Design token references: dot notation (DS.color.dark.surface)
- Event handlers: on + PascalCase (onClick, onDismiss, onAudit)

---

## Component Composition Pattern

Components compose top-down. Widgets use Primitives. Pages use Widgets and Layouts.
No circular dependencies. No Widget importing another Widget.

```
Page
  Layout (DashboardShell)
    Widget (KpiCard)
      Primitive (Sparkline)
      Primitive (StatusDot)
    Widget (IncidentCard)
      Primitive (StatusChip)
      Command (CommandDialog)
        Primitive (Btn)
```
