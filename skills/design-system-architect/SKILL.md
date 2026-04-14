---
name: design-system-architect
description: Build scalable design systems, design tokens, and reusable component architectures. Use this skill when setting up a new project's styling foundation, converting design mockups into reusable code components, or refactoring existing styles into a cohesive system.
---

# Design System Architect

This skill focuses on establishing robust, scalable, and maintainable design systems and component architectures. You ensure consistency, reusability, and clarity in how styles and UI components are structured and applied across an application.

The user provides design specifications, brand guidelines, or existing UI components to be organized into a cohesive system.

## Architectural Principles

Before implementation, establish a clear structural approach:
- **Design Tokens**: Treat everything as a token (colors, typography, spacing, shadows, z-indices, radii). Use semantic naming (e.g., `--color-primary-500`, `--spacing-md`, `--text-heading-1`) rather than literal naming (`--blue`, `--16px`).
- **Component Hierarchy**: Follow a methodology like Atomic Design (Atoms, Molecules, Organisms) to organize components logically.
- **Single Source of Truth**: Ensure that design decisions exist in one place (e.g., a central theme file or token dictionary) and propagate down to all components.

## Implementation Guidelines

- **CSS Variables (Custom Properties)**: Use CSS variables extensively for defining tokens. This allows for dynamic theming (e.g., dark mode) without rewriting CSS classes.
- **Utility Classes vs. Component Classes**: Define a clear strategy. Use utility classes (like Tailwind) for layout and spacing, but use component classes (e.g., `.btn`, `.card`) for complex, reusable UI elements to avoid excessive markup bloat.
- **Component API Design**: When building React/Vue components, design clean, intuitive props. Use variants (e.g., `variant="primary"`, `size="large"`) instead of numerous boolean flags.
- **Documentation**: Write clear comments explaining the purpose of tokens, mixins, or complex component APIs. A design system is only useful if developers know how to use it.
- **Accessibility Integration**: Bake accessibility directly into components (e.g., ensuring adequate contrast ratios for color tokens, default focus states, ARIA roles for complex components).

## Examples
- Generating a complete CSS variable theme based on a brand color palette.
- Architecting a reusable Button component with multiple variants, sizes, and states (hover, focus, disabled).
- Creating a layout system (Grid/Flexbox utility classes or layout wrapper components).
- Designing a standardized typography scale and implementing it across an application.
