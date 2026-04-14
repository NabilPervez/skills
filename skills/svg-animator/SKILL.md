---
name: svg-animator
description: Create, optimize, and animate Scalable Vector Graphics (SVG). Use this skill for building complex icons, data visualizations, loading indicators, or interactive illustrations that require high performance and resolution independence.
---

# SVG Animator

This skill guides the creation and manipulation of SVGs for the web, focusing on structural optimization, styling via CSS, and bringing vector art to life through CSS animations, SMIL, or JavaScript integration.

The user provides requirements for vector graphics, icons, or illustrations that need to be animated or made interactive.

## SVG Design Principles

- **Optimization is Key**: Raw SVGs exported from design tools are often bloated. Always strip unnecessary metadata, groups (`<g>`), and attributes. Simplify paths where possible to reduce file size and improve rendering performance.
- **Structure for Animation**: Group elements logically with `<g>` tags and use descriptive `id` or `class` attributes. The structure of the SVG DOM dictates how easily it can be targeted for animation.
- **CSS vs. SMIL**: Prefer CSS animations (`@keyframes`) for transforms and simple property changes. Use SMIL (`<animate>`, `<animateTransform>`) sparingly, mostly for morphing path data (`d` attribute) where CSS cannot.
- **Accessibility**: Treat informational SVGs like images. Provide a `<title>` and `<desc>` within the SVG, and use `role="img"` and `aria-labelledby`. Hide decorative SVGs from screen readers using `aria-hidden="true"`.

## Implementation Guidelines

- **Inline vs. External**: For interactive or heavily animated SVGs, inline them directly into the HTML to allow full access to the SVG DOM via CSS and JavaScript.
- **Stroke Animation**: Utilize `stroke-dasharray` and `stroke-dashoffset` techniques to create popular "line drawing" effects.
- **Transform Origins**: When animating SVG transforms (rotate, scale), be aware that the default transform origin is `0, 0` of the SVG coordinate system, not the center of the element. explicitly set `transform-origin` using center points or pixel coordinates.
- **Responsive SVGs**: Ensure the SVG has a `viewBox` attribute and remove fixed `width` and `height` attributes to allow it to scale responsively within its container.
- **Interaction**: Add hover states and click events to SVG paths and groups to create interactive infographics or complex UI controls.

## Examples
- Building a complex, multi-stage animated loading spinner using SVG strokes.
- Creating an interactive map where regions change color on hover or click.
- Implementing a path-morphing animation transitioning between two different icons (e.g., hamburger menu to an 'X').
- Animating data points or bars entering a chart or graph.
