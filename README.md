<a id="readme-top"></a>

<div align="center">

<!-- No screenshot in the repo; the event-flow diagram below is the main visual. -->
<h1>Mouse Following Pointer</h1>

<p><b>A two-dot custom cursor that trails the mouse, built in about 20 lines of vanilla JavaScript.</b><br/>
Both dots move with GPU-composited `translate3d`; only the smaller follower eases behind.</p>

<p>
  <a href="https://siddhu-123.github.io/mouse-following-pointer/cursor.html"><b>Live demo</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white" alt="CSS" />
  <img src="https://img.shields.io/badge/status-complete-brightgreen" alt="Status: complete" />
</p>

</div>

## Highlights

- **Two-dot cursor.** A solid cyan dot tracks the pointer and a smaller dot lags behind it.
- **GPU-composited movement.** Both elements are positioned with `translate3d` on every `mousemove`.
- **CSS-only trailing.** The effect comes from a `0.3s` transform transition on the smaller follower, not from animation code.
- **Self-contained.** `cursor.js` creates both divs and appends them to `<html>`, so the page markup is only a heading and a script tag.
- **No dependencies or build.** Open the HTML file directly; the Anton font loads from Google Fonts.

## Features

- **Hidden system cursor.** `cursor: none` replaces the native pointer with two divs.
- **Mouse tracking.** Both dots follow `mousemove` through `translate3d`, so movement is GPU-composited.
- **Trailing follower.** The follower is smaller (7 px vs 10 px) and has a `0.3s` transition, which creates the trailing effect.
- **Runtime elements.** Cursor elements are created in JavaScript and appended to `<html>`, so the HTML file only needs the script tag.
- **Heading.** A centred "VIRTUAL CURSOR" heading styled with the Anton web font.

## How it works

```mermaid
flowchart LR
  A["HTML page"] --> B["cursor.js creates two divs"]
  B --> C["mousemove listener on html"]
  C --> D["translate3d sets both positions"]
  D --> E["CSS transition lags the follower"]
```

The script appends a `.cursor` div and a smaller `.cursor__follower` div to the root element. A single `mousemove` listener calls `setPosition()` for both, writing `translate3d` with the event's `clientX` and `clientY`. The follower has a `0.3s` transform transition in CSS, so it arrives slightly after the solid dot that has no transition.

## Progress

| Area / Feature | Status | Notes |
|---|---|---|
| Cursor and follower elements | ✅ Done | created in `cursor.js` |
| Smooth trailing effect | ✅ Done | CSS transition on the follower |
| Touch support | ⏳ Planned | only `mousemove` is handled |

## Quick start

1. Open `cursor.html` in a browser.

   ```html
   <!-- cursor.html loads cursor.css and cursor.js -->
   ```

2. Move the mouse — the cyan dot sits on the pointer and the smaller dot trails behind.

No build step and no dependencies; the Anton font loads from Google Fonts.

<details>
<summary><b>Project structure</b></summary>

```
mouse-following-pointer/
├── cursor.html   # page markup and heading
├── cursor.js     # creates the dots and tracks mousemove
└── cursor.css    # dot styles, page layout, hidden native cursor
```

</details>

## Tech stack

| Layer | Technology |
|---|---|
| Logic | Vanilla JavaScript (`document.createElement`, `translate3d` transforms) |
| Styling | CSS absolute positioning, border radius and transitions |
| Typography | Google Fonts (Anton) |

## Credits

The effect follows the common "custom cursor with a follower" pattern; the page is a self-contained demo of it.

<p align="right"><a href="#readme-top">Back to top ↑</a></p>
