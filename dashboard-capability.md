# Dashboard Capability - BHIV Dashboard Engineering Framework

Owner: Rahil Mulani
Test: 3 - Final Technical Evaluation

---

## What dashboard capability means

Dashboard capability is not the ability to build one dashboard.
It is the ability to build the tenth dashboard in half the time it took to build the first one, and have it look and behave consistently.

This document describes what capability has been built and how it delivers that outcome.

---

## The five-second test

Every dashboard in this kit must answer its primary question within 5 seconds for a new user who has never seen it before.

| Dashboard | Primary question | Where the answer lives |
|---|---|---|
| Executive | Is the company healthy? What do I need to decide? | Situation Bar + Approvals + Incidents, top of screen |
| Operations | Are all services healthy? What is degraded? | Service grid + Incident console, primary zone |
| Engineering | What is the current build and deploy state? | Metric cards (release, coverage, latency, errors) |
| SOC | Are we under attack? What is the threat level? | Metric cards (active threats) + Threat console |
| Finance | Are we hitting revenue targets? | KPI row (ARR, MRR, burn, runway) |
| Analytics | How are users behaving? Is growth healthy? | KPI row + trend charts |

Each of these is answered in the first visible zone, without scrolling.

---

## Information hierarchy applied

Every dashboard in the kit uses the same three-level hierarchy:

Level 1 - Summary (top 25% of screen)
What is the current state? Can be scanned in under 5 seconds.
Implemented as: Situation Bar, KPI row, or Metric cards.

Level 2 - Operational (middle 50%)
What requires action? What is in progress? Requires 10-30 seconds.
Implemented as: Incident console, Approval queue, Service grid, Op cards.

Level 3 - Context (bottom 25% or secondary tabs)
What happened? What is the trend? Requires focused attention.
Implemented as: Timeline, Charts, Audit log.

---

## Dashboard zoning applied

Each dashboard uses a CSS Grid layout that enforces zones:

Executive: 3-column grid (approvals | incidents + ops | service health)
Operations: Service grid full-width, then 2-column (incidents | ops), then charts
Engineering: KPIs, then 2-column charts, then 3-column sprint data
SOC: KPIs, then threat console, then 2-column charts
Finance: KPIs, then 2-column charts (revenue + product mix), then more charts
Analytics: KPIs, then 2-column trend charts, then sources + device split

No dashboard is a vertical scroll of random cards. Every layout has intentional column structure.

---

## Component reuse across dashboards

The same components appear across multiple dashboard types:

| Component | Executive | Operations | Engineering | SOC | Finance | Analytics |
|---|---|---|---|---|---|---|
| KpiCard | - | - | - | - | yes | yes |
| MetricCard | - | - | yes | yes | - | yes |
| SituationBar | yes | yes | - | - | - | - |
| IncidentCard | yes | yes | - | - | - | - |
| ApprovalCard | yes | - | - | - | - | - |
| HealthCard | yes | yes | - | - | - | - |
| OpCard | yes | yes | - | - | - | - |
| ThreatCard | - | - | - | yes | - | - |
| TimelineCard | yes | yes | - | yes | - | - |
| AreaChartCard | - | - | - | yes | yes | yes |
| BarChartCard | - | yes | yes | yes | yes | yes |
| LineChartCard | - | yes | yes | - | - | yes |
| DonutChartCard | - | - | - | - | yes | yes |

Every new dashboard adds only its unique page layout. It does not rebuild anything in the table above.

---

## Color discipline applied

Status colors are used in exactly these contexts and no others:

Red (#EF4444): critical incidents, critical service health, critical metric values, threat indicators, failed command states
Amber (#F59E0B): warning incidents, warning service health, warning priority, degraded states
Green (#22C55E): healthy service status, resolved incidents, successful commands, positive metric trends
Blue (#2E7CF6): primary actions, active navigation, informational notifications, in-progress states, accent UI elements

No status color appears as a decorative element. No chart uses a status color as a data series color (only as threshold lines).

---

## How executives consume this differently from operators

Executive view (Executive Dashboard):
- Situation Bar is the only required reading. 6 numbers, 5 seconds.
- Approvals are surfaced immediately because they require executive authority
- No chart is visible in the primary viewport - charts are on the Business tab
- The executive can take action (approve, escalate, generate report) without navigating away

Operator view (Operations Dashboard):
- Service grid is the primary surface - 9 services with live status
- Incidents are shown with full detail: owner, age, assignee, status progression
- Running operations are visible with progress and controls
- Charts show trends for investigation context

The same underlying data (service health, incidents, audit log) is presented differently because the questions being asked are different.
