# Implementation Plan: Cat Clicker App

## Overview

Build a single `index.html` file that contains all markup, styles, and JavaScript for the Cat Clicker App. The implementation proceeds in five stages: (1) document skeleton + Tailwind config, (2) SVG cat + static layout, (3) state block + Reaction Engine pure logic, (4) Sound Engine + Animation Helpers, (5) full wiring + end-to-end integration. Property-based tests (fast-check) are placed immediately after the pure-logic tasks they validate so errors are caught early.

---

## Tasks

- [x] 1. Set up document skeleton and Tailwind configuration
  - Create `index.html` with correct `<!DOCTYPE html>` declaration, `<head>`, and `<body>` tags
  - Add `<link>` tag for Google Fonts (Quicksand + Varela Round) in `<head>`
  - Add inline `<script>` block **before** the Tailwind CDN tag that defines `window.tailwind = { config: { … } }` extending `theme.extend.keyframes` with `wiggle`, `zzzFloat`, `bounce` (1000ms), and `pulse` (2000ms), and `theme.extend.animation` with corresponding utilities
  - Add the official Tailwind CDN `<script>` tag after the config script
  - Add a fallback `<style>` block with minimal inline styles (gradient background, centering) so the layout survives a CDN failure
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 11.1, 11.2, 11.3_

- [x] 2. Implement static HTML layout and Cat SVG
  - [x] 2.1 Build the static body layout
    - Add `<body>` classes for full-viewport pink-to-cyan gradient, flex column centering
    - Add `#counter-container` (glassmorphic pill) and `#counter-display` span with initial text `"Total Pets: 0 ✨"`
    - Add `#cat-wrapper` (relative, `w-48 h-48`) with nested `#overlay-text` div (hidden, absolute) and `#cat-svg` placeholder
    - _Requirements: 2.1, 2.2, 2.4, 10.1, 10.3_

  - [x] 2.2 Draw the Cat SVG (8 shapes)
    - Insert inline `<svg id="cat-svg" viewBox="0 0 100 100">` with exactly 8 shapes: head ellipse, left ear polygon, right ear polygon, left eye circle, right eye circle, nose ellipse, mouth path, cheek blush ellipse(s)
    - Apply pastel fill colours; add `cursor-pointer select-none` classes and `role="img" aria-label="Pet the cat"` for accessibility
    - Verify cat is rendered ≥160px wide on ≥1024px viewports and ≥120px on narrower viewports via Tailwind responsive prefixes (`w-48` desktop / `w-32` mobile)
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [x] 3. Implement State Block and Reaction Engine (pure logic)
  - [x] 3.1 Write the State Block and `rollReaction` function
    - Declare `let petCount = 0`, `let reactionActive = false`, `let activeTimers = []`, `let audioCtx = null` in the inline `<script>` block
    - Implement `rollReaction(r)` as a pure function: accepts integer r ∈ [1,100] and returns `'happy'` for [1–40], `'purring'` for [41–70], `'sleeping'` for [71–90], `'zoomies'` for [91–100]
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

  - [ ]* 3.2 Write property test for `rollReaction` — Property 1
    - **Property 1: Roll-to-reaction mapping is a total, deterministic function**
    - Assert that `fc.integer({min:1,max:100})` always produces a value in `{'happy','purring','sleeping','zoomies'}`, never null/undefined, and calling with the same r twice returns the same result
    - **Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**
    - Tag: `// Feature: cat-clicker-app, Property 1: Roll-to-reaction mapping is a total, deterministic function`

  - [x] 3.3 Implement `updateCounter` and counter display formatter
    - Implement `updateCounter()` which increments `petCount` by 1 and sets `#counter-display.textContent` to exactly `"Total Pets: " + petCount + " ✨"`
    - _Requirements: 5.3, 6.4, 7.4, 8.6, 10.2, 10.3_

  - [ ]* 3.4 Write property test for counter — Property 2 & Property 3
    - **Property 2: Counter monotonicity** — simulate N calls to `updateCounter` starting from any non-negative value; assert final value equals `startValue + N`
    - Use `fc.array(fc.constant(null), {minLength:0,maxLength:200})` as the arbitrary
    - **Property 3: Counter display format consistency** — for any `fc.nat()` value of `petCount`, assert `#counter-display.textContent === "Total Pets: " + petCount + " ✨"`
    - **Validates: Requirements 5.3, 6.4, 7.4, 8.6, 10.2, 10.3**
    - Tag: `// Feature: cat-clicker-app, Property 2: Counter monotonicity` and `Property 3: Counter display format consistency`

