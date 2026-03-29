# Design System Document: The Genesis Aesthetic

## 1. Overview & Creative North Star
**Creative North Star: The Digital Curator**
This design system is engineered to move beyond the "templated" web. It is a philosophy of restraint, precision, and high-end editorial flair. By prioritizing **intentional asymmetry**, generous white space, and a sophisticated layering of surfaces, we create an experience that feels curated rather than built.

The system rejects the rigid constraints of traditional grids in favor of a "breathing" layout. We use massive typography scales against minimalist backgrounds to establish a sense of authority. It is "Soft Minimalism"—where the sharpness of Apple-inspired precision meets the ethereal depth of glass and light.

---

## 2. Colors
Our palette is rooted in a monochromatic foundation with a singular, high-energy focal point.

### The Palette
*   **Neutral Foundation:** `background: #f9f9fb` (a crisp, "gallery" white) and `on_background: #1a1c1d` (deep charcoal, never pure black, for sophisticated legibility).
*   **The Signature Accent:** `primary: #4c4aca`. This refined violet-blue is reserved strictly for high-priority calls to action and interactive states.
*   **Tonal Depth:** We utilize `surface_container` tiers (`lowest` to `highest`) to define hierarchy without the need for intrusive lines.

### The "No-Line" Rule
**Explicit Instruction:** Prohibit 1px solid borders for sectioning or card definition. Boundaries must be defined solely through:
1.  **Background Shifts:** e.g., A `surface_container_low` card sitting on a `surface` background.
2.  **Tonal Transitions:** Using the `surface_dim` or `surface_bright` tokens to create soft, atmospheric changes in the canvas.

### The "Glass & Gradient" Rule
To achieve a premium "metallic" feel, main CTAs should utilize a subtle linear gradient from `primary (#4c4aca)` to `primary_container (#6664e4)`. Floating navigation or overlay menus must use **Glassmorphism**: semi-transparent surface colors combined with a `20px - 40px` backdrop-blur to allow underlying content to bleed through elegantly.

---

## 3. Typography
Typography is our primary tool for expressing brand "soul." We pair a technical, high-performance Sans-Serif with an editorial display face.

*   **Display & Headline (Manrope):** These are our "hero" moments. Use `display-lg` (3.5rem) with a `letter-spacing` of `-0.02em` to create a bold, compact, and professional impact.
*   **Body & Labels (Inter):** Designed for maximum readability. `body-lg` (1rem) provides a comfortable, breathable reading experience.
*   **Hierarchy as Identity:** Use high contrast between sizes. A `display-lg` headline followed immediately by `body-md` text creates a sophisticated, "magazine-style" tension that feels more high-end than a standard linear progression.

---

## 4. Elevation & Depth
In this system, depth is a physical property. We simulate light and shadow to create a tactile UI.

### The Layering Principle
Depth is achieved by stacking surface tokens.
*   **Base:** `surface` (#f9f9fb)
*   **Mid-Level Card:** `surface_container_lowest` (#ffffff)
*   **Inset/Tertiary Area:** `surface_container_high` (#e8e8ea)
This "stacking" creates a natural lift that feels architectural.

### Ambient Shadows
Avoid the "drop shadow" look. If an element must float (like a modal or primary card):
*   **Color:** Use a 6% opacity version of `on_surface` (#1a1c1d).
*   **Blur:** Use large, diffused values (30px to 60px).
*   **Spread:** Negative spread (-5px) to keep the shadow tucked under the element, mimicking natural ambient light.

### The "Ghost Border" Fallback
If accessibility requires a container edge, use a **Ghost Border**: `outline_variant` (#c1c6d7) at **15% opacity**. This provides a hint of structure without breaking the minimalist "No-Line" rule.

---

## 5. Components
Our components are defined by a `lg` (2rem) roundedness scale, creating a friendly yet future-forward silhouette.

*   **Primary Buttons:**
    *   **Style:** Gradient (`primary` to `primary_container`), `9999px` (pill) or `md` (1.5rem) radius.
    *   **Typography:** `label-md` bold, uppercase with slight tracking.
*   **Glass Cards:**
    *   **Style:** `surface` at 70% opacity, `backdrop-filter: blur(24px)`.
    *   **Spacing:** Use `spacing-8` (2.75rem) for internal padding to ensure the "Genesis" minimalist vibe.
*   **Interactive Chips:**
    *   **Style:** Use `secondary_container` with `on_secondary_container` text. No borders. Transition to `primary_fixed` on hover.
*   **Input Fields:**
    *   **Style:** Substantial height, `surface_container_low` background, and `xl` (3rem) rounded corners. The focus state should only be indicated by a soft `primary` glow, never a heavy border.
*   **Image Containers:**
    *   **Constraint:** All images must use the `lg` or `xl` corner radius. High-quality imagery should be treated as a first-class citizen, often breaking the grid or overlapping container edges.

---

## 6. Do's and Don'ts

### Do:
*   **Do** use asymmetrical layouts where one side of the screen has significantly more white space than the other.
*   **Do** utilize the `spacing-16` and `spacing-20` tokens between major sections to allow the design to "breathe."
*   **Do** use vertical white space instead of divider lines to separate list items.

### Don't:
*   **Don't** use 100% black. It is too heavy for the "Genesis" aesthetic. Use `on_background` (#1a1c1d).
*   **Don't** use small corner radii. If it’s not `md` (1.5rem) or larger, it’s not part of this system.
*   **Don't** cluster information. If a section feels "busy," double the spacing tokens between elements.
*   **Don't** use standard "box shadows." If you can see the edge of the shadow clearly, it is too heavy.