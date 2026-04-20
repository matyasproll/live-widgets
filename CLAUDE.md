# Live Widgets — StreamElements Custom Widgets

Custom widgets for OBS/StreamElements live stream overlays. Each widget is a self-contained single HTML file designed to be pasted into SE's Custom Widget HTML tab.

## Folder Structure

```
live-widgets/
├── Alerts/
│   ├── stream-alert-banner.html    ← Follower / Sub / Donate alerts
│   ├── iPhone Notification Sound.mp3   ← sub sound asset
│   └── pornhub intro.mp3               ← donate sound asset
└── Donations&Subs/
    └── donations-subs-widget.html  ← Top Donations + Daily Sub Goal
```

## Deployment Model

All widgets are **SE Custom Widgets**, NOT Alert Box widgets. The streamer:
1. Creates a new Custom Widget in the SE overlay editor
2. Pastes the entire HTML file into the **HTML tab** (including inline `<style>` and `<script>` — SE wraps the content into a full HTML document)
3. Leaves CSS / JS tabs empty (everything is inline)
4. Fields tab gets the Fields JSON commented at the end of each HTML file (controls uploadable assets + config)
5. Data tab auto-populates once Fields are set

Users may paste the full `<!DOCTYPE>` / `<html>` / `<head>` / `<body>` structure — browsers tolerate the nesting SE produces. No performance impact.

## Widget: stream-alert-banner.html

One 580×96 banner at top-center of a 1920×1080 stage. Three alert types sharing one queue + one shader canvas:

- **follower** — blue palette (`#1E3A8A / #2A90BE / #67E8F9`)
- **sub** — red palette (`#5B1E1E / #DC2626 / #FCA5A5`), eyebrow changes for gift subs (`Gifted Subs` + count × `sub`/`subs`)
- **donate** — green palette (`#0F4C34 / #10B981 / #A7F3D0`), amount formatted per currency

### Key architecture