- [x] 4. Implement Animation Helpers and `cancelActiveReaction`
  - [x] 4.1 Implement `cancelActiveReaction` and animation helper utilities
    - Implement `cancelActiveReaction()`: clears all IDs in `activeTimers` via `clearTimeout`, removes all known animation classes (`animate-bounce`, `animate-pulse`, `animate-wiggle`) from `#cat-svg`, clears `#cat-svg.style.transform`, removes all dynamically appended floater elements from `#cat-wrapper`, calls `hideOverlay()`, sets `reactionActive = false`
    - Implement `showOverlay(text, durationMs)`: sets `#overlay-text.textContent = text`, removes `hidden`, schedules `hideOverlay()` after `durationMs` (timer ID pushed to `activeTimers`)
    - Implement `hideOverlay()`: sets `#overlay-text.textContent = ''` and adds `hidden`
    - Implement `spawnFloaters(emoji, count, durationMs)`: creates `count` `<span>` elements with `animate-zzz-float` class, random left offset within `#cat-wrapper` bounds, appended to `#cat-wrapper`; returns array of elements; removal scheduled after `durationMs` (pushed to `activeTimers`)
    - Implement `applyAnimationClass(el, cls, durationMs)`: adds `cls` to `el.classList`, schedules removal after `durationMs`, sets `reactionActive = false` at end
    - _Requirements: 4.6, 5.1, 5.2, 6.1, 6.3, 7.1, 7.2, 7.3, 7.5, 8.1, 8.2, 8.3, 8.5, 11.4_

  - [ ]* 4.2 Write property test for reaction cancellation — Property 4
    - **Property 4: Reaction cancellation completeness**
    - Use `fc.tuple(fc.integer({min:1,max:100}), fc.integer({min:1,max:100}))` to generate two successive roll values; after firing the first reaction and immediately calling `cancelActiveReaction()`, assert that `activeTimers` is empty, no animation classes remain on `#cat-svg`, `style.transform` is cleared, no floater elements exist in `#cat-wrapper`, and `#overlay-text` contains no text from the first reaction
    - **Validates: Requirements 4.6, 7.5**
    - Tag: `// Feature: cat-clicker-app, Property 4: Reaction cancellation completeness`

- [x] 5. Implement per-reaction handlers
  - [x] 5.1 Implement `handleHappy`
    - Call `updateCounter()`, call `showOverlay("YAY! 😊 (+5 Aura)", 1200)`, call `applyAnimationClass(catSvg, 'animate-bounce', 1000)`
    - _Requirements: 5.1, 5.2, 5.3_

  - [x] 5.2 Implement `handlePurring`
    - Call `updateCounter()`, call `showOverlay("Purrr… 💜", 2000)`, call `applyAnimationClass(catSvg, 'animate-pulse', 2000)`, call `playPurrSound()`
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [x] 5.3 Implement `handleSleeping`
    - Call `updateCounter()`, set `catSvg.style.transform = 'scale(0.9) rotate(6deg)'`, spawn 1–3 Zzz floaters via `spawnFloaters('Zzz', count, 2000)`, schedule transform reset after 2000ms (push timer ID to `activeTimers`)
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

  - [ ]* 5.4 Write property test for floater count — Property 6
    - **Property 6: Floater count within reaction bounds**
    - For sleeping: assert `spawnFloaters('Zzz', count, 2000)` is called with a `count` ∈ [1, 3] every time `handleSleeping` fires (use `fc.integer({min:1,max:100})` filtered to sleeping rolls [71–90])
    - For zoomies: assert floater count ∈ [2, 4] when `handleZoomies` fires (rolls [91–100])
    - **Validates: Requirements 7.2, 8.3**
    - Tag: `// Feature: cat-clicker-app, Property 6: Floater count within reaction bounds`

  - [x] 5.5 Implement `handleZoomies`
    - Call `updateCounter()`, call `showOverlay("ZOOMIES!! 💨", 800)`, call `applyAnimationClass(catSvg, 'animate-wiggle', 600)`, spawn 2–4 💨 floaters via `spawnFloaters('💨', count, 600)`, call `playZoomSound()`
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6_

  - [ ]* 5.6 Write property test for overlay text timing — Property 5
    - **Property 5: Overlay text timing invariant**
    - Using fake timers (`jest.useFakeTimers` or equivalent), for any roll in [1–40] (happy), [41–70] (purring), or [91–100] (zoomies): assert overlay is non-hidden immediately after reaction fires and contains the correct string; advance clock by the reaction's `overlayDuration` and assert the overlay is hidden or empty
    - **Validates: Requirements 5.2, 6.3, 8.5**
    - Tag: `// Feature: cat-clicker-app, Property 5: Overlay text timing invariant`

