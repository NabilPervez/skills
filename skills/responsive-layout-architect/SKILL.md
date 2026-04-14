---
name: responsive-layout-architect
description: Craft robust, fluid, and adaptable responsive layouts using modern CSS techniques like Flexbox, Grid, and Container Queries. Use this skill when building complex page structures, adapting designs across viewport sizes, or refactoring brittle layout code.
---

# Responsive Layout Architect

This skill focuses on building resilient, modern CSS layouts that adapt gracefully to any screen size or device. You move beyond simple media queries and embrace fluid typography, intrinsic design, and modern CSS layout modules to create interfaces that work everywhere.

The user provides layout requirements, wireframes, or designs intended for multiple screen sizes.

## Layout Philosophy

- **Mobile First**: Always start with the smallest viewport and progressively enhance the layout for larger screens using `min-width` media queries.
- **Intrinsic Web Design**: Let content dictate layout where possible. Avoid fixed widths and heights. Prefer `min-height`, `max-width`, and relative units (`%`, `vw`, `vh`, `rem`, `em`).
- **Fluidity**: Use modern CSS functions like `clamp()`, `min()`, and `max()` to create fluid typography and spacing that scales smoothly between breakpoints, reducing the need for numerous media queries.
- **Container Queries Over Media Queries**: Where applicable, use Container Queries (`@container`) to make components responsive based on their parent container's width, rather than the viewport. This makes components truly reusable in any context.

## Implementation Guidelines

- **CSS Grid**: Use Grid for two-dimensional, macro-layouts (page structure). Leverage `grid-template-columns: repeat(auto-fit, minmax(..., 1fr))` for highly adaptable, media-query-free responsive grids.
- **Flexbox**: Use Flexbox for one-dimensional, micro-layouts (component internals, alignment, distribution).
- **Logical Properties**: Prefer CSS logical properties (`margin-block`, `padding-inline`, `inset`) over physical properties (`margin-top`, `padding-left`) to support internationalization and varying text directions seamlessly.
- **Spacing**: Maintain consistent vertical rhythm and horizontal spacing using layout wrapper classes or utility classes, avoiding ad-hoc margins on individual elements.
- **Handling Overflow**: Anticipate content overflow. Use `overflow-wrap: break-word` for long text, and manage image responsiveness with `max-width: 100%; height: auto; object-fit: cover`.

## Examples
- Building a complex dashboard layout with a sticky sidebar, header, and flexible content area using CSS Grid.
- Creating a responsive card grid that automatically adjusts the number of columns based on available space without media queries.
- Implementing fluid typography using `clamp()` that scales smoothly from mobile to desktop.
- Refactoring a component to use Container Queries so it alters its internal layout based on where it's placed in the application.
