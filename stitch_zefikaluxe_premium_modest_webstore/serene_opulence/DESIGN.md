---
name: Serene Opulence
colors:
  surface: '#fff8f9'
  surface-dim: '#e3d7db'
  surface-bright: '#fff8f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fef0f5'
  surface-container: '#f8ebef'
  surface-container-high: '#f2e5e9'
  surface-container-highest: '#ecdfe4'
  on-surface: '#201a1d'
  on-surface-variant: '#51434a'
  inverse-surface: '#362e32'
  inverse-on-surface: '#fbedf2'
  outline: '#83737b'
  outline-variant: '#d5c1ca'
  surface-tint: '#8c4675'
  primary: '#541643'
  on-primary: '#ffffff'
  primary-container: '#6f2d5b'
  on-primary-container: '#ed99cd'
  inverse-primary: '#ffade0'
  secondary: '#7a5173'
  on-secondary: '#ffffff'
  secondary-container: '#fecbf3'
  on-secondary-container: '#7a5274'
  tertiary: '#3f273c'
  on-tertiary: '#ffffff'
  tertiary-container: '#573d53'
  on-tertiary-container: '#cba9c3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd8ed'
  primary-fixed-dim: '#ffade0'
  on-primary-fixed: '#3b002e'
  on-primary-fixed-variant: '#712e5c'
  secondary-fixed: '#ffd7f5'
  secondary-fixed-dim: '#e9b7df'
  on-secondary-fixed: '#2f0f2d'
  on-secondary-fixed-variant: '#603a5a'
  tertiary-fixed: '#fcd8f3'
  tertiary-fixed-dim: '#dfbcd7'
  on-tertiary-fixed: '#291427'
  on-tertiary-fixed-variant: '#583f54'
  background: '#fff8f9'
  on-background: '#201a1d'
  surface-variant: '#ecdfe4'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 48px
    fontWeight: '500'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 36px
    fontWeight: '500'
    lineHeight: '1.2'
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.2'
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style
The design system is centered on a "Soft Luxury" aesthetic, blending the traditional elegance of high-end modest fashion with a contemporary, airy digital experience. The brand personality is feminine, poised, and nurturing, targeting a discerning audience that values quality and spiritual grace.

The visual style leans into **Minimalism** with **Tactile** accents. It utilizes expansive whitespace to allow product imagery to breathe, while subtle textures and Champagne Gold details provide a sense of physical craft. The emotional response should be one of immediate calm and "quiet luxury," moving away from aggressive e-commerce tactics in favor of a curated, editorial-feeling boutique.

## Colors
The palette is a sophisticated tonal progression of plums and lavenders, anchored by a warm, organic neutral base. 

- **Primary (Deep Plum):** Used for key actions, brand marks, and high-level headings. It provides the necessary weight and authority.
- **Secondary & Accent (Lavender/Mauve):** These shades facilitate tonal layering for backgrounds, hover states, and categorization without introducing harsh contrast.
- **Champagne Gold:** Reserved strictly for "High-End" markers—thin borders, iconography accents, and premium callouts.
- **Warm Ivory & Soft Blush:** These form the canvas of the UI, replacing stark whites to ensure the experience feels soft on the eyes and physically evocative of fabric.

## Typography
The typography strategy relies on the contrast between the high-serif elegance of **EB Garamond** (as a high-quality alternative to Cormorant) and the clean, approachable nature of **Be Vietnam Pro**.

- **Serif Headings:** Use EB Garamond for all editorial titles, product names, and section headers. Its high contrast between thick and thin strokes mirrors the delicacy of silk and chiffon.
- **Sans-Serif Body:** Use Be Vietnam Pro for descriptions, UI labels, and navigation. It provides a contemporary balance to the serif, ensuring legibility at smaller scales.
- **Letter Spacing:** Apply generous tracking to all-caps labels to enhance the "luxury" feel of navigation and category tags.

## Layout & Spacing
This design system utilizes a **Fixed Grid** on desktop (12 columns) and a **Fluid Grid** on mobile (4 columns). 

- **Editorial Rhythm:** Horizontal spacing is wide to emphasize exclusivity. Avoid crowding elements; every product image should be treated like a gallery piece.
- **Verticality:** Use large section gaps (80px+) to separate distinct collection stories. 
- **Content Reflow:** On mobile, imagery should transition to full-width or a 2-column masonry staggered layout to maintain the "boutique" aesthetic without sacrificing clarity.

## Elevation & Depth
Depth is created through **Tonal Layering** and **Ambient Shadows** rather than traditional elevation scales.

- **Shadows:** Use extremely soft, low-opacity shadows (e.g., `box-shadow: 0 10px 30px rgba(59, 36, 52, 0.05)`). The shadow color should be a tinted Dark Plum, never pure black, to maintain the warmth of the palette.
- **The "Mist" Effect:** Use 1px solid borders in #D7B5CF (Soft Mauve) or #C8A26A (Gold) for containers that need subtle definition.
- **Glassmorphism:** Apply a light backdrop blur (8px) on navigation bars and floating action menus to suggest transparency and lightness, reminiscent of translucent veil fabrics.

## Shapes
The shape language is defined by the **Rounded** setting (0.5rem base), which extends to 1rem (rounded-lg) for primary cards and 1.5rem (rounded-xl) for large promotional banners.

This soft curvature avoids the "tech-heavy" feel of sharp corners while remaining more structured than a full "Pill" shape. Buttons and input fields should consistently use the 0.5rem radius to harmonize with the soft-luxury theme.

## Components
- **Buttons:**
  - *Primary:* Solid Deep Plum with white text. High padding (12px 32px), subtle hover lift.
  - *Secondary:* Ghost style with a 1px Champagne Gold border and Gold text.
- **Cards:**
  - Product cards use the Soft Blush surface color. They feature "hover-reveal" details where the text primary color shifts or a second image fades in.
- **Inputs:**
  - Text fields use the Warm Ivory background with a bottom-only 1px border for a cleaner, "stationary" look.
- **Chips & Tags:**
  - Small, pill-shaped tags in Dusty Lavender with Deep Plum text, used for "New In" or "Limited Edition" labels.
- **Decorative Accents:**
  - Incorporate "Baby's Breath" floral motifs as SVG background masks or corner flourishes on high-level promotional sections. Use thin, 0.5pt gold lines to separate top-level navigation items.