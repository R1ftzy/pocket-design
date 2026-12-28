# Pocket design language

A complete reference for reusing Pocket's frontend design in other projects.

- **Source:** `~/sync/pocket-repo`, commit `57a43f3` (2026-12-28). `public/` is identical to the live copy in `~/sync/pocket`.
- **How it was made:** `app.css` and `theme.js` read in full; the UI parts of `app.js`, `more.js`, `term.js`, `share.js` and `server.mjs` read by section. Token values, contrast, sizes and the tab-bar haptics were then measured in headless Chromium at 390×844.
- **Screenshots:** `shots/`, made with invented chats.
- **Not tested on a real device:** how haptics feel, real frame rate, iOS behaviour. Those parts come from the code.
- `function()` names point to the source, so you can search for them. "Why" notes come from the code comments unless marked *(my reading)*.

## Contents

1. [The design in one page](#1-the-design-in-one-page)
2. [Philosophy](#2-philosophy)
3. [Architecture that makes the design possible](#3-architecture-that-makes-the-design-possible)
4. [Theme language](#4-theme-language)
5. [Typography](#5-typography)
6. [Spacing, layout and layers](#6-spacing-layout-and-layers)
7. [Shape language](#7-shape-language)
8. [Surfaces, glass and shades](#8-surfaces-glass-and-shades)
9. [Iconography and the mascot](#9-iconography-and-the-mascot)
10. [Motion language](#10-motion-language)
11. [Transition catalogue](#11-transition-catalogue)
12. [Gestures](#12-gestures)
13. [Haptics](#13-haptics)
14. [Feedback, status and notifications](#14-feedback-status-and-notifications)
15. [UX language](#15-ux-language)
16. [Words](#16-words)
17. [Component catalogue](#17-component-catalogue)
18. [Signature pieces in detail](#18-signature-pieces-in-detail)
19. [Customisation](#19-customisation)
20. [Optimisations](#20-optimisations)
21. [Keyboard, viewport and platform fixes](#21-keyboard-viewport-and-platform-fixes)
22. [Accessibility](#22-accessibility)
23. [Problems not to copy](#23-problems-not-to-copy)
24. [Starter kit](#24-starter-kit)
25. [Porting guide and checklist](#25-porting-guide-and-checklist)
26. [Appendix: settings keys and source map](#26-appendix-settings-keys-and-source-map)

---

## 1. The design in one page

| Dark | Light | Glass | Settings |
|---|---|---|---|
| ![Home, dark](shots/home-dark.png) | ![Home, light](shots/home-light.png) | ![Home, glass](shots/home-glass.png) | ![Settings](shots/settings-dark.png) |

If you copy only ten things, copy these:

1. **Quiet neutral surfaces and one accent.** The accent means "selected", "on", "progress", "needs you" or "primary action". Large areas stay neutral.
2. **Depth by tone, not by lines.** In the Modern style, cards have no visible border. They are a slightly different tone from the page.
3. **Big soft radii in a family:** 28 for tiles, 20–22 for cards and buttons, 14 for small controls, full circles for icon buttons.
4. **Cut pipes and slices.** Related controls are one shape cut by a 4–5px gap. Outer corners stay at 28px, inner corners are 9px.
5. **Two curves.** `cubic-bezier(.32,.72,0,1)` moves big things. A spring with about 16 % overshoot is for small things you touch.
6. **Objects turn into each other.** A panel grows out of the message bar, header buttons split into tool pills, one panel splits into many cards.
7. **The finger leads.** During a drag there is no transition. On release, velocity or distance decides.
8. **Haptics mirror the picture.** A light notch while sliding, a stronger click when a value snaps, a double tick when work ends.
9. **Everything can be themed live** through CSS variables on `<html>`, set before the first paint.
10. **Nothing moves without a reason.** Endless effects rest after 8 seconds without input. Battery saver removes all blur.

## 2. Philosophy

**A phone app that also works on a laptop.** The phone layout is one-handed: message bar and tabs at the bottom, sheets from below, 44px targets. From 1000px it becomes a denser mouse layout with permanent sidebars, 36–38px controls and hover states. It is a second layout, not a stretched first one.

**Content is calm, controls are playful.** The chat is plain text without assistant bubbles. Personality lives in settings, stats, the mascot and the transitions. Reading is never decorated.

**The interface is one physical thing.** Panels do not appear from nowhere. Each has an origin and returns to it: the model picker is the message bar grown taller, and a new terminal opens out of the + button.

**Show the state on the control.** The usage tile is the usage meter. The corner tile is a live preview of the background. A cost row's fill is its share of the cost. You often do not need to open a page to learn something.

**Tap does it, hold explains it.** A tap performs the common action. Holding the same object opens its settings. This keeps the surface small without hiding power.

**Do not disturb what someone is reading or holding.** Text keeps its place when steps above it open or close. A slider in your hand is never redrawn. A "Show less" button stays under your finger after the list shrinks.

**Honest states.** The UI says when a page is out of date, a font is missing, a message may not have been sent, or a phone may be blocking vibration. It does not fake success.

**User choice beats designer taste.** Three design styles, 11 colour themes, a colour mixer, fonts, sizes, glass sliders, motion and battery controls. The defaults are strong enough that none are needed.

**Restraint is a performance feature.** Many visual decisions, such as clip-path reveals, transform-only drags and resting lights, exist because glass is expensive to redraw.

## 3. Architecture that makes the design possible

No framework and no build step. About 480 KB of plain source in `public/`.

| File | Role |
|---|---|
| `index.html` | A fixed skeleton: drawer, header, scroll area, message bar, tabs, two `<dialog>`s, toast, banners |
| `theme.js` | Runs **blocking in `<head>`**, before the page is drawn. Computes the palette, fonts and background and sets CSS variables |
| `app.css` | All styles. Later sections override earlier ones |
| `app.js` | Chat, home, list, sheets, settings, haptics, composer |
| `more.js` | Views, panel transitions, terminals, stats, tab bar, gestures, frame rate, battery saver |
| `term.html/js` | The terminal in an iframe; reads its colours from the parent |
| `share.js` | Loaded only when needed; makes a standalone page |
| `sw.js` | Push notifications |

### State lives in attributes on `<html>` and `<body>`

JavaScript changes a class or attribute. CSS decides how it looks.

| On `<html>` | Meaning |
|---|---|
| `data-theme` = `light` `dark` `oled` | Brightness |
| `data-style` = `app` `claude` `r1ytm` | Design: Modern, Classic, r1ytm |
| `data-pic` | Modern with an own background |
| `data-glass` | Glass is on in Modern |
| `data-sbar` = `shadow` `glass` `clear` | Phone status bar treatment |
| `.mob` | Style that has the phone app layout (Modern, r1ytm) |
| `.still` | No motion |
| `.saver` | Battery saver |
| `.slim` `.centre` `.notabs` `.nopin` `.noshade` | Layout choices |
| `.booting` `.booted` | Page hidden, then fading in |

| On `<body>` | Meaning |
|---|---|
| `data-view` = `chat` `term` `stats` | Main view |
| `.side` `.files` `.docked` | Drawer, files, bar panel open |
| `.drag` | A finger is moving something: transitions off |
| `.grown` `.capped` | A panel covers the chat; the header became tools |
| `.vk` `.kb` | On-screen keyboard (two mechanisms, see 21) |
| `.calm` | Endless lights are resting |

### Two helpers carry the UI

- `el(tag, props, ...children)` builds DOM nodes. `null` children are skipped.
- `fill(box, newChildren)` and `morph(old, new)` are a small DOM diff. They change only what differs, **because rebuilding makes glass and pictures flicker**. Any reactive framework gives you this. With plain JS you need it.

## 4. Theme language

### 4.1 The three styles

| | Modern (`app`, default) | Classic (`claude`) | r1ytm |
|---|---|---|---|
| Feel | Phone app, tonal, very round | Warm paper, outlined cards | Dark music-player glass |
| Separation | Tone | 1px line | Blur and light edge |
| Page | `#fff` / `#1a1a19` | `#faf9f5` / `#262624` | Theme colour with glows |
| Default accent | Clay | Clay | Coral |
| Interface font | Inter | System | Inter |
| Reply font | Inter | System serif | Inter |
| `--R` / `--r` / `--s` | 26 / 20 / 14 | 20 / 16 / 10 | 22 / 18 / 10 |
| Light mode | Yes | Yes | No, always dark |

`--R` is for large containers, `--r` for cards and `--s` for small controls. In r1ytm the user can change `--R` from 6 to 30.

### 4.2 Colour tokens

Few tokens, each with one job. Values were measured in the running page.

| Token | Job | Modern light | Modern dark | Classic light | Classic dark |
|---|---|---|---|---|---|
| `--bg` | Page | `#ffffff` | `#1a1a19` | `#faf9f5` | `#262624` |
| `--side` | Sidebar, quiet tile, code block | `#f3f3f1` | `#121211` | `#f2f0e8` | `#1f1e1d` |
| `--card` | Raised surface, message bar | `#ffffff` | `#272725` | `#ffffff` | `#30302e` |
| `--ink` | Text | `#1f1e1c` | `#f4f4f2` | `#1f1e1c` | `#f3f1ea` |
| `--dim` | Secondary text, idle icons | `#6d6d69` | `#a9a9a4` | `#6b6962` | `#aaa79c` |
| `--line` | Hairlines, off state | `#e6e6e2` | `#363633` | `#dedbd0` | `#45443f` |
| `--user` | Your message, inline code, tracks | `#e6eff9` | `#2b3644` | `#ece9de` | `#171716` |
| `--acc` | Accent | `#b9522f` | `#d97a55` | `#b9522f` | `#d97a55` |
| `--on` | Text on the accent | `#ffffff` | `#141013` | `#ffffff` | `#141013` |
| `--red` | Errors, danger | `#a8322b` | `#f0958c` | `#a8322b` | `#f0958c` |

Also: `--green`, `--gb`, `--rb` for diffs, and `--pop` for dialogs and banners (equal to `--bg` by default).

Two details worth keeping:

- In **dark Modern**, `--side` is *darker* than the page. Quiet tiles are sunk in and the message bar is raised. In **light Modern**, `--side` is a light grey on white. Same roles, opposite direction.
- The user bubble is a cool blue in an otherwise neutral, warm palette. It separates "you" from everything else without using the accent.

### 4.3 Colour themes

Each theme has two accents: a **deep one for light mode** and a **pastel for dark mode**. The same hue at the same lightness cannot work on both.

| Key | Name | Accent, light | Accent, dark | Tint | r1ytm page |
|---|---|---|---|---|---|
| `clay` | Clay | `#b9522f` | `#d97a55` | none | `#100d0b` |
| `coral` | r1ytm coral | `#b83a44` | `#ff9c9c` | `#fa586a` | `#0c0a0c` |
| `ember` | Ember | `#a8541c` | `#ffc08a` | `#ff5e3a` | `#0a0303` |
| `sunset` | Sunset | `#80651a` | `#fae48c` | `#ff9500` | `#120814` |
| `forest` | Forest | `#2f7a48` | `#a3e6b0` | `#3f9a63` | `#060d09` |
| `aurora` | Aurora | `#1f757f` | `#95e2ea` | `#00c7be` | `#04060d` |
| `ocean` | Ocean | `#2f69b5` | `#9ccaff` | `#3d7bd9` | `#060b16` |
| `violet` | Violet | `#5f55c4` | `#b7b3ff` | `#7a5cff` | `#0a0814` |
| `nebula` | Nebula | `#8a45ac` | `#dbb0fa` | `#c45cd6` | `#04030c` |
| `candy` | Candy | `#b03a72` | `#ffb0d5` | `#ff6ec7` | `#1a0f1f` |
| `graphite` | Graphite | `#3f4148` | `#d3d5dc` | `#808592` | `#0a0a0c` |

Each also has four glow colours for the r1ytm background (`COLOURS` in `theme.js`). The order is a pastel rainbow, so the dots in Settings form a colour band.

### 4.4 How a tint colours the whole page

A theme does not only swap the accent. Its tint is mixed into every surface in **OKLab**, in small amounts:

| Token | Light: tint % into | Dark: tint % into |
|---|---|---|
| `--bg` | 4 % into `#fcfcfc` | 9 % into `#1f1f21` |
| `--side` | 8 % into `#f6f6f6` | 8 % into `#18181a` |
| `--card` | 1 % into `#fff` | 10 % into `#2a2a2d` |
| `--user` | 13 % into `#efefef` | 9 % into `#121214` |
| `--line` | 16 % into `#dcdcdc` | 16 % into `#434348` |

Rule: the **smaller or thinner** the element, the more tint it can carry. Clay has no tint and uses the hand-picked neutrals.

**OLED ("Pure black"):** `--bg` and `--side` `#000`, `--card` `#0f0f0e`, `--user` `#1b1b19`, `--line` `#2e2d2a`. The tint is ignored.

### 4.5 Computed colours

- **Text on the accent:** relative luminance above `0.19` gives `#141013`, otherwise `#fff` (`onIt()`).
- **An own shade** builds a full theme from one colour: page `hsl(h, .4, .045)` and three more glows at hue +40, hue −40 (+320) and the same hue but darker.
- **Washes instead of new tokens.** Most tonal fills are the text colour at low strength, so they adapt to every theme:

```css
background: color-mix(in srgb, var(--ink) 9%, transparent);
```

| Strength of ink | Used for |
|---|---|
| 6–7 % | Settings card, search field, hover in lists |
| 8–9 % | Settings tile, hover on controls, bar slices |
| 10–14 % | Selected row, ring track, pressed chip, glass edge |
| 16–20 % | Segment highlight, slider fill |
| 26–28 % | Drag handle, dashed placeholder |

Accent washes: 20 % for a working block, 34 % for a "hot" fill, 38 → 12 % for the hero gradient, 45 % for a disabled primary button.

### 4.6 Project colours

- Without a picture: `oklch(.62 .12 h / .15)`, hue `12 + i × 137.5°`. The golden angle keeps neighbours far apart.
- With a background picture: `readTints()` takes 56px-wide pixels, clusters them in OKLab (12 groups, 8 rounds), keeps vivid groups that differ, and orders them so neighbours contrast. Lightness is clamped to .46–.76 and chroma to .035–.16. When the colours run out it reuses them lighter, then darker.
- Each project's place is stored (`projSeats`), so it keeps its colour when the list is reordered.
- Selected row: the same colour with alpha + .22.

### 4.7 Measured contrast

| | Text on page | Dim on page | Accent on page | Text on accent |
|---|---|---|---|---|
| Modern light | 16.66 | 5.20 | 4.87 | 4.87 |
| Modern dark | 15.82 | 7.38 | 5.69 | 6.17 |
| Classic light | 15.81 | 5.22 | 4.62 | 4.87 |
| Classic dark | 13.41 | 6.29 | 4.96 | 6.17 |

Over all 11 themes in Modern, the lowest values were: accent on page 4.87, text on accent 4.87, dim on page 4.83. All pass WCAG AA for normal text (4.5). Not covered: glass over a user's picture, and own colours, which have no contrast guard.

## 5. Typography

### Families

| Slot | Variable | Modern | Classic |
|---|---|---|---|
| Interface | `--sans` | Inter, then system | `system-ui, -apple-system, Roboto, sans-serif` |
| Replies | `--serif` | Inter, then system | `ui-serif, "Iowan Old Style", "Noto Serif", Georgia, serif` |
| Code | `--mono` | `ui-monospace, "Roboto Mono", Menlo, monospace` | Same |

`--serif` means "reading font", not "a serif". In Modern it holds Inter. Page titles (the greeting, "Stats") name the serif stack directly. **One serif headline per page** is the only editorial touch in Modern.

Inter, Manrope, Space Grotesk, Newsreader and JetBrains Mono ship as variable woff2 with `font-display: swap`.

### Scale

| Role | Size / line | Weight |
|---|---|---|
| Hero number (today's cost) | `clamp(32px, 10.5vw, 44px)` / 1.15, −.02em | 700 |
| Count inside a large shape | 34 / 1.05 | 700 |
| Greeting | 32, or 26 on short wide windows | 400 serif |
| Page title | 30 / 1.2 | 400 serif |
| Settings sheet title, "Look" | 20 | 700 |
| Closed project tile | 18 / 1.2 | 620 |
| Reply text | 17 / 1.6 | 400 |
| Sheet title | 17 | 600 |
| Body, inputs, your message | 16 / 1.5 | 400 |
| Row title | 15 | 500 |
| Tile label, chip row | 14 | 500–600 |
| Section label | 13, `--dim` | 600 |
| Secondary line | 12.5–13, `--dim` | 400 |
| Time, axis, strip label | 11.5–12 | 400–500 |
| Code | 13 / 1.5 mono | 400 |

### Rules

- **Two-line row:** title in `--ink`, then a `--dim` line about 2px smaller. This one pattern covers most of the app.
- Hierarchy comes from **weight and dimness before size**.
- Numbers that change or align use `font-variant-numeric: tabular-nums`.
- Section labels are small, grey and in sentence case. There are no capitals or wide tracking.
- Inputs are never under 16px, so iOS does not zoom.
- One-line labels use ellipsis. User content uses `overflow-wrap: anywhere`. Project names get a `<wbr>` after `-`, `_` and `.`.
- `text-wrap: balance` on the greeting.

### Scaling

`--tz` scales reply and prompt text and `--cz` scales code, both `.94/.9 · 1 · 1.15 · 1.3`. "Interface size" sets `zoom` on `<html>` and mirrors it in `--uz`. Because of zoom, viewport heights must be divided: `calc(100dvh / var(--uz, 1))`. JavaScript that mixes `getBoundingClientRect()` with CSS pixels divides by `currentCSSZoom`.

## 6. Spacing, layout and layers

### Two spacing variables

```css
:root { --g: 12px; --i: 12px }
```

**Boxes start at `--g` from the edge. Text inside them starts at `--g + --i`.** Loose text on the page also starts at `--g + --i`, so text lines up with text everywhere, whether or not it is in a box.

Common gaps: 4–6 between slices, 8 between buttons, 10 between tiles, 12 between icon and text, 20 between home sections, 24 above a prompt.

### Sizes

| Thing | Size |
|---|---|
| Icon button | 44×44 on phones, 36–38 on wide screens |
| Buttons, inputs, list rows | 44 high minimum |
| Home row | 56 high minimum |
| Slim message bar | 366×54, radius 28 (measured at 390 wide) |
| Tab button | 70×44, in a 54px bar plus safe area |
| Tool pill | 68 high, radius 24 |
| Settings tile icon | 22 |
| Line icon | 22, stroke 1.8 |
| Drawer | `min(86vw, 340px)`; 300 or 340 on wide screens |
| Chat column | 680 / **820** / 1040 / full |
| Settings sheet | up to 480×746 on a phone, 880×680 on wide screens |

### Breakpoints

| Query | Effect |
|---|---|
| `max-width: 999px` | Phone app: tabs, push drawer, panels grown from the bar |
| `min-width: 1000px` | Fixed left sidebar, mouse density, centred dialogs |
| `min-width: 1200px` | Files can sit beside the chat |
| `min-width: 700px` | Two-column home and stats |
| `min-width: 700px and max-height: 920px` | Tighter home so it fits without scrolling |
| `hover: hover` | Hover states only here |
| `@container` on the settings pane | Tile measures shrink at 335, 318 and 300 wide, and at 540 and 470 high |

If chat, list and files do not all fit, the chat list steps aside until files close, unless you bring it back (`room()`). The chat is never squeezed.

### Layers

| Level | What |
|---|---|
| −1 | Background picture or glows |
| 0 | Drawer, under the page in the plain phone layout |
| 1 | Page, content shades |
| 2 | Message bar, stuck prompt |
| 3 | Header, tabs |
| 4–5 | Scrim, drawer, files |
| 6–7 | Grown panels, tool pills, ghost |
| 20–30 | Status bar layer, tab popover, upload bar |
| Top layer | `<dialog>`, and toast and banners as `popover="manual"`, so they also show over dialogs |

## 7. Shape language

Pocket mixes **rounded rectangles** for structure with **soft Material-style shapes** for meaning.

### 7.1 Radius family

| Radius | Used for |
|---|---|
| 34 | Settings sheet |
| 30 | Other phone sheets (top corners) |
| 28 | Tiles, message bar, phone panels |
| 26 | Terminal name pills |
| 24 | Tool pills, tab popover, wheel |
| 22 | Your message, primary buttons, settings cards, project heads |
| 20 | Cards, toast, segment highlight |
| 14 | Small controls in Modern, effort slider |
| 7–9 | **Inner** corners where a shape is cut |
| 50 % | Icon buttons, send button, dots, round tiles |

**Keep nested corners parallel:** inner radius ≈ outer radius − padding. The settings tile is 28 with 8px padding, and the highlight inside it is 20. Use fixed values, not `999px`, for anything whose text can wrap.

### 7.2 Cut pipes

One pill, cut in two by a 5px gap. The outer corners are 28 and the corners at the cut are 9. It says "these belong together but do different things".

```css
.pipe  { display:flex; gap:5px }
.pipe > :first-child { border-radius:28px 9px 9px 28px }
.pipe > :last-child  { border-radius:9px 28px 28px 9px }
```

Used for Alerts (left opens the page, right is the choice), Git rows (name | counts) and load | uptime.

### 7.3 Slices

The same idea, vertical. A group is one block cut by 3–4px gaps. The first child has 28px top corners, the last has 28px bottom corners, and all others are 9px. Used for cost lists, the hero block in Stats and open projects (22 outer, 7 inner).

### 7.4 The corner cut

The "Look" tile bends around the round Dark button like an inverse corner. It is a `clip-path: path()` computed from the tile's size (`cornerTile()`): 28 outer radius, the button's radius + 10 for the bite, and `20 × k` for the two joins. It is one hero shape per page, not a pattern to repeat.

### 7.5 Meaningful shapes

Every shape is a `clip-path: polygon()` with **exactly 96 points**, starting at the same angle. Equal point counts let any shape morph into any other with a plain CSS transition.

| Shape | Meaning |
|---|---|
| `cookie9` | Changed files; colour swatches |
| `cookie12` | A total or summary |
| `cookie6` | One changed file |
| `pent` / `pentdn` | Point up: push. Point down: pull |
| `sunny` | New: unread badge, new file. Also the pressed and selected form |
| `clover8` | All clean (with a check mark) |
| `gem` | Deleted |
| `oval` | Renamed |

The shape is on `::before`. The content sits above it and **stays upright while the shape turns**. Pressing a button morphs its shape to `sunny`. Hero cookies rotate once in 48 s.

The three cookies follow a simple formula. I compared it with the source polygons: the largest error was 0.12 % of the box.

```js
// k bumps, a = depth. cookie6: .039, cookie9: .0285, cookie12: .022
const cookie = (k, a) => 'polygon(' + Array.from({ length: 96 }, (_, j) => {
  const t = 2 * Math.PI * j / 96, r = 50 - 100 * a + 100 * a * Math.cos(k * t)
  return `${(50 + r * Math.sin(t)).toFixed(1)}% ${(50 - r * Math.cos(t)).toFixed(1)}%`
}).join() + ')'
```

Copy the other shapes from the `:root{--m-cookie6:…}` line in `app.css`.

### 7.6 Data as shape

- **Row fill:** the background of the row is the bar (`.sf`, width = share).
- **Ring:** `conic-gradient` with a radial mask. Red from 80 % for usage and from 90 % for the machine.
- **Orbs:** size grows with the square root of cost, `49 + 25 × √(x / max)` px. The base of 49 keeps text readable, so area is only roughly proportional.
- **Bars:** at most 26 wide, 4px top corners, 45 % opacity. The current one is 100 %.

## 8. Surfaces, glass and shades

### Tonal surface (default)

No border and no shadow. Light mode gives the message bar one soft shadow: `0 2px 14px rgb(0 0 0/.06)`. Only things that float get real shadows:

| Element | Shadow |
|---|---|
| Banner | `0 12px 40px rgb(0 0 0/.3)` |
| Toast | `0 10px 34px rgb(0 0 0/.28)` |
| Tab popover | `0 12px 44px rgb(0 0 0/.22)` |
| Settings sheet | `0 20px 60px rgb(0 0 0/.4)` |

### Glass recipe

```css
.glass {
  background: color-mix(in srgb, var(--gl) calc(var(--ga) - 6%), transparent);
  backdrop-filter: blur(var(--gb)) saturate(var(--gs)) brightness(1.12);  /* brightness in dark only */
  box-shadow: inset 0 1px 0 color-mix(in srgb, #fff var(--gr), transparent);
  border: 1px solid color-mix(in srgb, var(--ink) 12%, transparent);
}
```

| Variable | Default | Range | Meaning |
|---|---|---|---|
| `--ga` | 50 % | 10–95 | Opacity |
| `--gb` | 28px | 0–60 | Blur |
| `--gs` | 200 % | 100–240 | Colour boost |
| `--gr` | 8 % | 0–40 | Light on the top edge |
| `--gl` | dark `#484a54`, OLED `#3c3d46`, light `#fff` | own colour | Glass colour |

What makes it work:

- The glass colour is **lighter than a black page**. Otherwise dark glass is invisible.
- **Two strengths:** `--fr` for bars and cards, `--fp` (12 % denser) for panels with a lot of text. Light mode adds about 14 % more.
- **Everything on glass is a wash** of the text colour, not another glass layer. Cards inside dialogs explicitly turn blur off. Do not nest blur.
- The 1px inset light on top gives the edge.
- Glass turns on by itself when you choose your own background, and can be switched separately.

### Background layer

One fixed element at `z-index: -1`: a picture, a flat colour, or radial-gradient glows sized in `vmax`. A veil in the **page's own colour** lies over it. In dark mode with a picture, its opacity is `.16 + dim × .7`; in light mode it is `.4 + dim × .55`. Light text backgrounds need more veil, and it never goes to zero.

### Shades

Content does not end at a bar. It melts away under the header and behind the message bar:

- Plain: a gradient from `--bg` to transparent.
- Glass: 16px blur with a `mask` gradient, so the *blur itself* fades out.
- The top shade appears only after 6px of scroll.
- On wide screens the shade runs the full width and uses more gradient stops, so there is no visible line.

## 9. Iconography and the mascot

- **Line icons:** 24 grid, `stroke-width: 1.8`, round caps and joins, `currentColor`, no fill. The active tab's stroke is 2.3. Most icons are one path string passed to `icon(d)`.
- **Settings icons:** Phosphor duotone (MIT), 256 grid, filled. The soft layer has 24 % opacity and becomes 100 % when the tile is on. **The icon fills in when the switch turns on.**
- **Rule:** line icons for navigation and actions, duotone icons for tiles with a state.
- Icon-only buttons always have an `aria-label`.
- **App icon:** a pixel-art pocket, no background, centred by visual weight. Its URL has a version so phones notice a change.

**The mascot (Clawd)** is an SVG made of rectangles on an 18-wide grid with `shape-rendering: crispEdges`. It replaces spinners:

| Pose | State | Motion |
|---|---|---|
| `type` | Working | Bobs, taps on a laptop |
| `stand` | Thinking, idle, greeting | Breathes, looks around, blinks |
| `wave` | Needs an answer | Waves, hops |

It uses `steps(1)`, so it jumps in whole poses like pixel art, unlike the smooth UI. All copies share the clock through `--t: -<Date.now() % 60000>ms`, so a redraw does not restart the movement. Clawd belongs to Anthropic. **Use your own mascot in other projects**, but keep the three-state idea.

## 10. Motion language

### Curves

| Name | Value | Use for |
|---|---|---|
| `--soft` | `cubic-bezier(.32,.72,0,1)` | Large moves: drawer, sheets, panels, morphs |
| `--ease` | `cubic-bezier(.2,.8,.2,1)` | Small entrances, toggles, height changes |
| `--spring` | `linear(…)`, peak 1.163 | Press release, popovers, tiles, shapes, drops |
| Keyboard | `cubic-bezier(.2,.7,.1,1)` | Things that ride on the keyboard |
| Colour flow | `cubic-bezier(.4,0,.2,1)` | Theme colour change |

The spring in full:

```css
--spring: linear(0,.009,.035 2.1%,.141,.281 6.7%,.723 12.9%,.938 16.7%,1.017,1.077,1.121,
  1.149 24.3%,1.159,1.163,1.161,1.154 29.9%,1.129 32.8%,1.051 39.6%,1.017 43.1%,.991,.977 51%,
  .974 53.8%,.975 57.1%,.997 69.8%,1.003 76.9%,1.004 83.8%,1);
```

It overshoots by about 16 % and settles after one small bounce. Do not use it for full-width panels or for text.

### Durations

| Range | For |
|---|---|
| 90–180 ms | Leaving, fading out, press down |
| 200–260 ms | Small elements, colour, keyboard ride |
| 280–350 ms | Cards, dialogs, bar height, segment highlight |
| 400–480 ms | Full panels, drawer, header and card morphs |
| 500–600 ms | Springs, shapes, growing bars |

### Rules

1. **Out is faster than in.** View: out 170 ms, in 240 ms after a 50 ms delay. Panel: open 420, close 340.
2. **Contents fade later than their container.** The box moves first. Its content stays invisible for the first 22–30 %, then fades in, so nothing looks stretched.
3. **Fades are linear, moves are curved.**
4. **Entrances are short:** 10px rise, 12px toast, 16px project row, 24px dialog. Your own sent message travels furthest: 70px, from the bar's corner.
5. **Press down is quick, release springs back.**
6. **Stagger is small and capped:** 30–38 ms per item, at most about 12 steps.
7. **Animate `transform`, `opacity`, `clip-path`.** Height is animated only for the message bar and small disclosures.
8. **Animations can be interrupted.** Starting a new one cancels the old one, and a new drag or segment starts from where the highlight *is* on screen.
9. **Every JS animation checks `still()`** and then goes straight to the end state. The CSS side is one rule: `.still * { animation:none!important; transition:none!important }`.

### Press scales

| Element | Scale |
|---|---|
| Rows, wide items | .985 |
| Stats tiles | .97 |
| Settings tiles | .96 |
| Buttons, chips | .95 |
| Pills, round Dark button | .94 |
| Own round button | .90 |
| Tab | .88 |
| Colour dot | .85 |

**The smaller the object, the more it shrinks.** The visible movement in pixels stays similar.

## 11. Transition catalogue

| Moment | What happens | Time | Source |
|---|---|---|---|
| Page opens | Hidden until fonts, background and chats are ready (never more than 1.6 s), then one fade | 420 | `showPage`, `.booted` |
| Change view | Old view fades in place; new one fades in and scales from .975 | 170 / 240+340 | `show()`, `.come`, `.leave` |
| Long chat returns | Fade only. Scaling would redraw every message | 240 | `#scroll.come` |
| Open Files or terminal | Panel is revealed by `clip-path: inset()` upwards from the message bar's height | 420 | `panel()` |
| Close it | Same clip back into the bar, then the bar's contents fade in | 340 | `panel()` |
| Files ↔ terminal | The glass stays; old content moves −14px and fades, new comes from 22px | 130 / 300 | `panel()` |
| Header → tools | Each new button starts as the nearest old one and grows into place | 440 | `tops()` |
| Panel → Stats | The panel **splits into the cards**. Cards start edge to edge, then gaps open | 480 | `splitTo()` |
| Stats → panel | The cards join back into one panel | 400–460 | `joinTo()` |
| Panel in the bar | Bar grows; its buttons glide to new places; parts that leave fade as ghosts | 350 | `flow()`, `glide()` |
| Bar becomes slim | Same mechanism | 350 | `slim()` |
| Drawer | Page moves right by the drawer width; drawer follows from −24 % with a fade (plain) or as one piece (glass) | 420 | `.side` |
| Sheet | Slides up its full height | 450 | `@keyframes up` |
| Settings sub-page | New page fades and moves 56px, up going in and down going back | 260 | `drawPage()` |
| Settings page, wide | Old content fades out, then new rises | 90 / 300 | `drawPage()` |
| Pick a colour theme | View Transition: the page is recoloured once and a picture of the old one fades out | 300 | `look()`, `.flow` |
| Segment | Highlight slides, and changes width where words differ | 350 | `segment()` |
| New terminal | + turns 90° and a sheet opens out of it into the page | 440 | `popTerm()` |
| Close terminal | Neighbour slides in, then its pill shrinks to nothing | 300 | `leave()` |
| Open project | Tile grows into a full-width head (FLIP); chats drop in one by one | 420 / 500 | `moved()`, `pdrop` |
| Send | Message flies up from the bar | 500 | `.sent` |
| Reply streams | New words fade in; words keep the fade time they have already had | 420 | `fresh()` |
| Stats bars | Grow from the baseline with a spring, left to right | 600 | `barup` |

### The five techniques to reuse

1. **Clip reveal.** The panel has its final size from the start and only the visible part changes. Nothing inside is laid out again. Round the clip with the origin's radius.
2. **FLIP by hand.** Read positions, change the DOM, read again, animate from old to new. Used for the bar, the list and the header.
3. **Nearest-partner morph.** With *m* old and *n* new buttons, new button *i* starts at old button `round(i × (m−1)/(n−1))`. For one or two buttons: the first and the last.
4. **Shared material.** If two panels occupy the same place, keep the surface and change only the contents.
5. **Real parent and child motion.** The surface moves and the contents fade separately. Scaling text along with a card looks cheap.

## 12. Gestures

| Gesture | Where | Result |
|---|---|---|
| Swipe right | Any page | Opens the chat list, following the finger |
| Swipe left | Chat list open | Closes it |
| Pull down | Sheets (when scrolled to the top), panel handle or a list at its start | Closes |
| Swipe across tabs | Tab bar | Next or previous tab (60px or more) |
| Swipe | Terminal page or its names | Moves the carousel; both parts move together |
| Drag | Segments, thick slider, effort bar | Continuous, snaps |
| Slide after hold | Colour dots | Mixes a shade |
| Hold | See below | Opens settings or recents |

**Intent.** Nothing moves for the first 10px. Horizontal wins only if `|dx| > 1.4 × |dy|`. Two fingers cancel. An element that scrolls sideways, a slider or a text field keeps its own swipe.

**Follow.** `.drag` removes transitions. Positions are written once per animation frame, and only to a few layers.

**Decide on release:**

| Object | Velocity (px/ms) | or distance |
|---|---|---|
| Drawer | > .4 | > 50 % |
| Sheet | > .5 | > 35 % of its height |
| Settings sheet | > .5 and at least 24px | > 110px |
| Panel | > .5 | > 30 % |
| Terminal carousel | > .35 | > 28 % of a page |

If it is not enough, a sheet springs back (350 ms). A carousel resists at its ends: the finger moves four times as far as the page.

**Hold times.** 280 ms for colour dots, 420 for tiles and tabs, 460 for projects, 480 for own buttons. The hold is cancelled after 4–12px of movement. After a hold, **the release is swallowed**, so it does not press whatever appeared under the finger. `contextmenu` is prevented, and `-webkit-touch-callout` and `user-select` are off on these elements.

**Back.** Settings add steps to the browser history, so Android's back gesture goes: sub-page → settings → page.

## 13. Haptics

Off by default. Turning it on answers with a pattern at once. All calls go through `buzz(pattern, soft)`.

### Vocabulary

| Base (ms) | Meaning | Where |
|---|---|---|
| `5` soft | One notch of a ratchet | While any slider moves |
| `10` | Light selection | Tabs, period, colour swatch |
| `12` | Wheel item passes the centre | Model wheel |
| `16` | Tap | Every button, link and summary; send; mic starts |
| `20`, `22`, `30` | Hold recognised | Project, own button, settings tile |
| `42` | **Snap**: a value clicked into place | Segments, sliders |
| `60` | Needs you | A permission or question card arrives |
| `[12, 80, 24]` | Done | Claude finishes in the open chat |
| `[18, 60, 18]` | Confirmation | Haptics turned on, strength changed |

### Rules

- **Strength stretches pulses, not pauses:** light ×1, medium ×1.9 (default), strong ×3.2. Small motors need longer pulses before you feel them.
- **Soft ticks never interrupt a stronger one.** After a snap there is a 70 ms gap, otherwise 14 ms. The comment describes the goal as "trrrr, not one long hum".
- **Ratchets are finer than values.** A segment has 18 notches, a thick slider 24 and the effort bar 28, plus a strong snap at each real step. You feel the material and then the choice.
- **One global listener** gives every real tap (`isTrusted`) its tick, so new components have haptics automatically.
- **Only for touch devices:** `navigator.vibrate` exists and `(pointer: coarse)`.
- Apple's WebKit gives web pages no vibration. Pocket then **replaces the Haptics tile** with a third button of your own instead of showing a dead switch.
- There is a 1.5 s test buzz and advice about Do Not Disturb, because phones can block vibration silently.

### Two gaps I found

- **Tabs vibrate twice.** Measured at medium strength: a tab tap calls `vibrate(30)` from the global listener and then `vibrate(19)` from `tap()`. The second call replaces the first. Exclude elements that send their own haptic.
- **The colour melt is silent.** Holding and sliding on the colour dots made no `vibrate` call. A `30` when it melts, notches while sliding and a `42` on release would fit the vocabulary.

## 14. Feedback, status and notifications

### The feedback ladder

Use the lowest step that does the job:

1. **The control itself** changes: press scale, filled icon, moved highlight.
2. **Haptic.**
3. **Text in place:** "Tap again to reset", "Sharing…", a note under the font name.
4. **Toast:** short, above the bar, tap to dismiss. Time = `min(9000, 3000 + 45 × characters)` ms.
5. **Toast with an action:** "notes.md moved to trash · Undo".
6. **Banner** at the top: another chat finished or needs you. 7 s, or 15 s for a question. It pauses under the pointer. At most three, one per chat.
7. **Card above the message bar:** a decision Claude waits for. It stays until answered.
8. **Sheet:** a decision with consequences.
9. **Push notification:** only when you are not looking.

### Status vocabulary

| Signal | Meaning |
|---|---|
| Accent dot | Unread, or running |
| Accent border on a card | Needs you |
| Mascot waving / typing | Needs you / working |
| `sunny` badge with a number | New replies in a closed project |
| Shimmer through "Working…" | Active |
| Light sliding under it | Thinking |
| Bold title | Unread |
| Red | Failed, dangerous, or a limit from 80 % |
| Dashed outline | Empty slot, or a queued message |
| App icon badge | Number of chats waiting |

### Presence-aware notifications

- With Pocket focused, the service worker sends a **banner in the page** instead of a system notification. On Apple, a system notification always shows because Apple requires it.
- "Here" means visible, focused and touched in the last 2 minutes. A page left open on a desk does not silence the phone.
- Notifications are removed once the chat was read or answered on any device.
- Three levels in one segment: **None · Important · All**. "Important" means only when Claude needs you. Sound is a separate setting.

### Connection

Reconnecting shows a thin line under the header. Your text is kept: "Not connected. Your message is still here." Retry waits `min(8 s, 500 ms × 2ⁿ)`. When a phone wakes the page, it pings and reconnects if there is no answer in 2.5 s.

## 15. UX language

**Information order.** Home shows: needs you → working now → usage → continue → folders. The chat list puts waiting and working chats above all projects. Urgent first, then active, then recent.

**Progressive disclosure.**
- The message bar is one line until you use it. Then it shows mode, model and commands.
- Steps of work are one line each. The detail level is a setting: Replies · Steps · Edits · All.
- Lists show a few items and "Show N more". There is never a "Show 1 more", since the button would take the same room as the item.
- A closed project is a tile. An open one takes the whole row.

**The prompt stays while you read.** Your message sticks to the top of its own answer and closes to two lines exactly as fast as you scroll. A tap opens it. You always know which question you are reading the answer to.

**Scroll rules.** Follow new text only if the reader is within 80px of the end. Otherwise show a "down" button.

**Safety scales with risk.**

| Risk | Pattern |
|---|---|
| Can be undone (delete) | Do it at once, offer **Undo** |
| Cosmetic reset | Second tap on the same button within 3 s |
| Would stop work | Sheet. The safe choice is the primary button ("Keep it") |
| Dangerous mode | Sheet that says what can go wrong. It applies to one chat and is never a default |
| Sharing | Risky messages start unselected, and the text says that some may be missed |

**Never lose input.** Drafts are saved per chat on every key. A failed send keeps the text. The page does not reload itself while attachments or a send are pending.

**Preserve context.** Open folders, scroll positions, last terminal, period and settings page are kept. Unchanged content is not redrawn.

**Dead ends are explained or removed.** Unsupported features are hidden (mic, awake, haptics), or a line says how to get them ("On iPhone, notifications work only from the Home Screen…").

**Loading.** Show the last known values, then update them. Prefer a named state ("Reading your chats…") to a spinner. Sheets open at once and then fill.

## 16. Words

- Short, plain, sentence case. No exclamation marks and no "Oops".
- A single short message has **no full stop**: "Copied", "Saved". Two sentences are punctuated.
- **Say what happened, then what to do:** "Not connected. Try again in a moment."
- Buttons are verbs with the result: "Use this folder", "Turn on for this chat", "Keep it". Not "OK" or "Yes".
- A setting is a noun, with at most one line of help that describes the effect: "Keep the prompt in view — Your message stays on top while you read its answer".
- Section titles speak to you: "Needs you", "Working now", "Continue", "Start in a folder".
- Name limits honestly: "What this would cost at API prices. A Claude plan is a fixed price."
- Compact time: now, 5 min, 3 h, 2 d, then a date.
- Secondary facts are joined with ` · `, from most to least urgent.

## 17. Component catalogue

| Component | Class / function | Look | Behaviour |
|---|---|---|---|
| Icon button | `.ic` | 44 square; round tonal in Modern header | .95 press |
| Primary | `.pri` | Accent fill, radius 22 | One per sheet |
| Secondary | `.sec` | Tonal, same size | |
| Mini | `.mini` | Outlined, 36 high, 13px | Inside a settings line |
| Option | `.opt` | Outlined; selected = accent border + 1px inset ring | Radio list with description |
| Switch | `.tog`, `toggle()` | 46×28, 22 knob; the whole row is the target | `role="switch"` |
| Switch tile | `flipTile()` | The tile fills with the accent, icon fills in | Hold opens its page |
| Segment | `segment()` | Tonal track, sliding highlight | Tap or drag |
| Thick slider | `thick()` | 48–60 high tile, its fill is the value, name left, value right | Drag relative, tap jumps, arrow keys |
| Range | `range()` | 4px track, 18px white knob | Applies live |
| Effort bar | `effortBar()` | 44 high, light and sparks | See 18.2 |
| Wheel | `wheel()` | 3 rows of 48, 3D turn | See 18.3 |
| Row | `.row1`, `.hrow` | Title + dim line, optional icon and time | |
| Card | `.hcard`, `.card` | Radius 20, 4px padding around rows with radius 12 | |
| Tile | `.bt`, `.stile` | Radius 28 | |
| Bar panel | `sheet()` from the bar | Title and close button inside the bar | Tap outside, Esc or the same button closes |
| Sheet | `sheet()` | Centred title, handle, stacked buttons | Pull down |
| Ask card | `permission()`, `question()` | Above the bar. Deny · Always allow · **Allow** | "Deny" turns into a text field: "Tell Claude what to do instead" |
| Popover | `.tpop` | Radius 24, springs out of the held tab | `transform-origin` at the finger |
| Toast, banner | `toast()`, `note()` | Inverted pill; card with mascot | Top layer |
| Ring, orb, slice, bars | `ring()`, `orbs()`, `slice()`, `chart()` | See 7.6 | |
| Tool pills | `.pill` | Icon over label, 4 in a row | Take the header's place |
| Upload bar | `#upbar` | Inverted, drops in from the top | Progress and Stop |

**Chat:** your message is a bubble on the right, at most 86 % wide, radius 22. The reply is plain text at full column width. Steps are single dim lines. Actions sit under the last reply only. Code has a tonal block with a text "Copy" button.

| Chat | Model panel | Decision | Files |
|---|---|---|---|
| ![Chat](shots/chat-light.png) | ![Model](shots/model-light.png) | ![Ask](shots/ask-dark.png) | ![Files](shots/files-dark.png) |

## 18. Signature pieces in detail

### 18.1 The melting colour picker

| Rest | 420 ms after touch | Full band |
|---|---|---|
| ![Dots](shots/settings-dark.png) | ![Melting](shots/melt-half.png) | ![Band](shots/melt-full.png) |

Tap a dot to use that theme. Hold one and the dots melt into a continuous band, where you slide to mix a shade.

- **Layout:** 11 dots on two arcs around the Dark button, from 161° over a 128° sweep. Outer dots sit between inner ones. All sizes scale with `k = min(H/296, W/350)`.
- **Liquid:** a canvas at 2/3 resolution. Each pixel uses its 5 nearest drops, joined with a smooth minimum. `m` runs 0 → 1 on a cosine curve, 420 ms out and 360 ms back. Neighbour tables are worked out once, so a frame is cheap.
- **Colour:** OKLab/OKLCH, smoothed along the band so there is no seam and no grey. Deeper towards the button, paler outwards.
- **While sliding,** only the knob and the Dark button are repainted. The whole page takes the colour once, on release, as a 300 ms flow.
- Holding without sliding changes nothing.
- The tables are prepared at idle time 450 ms after Settings opens, or 60 ms after a touch.

Cheaper version: keep the arcs, and on hold cross-fade the dots into a masked `conic-gradient`. You lose the liquid but keep the interaction.

### 18.2 The effort bar

Two variables with different jobs:

- `--p` is where the finger is. It only **moves** finished layers.
- `--l` is the step reached. It only changes the **light**.

Layers from below: gradient fill, moving diagonal stripes, a sheen, nine sparks, step dots and the thumb with two grip lines. Higher effort plays the *same* animations faster (up to 3.75×) through `updatePlaybackRate`, so nothing restarts. At the top step a halo pulses. The label changes with a small rise and says what the step means: "High — For hard problems".

### 18.3 The wheel

Native scrolling with `scroll-snap-type: y mandatory`, not a custom physics engine. Rows turn with `perspective(400px) rotateX(d × −24°)` and fade. The list exists three times, and at rest it jumps silently to the middle copy, so it is endless. The choice counts 160 ms after it stops, and not while a finger rests on it.

### 18.4 The settings "bento"

A 12-column grid with named areas. Row heights are proportions (`292fr 60fr 82fr …`) that **share the sheet's height, so the first page does not need to scroll**. One set of variables controls every tile:

```css
.bento { --gap:10px; --in:16px; --ic:22px; --ig:9px; --cp:15px }
/* gap between tiles · edge to content · icon · icon to word · padding around words in the corner tile */
```

Container queries change only these variables on small phones. Sizes follow how useful something is: the look tile is largest, common switches are medium, rarely used pages are four icons at the bottom.

On wide screens and in the other styles, Settings is a classic two-pane window.

### 18.5 The message bar as origin

The bar is the centre of the phone UI. It is a 54px pill at rest, becomes a composer on focus, and grows into the menu, model and permission panels. Files and terminal open out of it. Because the reserved space (`--foot`) stays at the bar's normal size, **the chat does not jump** when the bar grows over it.

### 18.6 Stats

![Stats](shots/stats-dark.png)

One hero number, a comparison in a cookie ("29 % of a usual day"), period tiles that already contain their totals, and a chart. A tapped bar changes the line above it, so there is no floating tooltip. Every element uses the shapes from section 7.

## 19. Customisation

| Area | Options |
|---|---|
| Design | Modern, Classic, r1ytm |
| Brightness | Auto, Light, Dark, plus Pure black |
| Colour | 11 themes, a mixed shade, and own accent, text, surfaces and page |
| Glass | On/off, opacity, blur, colour boost, edge light, (r1ytm) radius |
| Background | Theme, colour, three glows, picture with dim and blur |
| Fonts | Interface, replies and code separately: default, any Google font, device font, font file |
| Sizes | Text, code, whole interface, chat width |
| Layout | Tab bar, status bar style, fold the list, centre the bar, files left/right/popup |
| Chat | Detail level, sticky prompt, shade behind the header |
| Feel | Haptics and strength, animations, frame rate, battery saver |
| Own buttons | 2 slots (3 without haptics): menu action, slash command, switch or saved message |
| Projects | Name and colour (12 hues, grey, automatic) |

How it stays manageable:

- **Every choice applies live.** Only expensive changes wait for the release.
- **Settings belong to the browser** (`localStorage`, prefix `pocket.`). A phone and a laptop can look different. Pictures and fonts are in IndexedDB.
- **Only changes are stored.** Defaults live in the code, so they can improve later.
- **Themes are shown, not named:** each tile is a small Pocket in those colours (`preview()`).
- **Reset at each level:** per colour, for the glass, and "Reset look", which keeps your files.
- **Font names are checked:** "Not found on Google Fonts. Check the spelling".
- **The terminal, project colours and status bar follow the theme too.** A theme that stops at an iframe looks broken.

## 20. Optimisations

### First paint
- `theme.js` is blocking in `<head>`, so there is no flash of the wrong theme.
- The page is hidden until it is whole, with a hard limit of 1600 ms. Sub-limits: 900 ms for the background picture, 700 ms for the chat list.
- Last known chats, usage and models are in `localStorage`, so home is full before the server answers.

### Rendering
- Drags write `transform` once per frame to a few layers.
- Panels use `clip-path` at final size. The contents are not laid out again.
- Hidden heavy views keep their layout: on phones, the chat behind Stats has `opacity: 0`, not `display: none`, because toggling display restyles every message.
- `pointer-events` is not toggled on the chat, for the same reason.
- `will-change` only on a fixed set of movers.
- `contain: layout paint` on the settings sheet and effort bar.
- `@property` for `--cut` and `--kb`, so they can be animated as lengths.
- Diffing (`fill`, `morph`) and signatures: an unchanged folder or chart is not touched.

### Streaming text
The pause between two draws is `clamp(70 ms, 8 × last draw time, 500 ms)`. Drawing therefore uses only a small share of the time, even in very long replies. A hidden page does not draw at all.

### Glass
- Under open Settings, blur is removed from everything behind (`.under`).
- **Calm mode:** 8 s after the last input, endless lights stop. Every moving light behind glass forces the glass to be drawn again.
- **Battery saver** (Off · Auto · On; Auto at 20 % or less, off again when charging or above 25 %): no `backdrop-filter`, solid surfaces, no endless lights, no forced frame rate. The design still looks intentional without blur.

### Frame rate
- *High:* a 2×2px nearly invisible element animates while you interact and for 2.5 s after, which keeps variable-rate screens fast. Uses more battery.
- *60 Hz:* animations are paused and stepped by hand 60 times a second.
- Optional extras. Skip them in most projects.

### Loading and network
- Files and the last terminal are prepared off screen after 2.2 s plus idle time.
- At most five terminal pages stay loaded, plus the neighbours of the current one.
- Text is gzipped once per version (level 8) and has ETags. Versioned URLs are `immutable` for 30 days. HTML is `no-store`.
- All scripts of a release share one version in their URL, so old and new code cannot mix. If a script fails at start, the page refetches everything once.
- WebSocket compression above 2 KB. Nothing is streamed to hidden pages.
- Photos are resized to at most 1568px and JPEG .85 in the browser. Uploads go in 4 MB parts and shrink if a proxy refuses.
- Google Fonts are fetched and cached by the server, so the page contacts no other site.

### Perceived speed
- **Typing ahead** in the terminal: keys show at once and are checked against the real output. It waits for one confirmed key first, so passwords are never shown. Off when the delay is under 25 ms.
- Sheets open before their data arrives.
- Results that arrive during an animation wait until it ends (stats: 520 ms).

## 21. Keyboard, viewport and platform fixes

- `viewport-fit=cover, interactive-widget=resizes-content`, and `env(safe-area-inset-*)` on every edge.
- **Chrome on Android:** `navigator.virtualKeyboard.overlaysContent = true`. The page keeps its size, and only the bar rides up by `transform` in 260 ms.
- **Others, including iOS:** follow `visualViewport.height` into `--vh`, once per frame and only when it changed. A drop of more than 140px with a field in focus counts as a keyboard.
- `html, body` have `overflow: hidden` and `overscroll-behavior: none`. Inner areas scroll with `contain`.
- `touch-action: manipulation` on buttons, `pan-y` on horizontal controls, `none` on free ones.
- `-webkit-tap-highlight-color: transparent`, because press states replace it.
- Android colours the status bar from `<meta name="theme-color">`. "Shadow" darkens the page colour to 62 %.
- Buttons beside the text field cancel `pointerdown`, so the keyboard stays open.
- During a View Transition the browser sends taps to `<html>`. `look()` finishes the transition and passes the tap on.
- `scrollbar-width: thin` with 22 % ink and no track.
- Chrome on Android repeats itself in continuous speech recognition, so it stops after each phrase there.

## 22. Accessibility

**Done well**
- Real buttons, dialogs, `aria-label`s, `aria-pressed`, `aria-expanded`, `aria-current`.
- `role="switch"`, and `role="slider"` with value text and arrow keys on custom sliders.
- `:focus-visible` with a 2px accent outline.
- Reduced motion follows the system and can be overridden. Verified: with `prefers-reduced-motion`, `<html>` gets `.still` and the drawer's transition time is 0 s.
- Text up to 130 %, interface up to 130 %. AA contrast in all built-in themes.
- Colour is rarely the only signal: there is also a word, a shape or the mascot.

**To add in a new project**
- Hold actions need a visible or keyboard equivalent. Tab recents and the colour mixer have none that I found.
- Check contrast for user-chosen colours and pictures.
- Segments use a group of pressed buttons without arrow keys.
- Consider `prefers-contrast` and `prefers-reduced-transparency`. Neither is used.
- Haptics are not tied to reduced motion. That is acceptable, since they are off by default.

## 23. Problems not to copy

1. **`shade` is used for two settings.** The switch "Shade behind the header" stores `true/false` in `pocket.shade`, and the colour mixer stores its colour there too. Tested: with the header shade off, picking a mixed colour or a theme **turns it back on**. Use two keys.
2. **Tabs vibrate twice**, see 13.
3. **`app.css` is in layers of history.** Many rules are overridden later, and `!important` appears often. Start from the final values in this document, not from the file.
4. **Short class names** (`.bt`, `.hs`, `.sf`, `.ph`) collide easily. `.ph` is both an icon and a project head. Use clear names.
5. **Many near-equal radii** (18, 19, 20, 22, 24, 26, 28). Five or six steps are enough.
6. **`zoom` for interface size** forces divisions everywhere. With a new codebase, use `rem`.
7. **Colour literals in JS** for the palette make it hard for a designer to edit. Keep the table in one data file.
8. **New CSS features** (`linear()`, `@property`, `::details-content`, `overlay`, `interpolate-size`, `color-mix`) need recent browsers. The layout still works without most of them, but `color-mix` is essential.

## 24. Starter kit

A small, cleaned-up version of the language: tokens, tonal surfaces, tiles, pipes, slices, segment, switch tile, sheet, toast, haptics, reduced motion and calm mode. It is written for reuse and is not a copy of Pocket's code. Put the three blocks in one folder.

### `kit.css`

```css
:root{
  --bg:#fff;--side:#f3f3f1;--card:#fff;--ink:#1f1e1c;--dim:#6d6d69;--line:#e6e6e2;--user:#e6eff9;--acc:#b9522f;--on:#fff;--red:#a8322b;
  --r-xl:34px;--r-l:28px;--r-m:22px;--r-s:14px;--r-cut:9px;--g:12px;--i:12px;
  --sans:Inter,system-ui,-apple-system,Roboto,sans-serif;--title:ui-serif,"Iowan Old Style","Noto Serif",Georgia,serif;
  --soft:cubic-bezier(.32,.72,0,1);--ease:cubic-bezier(.2,.8,.2,1);
  --spring:linear(0,.009,.035 2.1%,.141,.281 6.7%,.723 12.9%,.938 16.7%,1.017,1.077,1.121,1.149 24.3%,1.159,1.163,1.161,1.154 29.9%,1.129 32.8%,1.051 39.6%,1.017 43.1%,.991,.977 51%,.974 53.8%,.975 57.1%,.997 69.8%,1.003 76.9%,1.004 83.8%,1);
  --wash:color-mix(in srgb,var(--ink) 9%,transparent);color-scheme:light}
:root[data-theme=dark]{--bg:#1a1a19;--side:#121211;--card:#272725;--ink:#f4f4f2;--dim:#a9a9a4;--line:#363633;--user:#2b3644;--acc:#d97a55;--on:#141013;--red:#f0958c;color-scheme:dark}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 var(--sans)}
button{font:inherit;color:inherit;background:none;border:0;padding:0;cursor:pointer;text-align:left;touch-action:manipulation;transition:transform .35s var(--spring),background-color .2s,color .2s}
button:active{transform:scale(.95)}:focus-visible{outline:2px solid var(--acc);outline-offset:2px}
small{display:block;color:var(--dim);font-size:12.5px;line-height:1.35}
.page{max-width:820px;margin:auto;padding:var(--g);display:grid;gap:10px}
.page h1{font:400 30px/1.2 var(--title);margin:20px var(--i) 8px}.label{font-size:13px;font-weight:600;color:var(--dim);margin:12px var(--i) 0}
/* tile, switch tile */
.tile{min-height:60px;padding:8px 18px;border-radius:var(--r-l);background:var(--side);display:flex;align-items:center;gap:10px}.tile b{font-size:15px;font-weight:600}
.tile[aria-checked=true]{background:var(--acc);color:var(--on)}.tile[aria-checked=true] small{color:inherit}
/* pipe and slices: one shape, cut */
.pipe{display:flex;gap:5px}.pipe>*{border-radius:var(--r-cut)}.pipe>:first-child{border-radius:var(--r-l) var(--r-cut) var(--r-cut) var(--r-l)}.pipe>:last-child{flex:1;border-radius:var(--r-cut) var(--r-l) var(--r-l) var(--r-cut)}
.slices{display:grid;gap:4px}.slices>*{border-radius:var(--r-cut);position:relative;overflow:hidden;width:100%}.slices>:first-child{border-radius:var(--r-l) var(--r-l) var(--r-cut) var(--r-cut)}.slices>:last-child{border-radius:var(--r-cut) var(--r-cut) var(--r-l) var(--r-l)}.slices>:only-child{border-radius:var(--r-l)}
.slices i{position:absolute;inset:0 auto 0 0;width:var(--v,0%);background:var(--wash);transition:width .5s var(--soft)}.slices span,.slices strong{position:relative}.slices strong{margin-left:auto;font-variant-numeric:tabular-nums}
/* buttons */
.btn{min-height:44px;padding:8px 18px;border-radius:var(--r-m);background:var(--side);font-weight:500;text-align:center}.btn.primary{background:var(--acc);color:var(--on)}
/* segment */
.seg{--n:3;--at:0;position:relative;display:grid;grid-template-columns:repeat(var(--n),1fr);width:100%;padding:3px;border-radius:var(--r-s);touch-action:pan-y;user-select:none;-webkit-user-select:none}
.seg::before{content:"";position:absolute;inset:3px auto 3px 3px;width:calc((100% - 6px)/var(--n));border-radius:11px;background:color-mix(in srgb,var(--ink) 16%,transparent);transform:translateX(calc(var(--at)*100%));transition:transform .35s var(--ease)}
.seg.drag::before{transition:none}.seg button{position:relative;min-height:38px;text-align:center;font-size:13.5px;font-weight:500;color:var(--dim)}.seg [aria-pressed=true]{color:var(--ink)}
/* shape */
.shape{position:relative;display:grid;place-items:center;width:112px;height:112px;color:var(--on);font-weight:700;font-size:24px}.shape::before{content:"";position:absolute;inset:0;background:var(--acc);clip-path:var(--m);transition:clip-path .55s var(--spring);animation:turn 48s linear infinite}.shape>*{position:relative}@keyframes turn{to{rotate:360deg}}
/* sheet */
dialog.sheet{width:calc(100% - 16px);max-width:480px;max-height:85dvh;margin:auto auto calc(env(safe-area-inset-bottom) + 8px);padding:26px 16px 16px;border:1px solid var(--wash);border-radius:var(--r-xl);background:var(--bg);color:var(--ink);box-shadow:0 20px 60px rgb(0 0 0/.4);overflow:auto;transform:translateY(105%);transition:transform .42s var(--soft),display .42s allow-discrete,overlay .42s allow-discrete}
dialog.sheet[open]{transform:none}@starting-style{dialog.sheet[open]{transform:translateY(105%)}}dialog.sheet.drag{transition:none}
dialog.sheet::backdrop{background:rgb(0 0 0/.4)}.sheet .handle{position:absolute;inset:0 0 auto;height:44px;touch-action:none}.sheet .handle::before{content:"";position:absolute;top:8px;left:50%;width:36px;height:5px;margin-left:-18px;border-radius:3px;background:color-mix(in srgb,var(--ink) 26%,transparent)}
/* toast */
.toast{inset:auto auto 32px 50%;translate:-50% 0;margin:0;border:0;padding:11px 18px;border-radius:20px;background:var(--ink);color:var(--bg);font-size:14px;max-width:min(440px,calc(100vw - 32px));box-shadow:0 10px 34px rgb(0 0 0/.28);animation:rise .3s var(--ease)}@keyframes rise{from{opacity:0;transform:translateY(12px) scale(.97)}}
.toast button{margin-left:14px;font-weight:600;text-decoration:underline}
/* rest and stillness */
.calm *,.calm *::before,.calm *::after{animation-play-state:paused!important}
.still *,.still *::before,.still *::after,.still ::backdrop{animation:none!important;transition:none!important}
@media(hover:hover){.btn:not(.primary):hover{background:color-mix(in srgb,var(--ink) 8%,var(--side))}}
```

### `kit.js`

```js
export const store = {
  get(k, d) { try { return JSON.parse(localStorage.getItem('app.' + k)) ?? d } catch { return d } },
  set(k, v) { try { localStorage.setItem('app.' + k, JSON.stringify(v)) } catch {} },
}
const root = document.documentElement, reduce = matchMedia('(prefers-reduced-motion:reduce)'), dark = matchMedia('(prefers-color-scheme:dark)')

// ----- look -----
export const still = () => { const m = store.get('motion', 'auto'); return m === 'off' || m === 'auto' && reduce.matches }
export function applyLook() {
  const t = store.get('theme', 'auto')
  root.dataset.theme = t === 'auto' ? (dark.matches ? 'dark' : 'light') : t
  root.classList.toggle('still', still())
}
for (const q of [reduce, dark]) q.addEventListener('change', applyLook)

// ----- haptics: tap 16, snap 42, hold 30, done [12, 80, 24] -----
export const TAP = 16, SNAP = 42, HOLD = 30, DONE = [12, 80, 24], CONFIRM = [18, 60, 18]
export const canBuzz = !!navigator.vibrate && matchMedia('(pointer:coarse)').matches
const FORCE = { light: 1, medium: 1.9, strong: 3.2 }
let busyUntil = 0
export function buzz(pattern, soft = false) {
  const now = performance.now()
  if (!canBuzz || !store.get('haptics', false) || soft && now < busyUntil) return
  const k = FORCE[store.get('force', 'medium')] ?? 1
  const l = [pattern].flat().map((x, i) => i % 2 ? x : Math.round(x * k))        // stretch pulses, keep pauses
  navigator.vibrate(l)
  busyUntil = now + l.reduce((a, b) => a + b, 0) + (!soft && l.length === 1 && pattern >= SNAP ? 70 : 14)
}
export const ratchet = (n = 24) => { let was = null; return p => { const k = p === null ? null : Math.round(p * n); if (k !== null && was !== null && k !== was) buzz(5, true); was = k } }
// Every real tap ticks. An element that sends its own haptic carries data-haptic="own".
addEventListener('click', e => { const b = e.isTrusted && e.target.closest?.('button,a,summary'); if (b && b.dataset.haptic !== 'own') buzz(TAP) }, true)

// ----- segment: tap or drag -----
export function segment(label, options, value, change) {
  const d = document.createElement('div'), n = options.length, notch = ratchet(18)
  d.className = 'seg'; d.role = 'group'; d.ariaLabel = label; d.style.setProperty('--n', n)
  let at = Math.max(0, options.findIndex(o => o[0] === value)), g = null, slid = false
  const mark = i => [...d.children].forEach((b, k) => b.setAttribute('aria-pressed', k === i)), place = p => d.style.setProperty('--at', p)
  const choose = i => { place(i); mark(i); if (i !== at) { at = i; change(options[i][0]) } }
  options.forEach(([, text], i) => { const b = document.createElement('button'); b.textContent = text; b.onclick = () => { if (slid) { slid = false; return } choose(i) }; d.append(b) })
  d.onpointerdown = e => { if (e.button) return; slid = false; g = { x: e.clientX, k: at, on: false }; notch(null) }
  d.onpointermove = e => {
    if (!g) return; const dx = e.clientX - g.x
    if (!g.on) { if (Math.abs(dx) < 7) return; g.on = true; d.setPointerCapture(e.pointerId); d.classList.add('drag') }
    const p = Math.max(0, Math.min(n - 1, at + dx / (d.clientWidth / n))), k = Math.round(p)
    place(p); if (k !== g.k) { g.k = k; mark(k); buzz(SNAP) } notch(p / (n - 1))
  }
  const end = ok => { const s = g; g = null; if (!s?.on) return; d.classList.remove('drag'); slid = true; setTimeout(() => { slid = false }, 60); choose(ok ? s.k : at) }
  d.onpointerup = () => end(true); d.onpointercancel = () => end(false)
  place(at); mark(at); return d
}

// ----- sheet: pull down by its handle -----
export function sheet(dialog) {
  const h = dialog.querySelector('.handle'); let g = null
  h.onpointerdown = e => { g = { y: e.clientY, d: 0, v: 0, t: e.timeStamp }; h.setPointerCapture(e.pointerId); dialog.classList.add('drag') }
  h.onpointermove = e => { if (!g) return; const d = Math.max(0, e.clientY - g.y); g.v = (d - g.d) / Math.max(1, e.timeStamp - g.t); g.d = d; g.t = e.timeStamp; dialog.style.transform = `translateY(${d}px)` }
  const end = ok => { if (!g) return; const go = ok && (g.d > 110 || g.d > 24 && g.v > .5); g = null; dialog.classList.remove('drag'); void dialog.offsetWidth; if (go) dialog.close(); dialog.style.transform = '' }
  h.onpointerup = () => end(true); h.onpointercancel = () => end(false)
  dialog.addEventListener('click', e => { if (e.target === dialog) dialog.close() })
  return { open: () => dialog.showModal(), close: () => dialog.close() }
}

// ----- toast, with an optional action such as Undo -----
let toastT, toastN
export function toast(text, action, run) {
  toastN ??= Object.assign(document.createElement('div'), { className: 'toast', popover: 'manual', role: 'status' }); if (!toastN.isConnected) document.body.append(toastN)
  if (toastN.matches(':popover-open')) toastN.hidePopover()
  toastN.replaceChildren(text); if (action) toastN.append(Object.assign(document.createElement('button'), { textContent: action, onclick: () => { toastN.hidePopover(); run() } }))
  toastN.showPopover(); clearTimeout(toastT); toastT = setTimeout(() => { if (toastN.matches(':popover-open')) toastN.hidePopover() }, Math.min(9000, 3000 + text.length * 45))
}

// ----- hold: the release after it is swallowed -----
export function onHold(el, run, ms = 420) {
  let t, from; const off = () => { clearTimeout(t); from = null }
  el.addEventListener('pointerdown', e => {
    if (e.button) return; from = { x: e.clientX, y: e.clientY }
    t = setTimeout(() => {
      buzz(HOLD); const eat = v => { v.preventDefault(); v.stopPropagation() }, done = () => setTimeout(() => removeEventListener('click', eat, true), 60)
      addEventListener('click', eat, true); for (const n of ['pointerup', 'pointercancel']) addEventListener(n, done, { once: true, capture: true }); run()
    }, ms)
  })
  el.addEventListener('pointermove', e => { if (from && Math.hypot(e.clientX - from.x, e.clientY - from.y) > 10) off() })
  for (const n of ['pointerup', 'pointercancel', 'pointerleave']) el.addEventListener(n, off)
  el.addEventListener('contextmenu', e => e.preventDefault())
}

// ----- shapes with 96 points each, so they can morph -----
export const cookie = (k, a) => 'polygon(' + Array.from({ length: 96 }, (_, j) => { const t = 2 * Math.PI * j / 96, r = 50 - 100 * a + 100 * a * Math.cos(k * t); return `${(50 + r * Math.sin(t)).toFixed(1)}% ${(50 - r * Math.cos(t)).toFixed(1)}%` }).join() + ')'

// ----- endless movement rests 8 s after the last input -----
let calmT; const lively = () => { root.classList.remove('calm'); clearTimeout(calmT); calmT = setTimeout(() => root.classList.add('calm'), 8000) }
for (const n of ['pointerdown', 'touchmove', 'wheel', 'keydown']) addEventListener(n, lively, { passive: true, capture: true })
applyLook(); lively()
```

### `index.html`

```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover,interactive-widget=resizes-content">
<title>Kit</title>
<script>/* before the first paint */
try{let t=JSON.parse(localStorage.getItem('app.theme'))||'auto';document.documentElement.dataset.theme=t==='auto'?(matchMedia('(prefers-color-scheme:dark)').matches?'dark':'light'):t}catch{}</script>
<link rel="stylesheet" href="kit.css"></head><body>
<main class="page">
  <h1>Good morning</h1>
  <div class="shape" id="shape"><span>29%</span></div>
  <p class="label">Look</p>
  <div class="pipe"><button class="tile" id="more"><b>Theme</b></button><div class="tile" id="theme"></div></div>
  <button class="tile" id="haptics" role="switch"><b>Haptics</b></button>
  <p class="label">Costs</p>
  <div class="slices">
    <button class="tile" style="--v:80%"><i></i><span><b>First</b><small>Today</small></span><strong>$8.00</strong></button>
    <button class="tile" style="--v:45%"><i></i><span><b>Second</b><small>Yesterday</small></span><strong>$4.50</strong></button>
    <button class="tile" style="--v:20%"><i></i><span><b>Third</b><small>Monday</small></span><strong>$2.00</strong></button>
  </div>
  <button class="btn primary" id="open">Open a sheet</button>
</main>
<dialog class="sheet" id="sheet" aria-label="Example"><div class="handle"></div><p>Pull the handle down to close.</p><button class="btn" id="undo">Delete something</button></dialog>
<script type="module">
import { applyLook, buzz, canBuzz, CONFIRM, cookie, onHold, segment, sheet, store, toast } from './kit.js'
const $ = id => document.getElementById(id), s = sheet($('sheet')), H = $('haptics')
$('shape').style.setProperty('--m', cookie(12, .022))
$('theme').append(segment('Theme', [['auto', 'Auto'], ['light', 'Light'], ['dark', 'Dark']], store.get('theme', 'auto'), v => { store.set('theme', v); applyLook() }))
H.hidden = !canBuzz; H.dataset.haptic = 'own'; H.ariaChecked = store.get('haptics', false)
H.onclick = () => { const v = !store.get('haptics', false); store.set('haptics', v); H.ariaChecked = v; buzz(CONFIRM) }
$('open').onclick = s.open; onHold($('more'), s.open)
$('undo').onclick = () => { s.close(); toast('Moved to trash', 'Undo', () => toast('Restored')) }
</script></body></html>
```

## 25. Porting guide and checklist

**Suggested order**

1. Tokens and the pre-paint script. Check light and dark.
2. The two spacing variables and the 44px targets.
3. Tonal surfaces and the radius family. Stop and look: it should already feel like the family.
4. Press states, segment, switch tile, sheet, toast.
5. Haptics through one function.
6. One origin transition for your main panel (clip reveal).
7. Pipes, slices and shapes where they carry meaning.
8. Themes by tint, then glass, if the project needs them.
9. Battery saver and calm mode **before** you ship glass.

**What to adapt**

| Pocket | In your project |
|---|---|
| Message bar is the origin | Your main action: a player bar, search field or create button |
| Clawd | An own mascot or status shape with working, idle and needs-you states |
| Clay | One accent with a deep and a pastel version |
| Serif greeting | One display font, once per page |
| Tasks, git and usage shapes | Your own small vocabulary, at most 6–8 shapes |

**Review checklist**

- [ ] Accent only for selected, on, progress, urgent or primary
- [ ] No border where a change of tone is enough
- [ ] Text inside and outside boxes lines up
- [ ] Inner radius = outer radius − padding
- [ ] Every panel has an origin and returns to it
- [ ] Leaving is faster than entering
- [ ] No transition while a finger is dragging; release uses velocity or distance
- [ ] Every value that snaps has a snap haptic; every tap has exactly one
- [ ] Hold has a visible hint or another way in, and its release is swallowed
- [ ] Destructive actions have undo, or the safe choice as primary
- [ ] Reduced motion goes straight to the end state
- [ ] No nested blur; the design holds without blur
- [ ] Endless animations rest
- [ ] Drafts, scroll and open state survive a reload or redraw
- [ ] 390px and 320px wide, a short phone, 1440px, 130 % interface size
- [ ] Light, dark, pure black, and glass over a bright picture
- [ ] Messages say what happened and what to do next

## 26. Appendix: settings keys and source map

Keys in `localStorage`, all with the prefix `pocket.`:

| Group | Keys |
|---|---|
| Look | `style` `theme` `oled` `colour` `shade` `colors` `mglass` `glass` `bg` `bgTints` `fonts` |
| Sizes | `textSize` `codeSize` `uiSize` `chatWidth` |
| Layout | `slim` `centre` `tabBar` `sbar` `filesPos` `filesOpen` `hidden` `byProject` |
| Reading | `detail` `focus` `pinPrompt` `shade` (shared by mistake, see 23) |
| Feel | `haptics` `force` `motion` `rate` `saver` `awake` |
| Alerts | `push` `pushOn` `quiet` |
| Own | `slots` `projSeats` `projOpen` |
| Remembered | `draft.<chat>` `homeList` `usage` `models` `termLast` `cwd` `pinned` `sttTold` |

In IndexedDB (`pocket`, store `kv`): `bg-image`, `font-ui`, `font-read`, `font-code`, `quiet`.

| Topic | Where to look |
|---|---|
| Palette, fonts, background | `theme.js`: `palette()`, `family()`, `applyBg()`, `readTints()`, `applyTheme()` |
| Haptics | `app.js`: `buzz()`, `ratchet()`, `FORCE`, `SNAP`, `pulse()` |
| Diffing | `app.js`: `morph()`, `fill()` |
| Sticky prompt | `app.js`: `drawPin()` |
| Bar panels and sheets | `app.js`: `flow()`, `glide()`, `sheet()`, `shrink()` |
| Effort bar, wheel | `app.js`: `effortBar()`, `wheel()` |
| Settings | `app.js`: `segment()`, `thick()`, `ccPage()`, `holds()`, `drawPage()` |
| Colour mixer | `app.js`: `cornerTile()`, `bandTones()`, `liquid()`, `shadeBand()` |
| Chat list | `app.js`: `grouped()`, `moved()`, `tint()`, `projectSheet()` |
| Keyboard | `app.js`: `keyboard()`, `fit()` |
| Panels, header morph, split and join | `more.js`: `panel()`, `tops()`, `splitTo()`, `joinTo()`, `tiles()` |
| Carousel | `more.js`: `swipe()`, `pick()`, `popTerm()` |
| Stats | `more.js`: `costs()`, `chart()`, `slice()`, `orbs()`, `drawGit()` |
| Gestures | `more.js`: `touchstart` / `touchmove` / `drop` |
| Frame rate, saver, calm | `more.js`: `setRate()`, `setSaver()`, `lively()` |
| Typing ahead | `term.js`: `guess()`, `check()`, `draw()` |
| Caching and versions | `server.mjs`: `version()`, `reply()` |

Other looks for comparison: [Classic](shots/home-classic.png), [r1ytm](shots/home-r1ytm.png), [chat list](shots/sidebar-dark.png), [wide screen](shots/desktop-dark.png).
