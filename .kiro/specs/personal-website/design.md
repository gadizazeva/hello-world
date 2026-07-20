# Personal Website Design

## Overview

The personal website is a single-page static site built with one HTML file (`index.html`) and one CSS file (`style.css`). No JavaScript is used. The page is divided into four main content sections — Hero, About Me, Hobbies, and Contact — each reachable via anchor navigation in the header. The design prioritizes readability and simplicity, making it easy for a beginner to understand and modify.

---

## Architecture

```
hello-world/
├── index.html       # Single HTML document, all content
└── style.css        # Single external stylesheet, all visual rules
```

The architecture is deliberately minimal:
- **No build tools** — plain files, open in any browser
- **No JavaScript** — pure HTML + CSS, anchor links handle navigation
- **Single stylesheet** — all CSS in one file, organized by section
- **CSS custom properties** — color palette and font size defined as variables at the top of the stylesheet for easy customization

---

## Components and Interfaces

### Header / Navigation Bar

- Rendered as a `<header>` element containing a site title (the owner's name as plain text) and a `<nav>` with four anchor links
- Sticky positioning (`position: sticky; top: 0`) keeps it visible while scrolling
- Links use `href="#hero"`, `href="#about"`, `href="#hobbies"`, `href="#contact"` to target section `id` attributes

### Hero Section (`<section id="hero">`)

- Full-width banner with a centered layout
- Contains an `<h1>` with the owner's name and a `<p>` tagline beneath it
- Background uses the accent color; text uses a contrasting light color
- Vertically centered using flexbox (`display: flex; flex-direction: column; align-items: center; justify-content: center`)

### About Me Section (`<section id="about">`)

- Standard content section with a `<h2>` heading and 1–3 `<p>` paragraphs
- Max-width container (`max-width: 700px; margin: 0 auto`) keeps line lengths comfortable to read
- Alternating section background (light background to visually separate from Hero)

### Hobbies Section (`<section id="hobbies">`)

- `<h2>` heading followed by a `<ul>` of hobby items
- List uses default or lightly styled bullets; items have comfortable line spacing
- Same max-width container as About Me

### Contact Section (`<section id="contact">`)

- `<h2>` heading, a short prompt sentence, and a `<a href="mailto:...">` link
- The mailto link is styled as a button (padding, border-radius, background color) so it reads as a clear call-to-action
- Uses the accent color for the button background with contrasting text

### Footer (`<footer>`)

- Simple one-line footer with a copyright notice
- Dark background, light text — visually anchors the bottom of the page

---

## Data Models

This is a static content site; there are no dynamic data models or state. All content is hard-coded in `index.html` using placeholder values:

| Placeholder | Location | Example value |
|---|---|---|
| Owner name | `<h1>`, `<header>` title, `<title>` | "Your Name" |
| Tagline | Hero `<p>` | "Aspiring developer · Lifelong learner" |
| Bio paragraphs | About Me `<p>` tags | Generic intro text |
| Hobby items | Hobbies `<li>` tags | Reading, Hiking, Photography |
| Email address | Contact `<a href="mailto:...">` | "yourname@example.com" |

---

## Visual Design

### Color Palette (max 4 colors)

Defined as CSS custom properties on `:root`:

```css
:root {
  --color-bg: #f9f9f9;        /* Page background — off-white */
  --color-surface: #ffffff;   /* Section cards / alternating bg */
  --color-accent: #2d6a4f;    /* Primary accent — deep green */
  --color-text: #1a1a1a;      /* Body text — near-black */
}
```

The accent color (`#2d6a4f` on `#f9f9f9`) meets WCAG AA contrast requirements for normal text (contrast ratio ≈ 7:1).

### Typography

```css
:root {
  --font-family: 'Segoe UI', Arial, sans-serif;
  --font-size-base: 16px;
  --font-size-h1: 2.5rem;
  --font-size-h2: 1.75rem;
}

body {
  font-family: var(--font-family);
  font-size: var(--font-size-base);
  color: var(--color-text);
}
```

- All body text is at least 16px (satisfies Requirement 3.3)
- Heading sizes use `rem` units so they scale with browser preferences
- Only system sans-serif fonts are used — no external font loading needed

### Layout

```
┌─────────────────────────────────────────┐
│  HEADER  [Your Name]   Nav: Home About… │  ← sticky
├─────────────────────────────────────────┤
│                                         │
│   HERO   Your Name · Tagline            │  ← accent bg, centered
│                                         │
├─────────────────────────────────────────┤
│   ABOUT ME                              │  ← light bg
│   Paragraph…                            │
├─────────────────────────────────────────┤
│   HOBBIES                               │  ← off-white bg
│   • Reading                             │
│   • Hiking                              │
│   • Photography                         │
├─────────────────────────────────────────┤
│   CONTACT                               │  ← light bg
│   [Email Me →]                          │
├─────────────────────────────────────────┤
│  FOOTER  © 2024 Your Name               │  ← dark bg
└─────────────────────────────────────────┘
```

### Responsiveness

- All layout uses `width: 100%` with `max-width` on content containers
- No fixed pixel widths on major blocks; padding uses relative units
- The nav bar wraps naturally at narrow widths (`flex-wrap: wrap`)
- Tested breakpoint: 375px (iPhone SE / smallest common viewport)
- No media query required for basic readability, but an optional one can tighten spacing at `@media (max-width: 480px)`

---

## Error Handling

This is a static HTML/CSS site with no server-side logic or JavaScript. Error handling is limited to graceful degradation:

| Scenario | Handling |
|---|---|
| Image fails to load | `alt` attribute provides text fallback |
| CSS fails to load | HTML5 semantic structure remains readable without styles |
| mailto: not configured on device | Browser shows its own warning — no action needed from the site |
| Anchor link target missing | Browser stays at current scroll position — mitigated by using consistent `id` attributes |

---

## Testing Strategy

Property-based testing is **not applicable** to this feature. The deliverable is a static HTML/CSS page with no pure functions, algorithmic logic, or data transformations to test universally. The correct testing approach is manual verification and example-based checks.

### Manual / Example-Based Checklist

**Structure and Navigation (Requirement 1)**
- [ ] Page loads without errors in a modern browser (Chrome, Firefox)
- [ ] Header is visible and stays at the top when scrolling
- [ ] All four nav links scroll to the correct section

**Hero Section (Requirement 2)**
- [ ] `<h1>` with owner's name is present and prominent
- [ ] Tagline paragraph is visible beneath the name
- [ ] Text is readable against the accent background (visual check)

**About Me Section (Requirement 3)**
- [ ] Section heading reads "About Me"
- [ ] At least one paragraph of bio text is present
- [ ] Body font size renders at 16px or larger (browser DevTools check)

**Hobbies Section (Requirement 4)**
- [ ] Section heading reads "Hobbies"
- [ ] An unordered list (`<ul>`) contains at least three items

**Contact Section (Requirement 5)**
- [ ] Section heading reads "Contact"
- [ ] A `mailto:` link is present and styled as a button
- [ ] Clicking the link opens the default email client

**Visual Design (Requirement 6)**
- [ ] Only `style.css` is linked; no inline styles or `<style>` blocks
- [ ] Font is sans-serif throughout
- [ ] No more than four colors are used
- [ ] Page renders correctly at 375px viewport width (browser DevTools responsive mode)

**Accessibility (Requirement 7)**
- [ ] Page passes HTML5 validation (validator.w3.org)
- [ ] Only one `<h1>` exists; section headings use `<h2>`
- [ ] `<title>` tag contains a meaningful description
- [ ] Any images include descriptive `alt` text

### Tools

- **HTML validation**: [W3C Markup Validator](https://validator.w3.org/)
- **Color contrast**: [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- **Responsive preview**: Browser DevTools responsive mode (375px breakpoint)
