# Wanderly – Find Your Next Escape

A responsive travel-themed landing page built with semantic HTML5, CSS3, and vanilla JavaScript. The project focuses on implementing an accessible, smooth CSS Call-To-Action (CTA) button hover effect inside a balanced hero section.

## Objective

Create a clean, beginner-friendly responsive landing page featuring a prominent **"Explore Destinations"** CTA button that enlarges and tilts smoothly on hover using pure CSS transitions and transforms, while returning smoothly to its original state on mouse leave.

## Features

- **Responsive Navigation Bar:** Features the **Wanderly** text logo, four navigation links (`Home`, `Destinations`, `About`, `Contact`), and a mobile toggle menu for smaller screens.
- **Hero Section:** Two-column layout pairing a travel headline, short descriptive paragraph, and CTA button on the left with a local travel illustration on the right.
- **Pure CSS CTA Hover Effect:** Smoothly scales (`scale(1.08)`) and tilts (`rotate(-3deg)`) the terracotta CTA button on hover without altering its color identity or causing horizontal overflow.
- **Keyboard Accessibility:** Includes `:focus-visible` styling for navigation links, the mobile menu button, and the CTA button.
- **Responsive Layout:** Adapts cleanly across desktop, laptop, tablet, and mobile viewports using Flexbox and CSS media queries.

## Technologies Used

- **HTML5** (Semantic elements: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- **CSS3** (Flexbox, CSS Transitions, CSS Transforms, Media Queries, `:hover`, `:focus-visible`)
- **Vanilla JavaScript** (Used solely for toggling the mobile navigation menu)
- **SVG** (Local travel-inspired illustration)

## Project Structure

```text
TuteDude-Task-Hover-Effects/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    └── images/
        └── travel-escape.svg
```

## Instructions to Run the Project

1. Download or clone the `TuteDude-Task-Hover-Effects` folder.
2. Open the folder and double-click `index.html` to open it directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
3. *(Optional)* Serve the folder with a local server (for example, `python -m http.server 8000` or the VS Code Live Server extension) and visit `http://localhost:8000`.

## Explanation of the CTA Hover Effect

The **"Explore Destinations"** button uses CSS `transform` and `transition` in `style.css`:

- **Normal State (`.cta-button`):** Starts at `transform: scale(1) rotate(0deg);` with a terracotta background (`#D96B43`) and a soft shadow. The `transition: transform 0.3s ease, box-shadow 0.3s ease;` property ensures all changes animate smoothly.
- **Hover State (`.cta-button:hover`):** Applies `transform: scale(1.08) rotate(-3deg);` and slightly deepens the shadow while keeping the exact `#D96B43` background color.
- **Mouse Leave:** Because the hover rule only applies while the pointer is over the button, moving the cursor away smoothly transitions the button back to `scale(1) rotate(0deg)` over `0.3s`.
- **Keyboard Focus (`.cta-button:focus-visible`):** Adds a high-contrast forest-green outline (`#1E4631`) with `outline-offset: 4px` so keyboard users can clearly see focus.

## Learning Outcomes

- Structuring a landing page using semantic HTML5 tags.
- Combining multiple CSS transform functions (`scale()` and `rotate()`) in a single hover interaction.
- Using `transition` for smooth enter and leave animations without JavaScript.
- Preventing horizontal overflow when elements scale up on hover.
- Implementing responsive layouts with Flexbox and media queries, plus progressive mobile navigation with vanilla JavaScript.

## Author

Samendra Bankar
