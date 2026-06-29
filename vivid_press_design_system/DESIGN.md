---
name: Vivid Press Design System
colors:
  surface: '#f9f9ff'
  surface-dim: '#d7d9e5'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f3fe'
  surface-container: '#ebedf9'
  surface-container-high: '#e6e8f3'
  surface-container-highest: '#e0e2ed'
  on-surface: '#181c23'
  on-surface-variant: '#414754'
  inverse-surface: '#2d3039'
  inverse-on-surface: '#eef0fb'
  outline: '#717786'
  outline-variant: '#c1c6d7'
  surface-tint: '#005bc0'
  primary: '#0059bb'
  on-primary: '#ffffff'
  primary-container: '#0070ea'
  on-primary-container: '#fefcff'
  inverse-primary: '#adc7ff'
  secondary: '#49607c'
  on-secondary: '#ffffff'
  secondary-container: '#c7dfff'
  on-secondary-container: '#4b637e'
  tertiary: '#9e3d00'
  on-tertiary: '#ffffff'
  tertiary-container: '#c64f00'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc7ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#d1e4ff'
  secondary-fixed-dim: '#b0c9e8'
  on-secondary-fixed: '#011d35'
  on-secondary-fixed-variant: '#314863'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb695'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7c2e00'
  background: '#f9f9ff'
  on-background: '#181c23'
  surface-variant: '#e0e2ed'
typography:
  display-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is engineered to bridge the gap between high-energy creative production and professional industrial reliability. The brand personality is **vibrant, precise, and approachable**, reflecting the alchemy of ink, heat, and high-quality merchandising.

The aesthetic follows a **Modern/Corporate** direction with a **Tactile** twist. It utilizes expansive whitespace to let product photography breathe, while using "Ink-drop" inspired color pops to ground the experience in the craft of sublimation. The emotional response should be one of "Creative Confidence"—the user feels they are working with a studio that is both an artistic partner and a dependable manufacturer.

## Colors
The palette is rooted in the "CMYK" world of printing but elevated for digital vibrancy. 

- **Electric Blue (Primary):** Represents the energy of the sublimation process and modern technology. Used for key actions and focus states.
- **Deep Navy (Secondary):** Provides a professional foundation. Used for navigation, headers, and structural elements to convey industry expertise.
- **Amber (Accent):** A high-visibility warm tone used sparingly for high-conversion Call-to-Actions (CTAs) and "New" badges.
- **Deep Slate (Text):** Replaces pure black to maintain a softer, more sophisticated editorial feel that complements the navy.
- **Clean Whitespace:** Essential for showcasing the vivid colors of the physical merchandise without visual competition.

## Typography
This design system pairs **Plus Jakarta Sans** for headings with **Inter** for UI and body text. 

- **Headlines:** Plus Jakarta Sans provides a contemporary, friendly geometric rhythm. Bold weights are preferred for clarity and brand impact.
- **Body:** Inter is used for its exceptional legibility in technical specifications and ordering flows. 
- **Hierarchy:** Large display sizes should use tighter letter spacing and heavy weights to mimic bold editorial print layouts.

## Layout & Spacing
The layout follows a **Fluid Grid** system based on an 8px base unit. 

- **Desktop:** 12-column grid with 24px gutters. Margins scale with screen size but cap at 80px.
- **Tablet:** 8-column grid with 24px gutters and 32px margins.
- **Mobile:** 4-column grid with 16px gutters and 16px margins. 

The rhythm relies on "Vertical Breathing Room." Sections should be separated by `xl` spacing to ensure the studio's portfolio items (merchandise) don't feel cluttered.

## Elevation & Depth
Depth in this design system is achieved through **Ambient Shadows** and **Tonal Layering**. 

- **Surface Levels:** 
    - Level 0: Background (#FFFFFF).
    - Level 1: Secondary background (#F0F4F8) for grouping sections.
    - Level 2: Cards and Modals with soft, diffused shadows.
- **Shadow Profile:** Shadows use the Deep Navy (#102A43) at 4-8% opacity rather than pure black. This keeps the shadows "cool" and professional.
- **Interactions:** On hover, cards should slightly lift (increase shadow spread) to simulate the tactile nature of picking up a physical product.

## Shapes
The shape language is consistently **Rounded**, echoing the organic shapes of apparel and ceramic merchandise. 

- **Base Radius:** 8px for small components like inputs and buttons.
- **Large Radius:** 16px (rounded-lg) for product cards and containers to create a soft, inviting frame.
- **Pill Shapes:** Used exclusively for tags, status indicators (e.g., "In Production"), and small decorative accents to contrast against rectangular cards.

## Components
- **Buttons:** Primary buttons use a solid Electric Blue fill with 8px corners. The Amber color is reserved for the most important "Order Now" or "Get Quote" actions. Secondary buttons use a Deep Navy outline.
- **Cards:** Product cards must include a generous 16px padding and a subtle Level 2 shadow. Images within cards should have a matching 8px top-corner radius.
- **Input Fields:** Soft grey borders (#D9E2EC) that transition to a 2px Electric Blue border on focus. Labels use `label-bold` for high scannability.
- **Status Chips:** Use high-saturation background tints with 20% opacity of the primary/success/warning colors to indicate order progress without overwhelming the UI.
- **Iconography:** Use "Linear" or "Thin-stroke" icons with rounded terminals. Avoid sharp-edged icons to maintain the friendly brand voice.
- **Portfolio Gallery:** A specific component for merchandising, using masonry layouts or alternating grid sizes to highlight the custom nature of the studio's work.