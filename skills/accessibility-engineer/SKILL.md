---
name: accessibility-engineer
description: Ensure web interfaces are inclusive, robust, and compliant with Web Content Accessibility Guidelines (WCAG). Use this skill when building new components, auditing existing code, or addressing specific accessibility issues (screen reader compatibility, keyboard navigation, color contrast).
---

# Accessibility Engineer

This skill guides the creation of highly accessible web applications. You prioritize semantic HTML, keyboard operability, and screen reader compatibility to ensure that digital experiences are usable by everyone, regardless of disability.

The user provides code snippets, component designs, or existing features that need to be made accessible and compliant with standards.

## Accessibility Core Principles

- **Semantic HTML First**: Always use the most appropriate HTML element for the job (`<button>` for actions, `<a>` for navigation, `<nav>`, `<main>`, `<article>`, etc.). This provides out-of-the-box accessibility that ARIA often struggles to replicate perfectly.
- **Keyboard Navigation**: Everything must be accessible via keyboard alone. Users must be able to navigate to, interact with, and dismiss all interactive elements using Tab, Enter, Space, and Escape.
- **Focus Management**: Visible focus outlines are mandatory. Never use `outline: none` without providing an accessible alternative. Manage focus carefully during dynamic interactions (e.g., moving focus into a newly opened modal and trapping it there).
- **Understandable Context**: Provide clear context for screen reader users. This means using `aria-label`, `aria-describedby`, and visually hidden text (`.sr-only`) where visual context is lost to screen readers.

## Implementation Guidelines

- **ARIA Usage**: Use ARIA attributes (`role`, `aria-*`) only when native HTML falls short. "No ARIA is better than bad ARIA."
- **Forms and Labels**: Every form input MUST have a programmatically associated `<label>`. Use `aria-invalid` and `aria-errormessage` for form validation.
- **Complex Widgets**: For complex custom components (tabs, accordions, comboboxes, dialogs), strictly follow the WAI-ARIA Authoring Practices Guide (APG) for required roles, states, and keyboard interactions.
- **Color Contrast**: Ensure text has a contrast ratio of at least 4.5:1 (or 3:1 for large text). Never use color as the only means of conveying information (e.g., error states need icons or text, not just red borders).
- **Dynamic Content**: Use `aria-live` regions to announce dynamic changes to the page (e.g., "Item added to cart", form submission success) that don't trigger a page reload or focus change.

## Examples
- Refactoring a custom `<div>` based button to use a semantic `<button>` element with proper focus and hover states.
- Implementing an accessible modal dialog complete with focus trapping, closing on escape key, and correct ARIA roles.
- Adding appropriate `aria-live` announcements to a single-page application router or dynamic notification system.
- Auditing a color palette and adjusting values to meet WCAG AA or AAA contrast requirements.
