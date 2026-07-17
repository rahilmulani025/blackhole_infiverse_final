# Reusable Components - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani

---

## Component inventory

### Primitives (no state, pure display)

**StatusDot**
Purpose: Visual health indicator - colored dot with optional pulse animation.
Props: s (status string), pulse (boolean), size (number, default 7)
States: healthy (green), warning (amber), critical (red, pulsing when pulse=true), info (indigo), neutral (grey)
Used in: IncidentCard, ThreatCard, AlertCard, HealthCard, Topbar notifications

**StatusBadge**
Purpose: Inline text badge showing status with color and dot.
Props: status (string), label (override text)
Used in: IncidentCard, ThreatCard

**StatusIcon**
Purpose: Icon + optional text label for command result states.
Props: s (success | failure | rollback), withLabel (boolean)
Used in: CommandPanel history tab, AuditLogTable

**PriorityIcon**
Purpose: AlertOctagon icon colored by priority level.
Props: p (high | medium | low)
Used in: ApprovalCard, CommandPanel pending tab

**Avatar**
Purpose: Circular initials avatar.
Props: initials (string), color (css color), size (number)
Used in: Sidebar user section, future user list components

**ProgressBar**
Purpose: Labeled horizontal progress bar with percentage.
Props: val (0-100), t (theme tokens), color (optional override)
Used in: SprintCard, OpCard details

**MiniProgress**
Purpose: Compact unlabeled progress bar for inline use.
Props: val (0-100), t (theme tokens), color (optional override)
Used in: OpCard, CommandPanel running ops tab

**Sparkline**
Purpose: Minimal area chart for KPI trend visualization.
Props: data (number array), color (hex), height (number)
Used in: KpiCard

**Btn**
Purpose: Themed button with variant system.
Props: variant (primary | ghost | danger | success | warning), t, small (boolean), disabled
Variants: primary (blue fill), ghost (border only), danger (red tinted), success (green tinted), warning (amber tinted)
Used in: CommandDialog, all command surfaces

**Card**
Purpose: Surface container with border, radius, and shadow.
Props: t, p (padding), style, loading, empty, emptyIcon, emptyMsg, error
States: default, loading (skeleton animation), empty (icon + message), error (red border + message)
Used in: All widget components wrap Card

**SectionHeader**
Purpose: Consistent section title with optional subtitle and action slot.
Props: t, title, sub, action
Used in: All dashboard pages for section separation

**MonoTooltip**
Purpose: Custom Recharts tooltip in monospace font.
Props: active, payload, label, t (passed via Recharts content prop)
Used in: All chart wrappers

---

### Widgets (may have local state)

**KpiCard**
Purpose: KPI display with value, trend indicator (up/down + %), and sparkline.
Props: k (kpi object with id/label/value/change/up/icon/spark), t, loading
Dashboard use: Executive (8 cards), Finance (4 cards)

**MetricCard**
Purpose: Simple metric display without sparkline. For current-state numbers.
Props: t, label, value, icon, note, color, variant (large), loading
Dashboard use: Engineering (4 cards), SOC (4 cards), Analytics (4 cards)

**AlertCard**
Purpose: Alert row with Silence command integrated.
Props: a (alert object), t, addAudit, addNotif
Dashboard use: Alerts page

**IncidentCard**
Purpose: Incident display with Acknowledge and Escalate commands.
Props: inc (incident object), t, addAudit, addNotif
Dashboard use: Executive (col 2), Operations (section 2)

**ApprovalCard**
Purpose: Approval item with Approve and Reject commands.
Props: a (approval object), t, addAudit, addNotif, onDismiss
Dashboard use: Executive (col 1)

**HealthCard**
Purpose: Service health display with optional Restart command (appears only when not healthy).
Props: s (service object), t, addAudit, addNotif
Dashboard use: Executive (col 3), Operations (service grid)

**OpCard**
Purpose: Running operation with progress bar, Pause and Stop commands.
Props: op (operation object), t, addAudit
Dashboard use: Executive (col 2), Operations

**TimelineCard**
Purpose: Activity feed list from MOCK.activityFeed.
Props: t
Dashboard use: Executive (bottom), Operations, SOC

**ThreatCard**
Purpose: Security threat display with severity, source, country, status.
Props: threat (threat object), t
Dashboard use: SOC (threat console)

**SystemPulseWidget**
Purpose: Composite health sparkline in the topbar. Shows overall system health score.
Props: t
Dashboard use: Topbar (all dashboards)

**SituationBar**
Purpose: 6-metric situational awareness strip. Answers "is everything OK?" in 5 seconds.
Props: t
Dashboard use: Executive, Operations

---

### Chart Wrappers

**ChartCard**
Purpose: Card wrapper with title and subtitle for any chart.
Props: t, title, sub, children, span (grid column span)

**AreaChartCard**
Purpose: Gradient area chart for trends over time.
Props: t, title, sub, data, dataKey, color, target (optional second line)
When to use: Single metric over time where the filled area shows magnitude

**BarChartCard**
Purpose: Bar or stacked bar chart for category comparison.
Props: t, title, sub, data, bars (array of {key, name, color}), stacked
When to use: Comparing categories, showing composition (success vs failed deployments)

**LineChartCard**
Purpose: Multi-line chart for comparing series over time.
Props: t, title, sub, data, lines (array of {key, name, color})
When to use: Multiple metrics on the same time axis (P50/P95/P99 latency)

**DonutChartCard**
Purpose: Donut pie chart for part-of-whole visualization.
Props: t, title, sub, data (array of {name, value, color})
When to use: Share or distribution data (product revenue mix, device split)

---

### Layout Components

**Sidebar**
Props: activeDash, setActiveDash
Contains: Logo, Command Panel toggle, Dashboard navigation, Settings nav, User profile

**Topbar**
Props: activeDash
Contains: Dashboard title, System Pulse, Theme toggle, Notification center

**CommandPanel**
Props: none (reads from PanelCtx and AuditCtx)
Contains: Three tabs - History (audit log), Pending (approvals), Running (operations)

---

### Command System

**useCommand (hook)**
Purpose: State machine for any operational command.
Args: { label, serviceCall, canRollback, onAudit }
Returns: { state, confirm, cancel, execute, reset, rollback, phase }
Used by: Every command button in the system

**CommandDialog**
Purpose: Renders the correct UI for every phase of a command lifecycle.
Props: cmd (useCommand result), label, description, canRollback, children, trigger (render prop)
Phases handled: CONFIRM, EXECUTING, SUCCESS, FAILURE, ROLLING_BACK, ROLLED_BACK
Used by: All 11 command surfaces
