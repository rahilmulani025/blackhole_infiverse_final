# Charts - BHIV Dashboard Design System

---

## Chart Selection Guide

Choosing the wrong chart type is one of the most common dashboard mistakes.
Every chart must answer: what decision does this chart support?

| Data Type | Question | Chart Type | Library |
|---|---|---|---|
| Value over time (single series) | Is this trending up or down? | Area chart | Recharts |
| Value over time (comparison) | How do two metrics relate? | Line chart | Recharts |
| Part of whole (few items) | What is the biggest contributor? | Donut chart | Recharts |
| Distribution across categories | How do categories compare? | Bar chart | Recharts |
| Frequency / event density | When do events cluster? | Heatmap | ECharts |
| Current value vs max | How close to threshold? | Gauge | ECharts |
| Geographic distribution | Where is activity concentrated? | Map | ECharts |
| Correlation | Do two variables move together? | Scatter | ECharts |
| Small summary trend | Is this metric going up? | Sparkline | Recharts |
| Hierarchical data | How is a value broken down? | Treemap | ECharts |

---

## Why Two Libraries

### Recharts - used for standard operational charts
Recharts is a composable React charting library built on SVG. It is used for:
- Area charts (revenue trend, user growth)
- Bar charts (deployment frequency, team performance)
- Line charts (latency percentiles, retention)
- Pie / donut charts (product mix)
- Small sparklines in KPI cards

Recharts is chosen for these cases because:
- Composable API matches React component architecture
- Easy to style with design tokens
- Responsive containers built in
- Small bundle impact for common chart types

### Apache ECharts - used for advanced visualization
ECharts (via echarts-for-react) is used for:
- Heatmaps (activity density, error rate over time)
- Gauge charts (current utilization vs capacity)
- Radar charts (team capability comparison)
- Geographic maps (regional distribution)
- Candlestick / financial charts
- Large dataset visualization (ECharts handles 100k+ data points)

ECharts is chosen for these cases because:
- Superior performance with large datasets
- Native heatmap, gauge, and map support
- More sophisticated animation options
- Better WebGL rendering for high-density visualizations

---

## Chart Configuration Standards

### Grid and axes
- CartesianGrid: always use, strokeDasharray="3 3", vertical={false}
- XAxis: hide axis line, hide tick lines, small font (9-10px), muted color
- YAxis: hide axis line, hide tick lines, small font, muted color, width=28-44
- All axes use text.muted color

### Tooltips
- Always use a custom MonoTooltip component
- Monospace font for all values in tooltips
- Dark surface background with border
- Show label (x-axis value) at top, series values below

### Responsiveness
- Always wrap in ResponsiveContainer width="100%"
- Set explicit height in pixels, never percentage height

### Colors
- Single series: always use accent.primary (#2E7CF6)
- Multi-series: use chart palette in order (chart.1 through chart.6)
- Status threshold lines: use status colors (critical = red, warning = amber)
- Area fills: always gradient from chart color at 35-40% opacity to 0%

### Gradients
Every area fill uses a linearGradient:
- id: unique per chart instance
- x1="0" y1="0" x2="0" y2="1" (top to bottom)
- stop 1: chart color at 35-40% opacity
- stop 2: chart color at 0% opacity

---

## Sparkline Standard

Sparklines appear in KPI cards to show micro-trend.
- Height: 26-32px
- No axes, no grid, no tooltip
- Area chart with gradient fill
- Color matches trend direction (green if up and good, red if up and bad)
- No interactive elements

---

## Chart Accessibility

- Never rely on color alone to distinguish series - use different line styles (solid, dashed)
- Always provide a text alternative for the key insight a chart shows
- Tooltips must be keyboard-accessible (focus on chart element)
- Minimum contrast ratio for chart text: 4.5:1
