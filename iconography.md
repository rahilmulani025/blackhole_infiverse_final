# Iconography - BHIV Dashboard Design System

---

## Icon Library

Primary library: lucide-react (v0.383.0)
All icons are SVG, strokeWidth={2} by default.

---

## Icon Size Scale

| Size | Usage |
|---|---|
| 10-11px | Icons inside tight buttons (small variant) |
| 12-13px | Icons in cards alongside text |
| 14-15px | Navigation icons, topbar icons |
| 16-18px | Section-level icons, widget headers |
| 20-22px | Dialog state icons (success, error, confirm) |
| 24-28px | Empty state icons, large status indicators |

---

## Semantic Icon Mapping

### Status and health
| Concept | Icon | Notes |
|---|---|---|
| Healthy / OK | CheckCircle2 | Always green |
| Warning | AlertCircle | Always amber |
| Critical | XCircle or AlertTriangle | Always red |
| Unknown | CircleDotDashed | Neutral |
| In progress | Loader2 (animated spin) | Blue |
| Rollback | RotateCcw | Amber |

### Navigation
| Concept | Icon |
|---|---|
| Dashboard | LayoutGrid |
| Operations | Activity |
| Engineering | Cpu |
| Business | BarChart3 |
| Projects | Briefcase |
| Alerts | AlertTriangle |
| Teams | Users |
| Reports | FileText |
| Settings | Settings |

### Actions
| Concept | Icon |
|---|---|
| Approve / Confirm | CheckSquare |
| Reject / Ban | Ban |
| Escalate | Siren |
| Acknowledge | Eye |
| Pause | Pause |
| Stop | StopCircle |
| Restart | RefreshCw |
| Rollback | RotateCcw |
| Generate report | Download |
| Create incident | PlusCircle |
| Silence alert | Ban |

### Services
| Service type | Icon |
|---|---|
| API / Server | Server |
| Database | Database |
| Network | Wifi |
| Security / Auth | Shield |
| Payment | CreditCard |
| Notification | Mail |
| Queue / Jobs | GitBranch |
| Microservices | Layers |
| Compute | Cpu |

---

## Icon Usage Rules

1. Icons are always accompanied by a text label in navigation and action contexts
2. Icons used alone (without text) must have an aria-label attribute
3. Status icons must always be paired with status color - never use a status icon in a neutral color
4. Decorative icons (used purely for visual interest) are not permitted
5. All icons use strokeWidth={2} unless a specific exception is needed
6. Icon color always comes from the design token system, never hardcoded hex
