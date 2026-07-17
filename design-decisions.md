# Design Decisions - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani

---

## Why CSS Grid instead of flexbox for layouts

Flexbox is one-dimensional. Dashboard layouts are two-dimensional. A 3-column executive dashboard where columns have independent scroll needs a grid, not nested flexboxes.

CSS Grid allows explicit placement of components into named zones. This makes the layout intent readable in code - you can see the zone structure without running the app.

Flexbox is still used inside components (card internals, button alignment) because those are one-dimensional arrangements.

---

## Why no scrolling on the primary dashboard zone

The brief specified minimal scrolling. More importantly, the cognition research is clear: if the most important information requires scrolling to reach, users will not reach it consistently.

The primary decision zone (situation bar, incidents, approvals) is always visible without scrolling on a 1280px+ viewport. Secondary information (timeline, charts, audit log) may scroll because it is investigation material, not decision material.

---

## Why charts are not on the Executive dashboard

The executive dashboard deliberately excludes charts. This is the key design decision that most people get wrong.

Charts show trends. Executives need decisions. A 14-day revenue trend chart does not tell an executive what to do right now. An open incident and a pending approval do.

Charts live on the Business tab for the analyst user who reads them for context and pattern recognition. The executive who needs to know if revenue is healthy gets a single KPI card with a trend indicator and a sparkline - not a full chart.

---

## Why monospace font for all numeric values

Monospace fonts render numbers in fixed-width columns. This prevents layout shift when a number changes from 9 to 10 (one digit to two). In a live dashboard where values update, proportional fonts cause adjacent text to jump. Monospace does not.

It also makes columns of numbers align vertically, which is essential for scanning tables and comparing metric cards.

---

## Why useReducer for command state instead of useState

Command execution has multiple states that transition in a defined sequence (idle, confirm, executing, success/failure, rollback). This is a state machine.

useState would require multiple boolean flags (isConfirming, isExecuting, isSuccess, isFailure) that can get into impossible combinations (isSuccess AND isFailure both true). useReducer with explicit state names prevents impossible states.

---

## Why a single CommandDialog component for all commands

The alternative is each command implementing its own dialog. With 11 command types, that means 11 dialog implementations that each need to handle loading states, error states, retry logic, and audit logging.

A single CommandDialog that accepts a useCommand result handles all of this once. Adding a new command requires zero changes to the dialog.

---

## Why React Context instead of Zustand for this delivery

Zustand would be the production choice. React Context is used here because:
1. This is delivered as a single self-contained file for artifact preview
2. Zustand requires an npm install that cannot be done inside the artifact sandbox
3. The interface exposed by the contexts (useTheme, useAudit, usePanel, useNotif) is identical to what Zustand hooks would expose

Migrating from Context to Zustand is a mechanical find-and-replace, not an architectural change.

---

## Why status colors are never used as chart data series colors

If red appears in a bar chart as a data series color, users will instinctively interpret it as a critical status indicator. This creates confusion when the red bar is just "the Sales team" in a team performance chart.

Chart series always use the chart color palette (blue, teal, purple, amber, green, orange). Status colors (red, amber, green) only appear in charts as threshold lines or fill zones that indicate alert boundaries.

---

## Why the Situation Bar has exactly 6 metrics

Miller's Law: humans can hold 4-7 items in working memory. 6 metrics fits within this range while covering the essential dimensions of system health:
- 2 red numbers (things wrong) for immediate attention
- 2 amber/blue numbers (things in progress) for situational awareness
- 2 green values (confirmation of health) for psychological grounding

More than 6 would exceed comfortable working memory. Fewer than 5 would miss important dimensions.

---

## Why the Payment Service restart intentionally fails

The failure path in the command lifecycle is as important as the success path. If only success is ever demonstrated, the error handling looks like decoration rather than a functional system.

The Payment Service restart throws an error ("Locked - requires Platform Lead approval") to demonstrate:
- The failure state in CommandDialog
- The error message rendering
- The retry button appearing after failure
- The audit entry recording a failure status

This is explicitly documented in the REVIEW_PACKET so reviewers know it is intentional.

---

## Why the sidebar shows all 6 dashboards always

The alternative is role-based visibility (executives only see the Executive dashboard). Role-based visibility is correct for production but wrong for a capability demonstration.

Showing all 6 dashboards allows the reviewer to switch between them and observe that the same components (KpiCard, IncidentCard, HealthCard) appear consistently across different contexts. This demonstrates reusability, which is 15% of the evaluation criteria.

---

## Trade-offs identified for future improvement

1. The single-file delivery format prevents tree-shaking. In production, splitting into proper modules would reduce bundle size significantly.

2. Mock data is static. In production, TanStack Query would handle data fetching, caching, background refetch, and optimistic updates. The MockService methods map directly to what useQuery/useMutation would call.

3. The ECharts integration (heatmaps, gauges, geographic maps) is planned but not implemented in this file. The charts.md design system document specifies exactly which chart types would use ECharts and why.

4. Accessibility is partially implemented (focus-visible styles, aria-labels on icon buttons). A full WCAG AA audit would require keyboard navigation for all interactive elements, ARIA live regions for real-time updates, and screen reader testing.

5. The Government Command Center dashboard template is specified in layout.md but not implemented as a React page. The infrastructure (components, charts, command system) is ready - only the page layout and mock data need to be added.
