# BHIV Dashboard Capability Starter Kit

Internship Task - Data Science & AI Intern, Blackhole Infiverse
Test: 3 - Final Technical Evaluation (24-30 hours)
Owner: Rahil Mulani

---

## What this is

A reusable dashboard engineering framework. Not a single dashboard.

The goal: adding a tenth BHIV dashboard should take hours, not days, because all the infrastructure already exists.

This kit delivers:
- 6 implemented dashboard types
- 16 reusable components (primitives, widgets, charts)
- A command system covering 11 operational actions with full state machine
- A design system (8 specification files)
- Research documentation (9 reference systems analyzed, cognition study)
- Architecture and design decision documentation

---

## How the task was approached

The brief was pasted into Claude before any work started. The plan it produced:

1. Do research first. The 9-system analysis and cognition study inform every layout decision. Without this foundation, the code is just another generic dashboard.
2. Build the design system as explicit specifications, not just implicit in the code.
3. Build primitives before widgets before pages. Nothing at a higher level is built until the lower level is complete and consistent.
4. Make the command system the architectural center. Every action flows through one hook and one dialog. No exceptions.
5. Build 6 dashboards that visibly share components. Reusability is only demonstrated by showing the same component in multiple contexts.
6. Document every decision. The live demo requires justifying every choice.

---

## The 6 dashboards

| Dashboard | Primary question answered | Key components |
|---|---|---|
| Executive | Is the company healthy? What do I decide today? | SituationBar, ApprovalCard, IncidentCard, HealthCard |
| Operations | Are all services healthy? What is degraded? | HealthCard (x9), IncidentCard, OpCard, charts |
| Engineering | What is the build and deploy state? | MetricCards, deploy/latency charts, sprint data |
| SOC | Are we under attack? What is the threat level? | ThreatCard, MetricCard, security charts |
| Finance | Are we hitting revenue targets? | KpiCard (x4), revenue/growth charts, team performance |
| Analytics | How are users behaving? Is growth healthy? | MetricCard (x4), trend/conversion/source charts |

---

## File structure

```
bhiv-dashboard-kit/
|
+-- README.md                          this file
|
+-- research/
|   +-- dashboard-research.md          9 reference systems analyzed
|   +-- dashboard-cognition.md         F-pattern, Z-pattern, zoning, density
|
+-- design-system/
|   +-- colors.md                      semantic color system, 4 status colors, chart palette
|   +-- typography.md                  Sora + Inter + JetBrains Mono, type scale
|   +-- spacing.md                     4px base unit, radius, shadow tokens
|   +-- layout.md                      CSS Grid zones, fixed-zone model, breakpoints
|   +-- component-library.md           component hierarchy, contracts, naming
|   +-- iconography.md                 lucide-react, semantic icon mapping
|   +-- motion.md                      animation tokens, keyframes, rules
|   +-- charts.md                      chart selection guide, Recharts vs ECharts
|
+-- docs/
|   +-- architecture.md               layer diagram, command lifecycle, API mapping
|   +-- dashboard-capability.md        5-second test, information hierarchy applied
|   +-- design-decisions.md            why each major decision was made
|   +-- reusable-components.md         full component inventory with props
|   +-- future-roadmap.md              ECharts, Zustand, TanStack Query, more dashboards
|
+-- src/
    +-- bhiv-dashboard-kit.jsx         complete application, all 6 dashboards
```

---

## Running the kit

1. Copy bhiv-dashboard-kit.jsx into a React project (Vite or CRA).
2. Install dependencies:
   ```
   npm install recharts lucide-react
   ```
3. Import and render:
   ```jsx
   import BHIVDashboardKit from "./bhiv-dashboard-kit";
   export default function App() { return <BHIVDashboardKit />; }
   ```
4. Run dev server.

---

## What to look for in the live demo

**Component reuse:** Switch between Executive and Operations - IncidentCard and HealthCard appear in both. Switch to Finance - KpiCard appears. Every dashboard pulls from the same component library.

**Command system:** On the Executive dashboard, click Approve on any approval card. Watch the full lifecycle: confirm dialog, executing state with progress bar, success state with audit ID, Done button. Then try restarting the Payment Service (Operations page, service grid) - it intentionally fails to show the failure path and retry button.

**Information hierarchy:** On every dashboard, the first visible zone answers the primary question without scrolling. Executive: situation bar + approvals + incidents. SOC: metric cards (active threats count). Finance: KPI row (ARR, MRR, burn, runway).

**Design system consistency:** The same status colors, the same font sizes, the same card padding, the same border radius appear across all 6 dashboards because they all consume the same DS token object.

**Dark and light mode:** The sun/moon icon in the topbar switches themes. Every component uses token-based colors, so the switch is complete and consistent.

---

## Author

Rahil Mulani
Data Science & AI Intern, Blackhole Infiverse
BE Information Technology, Sinhgad Institutes, Pune
