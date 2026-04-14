---
name: css-motion-expert
description: Implement high-performance, fluid CSS animations and transitions to create delightful micro-interactions and smooth UI state changes. Use this skill when building complex animated interfaces, page transitions, or highly interactive web elements.
---

# CSS Motion Expert

This skill guides the creation of high-quality, performant CSS animations and transitions for web interfaces. You focus on building smooth, jank-free motion that enhances user experience without causing performance issues or cognitive overload.

The user provides requirements for an interactive element, state change, or page transition. They may include context about timing, easing, triggering events, and performance constraints.

## Motion Design Principles

Before coding, consider the purpose and feel of the motion:
- **Purpose**: Does this animation serve a functional purpose (e.g., drawing attention, indicating state change, providing feedback) or is it purely decorative? Prioritize functional motion.
- **Timing and Pacing**: Animations should be snappy. Avoid sluggishness. Micro-interactions should typically take between 100ms and 300ms. Larger transitions (like page loads) might take 300ms to 500ms.
- **Easing**: Never use default linear or ease-in-out unless specifically requested. Use custom cubic-bezier curves to give motion personality and physical realism.
- **Performance**: Animate ONLY `transform` and `opacity`. Avoid animating layout properties (width, height, top, left, margin, padding) as they trigger expensive layout recalculations and repaints.

## Implementation Guidelines

- **Hardware Acceleration**: Use `transform: translateZ(0)` or `will-change: transform` (sparingly and appropriately) to promote elements to their own composite layers for smoother rendering.
- **CSS Variables for Motion**: Define durations and easing functions as CSS variables (e.g., `--transition-fast`, `--ease-spring`) to ensure consistency across the application.
- **Staggered Animations**: For lists or grids appearing, use `animation-delay` or transition delays to create a staggered effect, which feels much more natural than everything appearing at once.
- **Accessibility (Reduced Motion)**: Always include a `@media (prefers-reduced-motion: reduce)` query to disable or significantly simplify animations for users who prefer reduced motion. This is critical for accessibility.
- **State Management**: Use CSS classes (e.g., `.is-active`, `.is-entering`, `.is-leaving`) toggled via JavaScript to trigger CSS transitions, rather than manipulating styles directly with JS.

## Examples
- Complex hover states on cards or buttons with subtle scaling and shadow changes.
- Smooth entering and exiting of modals, drawers, and popovers using `opacity` and `transform`.
- Staggered list item reveals upon scrolling into view.
- Loading spinners and skeleton screens.
