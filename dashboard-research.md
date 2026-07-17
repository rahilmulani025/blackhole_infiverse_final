# Dashboard Research - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani
Phase: 1 - Reference System Analysis
Purpose: Study what makes great operational dashboards and extract reusable patterns

---

## How to read this document

Each system is analyzed across the same six dimensions so patterns can be compared directly:
- Information hierarchy: what sits where and why
- Layout strategy: how the screen is divided
- Cognition speed: how fast a trained user orients
- Strengths: what this system does better than most
- Weaknesses: what it gets wrong or what breaks under pressure
- Reusable ideas: what BHIV can borrow

---

## 1. Bloomberg Terminal

### What it is
The Bloomberg Terminal is used by financial professionals to monitor markets, execute trades, and access financial data. It is one of the most studied dense-information interfaces in the world. It runs on two monitors simultaneously and has been largely unchanged since the 1980s.

### Layout strategy
The screen is divided into four quadrants by default. Each quadrant is independently configurable. The layout never changes its grid structure - only the content inside each quadrant changes. There are no cards, no rounded corners, no shadows. Everything is text on a black background in a fixed-width monospace font. Color is used only for function: green for price increases, red for decreases, yellow for key labels, white for primary data, grey for secondary data. No color is ever decorative.

```
+------------------+------------------+
|                  |                  |
|   QUADRANT 1     |   QUADRANT 2     |
|   (Primary)      |   (Supporting)   |
|                  |                  |
+------------------+------------------+
|                  |                  |
|   QUADRANT 3     |   QUADRANT 4     |
|   (Context)      |   (Watchlist)    |
|                  |                  |
+------------------+------------------+
     Command bar always visible at top
```

### Information hierarchy
The most important number (the price) is always the largest element on screen. Secondary data (volume, change percentage, timestamp) is smaller. Tertiary data (historical context, related securities) is smallest. This hierarchy never breaks. You always know what the most important number is.

### Cognition speed
Trained users orient in under 2 seconds. Untrained users cannot use it at all without hours of training. This is acceptable because the user base is narrow and fixed. Bloomberg optimizes for expert speed, not first-time comprehension.

### Strengths
- Maximum information density per square pixel of any commercial interface
- Color is purely semantic - no ambiguity about what a color means
- Fixed grid means muscle memory builds quickly
- Command-line input (the amber command bar) makes navigation faster than any mouse interaction
- No decorative elements means zero cognitive noise from aesthetics

### Weaknesses
- Zero onboarding for new users
- Typography is functional but ugly by modern standards
- No responsive design - it only works on specific hardware
- Accessibility is essentially nonexistent
- The interface is intimidating to non-finance executives

### What BHIV can borrow
- Strict semantic color: each color means exactly one thing across the entire system
- Quadrant-based layout thinking: divide the screen into fixed zones, not a scrolling page
- Prioritizing the most important number as the largest element
- The concept of a persistent command input that works faster than navigation menus

---

## 2. Grafana

### What it is
Grafana is an open-source analytics and monitoring platform. It is primarily used by engineering and DevOps teams to visualize time-series data from infrastructure, applications, and services. It is the most widely deployed operational dashboard in the software industry.

### Layout strategy
Grafana uses a grid of panels. Each panel is a chart, stat, table, or text block. Panels snap to a 24-column grid. The most important panels are placed top-left because that is where the eye lands first. Panels can be different sizes. A common pattern is a row of small stat panels at the top (the most critical numbers at a glance) followed by larger time-series charts below for context.

```
+--------+--------+--------+--------+
| STAT   | STAT   | STAT   | STAT   |  <- Critical numbers, top row
+--------+--------+--------+--------+
|                          |        |
|   TIME SERIES (wide)     | GAUGE  |  <- Trend context
|                          |        |
+--------+--------+---------+-------+
|        |        |                 |
| TABLE  | BAR    |   HEATMAP       |  <- Detail / investigation
|        |        |                 |
+------- +--------+-----------------+
```

### Information hierarchy
Top row: current state (stats). Middle row: trend over time (charts). Bottom row: detail for investigation (tables, heatmaps). This is a consistent pattern across nearly every well-designed Grafana dashboard.

