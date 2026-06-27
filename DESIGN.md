---
name: Premium Somali Sentinel
colors:
  surface: '#131317'
  surface-dim: '#131317'
  surface-bright: '#39393d'
  surface-container-lowest: '#0e0e12'
  surface-container-low: '#1b1b1f'
  surface-container: '#1f1f23'
  surface-container-high: '#2a292e'
  surface-container-highest: '#353439'
  on-surface: '#e4e1e7'
  on-surface-variant: '#d0c5af'
  inverse-surface: '#e4e1e7'
  inverse-on-surface: '#303034'
  outline: '#99907c'
  outline-variant: '#4d4635'
  surface-tint: '#e9c349'
  primary: '#f2ca50'
  on-primary: '#3c2f00'
  primary-container: '#d4af37'
  on-primary-container: '#554300'
  inverse-primary: '#735c00'
  secondary: '#c8c5cc'
  on-secondary: '#303035'
  secondary-container: '#47464c'
  on-secondary-container: '#b6b4bb'
  tertiary: '#d0cdd6'
  on-tertiary: '#303036'
  tertiary-container: '#b4b2ba'
  on-tertiary-container: '#45444b'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffe088'
  primary-fixed-dim: '#e9c349'
  on-primary-fixed: '#241a00'
  on-primary-fixed-variant: '#574500'
  secondary-fixed: '#e4e1e8'
  secondary-fixed-dim: '#c8c5cc'
  on-secondary-fixed: '#1b1b20'
  on-secondary-fixed-variant: '#47464c'
  tertiary-fixed: '#e4e1ea'
  tertiary-fixed-dim: '#c8c5ce'
  on-tertiary-fixed: '#1b1b21'
  on-tertiary-fixed-variant: '#47464d'
  background: '#131317'
  on-background: '#e4e1e7'
  surface-variant: '#353439'
typography:
  display:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  container-margin: 20px
  gutter: 16px
---

## Brand & Style

The design system is engineered for a premium, high-trust environment tailored for the Somali professional community. The brand personality is authoritative yet welcoming, emphasizing reliability, status, and community presence. 

The design style is **Minimalist with Tactile Accents**. It leverages a deep, monochromatic foundation to allow the gold accents to signal importance and activity. The interface prioritizes focus, removing unnecessary decorative elements to ensure that status-sharing and attendance tracking remain the primary user goals. By combining generous whitespace (or "dark space") with sharp typographic hierarchy, the system evokes a sense of modern prestige and professional discipline.

## Colors

The palette is rooted in a "Luxury Noir" aesthetic. 

- **Primary (Gold):** Used exclusively for high-priority actions, active status indicators, and critical brand touchpoints. It represents excellence and presence.
- **Surface Tiers:** The background uses the deepest charcoal (#0B0B0F) to provide infinite depth. Cards and interactive surfaces use slightly lighter shades (#15151B and #1A1A1F) to create a subtle sense of elevation without relying on heavy shadows.
- **Typography:** Pure white is reserved for headers and primary data points. Light grey provides a soft contrast for metadata and secondary descriptions, reducing visual fatigue in low-light environments.

## Typography

The design system utilizes **Plus Jakarta Sans** for its clean, geometric, yet friendly personality. It provides excellent legibility for both Latin and Somali scripts.

- **Directionality:** The system is built to support RTL (Right-to-Left) layouts seamlessly. Typography alignment should flip dynamically based on the locale, ensuring Somali messages are natural and readable.
- **Hierarchy:** Use the `label-caps` style for section headers and status labels to provide a structured, "dashboard" feel.
- **Scalability:** Display and Headline-LG styles must scale down on mobile devices to prevent awkward text wrapping, particularly for longer Somali words.

## Layout & Spacing

This design system employs a **Fluid Grid** model with a base-4 vertical rhythm.

- **Mobile:** A 4-column grid with 20px outside margins.
- **Desktop:** A 12-column centered grid with a maximum content width of 1200px.
- **Spacing Logic:** Use `lg` (24px) for padding within cards and `md` (16px) for spacing between related elements. The "Status-First" layout philosophy dictates that the most critical information—who is live and where—is always anchored to the top of the viewport with generous clear space.

## Elevation & Depth

Depth is communicated through **Tonal Layering** and **Accent Borders** rather than traditional shadows.

1. **Base Layer:** #0B0B0F (The Canvas).
2. **Surface Layer:** #15151B (Cards and Modules).
3. **Overlay Layer:** #1A1A1F (Modals, Tooltips, and Active Hover states).

**The Signature Accent:** Every primary card or active status container features a 4px solid Gold (#D4AF37) left-hand border (right-hand for RTL). This vertical line serves as a "Status Bar" that immediately draws the eye to the content while reinforcing the premium brand identity. 

**Shadows:** Use only for high-elevation components like dropdowns or floating action buttons. Use a sharp, 15% opacity black shadow with a 12px blur to keep the look clean and professional.

## Shapes

The shape language is defined by a consistent **12px (0.75rem)** radius for standard UI elements (Cards, Buttons, Inputs).

- **Standard Radius:** 12px for primary containers to create a modern, approachable feel.
- **Small Elements:** 8px for inner nested elements like status chips or progress bars.
- **Full Round:** Only used for profile avatars and "Live" status indicators to signify organic, human presence.

## Components

### Buttons
- **Primary:** Solid Gold (#D4AF37) with Black text. 12px rounded corners.
- **Secondary:** Transparent with a 1px Gold border.
- **Ghost:** No border, White text, for low-emphasis actions.

### Cards (The "Sentinel" Card)
- **Background:** #15151B.
- **Border:** 4px Gold (#D4AF37) left-accent (RTL: right-accent).
- **Radius:** 12px.
- **Padding:** 24px (lg).

### Status Indicators
- **Live Now:** A pulsed Gold dot next to the user's name.
- **Away/Offline:** A Light Grey outline dot.

### Input Fields
- **Style:** Filled (#1A1A1F) with a subtle bottom border.
- **Focus State:** Bottom border transitions to Gold.
- **Text:** White for input, Light Grey for placeholder.

### Chips & Badges
- **Role:** Compact labels used for locations or departments.
- **Style:** Semi-transparent Gold (15% opacity) with Gold text for active states; Dark Grey with Light Grey text for inactive.

### Lists
- **Style:** Clean dividers using #1A1A1F. 
- **Interaction:** On hover/tap, the background shifts to #1A1A1F to provide immediate tactile feedback.