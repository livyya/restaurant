---
name: Guulak Contemporary
colors:
  surface: '#faf9f6'
  surface-dim: '#dbdad7'
  surface-bright: '#faf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeeb'
  surface-container-high: '#e9e8e5'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1a'
  on-surface-variant: '#444748'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f2f1ee'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#b61620'
  on-secondary: '#ffffff'
  secondary-container: '#da3335'
  on-secondary-container: '#fffbff'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdad6'
  secondary-fixed-dim: '#ffb3ad'
  on-secondary-fixed: '#410004'
  on-secondary-fixed-variant: '#930012'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#faf9f6'
  on-background: '#1a1c1a'
  surface-variant: '#e3e2e0'
typography:
  display-xl:
    fontFamily: Epilogue
    fontSize: 4.5rem
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 2.5rem
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Epilogue
    fontSize: 1.75rem
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Noto Serif
    fontSize: 1.125rem
    fontWeight: '400'
    lineHeight: '1.7'
  body-md:
    fontFamily: Noto Serif
    fontSize: 1rem
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Epilogue
    fontSize: 0.875rem
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin: 32px
  stack-sm: 16px
  stack-md: 32px
  stack-lg: 64px
---

## Brand & Style

The brand personality is sophisticated, precise, and culturally resonant. It balances the high-energy pulse of modern Seoul with the mindful, slow-paced heritage of traditional Korean dining. This design system evokes a sense of "quiet luxury"—where the quality of the ingredients and the craft of the preparation are mirrored in the clarity of the interface.

The design style follows a **Minimalist** philosophy enriched with **Tactile** accents. It utilizes generous negative space to allow food photography to breathe, while employing subtle textures reminiscent of Hanji (traditional paper) and ceramics. The interface is intentionally "uncluttered" to guide the user toward a premium sensory experience, prioritizing legibility and effortless navigation.

## Colors

The palette is rooted in the "Obangsaek" traditional color spectrum but filtered through a contemporary lens. 

- **Deep Charcoal (Primary):** Replaces standard black to provide a softer, more organic depth. It is used for primary text and structural elements to ground the design.
- **Warm White (Neutral):** The canvas of the system. It avoids the sterile feel of pure white, opting for a creamy, ceramic-inspired tone that feels inviting.
- **Gochujang Red (Secondary):** A vibrant, high-energy accent used sparingly for calls to action and critical highlights, reflecting the heat and heart of the cuisine.
- **Soft Gold (Tertiary):** Used for fine details, iconography, and decorative borders, symbolizing the premium nature of the brand and brass-ware (Bangjja Yugi) traditions.

## Typography

This design system utilizes a high-contrast typographic pairing to bridge the modern and the traditional. 

**Epilogue** serves as the headline and label face. Its geometric yet expressive nature provides a bold, contemporary structural feel. It should be used for menu categories, section headers, and navigation to establish a rhythmic visual hierarchy.

**Noto Serif** is used for body copy and descriptions. Its refined serifs and literary character provide an elegant counterpoint to the sans-serif headings, making long-form menu descriptions or brand stories highly readable and sophisticated. Use generous line-height for body text to maintain the open, airy aesthetic.

## Layout & Spacing

This design system employs a **Fixed Grid** model centered on a 12-column architecture for desktop and a 4-column architecture for mobile. The layout philosophy is built on "meaningful intervals"—using an 8pt rhythm to ensure every element has room to exist without crowding others.

Spacing should be used to group related items (like a dish and its price) tightly, while using larger "stack" units to separate distinct menu sections. Margins are intentionally wide to frame the content, mimicking the presentation of a well-plated dish where the negative space of the plate is as important as the food itself.

## Elevation & Depth

Hierarchy is established through **Tonal Layers** and extremely subtle **Ambient Shadows**. This design system avoids aggressive depth, preferring to feel flat and grounded like a table setting.

- **Surface Levels:** The primary background uses the Warm White. Secondary containers (like cards or sidebars) use a slightly darker off-white or a very faint charcoal tint to create separation.
- **Shadows:** When used, shadows should be highly diffused with low opacity (3-5%), tinted with the Primary Charcoal color rather than pure black. This prevents "dirty" looking UI and maintains a soft, premium feel.
- **Overlays:** Use semi-transparent Deep Charcoal for modals to focus the user’s attention, creating a dramatic, high-contrast moment that highlights the content within.

## Shapes

The shape language is **Soft**, favoring architectural precision over playful curves. 

Standard components use a subtle 4px (0.25rem) radius. This creates an inviting touch without sacrificing the "sleek" and modern intent of the brand. For large imagery or featured content blocks, a larger 12px radius may be used to soften the visual impact. Buttons and interactive chips should maintain the subtle soft edge, avoiding pill-shapes to stay aligned with the premium, structured aesthetic.

## Components

- **Buttons:** Primary buttons are solid Deep Charcoal with Warm White text. Secondary buttons are outlined in Gold or Charcoal. Hover states should involve a subtle shift in background tone or a slight elevation increase.
- **Input Fields:** Use "minimalist" styling—a bottom border in soft grey that turns Charcoal or Red on focus. This mimics the lines of traditional calligraphy grids.
- **Cards:** Cards should have no visible border; instead, use a subtle tonal shift from the background or a very light ambient shadow. Images within cards should always be full-bleed at the top.
- **Chips/Tags:** Used for dietary labels (e.g., "Vegan", "Spicy"). These should use the Red accent for warnings/heat and Gold for premium recommendations, using a light fill version of the color with dark text.
- **Lists:** Menu lists should feature the dish name in Epilogue (Bold) and the price in Noto Serif (Italic), separated by a subtle dotted leader or significant whitespace.
- **Interactive Details:** Use Gold for fine-line dividers and icons. Icons should be thin-stroke (1.5pt) to match the elegant typography.