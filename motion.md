# Motion - BHIV Dashboard Design System

---

## Philosophy

Animation in operational dashboards serves one purpose: communicating state change.
Animation is never decorative.
Every animation must answer: does this help the user notice something important faster?

---

## Animation Tokens

| Token | Duration | Easing | Usage |
|---|---|---|---|
| motion.instant | 0ms | - | State changes that must be immediate (loading completion) |
| motion.fast | 150ms | ease-out | Hover states, button presses |
| motion.default | 220ms | ease-in-out | Theme switches, panel open/close |
| motion.slow | 400ms | ease-in-out | Progress bar fills, page transitions |

---

## Keyframe Animations

### pulseRing - critical status indicator
Used on StatusDot when severity is critical. Draws attention without being distracting.
```css
@keyframes pulseRing {
  0%   { transform: scale(1); opacity: 0.6; }
  100% { transform: scale(2.8); opacity: 0; }
}
Duration: 1.8s, ease-out, infinite
```

### blink - running operation indicator
Used on the live indicator dot in OpCard.
```css
@keyframes blink {
  0%, 100% { opacity: 1; }
  50%       { opacity: 0.3; }
}
Duration: 1.4s, ease, infinite
```

### spin - loading state
Used on Loader2 icon during command execution.
```css
@keyframes spin {
  to { transform: rotate(360deg); }
}
Duration: 1s, linear, infinite
```

### progress - indeterminate progress bar
Used in CommandDialog during execution.
```css
@keyframes progress {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(200%); }
}
Duration: 1.4s, ease-in-out, infinite
```

---

## Motion Rules

1. Never animate layout changes (grid shifts, card resizes) - this is disorienting
2. Hover states animate in motion.fast (150ms) - they must feel instant
3. Theme switch animates in motion.default (220ms) - visible but not slow
4. Only critical status gets pulseRing animation - warning and info are static
5. Always respect prefers-reduced-motion:
   ```css
   @media (prefers-reduced-motion: reduce) {
     * { animation: none !important; transition: none !important; }
   }
   ```
6. No animation on initial page load - data appears immediately
7. Progress bars animate their width fill on mount (motion.slow, 400ms)
