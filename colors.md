# Color System - BHIV Dashboard Design System

---

## Philosophy

Color in BHIV dashboards is a communication protocol, not decoration.
Every color has exactly one meaning. No color is used for aesthetics.
A new user should be able to infer system state from color alone within 3 seconds.

---

## Status Colors (semantic - never decorative)

| Token | Hex | Usage |
|---|---|---|
| status.critical | #EF4444 | System failure, requires immediate action |
| status.warning | #F59E0B | Degraded state, requires attention within 1 hour |
| status.healthy | #22C55E | Operating normally, no action required |
| status.info | #6366F1 | In progress, informational, action underway |
| status.neutral | #64748B | Unknown, offline, or not applicable |

**Rules:**
- status.critical is NEVER used for decorative purposes
- status.warning is NEVER used for hover or selection states
- status.healthy is NEVER used as a general "positive" aesthetic
- These five colors are the complete set. No additional status colors are added.

---

## Accent Colors (interactive - limited use)

| Token | Hex | Usage |
|---|---|---|
| accent.primary | #2E7CF6 | Primary actions, active navigation, focus states |
| accent.secondary | #06B8D0 | Supporting actions, secondary highlights |
| accent.gradient | linear-gradient(135deg, #2E7CF6, #06B8D0) | Logo, primary CTAs only |

**Rules:**
- Accent colors are for interactive elements and brand identity only
- Never use accent colors on status indicators
- Never use accent colors on chart data lines (use chart palette instead)

---

## Surface Colors (background system)

### Dark theme
| Token | Hex | Usage |
|---|---|---|
| surface.bg | #090C12 | Main page background |
| surface.elevated | #0C1018 | Sidebar, topbar, elevated surfaces |
| surface.card | #101520 | Card backgrounds |
| surface.hover | #141A24 | Hover states on cards and rows |
| surface.active | #182030 | Active / selected states |

### Light theme
| Token | Hex | Usage |
|---|---|---|
| surface.bg | #F0F2F6 | Main page background |
| surface.elevated | #FAFBFD | Sidebar, topbar |
| surface.card | #FFFFFF | Card backgrounds |
| surface.hover | #F4F6FA | Hover states |
| surface.active | #EAF0FC | Active states |

---

## Border Colors

### Dark theme
| Token | Hex | Usage |
|---|---|---|
| border.subtle | #1C2230 | Default card borders |
| border.strong | #263040 | Dividers, table borders, focused states |

### Light theme
| Token | Hex | Usage |
|---|---|---|
| border.subtle | #E0E4EE | Default card borders |
| border.strong | #C8CEDC | Dividers, table borders |

---

## Text Colors

### Dark theme
| Token | Hex | Usage |
|---|---|---|
| text.primary | #DDE2EC | Primary text, headings, values |
| text.secondary | #8892A6 | Labels, subheadings, secondary info |
| text.muted | #546070 | Timestamps, metadata, tertiary info |

### Light theme
| Token | Hex | Usage |
|---|---|---|
| text.primary | #111520 | Primary text |
| text.secondary | #505C72 | Labels |
| text.muted | #8892A6 | Metadata |

---

## Chart Palette (data visualization only)

These colors are used only for chart data series. They are chosen for:
- Distinguishability by colorblind users
- Sufficient contrast on both dark and light backgrounds
- Not conflicting with status colors

| Token | Hex | Usage |
|---|---|---|
| chart.1 | #2E7CF6 | Primary data series |
| chart.2 | #06B8D0 | Secondary data series |
| chart.3 | #8B5CF6 | Tertiary data series |
| chart.4 | #F59E0B | Quaternary (not amber - slightly different) |
| chart.5 | #10B981 | Fifth series |
| chart.6 | #F97316 | Sixth series |

**Rule:** chart colors are never used outside charts. Status colors are never used inside charts as data series colors (only as threshold lines or fill zones).

---

## Accessibility Requirements

- All text on backgrounds must meet WCAG AA: minimum 4.5:1 contrast ratio for body text
- Status colors must always be paired with a secondary indicator (icon or shape)
- Never rely on color alone to communicate status
- Minimum touch target size: 44x44px for interactive elements
