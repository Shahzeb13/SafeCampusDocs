---
name: Stealth Professional
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1b1b1b'
  on-surface-variant: '#414754'
  inverse-surface: '#303030'
  inverse-on-surface: '#f1f1f1'
  outline: '#727786'
  outline-variant: '#c1c6d7'
  surface-tint: '#0059c5'
  primary: '#0058c3'
  on-primary: '#ffffff'
  primary-container: '#0070f3'
  on-primary-container: '#ffffff'
  inverse-primary: '#aec6ff'
  secondary: '#585f6c'
  on-secondary: '#ffffff'
  secondary-container: '#dce2f3'
  on-secondary-container: '#5e6572'
  tertiary: '#845300'
  on-tertiary: '#ffffff'
  tertiary-container: '#a66900'
  on-tertiary-container: '#ffffff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#aec6ff'
  on-primary-fixed: '#001a43'
  on-primary-fixed-variant: '#004397'
  secondary-fixed: '#dce2f3'
  secondary-fixed-dim: '#c0c7d6'
  on-secondary-fixed: '#151c27'
  on-secondary-fixed-variant: '#404754'
  tertiary-fixed: '#ffddb8'
  tertiary-fixed-dim: '#ffb95f'
  on-tertiary-fixed: '#2a1700'
  on-tertiary-fixed-variant: '#653e00'
  background: '#f9f9f9'
  on-background: '#1b1b1b'
  surface-variant: '#e2e2e2'
typography:
  display:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
  caption:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style

The visual identity of the design system is anchored in the concept of "Security through Clarity." It adopts a high-end, minimalist aesthetic that prioritizes information density without sacrificing whitespace. Drawing inspiration from modern technical leaders like Linear and Vercel, the style is "The Stealth Professional"—unobtrusive, hyper-functional, and calm under pressure.

The design language uses a refined Corporate Modern approach. It avoids unnecessary decoration, relying instead on precise alignment, thin strokes, and a controlled color palette to convey a sense of high-stakes reliability and premium craftsmanship. The user should feel that the interface is an expert tool that stays out of the way until a decisive action is required.

## Colors

The color palette is strictly functional, designed to guide the eye toward critical data points and interactive zones. 

- **Action & Focus:** Electric Blue (#0070f3) is reserved exclusively for primary actions, active states, and focus indicators.
- **Surface Strategy:** The UI utilizes a dual-layered background system. Pure White (#ffffff) is used for the primary canvas, while Soft Off-white (#f9fafb) differentiates sidebar navigation, grouped containers, and secondary layouts.
- **Typography:** Pure Black (#000000) provides maximum legibility for primary headers, while Cool Gray (#6b7280) handles metadata and instructional text to maintain a clear hierarchy.
- **Safety & Alerts:** Safety Orange (#f59e0b) is the high-visibility signal for warnings, emergency statuses, and system alerts, standing out sharply against the grayscale foundation.

## Typography

This design system utilizes **Geist** for its systematic, technical, and neutral character. It provides the "stealth" look required for a security platform—highly legible but stylistically restrained. 

A secondary monospaced font, **JetBrains Mono**, is utilized for campus codes, serial numbers, and technical identifiers. This distinction ensures that data strings are instantly recognizable from standard UI text. 

For large displays, headings use tighter tracking (letter-spacing) to maintain a polished, editorial feel. Body text relies on generous line heights to ensure readability during high-stress monitoring tasks.

## Layout & Spacing

The layout philosophy follows a strict 8px spacing scale, ensuring a rhythmic and predictable interface. 

- **Desktop:** Uses a 12-column fluid grid with a maximum content width of 1440px for dashboards. Sidebars are fixed at 240px or 280px to maintain consistent navigation.
- **Tablet:** Transitions to an 8-column grid with reduced margins (24px).
- **Mobile:** Uses a 4-column grid with 16px margins. Content predominantly stacks vertically to prioritize scanning speed.

Whitespace is used aggressively to separate concerns. Rather than using heavy dividers, the system relies on the `lg` (24px) and `xl` (40px) spacing tokens to create logical groupings.

## Elevation & Depth

This design system avoids heavy shadows and skeuomorphism. Depth is communicated through **Tonal Layering** and **Low-Contrast Outlines**.

1.  **Level 0 (Floor):** Pure white or off-white background.
2.  **Level 1 (Card/Container):** 1px border (#e5e7eb) with no shadow. This is the default state for content modules.
3.  **Level 2 (Active/Hover):** A very subtle, diffused ambient shadow (0px 4px 12px rgba(0,0,0,0.03)) to indicate interactivity.
4.  **Level 3 (Overlays/Modals):** High-contrast 1px border with a slightly deeper shadow (0px 10px 30px rgba(0,0,0,0.08)) to focus the user’s attention on critical interrupts.

Transitions between states use a consistent 200ms ease-out duration to provide a "snappy" but premium feel.

## Shapes

The shape language is controlled and modern. By utilizing a base roundedness of 8px (0.5rem), the system softens the clinical nature of security software while maintaining a professional structure.

- **Small Elements (Inputs, Buttons, Chips):** 8px radius.
- **Large Elements (Cards, Modals):** 12px or 16px radius (rounded-lg/xl) to provide a more approachable, high-end look.
- **Icons:** Icons should utilize a 1px or 1.5px stroke width with slightly rounded terminals to match the UI's geometry.

## Components

- **Buttons:** Primary buttons use a solid Electric Blue background with white text. Secondary buttons use a 1px Light Gray border with black text. Ghost buttons are reserved for tertiary actions.
- **Inputs:** Text fields use a 1px border (#e5e7eb) that transitions to Electric Blue on focus. Labels use `caption` Geist Medium, and monospaced text is used for inputs requiring code entry.
- **Cards:** Cards should have no background color (transparent) or a subtle Off-white background, defined by a 1px border. 
- **Chips/Badges:** Small, 8px rounded elements used for status. "Active" uses a subtle blue tint; "Emergency" uses Safety Orange.
- **Lists:** High-density lists use subtle 1px horizontal dividers. Hover states are indicated by a shift to the Off-white background color.
- **Monospace Labels:** Any ID, campus code, or room number must be wrapped in a monospaced badge using JetBrains Mono to signify "System Data."
- **Icons:** Use ultra-thin (1.5pt) line icons. Icons should never be filled unless they are in an "active" navigation state.