### Cognition speed
A well-structured Grafana dashboard lets an operator orient in 3-5 seconds. A poorly structured one (which is most of them in the wild) requires 30+ seconds because panels are placed without hierarchy consideration.

### Strengths
- Panel-based composition is genuinely reusable
- Time range selector at top allows fast context switching
- Variables system allows one dashboard to serve multiple contexts (different services, regions, environments)
- Annotation system overlays events (deployments, incidents) directly on time-series charts - this is extremely valuable for correlation
- Threshold-based coloring on stats panels makes alerting visual without requiring separate alert lists

### Weaknesses
- Most real-world Grafana dashboards are terrible because there is no enforced hierarchy
- Infinite scrolling is the default outcome when there is no layout discipline
- Charts are chart-first, not insight-first - they show data without explaining what it means
- No native executive summary layer - it is built for operators who already know what they are looking at
- The dashboard editor is powerful but has a steep learning curve

### What BHIV can borrow
- Stat panels at the top: the most critical current numbers, always visible without scrolling
- Threshold coloring on stat values: no need to read text labels when the number turns red
- Annotation overlays: deploy marks and incident marks on time-series charts
- Variable-based filtering: one component that works across multiple contexts
- The 24-column grid as a layout foundation

---

## 3. Datadog

### What it is
Datadog is a commercial observability platform covering infrastructure monitoring, APM, log management, and security. It is the commercial evolution of what Grafana does for open-source, with better UX and a much larger feature surface.

### Layout strategy
Datadog dashboards use a widget-based grid similar to Grafana but with significantly better default layouts. The key difference is that Datadog provides curated out-of-the-box dashboards for common integrations that demonstrate good hierarchy. Time series charts have better defaults (filled areas, clearer legends). The top bar always shows the time range selector and template variables. The most important panels are consistently placed in the top-left zone.

### Information hierarchy
Datadog separates its interface into three levels:
1. Overview: top-level health indicators (service map, SLO status)
2. Investigation: time-series panels for drilling into problems
3. Context: logs, traces, and related data for root cause analysis

This three-level hierarchy matches how an operator actually works during an incident.

### Strengths
- Service map is one of the best tools for understanding system topology at a glance
- Notebook feature allows incident documentation inline with chart evidence
- Monitors and alerts are deeply integrated - clicking a stat takes you to the alerting rule
- Watchdog (AI) proactively surfaces anomalies without requiring the operator to know what to look for
- The correlation between metrics, logs, and traces in one interface removes the context switching that causes incident resolution delays

### Weaknesses
- Expensive. This shapes how many organizations use it (fewer dashboards, less complete coverage)
- Complex feature surface means most users only use 20% of its capabilities
- Executive-facing views are not well designed - it is an operator tool that executives sometimes have to look at
- Dashboard sharing requires account access - no public read-only links without configuration

### What BHIV can borrow
- The three-level hierarchy: overview, investigation, context
- Service map concept for showing system relationships visually
- Tight coupling between alert thresholds and the numbers that display them
- The idea of AI-surfaced anomalies (Watchdog equivalent) even as a static mock
- SLO tracking panels: uptime percentage with burn-rate visualization

---

## 4. Splunk

### What it is
Splunk is a data platform primarily used for security information and event management (SIEM), IT operations, and log analytics. It is heavily used in enterprise security operations centers (SOC) and government environments.

### Layout strategy
Splunk dashboards are built in XML or a visual editor and use a row-and-column layout. The most mature Splunk dashboards (in enterprise SOC environments) follow a strict top-to-bottom information flow: executive summary at top, operational detail in the middle, raw event tables at the bottom. This maps to the different users who read the same dashboard at different levels.

```
+------------------------------------------+
|  EXECUTIVE SUMMARY ROW                   |  <- CxO reads this row only
|  (Single numbers, status indicators)     |
+------------------+-----------------------+
|  TREND CHARTS    |  GEO MAP              |  <- Operator reads middle section
|  (Time series)   |  (Attack sources)     |
+------------------+-----------------------+
|  EVENT TABLE                             |  <- Analyst reads the bottom
|  (Raw logs, filterable)                  |
+------------------------------------------+
```

