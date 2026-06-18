# Design Document — Cat Clicker App

## Overview

The Cat Clicker App is a zero-dependency, single-file web application (`index.html`) that delivers a complete interactive experience without a build pipeline, local server, or external assets beyond CDN links. The entire program lives inside one HTML file structured into four logical sections:

1. **`<head>`** — metadata, Google Fonts `<link>`, and the Tailwind CDN `<script>` tag with the inline `window.tailwind.config` object placed *before* it.
2. **Static HTML markup** — a minimal skeleton for the layout zones (background, card, cat container, counter display).
3. **Inline `<style>` block** — a single CSS custom property for the viewport gradient and any non-Tailwind overrides.
4. **Inline `<script>` block** — all application logic (Reaction Engine, Sound Engine, animation helpers, event wiring).

The design deliberately avoids modules, bundlers, or any framework so the deliverable remains a single drag-and-drop file. All state is held in plain JS variables in the global script scope, and all DOM mutations are performed imperatively.

---

## Architecture

### High-Level Structure

```
index.html
├── <head>
│   ├── window.tailwind.config  (Tailwind_Config — keyframes + animation utilities)
│   └── Tailwind CDN <script>
├── <body>  (gradient background via Tailwind classes)
│   ├── #counter-container    (glassmorphic pill)
│   │   └── #counter-display  (live text node)
│   ├── #cat-wrapper          (positions overlay text + Zzz/wind elements)
│   │   ├── #overlay-text     (Overlay_Text label, hidden when idle)
│   │   └── #cat-svg          (inline SVG — Cat_Element)
│   └── (dynamically appended Zzz / 💨 elements)
└── <script>
    ├── State block           (petCount, reactionActive, activeTimers[])
    ├── Sound Engine          (AudioContext factory, click/purr/zoom synths)
    ├── Reaction Engine       (roll(), dispatch(), reaction handlers)
    ├── Animation helpers     (showOverlay, clearReaction, spawnFloaters)
    └── Event wiring          (click listener on #cat-svg)
```

### Module Responsibilities

| Module | Responsibility |
|---|---|
| **Tailwind_Config** | Declares custom `wiggle` and `zzzFloat` keyframes + animation utilities at Tailwind boot time |
| **State Block** | Single source of truth for pet count and in-progress reaction state |
| **Sound Engine** | Lazy AudioContext creation, per-reaction synth functions, resume-on-click |
| **Reaction Engine** | RNG roll → reaction dispatch → per-reaction animation + sound orchestration |
| **Animation Helpers** | DOM manipulation utilities consumed by reaction handlers |
| **Event Wiring** | Attaches a single `click` listener; also calls the universal click-sound trigger |

---

## Components and Interfaces

### 1. Tailwind Configuration (`window.tailwind.config`)

Placed in a `<script>` block **before** the Tailwind CDN tag.

```js
window.tailwind = { config: {
  theme: {
    extend: {
      keyframes: {
        wiggle: {
          '0%,100%': { transform: 'translateX(0)' },
          '14%':     { transform: 'translateX(-10px)' },
          '28%':     { transform: 'translateX(10px)' },
          '42%':     { transform: 'translateX(-10px)' },
          '57%':     { transform: 'translateX(10px)' },
          '71%':     { transform: 'translateX(-10px)' },
          '85%':     { transform: 'translateX(10px)' },
        },
        zzzFloat: {
          '0%':   { transform: 'translateY(0)',    opacity: '1' },
          '100%': { transform: 'translateY(-60px)', opacity: '0' },
        },
        bounce: {
          '0%,100%': { transform: 'translateY(0)' },
          '50%':     { transform: 'translateY(-20px)' },
        },
        pulse: {
          '0%,100%': { opacity: '1' },
          '50%':     { opacity: '0.4' },
        },
      },
      animation: {
        wiggle:     'wiggle 600ms ease-in-out',
        'zzz-float':'zzzFloat 2000ms ease-out forwards',
        bounce:     'bounce 1000ms ease-in-out',
        pulse:      'pulse 2000ms ease-in-out',
      }
    }
  }
}};
```

> **Design decision:** `bounce` and `pulse` shadow Tailwind's built-in utilities intentionally so the timings match the requirements exactly (1000ms / 2000ms) while being controlled by `classList` at runtime.

---

### 2. Static HTML Layout

