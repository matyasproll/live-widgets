# Live Widgets

Custom StreamElements widgets for live stream overlays — premium-feeling animated alerts and real-time donation/sub tracking. Built as standalone HTML files, no build step, pasteable directly into SE's Custom Widget editor.

## Widgets

### `Alerts/stream-alert-banner.html`

Animated alert banner that fires on new followers, subs (regular + gifted) and donations. One queue shared across all three types — alerts never interrupt each other. Fluid WebGL background (Voronoi + FBM shader) with per-type color modes:

- **Follower** — blue palette
- **Subscriber** — red palette (handles gift subs with count + gifter name)
- **Donation** — green palette with amount highlighted in gold

Donations and resubs with messages show a scrolling marquee that adapts its speed to text length — banner stays up until the full message has passed.

### `Donations&Subs/donations-subs-widget.html`

Compact info panel showing today's top 3 donations and sub goal progress. State persists across page reloads (localStorage), resets automatically at midnight. Gift subs count correctly toward the goal (one event with N gifts = +N, not +1).

## Installation in StreamElements

1. Go to [streamelements.com](https://streamelements.com) → **My Overlays** → your overlay → **Edit**
2. Click **Add Widget → Static/Custom → Custom Widget**
3. In the widget editor:
   - **HTML tab**: paste the entire contents of the widget's `.html` file (styles + scripts included — SE wraps it into a full document)
   - **CSS tab**: leave empty
   - **JS tab**: leave empty
   - **Fields tab**: paste the JSON block at the bottom of the widget's HTML file (it's in a comment; copy the `{ ... }` part only)
   - **Data tab**: auto-populates from Fields
4. Size the widget to **1920×1080** for the alert banner (gives space for future full-screen effects) or whatever fits for the info panel
5. **Save**

### Sounds (alert widget only)

After saving the widget with Fields configured:

1. Back in the overlay editor, open the widget settings (right panel)
2. You'll see upload slots for **Follower sound**, **Sub sound**, **Donate sound** and a **Volume** slider
3. Upload your own MP3s (this repo intentionally does **not** ship sound files — supply your own)

### OBS audio setup

1. In OBS: **Browser Source → Properties → "Control audio via OBS"** ✓
2. **Audio Mixer → gear icon on Browser Source → Advanced Audio Properties → Monitor and Output**
3. In **Settings → Audio → Advanced → Monitoring Device** pick your headphones/speakers

Without step 1, audio plays to your system output but doesn't reach the stream. Without step 2, you hear nothing in your own headphones.

## Testing

**Standalone preview** — open the `.html` file directly in a browser. The alert widget auto-fires the first demo on load; click anywhere to cycle through all alert types. The info widget can be driven via console (see below).

**In SE editor** — use the **Emulate** button in the overlay editor to fire test events. Sound needs a user gesture inside the widget iframe first (click once into the widget preview area before emulating). OBS bypasses this.

**Console APIs** (open DevTools, switch context to the widget's iframe):

```js
// Alert widget
fireAlert({ type: 'follower', name: 'Honza' });
fireAlert({ type: 'sub', name: 'Marek' });
fireAlert({ type: 'sub', name: 'Alex', isGift: true, giftCount: 10 });
fireAlert({ type: 'donate', name: 'Anna', amount: 500, currency: 'CZK' });
fireAlert({ type: 'donate', name: 'Leo',  amount: 50,  currency: 'USD',
            message: 'Díky za skvělý stream, jen tak dál!' });

// Donations + Sub Goal widget
__dsw.testDonate(200, 'Honza', 'CZK');
__dsw.testSub(5);
__dsw.reset();        // wipe today's data
__dsw.state();        // inspect current state
```

## Customization

- **Alert colors** — edit the `PALETTES` constant in the alert widget's inline JS (3 hex colors per type: deep → mid → bright accent)
- **Sub goal / accent color** — change via SE Fields tab in the donations widget (or the defaults at the top of its `<script>`)
- **Animation speed** — `OPEN_MS`, `CLOSE_MS`, `TICKER_SPEED` near the top of the alert controller script
- **Follower cooldown** — `COOLDOWN_MS` in the alert widget (default 30 min per username)

## Browser / Runtime Requirements

- Modern Chromium (OBS Browser Source ships with one). Uses WebGL, CSS `clip-path round`, CSS variables, ES2020.
- Network access for CDN dependencies at load time: [unpkg.com](https://unpkg.com) (Three.js 0.170) and [Google Fonts](https://fonts.google.com) (Inter).

## Files

```
live-widgets/
├── Alerts/
│   └── stream-alert-banner.html       ← follower/sub/donate alert banner
├── Donations&Subs/
│   └── donations-subs-widget.html     ← top donations + sub goal panel
├── CLAUDE.md                          ← architecture notes (for AI-assisted dev)
└── README.md                          ← this file
```

## License

MIT — use freely for your streams, modify, remix. Not affiliated with StreamElements, Twitch, Kick or YouTube. Three.js is MIT-licensed by its own authors.
