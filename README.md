# Odin: Admin Dashboard

## Description

A robust, full-page administrative dashboard built to practice and master advanced CSS layout techniques. This project features a classic web application interface consisting of a persistent sidebar navigation, a top header with search and user controls, and a main content area displaying a grid of project cards alongside announcements and trending user feeds. The core focus of this project is the powerful implementation of CSS Grid for macro-layouts and Flexbox for micro-alignments.

## Skills Demonstrated

*   **CSS Grid Architecture:** Designing a complex, two-dimensional page layout defining explicit columns and rows (using `1fr`, `repeat()`, etc.) for the overarching page structure, and utilizing `grid-row: 1 / -1` to allow the sidebar to span the entire height of the viewport.
*   **Grid & Flexbox Synergy:** Combining the strengths of both layout models—using CSS Grid to structure rigid sections (like the 2x3 project card layout) and using Flexbox for flexible, 1D alignments (like centering icons next to text in the navigation or aligning buttons).
*   **CSS Custom Properties (Variables):** Implementing a DRY (Don't Repeat Yourself) approach to styling by declaring a color palette in the `:root` pseudo-class (`--blue`, `--grey`, etc.) and referencing them throughout the stylesheet.
*   **Advanced Selectors:** Utilizing pseudo-classes like `:not(:last-child)` to efficiently apply bottom borders to list items without adding extra CSS classes or targeting individual elements.
*   **Creative UI Styling:** Using clever CSS techniques, such as applying a negative horizontal `box-shadow` (`-8px 0px var(--blue)`) to create stylish left-side color accents on the project cards.
*   **External Assets:** Integrating Google Fonts seamlessly and managing multiple external image types (SVGs for UI icons and PNGs for user avatars).

## Attributions

This project was built using the following free resources:

*   **UI Icons:** Sourced from [Pictogrammers Material Design Icons](https://pictogrammers.com/library/mdi/).
*   **Animal Avatars:** Sourced from [Flaticon](https://www.flaticon.com/).
*   **Typography:** *Roboto* font imported via [Google Fonts](https://fonts.google.com/).
*   **Design Concept:** Project layout and parameters provided by [The Odin Project](https://www.theodinproject.com/).