```html
<body class="min-h-screen flex flex-col items-center justify-center
             bg-gradient-to-b from-pink-200 to-cyan-200 font-[Quicksand,_Varela_Round,_sans-serif]">

  <!-- Pet Counter -->
  <div id="counter-container"
       class="mb-6 px-6 py-2 rounded-full
              bg-white/30 backdrop-blur-md border border-white/50 shadow-lg">
    <span id="counter-display" class="text-purple-700 font-semibold text-lg">
      Total Pets: 0 ✨
    </span>
  </div>

  <!-- Cat wrapper — anchors overlay and floaters -->
  <div id="cat-wrapper" class="relative flex items-center justify-center w-48 h-48">

    <!-- Overlay text (hidden at rest) -->
    <div id="overlay-text"
         class="absolute -top-10 left-1/2 -translate-x-1/2
                text-lg font-bold text-purple-800 whitespace-nowrap pointer-events-none
                hidden">
    </div>

    <!-- Cat SVG — Cat_Element -->
    <svg id="cat-svg" viewBox="0 0 100 100"
         class="w-full h-full cursor-pointer select-none"
         xmlns="http://www.w3.org/2000/svg"
         role="img" aria-label="Pet the cat">
      <!-- 8 shapes — see Cat Element Design section -->
    </svg>
  </div>
</body>
```

---

### 3. Cat Element (SVG Design)

The Cat_Element is a single inline `<svg>` with exactly 8 shapes, all drawn in a pastel palette.

| # | Shape | Description |
|---|---|---|
| 1 | `<ellipse>` | Head — large round face |
| 2 | `<polygon>` | Left ear |
| 3 | `<polygon>` | Right ear |
| 4 | `<circle>` | Left eye |
| 5 | `<circle>` | Right eye |
| 6 | `<ellipse>` | Nose (small, pink) |
| 7 | `<path>` | Mouth / smile curve |
| 8 | `<ellipse>` | Cheek blush (decorative, shared element covering both cheeks via two uses, but counts as one `<ellipse>` definition — or split to two at designer discretion staying ≤ 8) |

The SVG uses `viewBox="0 0 100 100"` and is sized by Tailwind classes on the wrapper (`w-full h-full`). The wrapper is `w-48 h-48` on desktop (192px) and `w-32 h-32` (128px) on mobile via a responsive prefix, both exceeding the 160px / 120px minimums.

---

### 4. State Block

```js
let petCount      = 0;          // Pet_Counter value
let reactionActive = false;     // guard flag
let activeTimers  = [];         // setTimeout IDs for the current reaction
let audioCtx      = null;       // lazy AudioContext (created on first click)
```

`activeTimers` is the mechanism for the "cancel in-progress reaction" requirement. Every `setTimeout` ID produced by a reaction is pushed here; on the next click, all IDs are cleared via `clearTimeout` before the new reaction runs.

---

### 5. Sound Engine Interface

```
SoundEngine
  ├── getAudioCtx()         → AudioContext (lazy + resume)
  ├── playClickSound()      → void  — short envelope click, ≤ 50ms latency
  ├── playPurrSound()       → void  — sustain 1700ms + 300ms fade
  └── playZoomSound()       → void  — rising-pitch tone ≤ 500ms
```

All synthesized using the Web Audio API chain: `OscillatorNode → GainNode → AudioContext.destination`.

---

### 6. Reaction Engine Interface

```
ReactionEngine
  ├── rollReaction()        → 'happy' | 'purring' | 'sleeping' | 'zoomies'
  ├── cancelActiveReaction()→ void  — clears timers + DOM state
  └── dispatchReaction(type)→ void  — delegates to per-reaction handler

ReactionHandlers
  ├── handleHappy()
  ├── handlePurring()
  ├── handleSleeping()
  └── handleZoomies()
```

---

### 7. Animation Helpers Interface

```
AnimationHelpers
  ├── showOverlay(text, durationMs)     → void
  ├── hideOverlay()                     → void
  ├── spawnFloaters(emoji, count, durationMs) → HTMLElement[]
  ├── clearFloaters(elements)           → void
  └── applyAnimationClass(el, cls, durationMs) → void
```

`applyAnimationClass` adds a class, then schedules its removal (and `reactionActive = false`) after `durationMs`.

---

## Data Models

### Pet Counter State

```
petCount: number
  — Non-negative integer.
  — Initialized to 0 on page load.
  — Incremented by exactly 1 on each valid click.
  — Displayed as "Total Pets: {petCount} ✨".
  — Not persisted to localStorage (session-scoped).
```