### Information hierarchy
Splunk excels at multi-audience dashboards: one screen serves an executive (who reads only the top row), an operator (who reads the top and middle), and an analyst (who reads everything). This is a pattern BHIV should adopt explicitly.

### Strengths
- Multi-audience dashboard design is built into how experienced Splunk users think
- Real-time updating without page refresh is native
- Drill-down from summary to detail is smooth
- Alert correlation is strong - multiple alerts grouped into a single incident view
- The security-focused color language (threat levels as traffic light colors) is immediately understood

### Weaknesses
- The visual editor produces mediocre results without manual XML editing
- Default styling is outdated - dashboards look like 2012 web design
- Performance degrades significantly with large data volumes
- The learning curve for custom visualizations is steep

### What BHIV can borrow
- Multi-audience zones: design each dashboard row for a specific audience level
- The executive summary row concept: top of every dashboard answers the CxO question in one row
- Drill-down patterns: clicking a summary number navigates to the detail that explains it
- Real-time refresh without full page reload (polling pattern)

---

## 5. Microsoft Azure Monitor

### What it is
Azure Monitor is Microsoft's cloud monitoring platform. It covers infrastructure, application performance, and security across Azure resources. It is the primary monitoring tool for organizations running on Microsoft cloud.

### Layout strategy
Azure Monitor workbooks use a markdown-driven layout with embedded charts. This is unique among monitoring tools. The result is that dashboards feel more like reports than operational tools, with explanatory text alongside charts. For operational use this is actually a weakness, but for executive reporting it is a strength.

The Azure portal dashboard (separate from workbooks) uses a tile-based layout with a fixed grid. Tiles can be resized and repositioned. The default tile sizes create a lot of wasted space.

### Information hierarchy
Azure Monitor follows a resource-centric hierarchy: you navigate to a resource (a virtual machine, a database, a web app) and then see its metrics. This is the opposite of a dashboard-centric approach. It works well for investigation but poorly for top-level situational awareness.

