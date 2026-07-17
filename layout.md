# Layout - BHIV Dashboard Design System

---

## Core Principle

Dashboards are fixed-zone interfaces, not scrolling pages.
Every dashboard layout must fit its primary content in one viewport without scrolling.
Detail and investigation sections may scroll, but the primary decision surface must not.

---

## The Fixed Zone Model

Every BHIV dashboard is divided into named zones. Each zone has one purpose.

```
+------------------+---------------------------+
|                  |                           |
|  SITUATION ZONE  |     METRIC ZONE           |
|  220px sidebar   |     flex: 1               |
|  + main top-left |     top-right area        |
|                  |                           |
+------------------+--------+------------------+
|                           |                  |
|  OPERATIONAL ZONE         |  CONTEXT ZONE    |
|  center, flex             |  right column    |
|                           |  fixed width     |
|                           |                  |
+---------------------------+------------------+
|                                              |
|  DETAIL ZONE                                 |
|  full width, may scroll                      |
|                                              |
+----------------------------------------------+
```

---

## CSS Grid System

All dashboard layouts use CSS Grid as the primary layout mechanism.
Flexbox is used only for component-level layout (inside cards).

### Base grid setup
```css
.dashboard-layout {
  display: grid;
  grid-template-columns: 216px 1fr;
  grid-template-rows: 54px 1fr;
  min-height: 100vh;
}

.main-grid {
  display: grid;
  grid-template-columns: 1fr 320px;
  grid-template-rows: auto 1fr auto;
  gap: 16px;
  padding: 18px 22px;
}
```

### KPI row grid
```css
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}
```

### Service grid (3 columns)
```css
.service-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}
```

### Chart grid (variable)
```css
.chart-grid-2 {
  display: grid;
  grid-template-columns: 1.4fr 1fr;
  gap: 14px;
}

.chart-grid-equal {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}
```

---

## Sidebar Layout

```
Width: 216px (fixed, never collapses on desktop)
Background: surface.elevated
Border: 1px right border
Structure:
  - Logo zone (64px)
  - Quick action (40px)
  - Nav items (flex: 1, scrollable)
  - User profile (60px)
```

---

## Topbar Layout

```
Height: 54px (fixed)
Background: surface.elevated
Border: 1px bottom border
Structure (left to right):
  - Breadcrumb + timestamp (flex: 0)
  - System Pulse widget (flex: 0)
  - Flex spacer (flex: 1)
  - Search bar (240px)
  - Theme toggle (32px)
  - Notification (32px)
```

---

## Responsive Breakpoints

| Breakpoint | Width | Layout change |
|---|---|---|
| Desktop (default) | > 1280px | Full layout, all columns |
| Laptop | 1024-1280px | Sidebar collapses to icons only |
| Tablet | 768-1024px | Sidebar hidden, hamburger menu |
| Mobile | < 768px | Single column, simplified layout |

**Note:** Operational dashboards are primarily desktop tools. Mobile layouts are for status-check use cases only, not full operational capability.

---

## Dashboard Template Zones

Each dashboard type uses the zone model differently:

| Dashboard Type | Top Zone | Middle Zone | Right Zone | Bottom Zone |
|---|---|---|---|---|
| Executive | Situation bar | Approvals + Incidents | KPIs | Audit log |
| Operations | Service health | Incidents + Ops | Activity feed | Timeline |
| SOC | Threat level | Alert queue | Asset map | Event log |
| Finance | Revenue summary | Budget status | Trend charts | Transactions |
| Analytics | KPI summary | Chart grid | Filters | Data table |
| Government | Event status | Resource deployment | Map | Decision log |
