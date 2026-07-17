# Dashboard Cognition Study - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani
Phase: 2 - How Executives Scan Dashboards
Purpose: Understand the cognitive principles that should drive every layout decision

---

## The core question

Before designing any dashboard, answer this: can a person who has never seen this screen before understand the state of the system within 3-5 seconds?

If the answer is no, the dashboard has failed before a single chart is drawn.

This document explains why that question is hard to answer well, and how to make it easier.

---

## How the human eye moves across a screen

### The F-pattern

Eye-tracking research (Nielsen Norman Group, 2006 and repeatedly confirmed since) shows that users reading a content-heavy page follow an F-shaped pattern:

```
+------------------------------------------+
| XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX  |  <- First horizontal sweep (full width)
| XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX  |  <- Second horizontal sweep (slightly shorter)
| XXXXX                                    |  <- Vertical scan down the left side
| XXXXX                                    |
| XXXXX                                    |
| XXXXX                                    |
```

The implication for dashboards: the top-left corner gets the most attention. Information placed in the bottom-right is seen last and least.

**When F-pattern applies:** Long pages of mixed content, email inboxes, search results, reading-heavy dashboards with many sections.

### The Z-pattern

For layouts with less text and more visual structure, the eye follows a Z-pattern:

```
+------------------------------------------+
| START XXXXXXXXXXXXXXXXXXXXXXXXXXXX END   |  <- First horizontal sweep
|                              /           |
|                            /             |  <- Diagonal movement
|                          /               |
| START XXXXXXXXXXXXXXXXXX END             |  <- Final horizontal sweep
+------------------------------------------+
```

The implication: place the most important information at the start of each horizontal sweep (top-left and bottom-left), with the diagonal movement carrying context between them.

**When Z-pattern applies:** Visual dashboards with distinct zones, landing pages, summary screens with limited text.

### What this means for dashboard zoning

For a dashboard designed for executive consumption (primary audience), the Z-pattern applies:
- Top-left: most critical status (is anything broken?)
- Top-right: most critical numbers (key metrics)
- Bottom-left: what requires action (pending decisions)
- Bottom-right: supporting context (trends, history)

For a dashboard designed for operator use (primary audience), the F-pattern applies more:
- Top: current alerts and status
- Left column: primary metrics and navigation
- Right area: detail and investigation

---

## Visual hierarchy

Visual hierarchy is the deliberate arrangement of elements so that the most important information is seen first. It is achieved through six tools:

### 1. Size
Larger elements are seen first. The most important number on a dashboard should be the largest number. This sounds obvious but most dashboards violate it by making all numbers the same size.

```
WRONG:                    RIGHT:

Revenue  $2.94Cr          REVENUE
Uptime   99.94%           $2.94Cr  +8.4%
Users    26,840
                          Uptime 99.94%    Users 26,840
```

### 2. Color
High contrast elements are seen before low contrast elements. Status colors (red, yellow, green) draw attention before neutral colors (grey, white). Use this deliberately: things that need attention should have high contrast; things that are normal should be low contrast (almost invisible).

```
Color attention order (fastest to slowest):
1. Red on dark background  (critical - seen immediately)
2. Yellow/amber            (warning - seen within 1 second)
3. Green                   (healthy - noticed but not urgent)
4. White/light grey        (normal data - read, not noticed)
5. Dark grey               (secondary data - scanned)
6. Medium grey             (muted data - only if looked for)
```

### 3. Position
Top-left is seen before top-right. Top is seen before bottom. Left is seen before right. Place information in order of importance following reading direction.

### 4. Contrast
Elements with higher contrast from their background are seen before low-contrast elements. A white number on a dark background is seen before a grey label on the same background. Use contrast to create reading order without using size.

### 5. Whitespace
Empty space around an element makes it more prominent, not less. A single number surrounded by space is more visible than five numbers packed together. This is frequently misunderstood as "wasted space" by people who have not studied information design.

### 6. Motion
Moving elements are seen before static elements. Use animation only for genuinely important state changes: a new critical alert, a status change from healthy to critical. Never animate for decoration.

---

## Dashboard zoning

Dashboard zoning is the practice of dividing the screen into regions with defined purposes. Good zoning means a user can learn once which region to look at for which type of information, and then rely on that knowledge every time they open any dashboard in the system.

### The BHIV zoning model (derived from research)