- **Three.js shader** (Voronoi + FBM domain-warped noise) runs behind the banner text. Rendered at 580×96 at 1× pixel ratio.
- **Shader pauses when idle** (`shaderApi.start/stop`) — renders only during alert visible phase. This is the primary perf fix; without it the shader eats GPU 60fps 24/7.
- **State machine** for banner animation: `.opening` (1.5s) → `.visible` (variable duration) → `.closing` (0.65s). Replaces the older fixed `banner-cycle` because messages require dynamic hold duration.
- **FIFO queue** across all alert types — no alert interrupts another. Queue processing happens in `processNext()`.
- **Follower cooldown**: 30 min per-username (Map). Subs + donates bypass cooldown (paid events are legit-distinct by nature).
- **Message ticker** (donates + resubs with text): single-line marquee scrolls right-to-left at 150 px/s. Banner visible duration = scroll time, min 6s. Font 20px, clamped to fit. Banner grows vertically (`min-height: 96px`, `has-message` class).
- **Sound**: SE Fields `sound-input` for follower/sub/donate + volume slider. Audio preloaded via `new Audio()`. Autoplay unlock on first user gesture (for SE editor preview; OBS bypasses via "Control audio via OBS").
- **Inter font** via Google Fonts `@import` (SE iframes don't have system Inter).

### Testing

- **Standalone** (`file://` or open directly): auto-fires first demo on load, click cycles through 5 demos (follower, sub, gift subs, donate USD, donate CZK with message).
- **SE editor preview**: Emulate button in overlay editor fires real events to `onEventReceived`.
- **Console API**: `fireAlert({ type, name, amount?, currency?, isGift?, giftCount?, message? })` — bypasses cooldown, useful for CZK and message testing.

### SE event mapping

```
follower-latest    → { type: 'follower', name }
subscriber-latest  → { type: 'sub', name, [isGift, giftCount, message] }
tip-latest         → { type: 'donate', name, amount, currency, message }
```

Gift subs use `event.sender` as name (the gifter), `event.amount` as count.

## Widget: donations-subs-widget.html

Small info panel with Top 3 donations of the day + daily sub goal progress bar. Independent of alert widget (no cross-widget communication).

### Key architecture

- **No shader / no Three.js** — static HTML + CSS + vanilla JS. Lightweight.
- **localStorage persistence** with **safe wrappers** (`lsGet / lsSet / lsDel`). SE sandboxed iframes can throw SecurityError on `localStorage` access — the wrappers fall back to an in-memory `mem` object. **Without these wrappers the entire IIFE crashes** (this is what broke the first version).
- **Daily reset at midnight** via stored `toDateString()` key. Checked on widget load AND every 60s via `setInterval` (so streams that cross midnight reset live).
- **Gift subs count correctly** — one gift event with `amount: N` increments sub goal by N (not by 1).
- **Public debug API exposed immediately** at top of IIFE (`window.__dsw = api; ...`) so it's available even if later init crashes.

### Fields

```json
{
  "subGoal":     { "type": "number",      "value": 10 },
  "accentColor": { "type": "colorpicker", "value": "#FF3D3A" }
}
```

Empty Fields tab = uses hardcoded defaults.

### Testing

- Console: `__dsw.testDonate(amount, name, currency)`, `__dsw.testSub(n)`, `__dsw.reset()`, `__dsw.state()`.
- Note: `__dsw.testDonate()` updates THIS widget only — does NOT fire a SE event to the alert widget (each widget runs in its own iframe; SE Emulate is the cross-widget trigger).

## Shared Design System

- **Font**: Inter (Google Fonts `@import`). Weights 500 / 600 / 700 / 800.
- **Dark BG**: `#0D0D0D` (alert banner) or `rgba(13,13,13,0.92)` (info panel).
- **Text**: `#F5F5F0` primary, `#6B6B6B` dim, `rgba(245,245,240,0.X)` various opacities.
- **Accent convention**: per-alert-type CSS variables (`--accent`, `--accent-glow`) set by `.type-*` modifier class on banner. Lets the shader stay identical while the text accent changes.
- **Dividers**: 1px solid at ~70% opacity of fg color.
- **Border-radius**: 10px (info panel) / 12px (alert banner).
- **Box-shadow**: `0 8px 32px rgba(0,0,0,0.45)` for depth, `0 0 0 1px inset` for subtle inner border.
- **Animation easing**: `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out-expo-ish) for open, `cubic-bezier(0.64, 0, 0.78, 0)` (ease-in) for close.

## Gotchas Learned the Hard Way

1. **localStorage in SE iframes may throw** → always wrap in try/catch with in-memory fallback.
2. **Autoplay policy blocks audio** in SE editor preview until first user gesture inside the iframe. OBS Browser Source with "Control audio via OBS" enabled bypasses this.
3. **SE editor preview doesn't always route emulate events** to Custom Widgets reliably. When in doubt, test in OBS — production pipeline is different and just works.
4. **Shader continuous rendering tanks GPU** — always pause when the visual is hidden (`shaderApi.stop()` in queue-empty branch of `processNext`).
5. **CSS animation keyframes with percentages** scale proportionally with `animation-duration`. If you need fixed-duration open/close with variable hold, split into multiple animations + state machine (don't try to parametrize one keyframe set).
6. **`window === window.parent`** is the reliable way to detect standalone (file://) vs iframe (SE) — used for preview-mode auto-fire behavior.
7. **Three.js clock (`performance.now()`) + virtual-time recording tools don't play well** — attempted WebM export via `timecut` failed (shader produced black frames). Production path is: run live in OBS, let OBS capture/record the stream normally. Do NOT try to pre-render.
8. **SE default Fields JSON** (the huge template with locales/eventsLimit/etc) has nothing to do with Custom Widgets — always replace with the widget's own Fields JSON or leave empty.
9. **Gift subs fire ONE event with `event.amount = N`**, not N separate events. Counting loop would double-count.

## Adding a New Widget

Recommended template structure:

1. **HTML skeleton**:
   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
     <meta charset="UTF-8" />
     <title>Widget Name</title>
     <style>@import url('...Inter...'); /* styles */</style>
   </head>
   <body>
     <div class="widget"><!-- markup --></div>
     <script>
       (function () {
         // Expose debug API IMMEDIATELY before any risky init
         const api = {};
         window.__widgetName = api;
         // Safe lsGet/lsSet wrappers if using storage
         // ...
         // SE event handlers:
         window.addEventListener('onWidgetLoad', obj => { /* fieldData */ });
         window.addEventListener('onEventReceived', obj => { /* events */ });
         // Standalone preview
         if (window === window.parent) { /* click demos */ }
         // Fill in api methods at END
         api.testFoo = () => {};
       })();
     </script>
     <!-- SE Fields JSON as HTML comment -->
   </body>
   </html>
   ```

2. **Alert-type widgets**: reuse the state machine pattern from `stream-alert-banner.html` (opening → visible → closing). Share the shader if an animated bg is needed (extract to a common module later if we get a third widget using it).

3. **Info/stats widgets**: follow `donations-subs-widget.html` — safe localStorage, daily reset, direct DOM render, console debug API.

4. **Always include** Inter via Google Fonts `@import`, consistent color palette, Fields JSON at end.

## External Dependencies

- **Three.js** 0.170.0 from `https://unpkg.com/three@0.170.0/build/three.module.js` (via importmap in alert widget only).
- **Google Fonts Inter** via `@import url('https://fonts.googleapis.com/css2?family=Inter:wght@...&display=swap')`.

Both load on widget init. SE iframes have network access, both work in OBS Browser Source. No package.json, no build step — pure HTML.

## File Locations

- `Alerts/stream-alert-banner.html` — paste into SE Custom Widget for follower/sub/donate alerts. 1920×1080 widget size. Expects 3 sound-input fields + volume slider in Fields tab.
- `Donations&Subs/donations-subs-widget.html` — paste into SE Custom Widget for top donations + sub goal. Small widget (~320×230 or similar). Optional `subGoal` + `accentColor` Fields.
- `Alerts/*.mp3` — audio assets to upload via SE Fields (not referenced directly in code, streamer uploads through dashboard UI).
