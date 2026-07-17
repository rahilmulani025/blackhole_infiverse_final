# Spacing - BHIV Dashboard Design System

---

## Base Unit

Base unit: 4px. All spacing values are multiples of 4.

| Token | Value | Usage |
|---|---|---|
| space.1 | 4px | Minimum internal gap, icon to text |
| space.2 | 8px | Tight internal padding, small gaps |
| space.3 | 12px | Default card padding (compact), row gaps |
| space.4 | 16px | Default card padding (standard), section gaps |
| space.5 | 20px | Larger internal padding |
| space.6 | 24px | Page horizontal padding |
| space.8 | 32px | Section separation |
| space.10 | 40px | Large section gaps |

---

## Component Spacing Standards

| Component | Padding | Gap |
|---|---|---|
| Card (compact) | 12px | - |
| Card (standard) | 16px | - |
| Card (relaxed) | 20px | - |
| Sidebar | 8px horizontal, 4px vertical between items | - |
| Topbar | 0 vertical, 20px horizontal | 10px between items |
| Section header | 0 padding, 4px below title | - |
| Grid layout | 12px gap between cells | - |
| Table row | 8px vertical, 12px horizontal | - |
| Button (small) | 4px vertical, 9px horizontal | - |
| Button (default) | 6px vertical, 12px horizontal | - |

---

## Border Radius

| Token | Value | Usage |
|---|---|---|
| radius.xs | 4px | Badges, chips, small pills |
| radius.sm | 6px | Buttons, small interactive elements |
| radius.md | 10px | Cards, medium components |
| radius.lg | 14px | Large cards, panels |
| radius.xl | 18px | Overlays, modals, command dialogs |
| radius.full | 9999px | Status dots, avatars, pill badges |

---

## Shadow System

| Token | Value | Usage |
|---|---|---|
| shadow.card | 0 1px 3px rgba(0,0,0,0.08) | Default card elevation |
| shadow.elevated | 0 4px 12px rgba(0,0,0,0.16) | Dropdowns, tooltips |
| shadow.overlay | 0 8px 32px rgba(0,0,0,0.32) | Modals, command dialogs |
| shadow.glow | 0 0 24px rgba(46,124,246,0.22) | Logo, primary accent elements only |

Shadows are used only to communicate elevation (z-axis position), not for decoration.
