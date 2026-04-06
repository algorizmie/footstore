# Design System Strategy: High-End Editorial

## 1. Overview & Creative North Star
**Creative North Star: "The Sovereign Gallery"**

This design system is built to transform a premium apparel brand into a cultural landmark. It moves beyond standard e-commerce templates by adopting an editorial, gallery-inspired layout that celebrates Moroccan heritage through a lens of modern luxury. 

We achieve this by breaking the rigid "box-and-grid" mentality. By utilizing **intentional asymmetry**, high-contrast typography scales, and a philosophy of **Tonal Layering**, we create a digital experience that feels curated and tactile rather than programmed. The system balances the high-energy vibration of bold Moroccan Red (#E60000) and Deep Green (#006233) with expansive whitespace and sophisticated "frosted" surfaces, ensuring the brand remains professional, energetic, and premium.

---

## 2. Colors
Our palette is a dialogue between vibrant cultural symbols and refined neutrals.

### Palette Highlights
*   **Primary (#B70100) & Primary Container (#E60000):** The lifeblood of the system. Used for high-impact CTAs and key brand moments.
*   **Secondary (#146C3C) & Secondary Container (#A1F5B7):** Provides a grounding, organic contrast. Used for success states, sustainability messaging, and secondary actions.
*   **Tertiary (#705D00):** A sophisticated gold/ochre used sparingly for "Premium" or "Limited Edition" labels to elevate the product's perceived value.

### The "No-Line" Rule
To maintain a high-end editorial feel, **designers are prohibited from using 1px solid borders for sectioning.** 
*   **Rule:** Boundaries must be defined solely through background color shifts.
*   **Example:** A `surface-container-low` section sitting directly on a `surface` background. This creates a clean, architectural break without the "cheapening" effect of hairline strokes.

### The "Glass & Gradient" Rule
Flat colors can often feel static. To provide visual "soul":
*   **CTAs & Heroes:** Use subtle gradients transitioning from `primary` (#B70100) to `primary-container` (#E60000). 
*   **Floating Elements:** Utilize **Glassmorphism**. Floating navigation or overlays should use semi-transparent surface colors with a `backdrop-blur` (e.g., 20px). This allows the vibrant reds and greens of the product photography to bleed through, softening the interface.

---

## 3. Typography
The typography system is designed to mimic a high-fashion magazine, using **Manrope** for authoritative headers and **Plus Jakarta Sans** for modern, legible body copy.

*   **Display (Manrope - Bold):** `display-lg` (3.5rem) is used for hero statements. It should often be used with tight letter-spacing (-0.02em) to feel impactful.
*   **Headlines (Manrope - SemiBold):** `headline-lg` (2rem) handles section titles. In an editorial layout, these can be placed asymmetrically to lead the eye.
*   **Body (Plus Jakarta Sans - Medium):** `body-lg` (1rem) is the workhorse. Its high x-height ensures readability against complex backgrounds.
*   **Labels (Plus Jakarta Sans - Bold):** `label-md` (0.75rem) is used for uppercase metadata and micro-copy, providing a "technical" contrast to the fluid headers.

---

## 4. Elevation & Depth
In this system, depth is a matter of **Atmospheric Layering** rather than artificial dropshadows.

### The Layering Principle
Hierarchy is achieved by "stacking" the surface-container tiers. 
*   **Base:** `surface` (#FCF9F8)
*   **Secondary Level:** `surface-container-low` (#F6F3F2)
*   **Interactive Cards:** `surface-container-lowest` (#FFFFFF)
This stack creates a soft, natural lift that feels like fine paper layered on a desk.

### Ambient Shadows
If an element must "float" (e.g., a "Quick Add" button):
*   **Specs:** Shadows must be extra-diffused. Use a Blur of 30px–60px at a low opacity (4%–8%).
*   **Tinting:** The shadow color must be a tinted version of the `on-surface` color, never a pure black, to mimic natural ambient light.

### The "Ghost Border" Fallback
If accessibility requirements demand a border, use the **Ghost Border**: the `outline-variant` token at 15% opacity. It provides just enough definition without interrupting the visual flow.

---

## 5. Components

### Buttons
*   **Primary:** High-gloss `primary` background, `on-primary` text, `xl` (1.5rem) rounded corners. Use a subtle inner-glow (top white 10% overlay) for a premium "button" feel.
*   **Secondary:** `surface-container-highest` background. No border.
*   **WhatsApp CTA:** Use the brand's specific green (#006233) with a `full` (pill) roundedness for high-speed recognition.

### Cards & Product Grids
*   **Strictly No Dividers:** Use vertical white space (32px or 48px) to separate items.
*   **Product Cards:** Use a `surface-container-lowest` background with a `md` (0.75rem) corner radius. 
*   **Hover State:** Increase elevation through a subtle shift to a higher surface-container tier rather than a heavy shadow.

### Input Fields
*   **Style:** Minimalist. Use `surface-container-high` as a filled background. 
*   **Active State:** A 2px `primary` bottom-border only, or a subtle `primary` ghost-border.

### Selection Chips (Sizes/Colors)
*   **Unselected:** `surface-container-low` with `plusJakartaSans` typography.
*   **Selected:** `inverse-surface` with `inverse-on-surface` text. This high-contrast flip provides immediate feedback.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical layouts. Place a large `display-lg` heading on the left and a product image slightly offset to the right.
*   **Do** prioritize whitespace. In a "premium" system, the space you don't use is as important as the space you do.
*   **Do** use cultural iconography (like the star or Hamsa) as subtle watermark textures in `surface-container` backgrounds.

### Don't
*   **Don't** use 1px black borders. It destroys the "Editorial" illusion and makes the UI look like a wireframe.
*   **Don't** use generic Material Design shadows. They are too aggressive for this sophisticated palette.
*   **Don't** crowd the "Add to Cart" area. Keep the purchase path clean, using the `secondary-fixed` color for "In Stock" indicators to provide a calm, reassuring signal.