```
+------------------+---------------------------+
|                  |                           |
|  SITUATION ZONE  |     METRIC ZONE           |
|  (top-left)      |     (top-right)           |
|  Is anything     |     Key numbers           |
|  wrong right now?|     current state         |
|                  |                           |
+------------------+--------+------------------+
|                           |                  |
|  OPERATIONAL ZONE         |  CONTEXT ZONE    |
|  (middle)                 |  (right column)  |
|  What requires action?    |  Trends, history |
|  What is running?         |  Supporting data |
|                           |                  |
+---------------------------+------------------+
|                                              |
|  DETAIL ZONE (bottom)                        |
|  Audit log, activity feed, investigation     |
|                                              |
+----------------------------------------------+
```

Each zone has one question it must answer:
- Situation zone: is anything wrong?
- Metric zone: what are the key numbers?
- Operational zone: what requires my action?
- Context zone: what does the trend look like?
- Detail zone: what happened and when?

---

## Scanability

Scanability is the degree to which a dashboard can be understood by glancing rather than reading. High-scanability dashboards use:

### Status indicators over text labels
A colored dot communicates faster than the word "critical." A red bar communicates faster than "98% of threshold." Use visual indicators as the primary communication and text as the secondary confirmation.

### Consistent data formatting
Numbers should use consistent formatting throughout. If revenue is in Cr on one card, it should be in Cr on all cards. If timestamps use "6 min ago" format, all timestamps use that format. Inconsistency forces reading where scanning should be possible.

### Alignment and grid
Elements aligned to a grid scan faster than elements placed freely. The eye can move in straight lines across aligned elements. It must slow down for misaligned ones.

### Information grouping
Related information should be visually grouped. Grouping by proximity (close together) and by visual boundary (same card, same row, same zone) reduces the cognitive work of understanding relationships.

### Labels that explain, not label
"PAYMENT SERVICE - LATENCY" is a label. "Payment Service slow (P99 > 1200ms)" is an explanation. Explanations scan faster because they provide immediate context.

---

## Operational density

Operational density is the amount of actionable information per square pixel. It is not the same as information overload.

### High density - good
The Bloomberg Terminal is high density and highly effective for its users because every piece of information is actionable and understood immediately by trained users.

### High clutter - bad
A dashboard with many decorative charts, large padding, rounded cards, and gradient backgrounds may have low information density despite looking busy. The visual complexity is not serving comprehension.

### How to measure density
Ask: if I removed this element, would a decision be made worse? If yes, keep it. If no, remove it.

### The density-comprehension curve

```
Comprehension
     |
 100%|        *****
     |      **     ***
     |    **           **
     |  **               **
     |**                   **
  0% +-------------------------> Density
    none    optimal         too much
```

The optimal point varies by user type:
- Executive users: lower density, higher-level information
- Operator users: moderate density, operational detail
- Analyst users: higher density, raw data accessible

---

## Information overload

Information overload occurs when the number of elements on a screen exceeds the user's ability to process them in the available time. Research consistently shows that humans can hold 4-7 items in working memory simultaneously (Miller's Law).

### Symptoms of overload in dashboard design
- User cannot identify the most important item in under 3 seconds
- User skips sections because processing all of them is too slow
- User develops habits of looking at only one part of the dashboard (the rest becomes invisible)
- User asks "can you just tell me if something is wrong?" instead of reading the dashboard

### Solutions
1. Ruthless prioritization: only show what requires a decision or informs a decision
2. Progressive disclosure: summary by default, detail on demand
3. Alert-first design: make the exception visible immediately, make the normal state invisible
4. Group related items: reduce perceived count by grouping (3 groups of 4 items scans faster than 12 separate items)
5. Consistent layout: when users know where to look, they stop consciously processing layout

---

## Color discipline

Color in operational dashboards is not decoration. It is a communication protocol.

### The four-color operational palette
```
RED     #EF4444  - Critical. Requires immediate action. Never used for anything else.
AMBER   #F59E0B  - Warning. Requires attention. Trending toward critical.
GREEN   #22C55E  - Healthy. No action required. Confirming normal state.
BLUE    #2E7CF6  - Informational. Context or action in progress. Not a problem.
```

### What each color must never be used for
- Red must never be used for decorative elements, brand colors, or design accents
- Amber must never be used for highlighting selected states or hover effects
- Green must never be used as a general "positive" or success aesthetic
- Blue must never be used for alerts or warnings

### The accessibility requirement
8% of males have red-green color blindness. A system that relies solely on red and green to communicate status is inaccessible to 1 in 12 male users.