### Strengths
- The resource health blade gives a clear topology view
- Application Map (equivalent to Datadog's service map) shows request flow between services
- Integration with Azure DevOps creates a deployment annotation capability
- The workbook sharing and export model is strong for reporting use cases
- Cost monitoring integration means operational and financial data coexist

### Weaknesses
- Resource-centric navigation means you need to know what to look for before you start
- No equivalent to Grafana's variable-based dashboard for multi-environment views
- The tile dashboard is not well suited to high-density operational use
- Design language is clean but very Microsoft - every screen looks like Office 365

### What BHIV can borrow
- Cost alongside operational metrics: financial awareness in operational views
- Workbook concept: narrative context around data (useful for executive reports)
- Resource topology view as a component type (the health map component)

---

## 6. AWS CloudWatch

### What it is
AWS CloudWatch is Amazon's monitoring and observability service for AWS resources and applications. Nearly every AWS deployment uses it for metrics, logs, and alarms.

### Layout strategy
CloudWatch dashboards use a widget-based grid similar to Grafana. The key difference is that everything is tied to AWS resource namespaces, so the layout is naturally organized by service type. A typical CloudWatch dashboard has a section per service: EC2 at top, RDS below, Lambda below that, and so on.

### Information hierarchy
CloudWatch prioritizes alarm state above everything else. The Alarm widget (a colored status indicator - red for alarm, yellow for insufficient data, green for OK) is the primary element. This is correct: the alarm state is the most important piece of information for an operator.

### Strengths
- Alarm state visualization is clear and immediate
- Composite alarms (one alarm that summarizes multiple underlying alarms) reduce noise significantly
- The metrics explorer allows ad-hoc investigation without building a dashboard first
- Cross-account and cross-region dashboards are supported natively
- Contributor Insights shows which individual resources are contributing most to a metric

### Weaknesses
- The default visual design is functional but dated
- No correlation between metrics from different services without manual configuration
- Log Insights query language (CloudWatch Logs Insights) has a steep learning curve
- No built-in anomaly detection as compelling as Datadog Watchdog
- Sharing dashboards requires IAM configuration - not easy for non-technical stakeholders

### What BHIV can borrow
- Alarm-first thinking: the first question is always "is anything alarming right now?"
- Composite alarm concept: one parent status that summarizes N child statuses
- The alarm state color pattern (3-state: OK / insufficient / alarm) maps well to healthy / warning / critical

---

## 7. NASA Mission Control

### What it is
NASA Mission Control (Johnson Space Center, Houston) is the operational command center for crewed spaceflight. It is the most studied example of a physical operational command center. The layout, information design, and communication protocols have been refined over 60 years of human spaceflight.

### Layout strategy
The room is physically divided into functional areas called consoles. Each console is responsible for a specific system (PROP for propulsion, GNC for guidance, FLIGHT for flight director, etc.). The large screens at the front of the room (the "big board") show information relevant to everyone. Individual console screens show system-specific detail.

This maps directly to dashboard design as follows:
- Big board = top-level summary visible to all stakeholders
- Console screens = role-specific detail views
- The flight director role = the executive who needs only the big board

```
PHYSICAL LAYOUT (mapped to dashboard zones):

+------------------------------------------+
|  BIG BOARD (All-up status, trajectory)   |  <- Executive / overview zone
+----+-------+-------+-------+-------+-----+
| GNC| PROP  | EECOM | FIDO  | CAPCOM| MMACS|  <- Operator zones (role-specific)
|    |       |       |       |       |      |
+----+-------+-------+-------+-------+------+
         FLIGHT DIRECTOR (center rear)
```

### Information hierarchy
NASA Mission Control uses a strict information protocol:
1. Is the crew safe? (always the top priority)
2. Is the vehicle performing nominally?
3. What is the current mission phase?
4. What decisions are required in the next 15 minutes?

This maps perfectly to executive dashboard design:
1. Is the system healthy?
2. Are operations performing nominally?
3. What is the current operational phase?
4. What decisions are required now?

### Strengths
- Physical zoning maps directly to information zoning in dashboards
- Every number on a console has a defined normal range and a defined action if it leaves that range
- No data is shown without a corresponding action plan - information always connects to a decision
- Communication protocols prevent information overload (only relevant information is surfaced at each role)
- The flight director can understand system state in under 5 seconds from the big board alone

### Weaknesses
- The physical setup does not translate directly to software without significant design work
- The protocol-heavy communication style is not appropriate for commercial dashboard contexts
- The level of specialization (one person per system) is economically impossible outside of government/aerospace

### What BHIV can borrow
- The big board concept: one summary view designed for the most senior person in the room
- Role-based information zoning: the same underlying data presented differently depending on who is looking
- Every metric has a defined normal range and a defined action - not just a number
- The concept of "what decisions are required in the next N minutes" as a dashboard section
- Separation of strategic awareness (flight director) from operational detail (console operators)

---

## 8. Airport Operations Centers

### What it is
Airport Operations Centers (AOC) are the nerve centers of major airports. They monitor gate status, aircraft movement, baggage systems, security, ground transport, weather, and air traffic control coordination simultaneously. A major airport AOC may track 500+ concurrent data points.

### Layout strategy
AOC screens are typically large-format (multiple 4K or 8K displays) and use a combination of:
- Live map view (aircraft positions, gate occupancy)
- Status board (flights, delays, ground operations)
- Alert queue (exceptions that require human action)
- Communication log (coordination with ATC, airlines, ground crews)

The map is always visible because spatial context is essential to airport operations. Status boards use color-coded rows (green for on-time, yellow for delayed, red for cancelled). The alert queue is the highest-priority surface because it represents exceptions from normal operation.

### Information hierarchy
1. Spatial state: where are things right now (the map)
2. Temporal state: what is scheduled vs actual (the status board)
3. Exceptions: what is deviating from plan (the alert queue)
4. Communication: what coordination is in progress

### Strengths
- Spatial + temporal + exception in one view covers 90% of operational decisions
- Color-coded status rows allow 100+ items to be scanned in seconds
- The alert queue separates exceptions from normal operations, preventing noise
- Large-format display design forces information density discipline
- Real-time updates (gate changes, delays) require the interface to handle state changes gracefully

### Weaknesses
- Designed for large physical displays - does not scale down to laptop screens well
- The combination of map + status board + alerts requires significant screen real estate
- Custom hardware and software integration makes the system expensive to maintain

### What BHIV can borrow
- The alert queue as a first-class component: separate exceptions from the status board
- Color-coded status rows: scan 100 items in 5 seconds using color alone
- Spatial + temporal + exception as three required zones in any operational dashboard
- State change animation: when a row changes status, animate it to draw attention
- The concept of "normal state is invisible" - only deviations from normal are highlighted

---

## 9. Government Command Centers

### What it is
Government command centers (emergency management, defense, public safety) are operational facilities that coordinate responses to large-scale events. Examples include FEMA's National Response Coordination Center, UK Cabinet Office Briefing Rooms (COBR), and state emergency operations centers.

### Layout strategy
Government command centers prioritize situational awareness above speed of action. The information hierarchy is:
1. Geographic scope of the event (map)
2. Resource deployment status (who is where, doing what)
3. Communication status (who is talking to whom)
4. Decision log (what has been decided, by whom, when)

The decision log is unique to government command centers and is not commonly seen in commercial dashboard design. It is extremely valuable for accountability and audit, which maps directly to BHIV's audit log requirement.

### Information hierarchy
Government command center design follows the principle of minimum viable information: show only what is needed to make the next decision. Every piece of information on screen must be actionable or contextual to an action. Decorative information is explicitly prohibited in well-run facilities.

### Strengths
- Decision log concept: every command issued is recorded with actor, timestamp, and outcome
- Geographic context is always visible - the map is never hidden
- Information is organized by decision timeline: immediate (next 30 minutes), short-term (next 4 hours), medium-term (next 24 hours)
- Accessibility is taken seriously because operators may be fatigued, stressed, or working in low-light environments
- Redundant display of critical information: important numbers appear in multiple zones so a single display failure does not cause information loss

### Weaknesses
- Designed for crisis situations, which creates high-anxiety visual design that is inappropriate for routine operation
- Update cycles are too slow for real-time data (designed for human-paced decision making, not millisecond data)
- Classification and access control complexity creates significant UX friction

### What BHIV can borrow
- Decision timeline: immediate / short-term / medium-term as a way of organizing action items
- Decision log as a core component, not an afterthought
- Minimum viable information principle: if it does not contribute to a decision, remove it
- Redundant display of critical metrics in multiple zones
- Accessibility requirements for high-stress environments (high contrast, large touch targets, keyboard navigation)

---

## Cross-System Pattern Summary

After studying all nine systems, the following patterns appear consistently in the best implementations:

### Pattern 1: Fixed zones, not scrolling pages
Every well-designed operational interface divides the screen into fixed zones with defined purposes. None of them are scrolling pages. The Bloomberg quadrant, the Grafana stat-then-chart-then-table hierarchy, the NASA big-board-then-console hierarchy, and the government map-then-status-then-decision hierarchy all use fixed zoning.

**BHIV application:** Design each dashboard as a fixed grid of zones, not a scrolling page of cards.

### Pattern 2: Three levels of information
All nine systems implicitly or explicitly use three information levels:
1. Summary (can be understood in under 3 seconds)
2. Operational detail (requires 10-30 seconds of attention)
3. Investigation / context (requires focused attention)

**BHIV application:** Every dashboard must have an explicit summary zone, operational zone, and detail zone.

### Pattern 3: Semantic color only
Every mature system uses color only for semantic purpose. Green means healthy. Yellow means warning. Red means critical. No color is ever used for aesthetic purposes in a primary operational interface.

**BHIV application:** The design system must define exactly what each color means and prohibit decorative color use.

### Pattern 4: Alert / exception queue
Every system separates exceptions from normal state. The alert queue, the alarm widget, the incident feed, the exception row - all of these are the same concept. The normal state becomes invisible; only deviations are surfaced.

**BHIV application:** Every dashboard must have a dedicated exception zone, not just exceptions mixed into the status feed.

### Pattern 5: Density, not decoration
The most effective interfaces are dense. Whitespace is used for separation, not for decoration. Rounded corners, shadows, gradients, and animations are kept to functional minimum.

**BHIV application:** Optimize for information density. Every pixel that shows a border radius instead of data is a design failure.
