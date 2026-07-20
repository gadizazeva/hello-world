# Implementation Plan: Personal Website

## Overview

Build a single-page static personal website using only `index.html` and `style.css`. No JavaScript, no build tools, no external fonts. Tasks follow the visual layout top-to-bottom and are wired together in the final integration step.

---

## Tasks

- [ ] 1. Set up project files and global styles
  - [ ] 1.1 Create `index.html` with HTML5 boilerplate
    - Add `<!DOCTYPE html>`, `<html lang="en">`, `<head>` (with `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, `<title>Your Name — Personal Website</title>`, and `<link rel="stylesheet" href="style.css">`), and an empty `<body>`
    - _Requirements: 7.1, 7.4_
  - [ ] 1.2 Create `style.css` with CSS custom properties and global reset
    - Define `:root` variables: `--color-bg: #f9f9f9`, `--color-surface: #ffffff`, `--color-accent: #2d6a4f`, `--color-text: #1a1a1a`, `--font-family: 'Segoe UI', Arial, sans-serif`, `--font-size-base: 16px`, `--font-size-h1: 2.5rem`, `--font-size-h2: 1.75rem`
    - Add global `body` reset: `margin: 0`, `font-family: var(--font-family)`, `font-size: var(--font-size-base)`, `color: var(--color-text)`, `background-color: var(--color-bg)`
    - _Requirements: 6.1, 6.2, 6.3_

- [ ] 2. Implement the Header and Navigation Bar
  - [ ] 2.1 Write the header HTML
    - Add a `<header>` element inside `<body>` containing a site-title span (owner's name as plain text) and a `<nav>` with four `<a>` anchor links: `href="#hero"` (Home), `href="#about"` (About), `href="#hobbies"` (Hobbies), `href="#contact"` (Contact)
    - Wrap all remaining page content in a `<main>` element after the `<header>`
    - _Requirements: 1.1, 1.3, 7.1_
  - [ ] 2.2 Style the header and navigation
    - In `style.css`, add rules for `header`: `position: sticky`, `top: 0`, `background: var(--color-surface)`, padding, and a bottom border for visual separation
    - Style `nav` links with horizontal spacing, `text-decoration: none`, and `color: var(--color-accent)`
    - Use `display: flex` and `flex-wrap: wrap` on the `nav` so links wrap naturally at narrow widths
    - _Requirements: 1.1, 6.3, 6.4_

- [ ] 3. Implement the Hero Section
  - [ ] 3.1 Write the hero HTML
    - Inside `<main>`, add `<section id="hero">` containing `<h1>Your Name</h1>` and `<p>Aspiring developer · Lifelong learner</p>`
    - _Requirements: 1.2, 2.1, 2.2, 7.1, 7.2_
  - [ ] 3.2 Style the hero section
    - In `style.css`, add rules for `#hero`: `background: var(--color-accent)`, `color: #ffffff`, `display: flex`, `flex-direction: column`, `align-items: center`, `justify-content: center`, `text-align: center`, generous `padding`
    - Set `h1` inside `#hero` to `font-size: var(--font-size-h1)`
    - _Requirements: 2.2, 2.3, 6.3_

- [ ] 4. Implement the About Me Section
  - [ ] 4.1 Write the about HTML
    - Add `<section id="about">` with `<h2>About Me</h2>` and 1–3 placeholder `<p>` paragraphs of bio text (e.g., "Hi, I'm Your Name, a …")
    - _Requirements: 1.2, 3.1, 3.2, 7.1, 7.2_
  - [ ] 4.2 Style the about section
    - In `style.css`, add rules for `#about`: `background: var(--color-surface)`, section-level `padding`
    - Add a `.section-content` wrapper class: `max-width: 700px`, `margin: 0 auto` — apply it to the inner content div if desired, or style the section directly
    - Set `h2` to `font-size: var(--font-size-h2)` and confirm body text is at least 16px via `var(--font-size-base)`
    - _Requirements: 3.3, 6.4_

- [ ] 5. Implement the Hobbies Section
  - [ ] 5.1 Write the hobbies HTML
    - Add `<section id="hobbies">` with `<h2>Hobbies</h2>` and a `<ul>` containing at least three `<li>` items: Reading, Hiking, Photography
    - _Requirements: 1.2, 4.1, 4.2, 4.3, 7.1, 7.2_
  - [ ] 5.2 Style the hobbies section
    - In `style.css`, give `#hobbies` a `background: var(--color-bg)` and matching section padding
    - Style `#hobbies ul` and `li` for comfortable line spacing (`line-height: 1.8`) and left padding
    - _Requirements: 4.2, 6.4_

- [ ] 6. Implement the Contact Section
  - [ ] 6.1 Write the contact HTML
    - Add `<section id="contact">` with `<h2>Contact</h2>`, a short prompt `<p>` ("Get in touch — I'd love to hear from you."), and `<a href="mailto:yourname@example.com" class="btn">Email Me →</a>`
    - _Requirements: 1.2, 5.1, 5.2, 5.3, 7.1, 7.2_
  - [ ] 6.2 Style the contact section and button
    - In `style.css`, give `#contact` a `background: var(--color-surface)` and matching section padding
    - Add `.btn` rules: `display: inline-block`, `background: var(--color-accent)`, `color: #ffffff`, `padding: 0.75rem 1.5rem`, `border-radius: 4px`, `text-decoration: none`
    - _Requirements: 5.4, 6.3_

- [ ] 7. Implement the Footer
  - [ ] 7.1 Write the footer HTML
    - Add `<footer>` after `</main>` with `<p>© 2024 Your Name</p>`
    - _Requirements: 1.4, 7.1_
  - [ ] 7.2 Style the footer
    - In `style.css`, add rules for `footer`: `background: var(--color-text)`, `color: #ffffff`, `text-align: center`, `padding`
    - _Requirements: 1.4, 6.3_

- [ ] 8. Accessibility polish and responsive verification
  - [ ] 8.1 Verify and complete semantic HTML structure
    - Confirm the document uses exactly one `<h1>`, `<h2>` for each section heading, and that `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>` are all present
    - Confirm the `<title>` tag in `<head>` contains a meaningful description (e.g., "Your Name — Personal Website")
    - Add `alt=""` on any decorative images or a descriptive `alt` on any content images
    - _Requirements: 7.1, 7.2, 7.3, 7.4_
  - [ ] 8.2 Ensure responsive layout at 375px
    - Confirm no element uses a fixed pixel width wider than the viewport
    - Ensure `padding` and `margin` use relative units or small pixel values that won't cause overflow
    - Add `@media (max-width: 480px)` rules if nav links or headings overflow at narrow widths (reduce padding/font sizes as needed)
    - _Requirements: 6.4_

- [ ] 9. Final checkpoint — Manual verification
  - Open `index.html` in a browser and verify all four nav links scroll to the correct section
  - Confirm the page renders without horizontal scroll at 375px (browser DevTools responsive mode)
  - Validate HTML at validator.w3.org and resolve any errors
  - Check color contrast for the accent color using WebAIM Contrast Checker
  - Ask the user if any questions arise before closing the task

---

## Notes

- No JavaScript, build tools, or external fonts — plain HTML and CSS only
- All placeholder content (name, email, bio, hobbies) should be replaced by the owner before publishing
- No property-based tests apply to this static site; all verification is manual/example-based per the design's testing checklist
- Task 9 is a manual verification checkpoint and is not included in the dependency graph

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "3.1", "4.1", "5.1", "6.1", "7.1"] },
    { "id": 2, "tasks": ["2.2", "3.2", "4.2", "5.2", "6.2", "7.2"] },
    { "id": 3, "tasks": ["8.1", "8.2"] }
  ]
}
```
