# FreshFold – Laundry Services

A clean, responsive Laundry Services landing page built with semantic HTML5 and CSS3. The layout is structured using `display: inline-block` for the navigation bar and viewport units (`vh` and `vw`) so the entire desktop experience fits within `100vh` without vertical scrolling.

## Objective

Rebuild the TuteDude Task 5 assignment as a dedicated Laundry Services website (**FreshFold**) that strictly follows the mentor's technical requirements: an `inline-block` three-part navigation bar (without Flexbox or CSS Grid), a `100vh` viewport-fitted hero layout, accessible hover/focus-visible states, and a local laundry photograph.

## Features

- **Three-Part `inline-block` Navbar:** Displays the **FreshFold** brand on the left, four navigation links (`Home`, `Services`, `About Us`, `Contact Us`) in the center, and **Samendra Bankar** on the right.
- **`100vh` Viewport-Fitted Hero Layout:** Combines an `11vh` header with an `89vh` main hero section so the desktop page fits cleanly inside a single viewport without vertical scrolling.
- **Two-Column Hero Content:**
  - **Left Section:** Introductory label (`YOUR LAUNDRY, OUR CARE`), heading (`Fresh Clothes. More Time for You.`), service description, and the **Book a Service Today** CTA button.
  - **Right Section:** High-resolution local laundry photograph styled with `object-fit: cover` and rounded corners.
- **Accessibility:** Readable sage-green and dark-green colour contrast on a warm off-white background, `:hover` feedback, `:focus-visible` keyboard outlines, and descriptive `alt` text.
- **Responsive Design:** Media queries adapt the navbar and hero layout smoothly for tablet and mobile screens without clipping content.

## Technologies Used

- **HTML5** (`<header>`, `<nav>`, `<main>`, `<section>`, `<div>`, `<a>`, `<img>`)
- **CSS3** (`display: inline-block`, `vh`/`vw` viewport units, CSS box model, `object-fit: cover`, `:hover`, `:focus-visible`, `@media` queries)

## Project Structure

```text
TuteDude-Task-5-Laundry-Resubmission/
│
├── index.html
├── style.css
├── README.md
│
└── assets/
    └── images/
        └── laundry-service.jpg
```

## Instructions to Run the Project

1. Open the `TuteDude-Task-5-Laundry-Resubmission` folder.
2. Double-click `index.html` to open it in any modern web browser.
3. *(Optional)* Run a local static server from inside the folder:
   ```powershell
   python -m http.server 8000
   ```
   and visit `http://localhost:8000`.

## Explanation of Inline and Inline-Block Navbar Layout

The navigation bar (`.navbar`) avoids Flexbox and CSS Grid completely and instead uses `display: inline-block`:

- `.navbar` is given `font-size: 0` to remove the default whitespace gap between inline-block children, and each child restores its own readable `font-size`.
- A `::before` pseudo-element with `height: 100%` and `vertical-align: middle` vertically centers all three navbar sections inside the `11vh` header.
- `.nav-brand` (`width: 22%`, `text-align: left`), `.nav-links` (`width: 56%`, `text-align: center`), and `.nav-user` (`width: 22%`, `text-align: right`) sit side-by-side on a single horizontal line (`22% + 56% + 22% = 100%`).
- Individual `<li>` items and `<a>` links inside `.nav-links` also use `display: inline-block` with horizontal `vw` margins.

## Explanation of Viewport Units

Viewport units size elements relative to the browser window:

- **`vh` (viewport height):** `1vh` equals 1% of the viewport height. Used for `.page-container` (`100vh`), `.site-header` (`11vh`), `.hero-main` (`89vh`), `.hero-image` (`74vh`), and vertical margins/paddings.
- **`vw` (viewport width):** `1vw` equals 1% of the viewport width. Used for horizontal container padding (`5vw`), navigation link spacing (`1.4vw`), button padding (`2.2vw`), and fluid `clamp()` typography.

## Explanation of the 100vh Layout

On desktop viewports, `.page-container` is set to `height: 100vh`. Inside it, `.site-header` occupies `11vh` and `.hero-main` occupies `89vh` (`11vh + 89vh = 100vh`). Because `box-sizing: border-box` is applied globally, padding and borders are included inside those heights rather than added on top, keeping the entire page fitted to the viewport without vertical scrolling. On screens `<= 768px`, `.page-container` switches to `height: auto; min-height: 100vh;` so stacked mobile content is never clipped.

## Explanation of the CSS Box Model

Every element uses `box-sizing: border-box` via the universal selector (`*`). This ensures that `width`, `height`, `padding`, and `border` are calculated within the element's declared dimensions, making percentage widths (`22% + 56% + 22%`) and viewport heights (`11vh + 89vh`) predictable and preventing unexpected overflow.

## Learning Outcomes

- Building a three-column horizontal navigation bar using `display: inline-block`, `text-align`, and `vertical-align` without Flexbox or Grid.
- Designing a full-screen `100vh` landing page using `vh` and `vw` viewport units.
- Applying `box-sizing: border-box` for predictable sizing across percentage and viewport-based layouts.
- Styling responsive photography with `object-fit: cover` and adapting layouts cleanly with media queries.
- Implementing accessible `:hover` and `:focus-visible` states with strong colour contrast.

## Author

Samendra Bankar