- [x] 6. Checkpoint — Verify reaction handlers
  - Ensure all tests pass, ask the user if questions arise.

- [x] 7. Implement Sound Engine
  - [x] 7.1 Implement `getAudioCtx` and `playClickSound`
    - Implement `getAudioCtx()`: lazily creates `AudioContext` (with `webkitAudioContext` fallback and a try/catch guard), calls `ctx.resume()` and returns the context
    - Implement `playClickSound()`: creates a short envelope oscillator (type `'sine'`, frequency ~800Hz, gain envelope: attack 0 → 0.3 over 5ms, decay to 0 over 45ms) — total duration ≤50ms
    - _Requirements: 9.1, 9.2, 9.3_

  - [x] 7.2 Implement `playPurrSound` and `playZoomSound`
    - Implement `playPurrSound()`: oscillator sustain 1700ms + linear ramp to 0 gain over 300ms (total 2000ms); frequency ~120Hz, type `'sawtooth'`
    - Implement `playZoomSound()`: rising-pitch oscillator from ~300Hz to ~1200Hz over ≤500ms; type `'square'`
    - _Requirements: 6.2, 8.4, 9.2_

  - [ ]* 7.3 Write unit tests for Sound Engine
    - Mock `AudioContext` (createOscillator, createGain, connect, start, stop); assert correct node graph is built and expected frequency/gain parameters are set for each of the three sound functions
    - Test that `getAudioCtx()` returns the same instance on repeated calls (lazy singleton behaviour)
    - Test that audio is silently skipped when `AudioContext` is unsupported (guard branch)
    - _Requirements: 9.2, 9.3_

- [x] 8. Wire event listener and `dispatchReaction`
  - [x] 8.1 Implement `dispatchReaction` and the click event listener
    - Implement `dispatchReaction(type)`: calls `cancelActiveReaction()`, sets `reactionActive = true`, delegates to the matching `handle*` function
    - Implement `rollAndDispatch()`: generates `Math.floor(Math.random() * 100) + 1`, passes to `rollReaction(r)`, passes result to `dispatchReaction`
    - Attach a single `'click'` event listener on `#cat-svg` that calls `playClickSound()` first, then `rollAndDispatch()`
    - _Requirements: 4.1, 4.6, 9.1_

  - [ ]* 8.2 Write unit tests for event wiring and dispatch
    - Assert that clicking `#cat-svg` increments `petCount` by exactly 1 each time
    - Assert that clicking during an active reaction cancels the previous reaction before starting a new one
    - Assert `playClickSound` is called on every click regardless of reaction type
    - _Requirements: 4.6, 9.1, 10.2_

- [x] 9. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

---

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP; they use **fast-check** (via npm + Node.js test runner) with **jsdom** for DOM assertions.
- The test file should import/extract the pure functions (`rollReaction`, `updateCounter`, `cancelActiveReaction`, etc.) by either extracting them into a small ES-module-compatible JS file or using a test harness that stubs `document`.
- All property tests must run with a minimum of 100 iterations (`numRuns: 100` in fast-check config).
- Each property test file header must include: `// Feature: cat-clicker-app, Property {N}: {description}`.
- Checkpoints ensure incremental validation after major phases.
- The `cancelActiveReaction` implementation is critical for correctness — Property 4 directly guards it.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1", "2.2", "3.1"] },
    { "id": 1, "tasks": ["3.2", "3.3"] },
    { "id": 2, "tasks": ["3.4", "4.1"] },
    { "id": 3, "tasks": ["4.2", "5.1", "5.2", "5.3", "7.1"] },
    { "id": 4, "tasks": ["5.4", "5.5", "7.2"] },
    { "id": 5, "tasks": ["5.6", "7.3", "8.1"] },
    { "id": 6, "tasks": ["8.2"] }
  ]
}
```