### Reaction Roll

```
roll: integer ∈ [1, 100]
  — Produced by: Math.floor(Math.random() * 100) + 1
  — Mapping:
      [1,  40]  → 'happy'    (40%)
      [41, 70]  → 'purring'  (30%)
      [71, 90]  → 'sleeping' (20%)
      [91, 100] → 'zoomies'  (10%)
```

### Reaction Descriptor

Each reaction is fully described by the following shape (used internally for documentation clarity — not a formal class in the implementation):

```
ReactionDescriptor {
  type:        'happy' | 'purring' | 'sleeping' | 'zoomies'
  animClass:   string          // Tailwind animation utility class
  animDuration: number         // ms — matches animation definition
  overlayText:  string         // displayed Overlay_Text value
  overlayDuration: number      // ms Overlay_Text remains visible
  sound:        function | null // Sound Engine call (null = no extra sound)
  floaters:     { emoji: string, count: [min, max] } | null
}
```

| type | animClass | animDuration | overlayText | overlayDuration | sound | floaters |
|---|---|---|---|---|---|---|
| happy | `animate-bounce` | 1000 | "YAY! 😊 (+5 Aura)" | 1200 | — | — |
| purring | `animate-pulse` | 2000 | "Purrr… 💜" | 2000 | `playPurrSound` | — |
| sleeping | (inline style) | 2000 | — | — | — | `{ emoji:'Zzz', count:[1,3] }` |
| zoomies | `animate-wiggle` | 600 | "ZOOMIES!! 💨" | 800 | `playZoomSound` | `{ emoji:'💨', count:[2,4] }` |

> The Sleeping reaction uses `style.transform` directly (scale + rotate) rather than a Tailwind class, because composing scale and rotate in a single Tailwind utility is not straightforward without a custom keyframe. A `sleeping` keyframe can optionally be added to `Tailwind_Config` as a team preference.

### Floater Element Model

Each spawned Zzz / 💨 element:

```
{
  tag:     'span'
  textContent: emoji string
  classList: ['absolute', 'pointer-events-none', 'text-xl',
              'animate-zzz-float' | (inline for zoomies fixed duration)]
  style.left: random offset within cat-wrapper bounds (px)
  style.top:  starting position above cat-wrapper (px)
}
```

Floater elements are appended to `#cat-wrapper` and removed either when their animation ends or when `cancelActiveReaction()` is called.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Roll-to-reaction mapping is a total, deterministic function

*For any* integer r ∈ [1, 100], `rollReaction(r)` SHALL return exactly one reaction type — `'happy'` when r ∈ [1, 40], `'purring'` when r ∈ [41, 70], `'sleeping'` when r ∈ [71, 90], and `'zoomies'` when r ∈ [91, 100] — and SHALL never return `null`, `undefined`, or any value not in that set. Calling `rollReaction(r)` twice with the same r SHALL always return the same result.

**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

---

### Property 2: Counter monotonicity

*For any* non-negative starting counter value and any sequence of N clicks on the Cat_Element, the Pet_Counter value after those N clicks SHALL equal `startValue + N`. The counter SHALL never decrease and SHALL never increase by more than 1 per click.

**Validates: Requirements 5.3, 6.4, 7.4, 8.6, 10.2**

---

### Property 3: Counter display format consistency

*For any* non-negative integer value of `petCount`, the text content rendered in `#counter-display` SHALL equal exactly `"Total Pets: " + petCount + " ✨"` — no other format is valid.

**Validates: Requirements 10.3**

---

### Property 4: Reaction cancellation completeness

*For any* pair of successive clicks (with any roll values, including the same reaction type twice), after the second click fires, ALL timers registered by the first reaction SHALL be cancelled, ALL animation classes added by the first reaction SHALL be removed from the Cat_Element, ALL inline transform styles set by the first reaction SHALL be cleared, ALL floater elements spawned by the first reaction SHALL be removed from the DOM, and the overlay text SHALL not contain text from the first reaction.

**Validates: Requirements 4.6, 7.5**

---

### Property 5: Overlay text timing invariant

*For any* reaction type that produces overlay text (Happy, Purring, Zoomies), the `#overlay-text` element SHALL be non-hidden and contain the correct reaction string immediately after the reaction triggers, and SHALL be hidden (or empty) both before any reaction fires and after the reaction's specified `overlayDuration` milliseconds have elapsed.