Solutions:
1. Always pair color with a second indicator (icon, shape, text label)
2. StatusDot: combine color with a shape (circle vs triangle vs square)
3. Status text: always include a text label alongside the color indicator
4. High contrast ratios: minimum 4.5:1 for normal text, 3:1 for large text (WCAG AA)

### Saturation and attention
High saturation colors draw attention. Low saturation colors recede. Use this deliberately:
- Status indicators: high saturation (draws attention appropriately)
- Background surfaces: very low saturation (recedes, reduces noise)
- Secondary labels: medium-low saturation (visible but not competing)
- Borders and dividers: very low saturation (structural, not communicative)

---

## Urgency management

Urgency management is how a dashboard communicates relative priority without creating constant anxiety.

### The urgency hierarchy
```
Priority 1 - Critical (RED):     Requires action in the next 5 minutes
Priority 2 - Warning (AMBER):    Requires action in the next hour
Priority 3 - Info (BLUE):        Requires awareness but not immediate action
Priority 4 - Normal (no color):  No action required
```

### Anti-patterns in urgency management

**Alert fatigue:** When too many things are red, operators stop treating red as urgent. Every monitoring system that has been running for more than a year develops alert fatigue if alerting rules are not maintained. Design the dashboard to fight alert fatigue by grouping related alerts and providing clear severity differentiation.

**Constant urgency:** A dashboard where everything has a color (status dot, colored card border, colored header) creates constant visual noise that trains users to ignore color. Reserve color for deviation from normal. Normal state should have no color.

**Missing hierarchy:** A dashboard where a P1 critical incident and a low-priority informational notice are displayed with the same visual weight teaches users that nothing is more important than anything else.

### Designing for urgency
1. Normal state is visually quiet (no color, no animation, no highlighting)
2. Warning state introduces color but no animation
3. Critical state introduces both color and subtle animation (pulse, blink)
4. Critical state also moves the item to the top of its list or zone
5. Dismissed / acknowledged state reverts to quiet visual treatment

---

## How executives consume information differently from operators

This is one of the most important distinctions in dashboard design and is frequently ignored.

### The executive user
- Time available: 30 seconds to 2 minutes
- Question: "is everything OK? What do I need to decide?"
- Needs: summary, exception, required action
- Does not need: raw metrics, time-series charts, log tables
- Pattern: Z-pattern scan, top-level zones only

### The operator user
- Time available: continuous attention, hours per day
- Question: "what exactly is wrong and how do I fix it?"
- Needs: specific metrics, trend data, correlation, investigation tools
- Does not need: executive summary (they already know it)
- Pattern: F-pattern scan, deep into operational zones

### The analyst user
- Time available: extended sessions, focused investigation
- Question: "what caused this? What is the pattern?"
- Needs: raw data, filtering, time range control, export
- Does not need: real-time updates or action buttons
- Pattern: Direct navigation to specific data points

### Designing for multiple audiences
The correct solution is not to build three separate dashboards. The correct solution is to zone one dashboard so each audience can extract what they need from their respective zones.

```
+---------------------------+
|  EXECUTIVE ZONE           |  <- Executive reads this and leaves
|  (top 25% of screen)      |
+---------------------------+
|  OPERATIONAL ZONE         |  <- Operator lives here
|  (middle 50% of screen)   |
+---------------------------+
|  DETAIL / ANALYST ZONE    |  <- Analyst navigates here
|  (bottom 25% of screen)   |
+---------------------------+
```

The executive never needs to scroll. The operator scrolls once. The analyst uses filters and navigation.

---

## Applied principles for BHIV

Derived from the research and cognition study above, the following principles are mandatory for all BHIV dashboards:

1. Every dashboard must answer its primary question in the top 25% of the screen without scrolling
2. Status colors (red, amber, green) are used only for operational status, never for aesthetics
3. Every dashboard must have a defined primary audience, and the layout must optimize for that audience
4. Normal state is visually quiet. Deviation from normal gets color and prominence.
5. No chart exists on a dashboard unless it answers a specific decision-support question
6. Every data point must connect to an action or inform an action. Pure information without decision relevance is removed.
7. The layout uses fixed zones, not scrolling cards
8. Alert / exception items are always separated from normal operational items
9. Text labels explain context, not just identify data ("Payment Service slow" not "Payment Service")
10. Every dashboard is tested against the 3-second question: can a new user understand system state in 3 seconds?
