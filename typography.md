# Typography - BHIV Dashboard Design System

---

## Font Stack

| Role | Font | Fallback | Usage |
|---|---|---|---|
| Display | Sora | Inter, system-ui | Section headers, dashboard titles, logo |
| Body | Inter | system-ui, sans-serif | All UI text, labels, descriptions |
| Mono | JetBrains Mono | IBM Plex Mono, monospace | All numeric values, IDs, timestamps, code |

**Why monospace for numbers:** Monospace fonts render numbers in fixed-width columns. This means a number changing from 9 to 10 (one to two digits) does not cause layout shift. It also makes columns of numbers align vertically, which is essential for scanning tables and comparing metric values.

---

## Type Scale

| Token | Size | Line Height | Weight | Usage |
|---|---|---|---|---|
| text.xs | 9px | 1.4 | 400 | Metadata, timestamps in tight spaces |
| text.sm | 10.5px | 1.5 | 400-500 | Secondary labels, chart axis labels |
| text.base | 12px | 1.6 | 400-500 | Body text, table cells, descriptions |
| text.md | 13.5px | 1.5 | 500-600 | Primary labels, card titles |
| text.lg | 16px | 1.4 | 600-700 | Section headers |
| text.xl | 20px | 1.2 | 700 | KPI values, primary metric numbers |
| text.2xl | 24px | 1.1 | 700 | Large metric displays |
| text.hero | 32px | 1.0 | 700-800 | Dashboard-level headline metrics |

---

## Typography Rules

1. KPI values and metric numbers always use the mono font stack
2. Section headers use the display font stack
3. All UI labels and body text use the body font stack
4. Never use more than 3 font sizes in a single card component
5. Minimum readable size for dashboard text is 10px (9px for metadata only)
6. Letter spacing on monospace metric values: 0 (default)
7. Letter spacing on uppercase label text: 0.05em (improves scanability)
8. Never use bold on body text for emphasis - use color or size instead
9. Timestamps and IDs always use mono font at text.sm size

---

## Number Formatting Rules

| Type | Format | Example |
|---|---|---|
| Currency (INR, large) | Cr with 2 decimal places | 2.94Cr |
| Currency (INR, small) | L with 2 decimal places | 14.25L |
| Percentage | 1 decimal place + % | 99.94% |
| Large integers | Comma separated | 26,840 |
| Latency (ms) | Integer + ms | 248ms |
| Latency (s) | 2 decimal + s | 1.24s |
| Duration (minutes) | Integer + min | 14 min |
| Uptime | 2 decimal % | 99.94% |

These formats must be consistent across all dashboards. Inconsistent number formats require reading instead of scanning.