**Validates: Requirements 5.2, 6.3, 8.5**

---

### Property 6: Floater count within reaction bounds

*For any* trigger of the Sleeping reaction, the number of Zzz floater elements appended to `#cat-wrapper` SHALL be an integer in [1, 3]. *For any* trigger of the Zoomies reaction, the number of 💨 floater elements appended SHALL be an integer in [2, 4]. No other count is valid.

**Validates: Requirements 7.2, 8.3**

---

## Error Handling

| Scenario | Handling Strategy |
|---|---|
| Google Fonts CDN unavailable | Font stack falls back to `Varela Round` then `sans-serif` — no JS error; layout unaffected |
| `AudioContext` creation blocked (browser autoplay policy) | `getAudioCtx()` wraps creation in a try/catch; on click, `ctx.resume()` is always awaited; if audio never starts, the visual reactions proceed silently |
| `AudioContext` not supported (very old browser) | Guard: `if (window.AudioContext \|\| window.webkitAudioContext)` — sound is silently skipped |
| Tailwind CDN unavailable | The app degrades gracefully with inline styles; critical layout (centering, gradient) is duplicated as a fallback `<style>` block |
| Rapid clicking during animation | `cancelActiveReaction()` is called synchronously before any new reaction; no timer leaks or stale DOM elements remain |
| `Math.random()` returning 0 | `Math.floor(Math.random() * 100) + 1` maps 0 → 1, so the range [1, 100] is always honoured |

---

## Testing Strategy

### PBT Applicability Assessment

This feature is a UI-driven single-page app built entirely in HTML/CSS/JS. The core logic amenable to property-based testing is:

- **Reaction Engine RNG mapping** — pure function, large input space ([1,100]), testable as a property.
- **Pet Counter arithmetic** — pure increment function, testable as a property (monotonicity, display format).
- **Overlay text timing** — depends on `setTimeout`, harder to PBT without mocking timers; better as example tests.
- **Animation class manipulation** — DOM side-effects, best as example/integration tests.
- **Sound Engine** — Web Audio API side-effects, not suitable for PBT; use mock-based unit tests.

**PBT IS applicable** to the pure logic layer (reaction mapping, counter arithmetic).

### Property-Based Testing

**Library choice:** [fast-check](https://github.com/dubzzz/fast-check) (runs in browser and Node; no build step needed for Node-based tests).

**Configuration:** Minimum 100 iterations per property.

| Property | Test Description | fast-check Arbitrary |
|---|---|---|
| Property 1 | Roll ∈ [1,100] always maps to a valid reaction type | `fc.integer({min:1,max:100})` |
| Property 2 | N clicks → counter equals N | `fc.array(fc.constant(null), {minLength:0,maxLength:200})` |
| Property 3 | Counter display string format | `fc.nat()` (any non-negative integer) |
| Property 4 | Reaction cancellation clears all state | `fc.tuple(fc.integer({min:1,max:100}), fc.integer({min:1,max:100}))` (two successive rolls) |
| Property 5 | Overlay text timing invariant (with fake timers) | `fc.integer({min:1,max:100})` |
| Property 6 | Roll-to-reaction mapping is deterministic and total | `fc.integer({min:1,max:100})` |

Tag format: `// Feature: cat-clicker-app, Property {N}: {property_text}`

### Unit / Example-Based Tests

- **Sound Engine**: mock `AudioContext`; assert `createOscillator`, `createGain`, and `connect` are called with expected parameters for each reaction.
- **Animation helpers**: use `jsdom`; assert correct classes are added/removed and overlay text content matches expected strings.
- **Overlay timing**: use `jest.useFakeTimers()`; advance clock by overlay duration and assert element is hidden.
- **Floater count**: assert spawned floater count is within `[min, max]` bounds for sleeping (1–3) and zoomies (2–4).
- **Sleeping transform**: assert `style.transform` contains `scale(0.9)` and `rotate(6deg)` during the reaction and is cleared afterwards.

### Integration / Manual Smoke Tests

- Open `index.html` directly in Chrome, Firefox, Edge, and Safari — verify no console errors.
- Click rapidly ×50 — verify no memory leaks (DevTools > Performance > Heap).
- Throttle network (DevTools) to block Google Fonts — verify layout renders with fallback font.
- Throttle network to block Tailwind CDN — verify fallback styles hold the layout together.
- Test on a mobile viewport (375 × 667) — verify cat is ≥120px and counter is visible.
