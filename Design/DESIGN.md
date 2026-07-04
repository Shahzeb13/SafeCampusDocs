---
name: SafeCampus Design System
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#3c4a42'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#6c7a71'
  outline-variant: '#bbcabf'
  surface-tint: '#006c49'
  primary: '#006c49'
  on-primary: '#ffffff'
  primary-container: '#10b981'
  on-primary-container: '#00422b'
  inverse-primary: '#4edea3'
  secondary: '#2b6954'
  on-secondary: '#ffffff'
  secondary-container: '#adedd3'
  on-secondary-container: '#306d58'
  tertiary: '#a43a3a'
  on-tertiary: '#ffffff'
  tertiary-container: '#fc7c78'
  on-tertiary-container: '#711419'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#6ffbbe'
  primary-fixed-dim: '#4edea3'
  on-primary-fixed: '#002113'
  on-primary-fixed-variant: '#005236'
  secondary-fixed: '#b0f0d6'
  secondary-fixed-dim: '#95d3ba'
  on-secondary-fixed: '#002117'
  on-secondary-fixed-variant: '#0b513d'
  tertiary-fixed: '#ffdad7'
  tertiary-fixed-dim: '#ffb3af'
  on-tertiary-fixed: '#410005'
  on-tertiary-fixed-variant: '#842225'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  h1:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: '0'
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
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
  gutter: 24px
  margin: 40px
---

## Brand & Style

The brand personality of this design system is rooted in **Reliability, Trust, and Clarity**. As a campus safety platform, the interface must feel authoritative yet accessible, ensuring that critical information is never obscured by visual noise. 

The aesthetic follows a **Modern Minimalism** approach, characterized by generous whitespace and a disciplined color palette. The goal is to evoke a sense of calm and order. By stripping away unnecessary decorative elements, the design system prioritizes functional efficiency and cognitive ease, allowing users—campus administrators and security personnel—to make informed decisions quickly.

## Colors

This design system utilizes a high-clarity color palette designed for high-stress environments where legibility is paramount. 

*   **Primary Emerald (#10b981):** Represents safety, growth, and "all-clear" status. It is used for primary actions, success indicators, and branding accents.
*   **Deep Emerald (#064e3b):** Used for high-contrast text on primary backgrounds or as a subtle hover state to maintain a professional depth.
*   **Grayscale Palette:** A range of cool neutrals from Slate 50 to Slate 900 provides structural hierarchy. White (#ffffff) is the absolute base for all backgrounds to maintain a "crisp" feel.
*   **Semantic Colors:** Traditional red for alerts and amber for warnings are used sparingly and always paired with the primary emerald to ensure the interface remains focused on "Safe" outcomes.

## Typography

The design system employs **Inter** for its exceptional legibility and neutral, professional tone. The typographic scale is designed to create a clear hierarchy between status reporting and administrative actions.

Headlines use bold weights and tighter letter spacing to command attention, while body text maintains a generous line height (1.6) to ensure readability during long periods of monitoring. Labels use a slightly increased letter-spacing and a semi-bold weight to distinguish metadata from content.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model for the dashboard environment to ensure consistent alignment of analytic modules. 

*   **Grid:** A 12-column layout with 24px gutters.
*   **Containers:** Maximum width of 1440px for desktop viewing, centered with 40px margins.
*   **Spacing Philosophy:** An 8px linear scale is the foundation for all spatial relationships. Ample whitespace is prioritized around "Alert" or "Incident" cards to prevent user overwhelm and isolate critical data points.

## Elevation & Depth

To maintain the "Minimalist SaaS" aesthetic, depth is conveyed through **Low-contrast outlines** and **Ambient shadows**.

*   **Surface Layers:** The primary background is white (#FFFFFF). All interactive cards use a subtle 1px border (#E2E8F0) rather than heavy shadows to define their boundaries.
*   **Shadows:** Shadows are reserved for floating elements like modals or active cards. These are "soft" shadows with a low blur (8px–12px) and very low opacity (5%–8%), tinted with the neutral slate color to avoid a "dirty" gray appearance.
*   **Active States:** When a user interacts with a card, a secondary subtle inner glow or a primary-colored 2px border may be used to indicate focus without shifting the layout.

## Shapes

The shape language for this design system is defined by **Rounded** corners that soften the corporate nature of the platform.

*   **Cards & Modules:** 12px to 16px corner radii provide a modern, approachable feel while maintaining structural integrity.
*   **Buttons & Inputs:** Consistent 8px to 12px radii.
*   **Consistency:** Avoid mixing sharp corners with rounded ones. Every container, including data tables and alert banners, must follow the 12px minimum radius to maintain a cohesive visual identity.

## Components

### Buttons
*   **Solid:** Primary Emerald background with white text. High-contrast, used for the main action (e.g., "Dispatch Alert").
*   **Outline:** 1.5px border in Emerald or Slate 300 with matching text. Used for secondary actions (e.g., "Export Log").
*   **Ghost:** No border or background; text only. Used for tertiary navigation.

### Cards & Analytics
*   **Standard Card:** White background, 1px Slate 200 border, 12px corner radius.
*   **Analytic Card:** Features a "Dashboard Preview" aesthetic—integrated thin-stroke sparklines and bolded primary metrics. 
*   **Alert Card:** Incorporates a subtle vertical color bar on the left edge (Emerald for safe, Amber for warning) to categorize status without overwhelming the minimal palette.

### Input Fields
*   Minimalist design with 1px borders. Focus states use a 2px Emerald border with a subtle 4px outer glow of the same color.

### Icons
*   **Style:** 1.5pt thin stroke icons. Open paths and simplified geometric shapes to match the Inter typeface.