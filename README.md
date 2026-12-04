# Responsive One-Page Site (Level 1)

A single-page portfolio site built with semantic HTML5 and mobile-first CSS3.

## What Was Built

- **Mobile & Desktop Layouts:** Uses a single-column mobile-first layout by default and transitions to a horizontal header, 2-column hero, and 3-column project grid at `768px` and above.
- **No Horizontal Scroll at 375px:** Enforced with `box-sizing: border-box`, fluid `.container` widths, and `max-width: 100%` on all images.
- **Real Content:** Includes structured navigation, hero introduction, project cards, an about note, and contact details.

## Key Decisions

1. **Mobile-first CSS:** Writing the `375px` layout as the base styles kept the media query simple (`@media (min-width: 768px)`) and prevented fixed-width desktop rules from leaking onto small viewports.
2. **Hosted responsive images:** Used sized Unsplash URLs paired with `max-width: 100%; height: auto;` so images scale cleanly without external local asset path issues.

## How to Run

1. Clone or download this repository.
2. Open `index.html` directly in any web browser (or serve it with VS Code Live Server).
3. To test the mobile breakpoint, open Browser DevTools (`F12` / `Cmd+Option+I`), toggle the Device Toolbar, and set the width to `375px`.
