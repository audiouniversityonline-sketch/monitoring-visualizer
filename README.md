# Monitoring Concepts Visualizer

Nine interactive demos for [Audio University](https://www.youtube.com/@AudioUniversity) members on speaker placement and room acoustics: aiming, front-wall distance (SBIR), room modes, the 38% guideline, reflections and comb filtering, the quarter-wavelength rule, absorption by material, room decay, and bass traps. Built as the on-camera visual aid for the Monitoring Upgrades tier list video, then published here for members.

Single HTML file, no build step. Everything is drawn in the browser on canvas. It loads nothing from other sites.

## Files

- `index.html` is the whole app.
- `fonts/` holds Jost 400 and 800 (SIL Open Font License, see `fonts/OFL-Jost.txt`). The CSS lists Futura PT first, so the page shows Futura PT only on a computer where it is installed. Futura PT is never served from this repo.
- `circle-embed-snippet.html` is the block to paste into the Circle page.

## Hosting

Served by GitHub Pages from `main`. A commit to `main` deploys within about a minute.

Base URL: `https://audiouniversityonline-sketch.github.io/monitoring-visualizer/`

Embedded in an iframe on a members-only Circle page. The page itself is public to anyone with the URL. The paywall is the Circle access group on the page that embeds it, the same as the Troubleshooting Lab and Ear Training Lab.

## Links and the email gate

Same three-link pattern as the Troubleshooting Lab:

| Audience | Link | Where it goes | Gate |
|---|---|---|---|
| Already on the list | `?optedin=1&v=N` | Circle page `/monitoring-visualizer` (linked from the Resources card), email sends, the members sidebar | Never shown |
| Cold | `?v=N` | Circle page `/monitoring-visualizer-sign-up`, YouTube descriptions, any public link | First demo free; opening a second asks for first name and email |
| Members | `?tier=member&v=N` | Available if a members-only page is ever needed | Never shown |

The gate posts to the Kit form in `KIT_FORM_ID` (index.html) and remembers the visitor in `localStorage` (`mv_subscribed`), so returning visitors are not asked again. It is friction for a lead magnet, not access control: the GitHub URL and the opted-in link both bypass it. With `KIT_FORM_ID` blank the gate still works but nothing reaches Kit. Kit answers 200 even when it holds a sign-up for its security check, so `submitToKit` reads the status: a held visitor sees Kit's check in the box, and the tool opens once they pass it. If Kit can't be reached, or its check page never loads, the visitor gets in.

## Circle embed

The Custom HTML block is a plain iframe at `width:100%; height:88vh`. Circle pages already run the content area edge to edge beside the 60 px left icon rail, so the full-bleed `100vw` wrapper used on the Troubleshooting Lab page is not used here: it centers on the whole window and pushes about 30 px past each edge. The visualizer fills whatever height it is given (the same layout used on camera), so every demo fits on one screen on desktop.

Below 900 px wide (phones, narrow windows) the demo's charts and readouts move into a panel pinned to the top of the screen (`#viz`, built by `mobileLayout()`), so the effect of every control stays in view while the controls scroll underneath. When a demo has two charts (for example the top view and what reaches your ears), both stay visible, stacked and shorter, so you can see how one changes the other. Readouts become one swipeable row. The demo list becomes a dropdown, readouts sit two to a row, every two-panel stage stacks, and the Absorption and Waterfall charts use tighter margins. The page scrolls inside the frame.

Fullscreen (F key) works inside the iframe because the embed sets `allow="fullscreen"`.

## Updating

Edit `index.html`, push to `main`, then bump `?v=N` in the iframe `src` on the Circle page so members load the new version instead of a cached copy.

## Keyboard

Number keys 1 to 9 jump between demos. F toggles fullscreen. P hides the demo menu.

## Phones

Screens 760px wide or narrower show a "Open this on a computer" message instead of the demos. Tablets and wider screens get the full visualizer.
