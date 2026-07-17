# Future Roadmap - BHIV Dashboard Capability Starter Kit

Owner: Rahil Mulani

---

## What exists now (Test 3 delivery)

6 dashboard types implemented (Executive, Operations, Engineering, SOC, Finance, Analytics)
16 reusable components (primitives + widgets + chart wrappers)
Command system with 11 command types, full state machine, audit trail
Design system documentation (8 files covering colors, typography, spacing, layout, motion, charts, components, iconography)
Research documentation (9-system analysis, cognition study)
Architecture and design decision documentation

---

## Phase 1 additions (next sprint, 1-2 weeks)

**Government Command Center dashboard**
The layout is specified in design-system/layout.md. Infrastructure is ready. Needs: page layout, government-specific mock data (event status, resource deployment, decision log), and a map component for geographic situational awareness.

**Apache ECharts integration**
Three chart types that Recharts cannot handle well:
- Heatmap: security event density (hour x day of week), activity patterns
- Gauge: current utilization vs threshold (payment service capacity, CPU/memory)
- Geographic choropleth: regional revenue distribution, threat source countries

Each ECharts component follows the same ChartCard wrapper pattern as the Recharts components.

**Zustand migration**
Replace the four React Contexts with Zustand stores:
- themeStore: { theme, t, setTheme }
- auditStore: { auditLog, addAudit }
- panelStore: { panelOpen, setPanelOpen }
- notifStore: { notifs, addNotif, markRead }

Interface to consumers is unchanged. Internal implementation gains DevTools support, selective subscription (components only re-render when their slice changes), and persistence middleware.

---

## Phase 2 additions (2-4 weeks)

**TanStack Query integration**
Replace static mock data with TanStack Query hooks:

```javascript
// Current
const services = MOCK.services;

// With TanStack Query
const { data: services, isLoading } = useQuery({
  queryKey: ['services'],
  queryFn: () => ServiceAPI.getServices(),
  refetchInterval: 30000, // refresh every 30 seconds
});
```

This unlocks:
- Background refetch with stale-while-revalidate
- Optimistic updates on mutations (command execution)
- Loading and error states from real data rather than mocked
- Cache invalidation after commands (e.g. restart service -> refetch service list)

**Real-time updates via WebSocket**
ServiceAPI connects to a WebSocket for live service health updates. The HealthCard component already handles the healthy/warning/critical state - it just needs live data.

Implementation:
```javascript
useEffect(() => {
  const ws = new WebSocket(WS_ENDPOINT);
  ws.onmessage = (event) => {
    const update = JSON.parse(event.data);
    queryClient.setQueryData(['services'], (prev) => 
      prev.map(s => s.id === update.id ? { ...s, ...update } : s)
    );
  };
  return () => ws.close();
}, []);
```

**Framer Motion animations**
Currently animation is done with CSS keyframes (fadeIn, blink, pulseRing). Framer Motion would add:
- Layout animations when cards are added or removed (incident resolved, approval dismissed)
- Page transition animations between dashboard types
- Drag-to-dismiss on notification items
- Stagger animations for card grids on initial load

---

## Phase 3 additions (1-2 months)

**TypeScript migration**
The codebase is written in JavaScript with JSDoc type hints. Full TypeScript migration adds:
- Component prop validation at compile time
- Service layer type safety (API response shapes)
- Design token type checking (prevent using invalid token keys)
- Auto-complete in IDEs for all component props

Priority migration order: types/ directory first, then services/, then hooks/, then components/.

**Accessibility audit and fixes**
Current state: focus-visible styles, aria-labels on icon buttons.
Required for WCAG AA:
- Keyboard navigation for all interactive elements (tab order, enter/space activation)
- ARIA live regions for real-time updates (screen readers announce new incidents)
- Role attributes on custom components (role="alert" on critical notifications)
- Color contrast audit for all text/background combinations
- Skip navigation link for keyboard users

**Component Storybook**
Each component documented with:
- Default story (normal state)
- Loading story
- Empty story
- Error story
- All variants
- Code example

Storybook serves as the living component library that designers and engineers reference.

**Dashboard template builder**
A configuration-driven approach where a dashboard layout is defined as JSON:

```json
{
  "id": "supply-chain",
  "title": "Supply Chain Operations",
  "zones": {
    "situation": { "component": "SituationBar", "metrics": [...] },
    "primary": { "layout": "3-col", "components": [...] },
    "charts": { "layout": "2-col", "components": [...] }
  }
}
```

This would allow non-engineers to create new dashboard layouts without writing React code.

---

## Dashboards not yet built (infrastructure ready)

| Dashboard | Key components needed | Estimated effort |
|---|---|---|
| Government Command Center | Map component, decision log, resource deployment | 2-3 days |
| HR Operations | Team metrics, headcount tracking, attrition | 1-2 days |
| Supply Chain | Logistics tracking, inventory, delivery status | 2-3 days |
| Customer Success | CSAT tracking, ticket queue, health scores | 1-2 days |
| Infrastructure Cost | Cloud spend, budget vs actual, resource efficiency | 1-2 days |
| Board-level Executive | Highest-level KPIs, quarterly trends, investor metrics | 1 day |

Each estimate assumes the component library and chart wrappers are already available (they are). Effort is only the page layout and data layer.
