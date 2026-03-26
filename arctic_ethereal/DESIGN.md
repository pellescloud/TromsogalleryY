# Design System Strategy: The Arctic Minimalist

## 1. Overview & Creative North Star
**Creative North Star: "The Glacial Gallery"**
This design system is not a store; it is a curated exhibition. We are moving beyond the "e-commerce template" by treating every digital interface as a high-end physical gallery space in the heart of Reykjavík. The goal is to let the photography breathe. We achieve this through **Atmospheric Expansion**—using exaggerated white space and intentional asymmetry to mimic the vastness of the Arctic landscape. 

The layout should feel "unanchored." By avoiding rigid boxes and heavy borders, we allow the imagery to float, creating a sense of weightlessness and premium quality. We prioritize the "quiet" moments in the UI to make the "loud" moments (the photography) more impactful.

---

## 2. Colors: The Tonal Palette
We are using a palette of environmental neutrals and deep atmospheric blues to ground the experience.

*   **Primary (`#000000`) & On-Primary (`#ffffff`):** Reserved strictly for high-impact calls to action and critical text.
*   **Surface Hierarchy (`#f7f9fb` to `#ffffff`):** Our "Snow & Ice" foundation. 
*   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. To separate the header from the hero, or a product grid from a filter bar, use a background shift from `surface` to `surface-container-low`.
*   **Surface-Nesting:** To create depth without clutter, nest a `surface-container-lowest` card inside a `surface-container` section. This creates a "soft lift" that feels organic rather than mechanical.
*   **The Glass & Gradient Rule:** For floating navigation or overlays, use `surface` at 80% opacity with a `backdrop-blur` of 20px. Use a subtle linear gradient (from `primary` to `primary-container`) on checkout buttons to give them a "polished stone" density.

---

## 3. Typography: Editorial Authority
We utilize **Inter** with a highly disciplined approach to weight and tracking.

*   **Display & Headlines:** (Display-LG to Headline-SM). These must use a letter-spacing of `+0.05em` to `+0.1em`. This "breathing room" between characters is the hallmark of high-end Scandinavian design.
*   **The Narrative Scale:**
    *   **Display-LG (3.5rem):** Used for atmospheric titles. Overlap these slightly with imagery to break the grid.
    *   **Body-MD (0.875rem):** Our workhorse. Ensure a line-height of 1.6 to maintain readability against high-contrast backgrounds.
    *   **Label-SM (0.6875rem):** Use `on-surface-variant` for metadata (camera specs, location coordinates). It should feel like a whisper, not a shout.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are too heavy for an Arctic aesthetic. We use light and tone to define space.

*   **The Layering Principle:** Depth is achieved by stacking. A `surface-container-highest` element (like a modal) should sit atop a `surface-dim` overlay. No borders required.
*   **Ambient Shadows:** If a product card requires a "floating" effect, use a shadow with a 40px blur, 0% spread, and 4% opacity using a tint of `primary-container`. This mimics the soft, diffused light of a polar cloudy day.
*   **The "Ghost Border" Fallback:** If a UI element (like an input field) risks disappearing, use the `outline-variant` token at **15% opacity**. It should be barely perceptible—a "suggestion" of a boundary.
*   **Glassmorphism:** Use semi-transparent `surface-container-lowest` for hover states on images. This allows the colors of the photography to bleed through the UI controls, integrating the interface with the art.

---

## 5. Components: Minimalist Utility

### Buttons
*   **Primary:** Solid `primary` background, `on-primary` text. No shadow. Corner radius: `md` (0.75rem).
*   **Secondary:** `surface-container-highest` background. Text in `on-surface`. This should feel like a soft pebble.
*   **Tertiary/Ghost:** Underlined text only, using `label-md` specs. No containing box.

### Inputs & Controls
*   **Text Inputs:** Forbid the 4-sided box. Use a 1px `outline-variant` (at 20% opacity) only on the bottom edge. On focus, transition the bottom line to `primary`.
*   **Checkboxes/Radios:** Use `tertiary-fixed-dim` for selected states to provide a "Glacial Cyan" pop without breaking the minimalist palette.

### Cards & Lists
*   **The "No-Divider" Mandate:** Forbid the use of horizontal rules (`<hr>`). Separate list items using the `3` (1rem) spacing token. Use vertical white space as the separator.
*   **Product Cards:** Images should have a `DEFAULT` (0.5rem) radius. Text should be left-aligned with a significant `8` (2.75rem) bottom margin to create an editorial "white-wall" effect.

### Special Component: The "Metadata Overlay"
*   Small, semi-transparent glass chips (`surface` at 60% + blur) that sit in the corner of photos, displaying ISO, Aperture, and Location using `label-sm`.

---

## 6. Do’s and Don’ts

### Do:
*   **Use Asymmetry:** Place a heading on the far left and the body copy on the far right. Use the vacuum of space to create tension.
*   **Embrace the "Empty" Square:** If a grid has an odd number of photos, leave the last slot empty. Do not stretch images to fit.
*   **Prioritize the Image:** UI controls (arrows, close buttons) should remain hidden or at 30% opacity until a user interaction occurs.

### Don’t:
*   **Don't use pure grey shadows:** Always tint your shadows with a hint of `primary-container` (Midnight Blue) to keep them "cool."
*   **Don't use bold weights for body copy:** High-end minimalism relies on the elegance of Regular and Light weights. Use `primary` color for emphasis instead of a heavier weight.
*   **Don't crowd the edges:** Maintain a minimum page margin of `12` (4rem) on desktop. The content should feel like it's floating in a vast landscape.