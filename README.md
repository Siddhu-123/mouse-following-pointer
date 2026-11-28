# Mouse Following Pointer

> A two-dot custom cursor that trails the mouse, built in about 20 lines of vanilla JavaScript.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

## At a glance
| | |
|---|---|
| **What** | Custom cursor demo: a solid dot plus a lagging follower dot |
| **Stack** | Vanilla JavaScript, CSS |
| **Status** | Complete (small demo) |
| **Run it** | open `cursor.html` |

Live version: https://siddhu-123.github.io/mouse-following-pointer/cursor.html

## Features
- Hides the system cursor with `cursor: none` and draws two divs instead.
- Both dots follow `mousemove` through `translate3d`, so movement is GPU-composited.
- The follower is smaller (7 px vs 10 px) and has a `0.3s` transition, which creates the trailing effect.
- Cursor elements are created in JavaScript and appended to `<html>`, so the HTML file only needs the script tag.
- Centred "VIRTUAL CURSOR" heading styled with the Anton web font.

## Progress
| Area / Feature | Status | Notes |
|---|---|---|
| Cursor and follower elements | ✅ Done | created in `cursor.js` |
| Smooth trailing effect | ✅ Done | CSS transition on the follower |
| Touch support | ⏳ Planned | only `mousemove` is handled |

## Quick start
1. Open `cursor.html` in a browser.
2. Move the mouse — the cyan dot sits on the pointer and the smaller dot trails behind.

No build step and no dependencies; the Anton font loads from Google Fonts.

## Project structure
```
mouse-following-pointer/
├── cursor.html   # page markup and heading
├── cursor.js     # creates the dots and tracks mousemove
└── cursor.css    # dot styles, page layout, hidden native cursor
```

## Tech stack
- Vanilla JavaScript (`document.createElement`, `translate3d` transforms)
- CSS absolute positioning, border radius and transitions
- Google Fonts (Anton)

## Credits
The effect follows the common "custom cursor with a follower" pattern; the page is a self-contained demo of it.
