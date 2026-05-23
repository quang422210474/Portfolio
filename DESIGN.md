---
name: Luminous Engineering Portfolio
colors:
  surface: '#fbf9f8'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#514536'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#847564'
  outline-variant: '#d6c3b0'
  surface-tint: '#845400'
  primary: '#845400'
  on-primary: '#ffffff'
  primary-container: '#e9a23b'
  on-primary-container: '#5f3b00'
  inverse-primary: '#ffb959'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#625e54'
  on-tertiary: '#ffffff'
  tertiary-container: '#b5b0a4'
  on-tertiary-container: '#46433a'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffddb6'
  primary-fixed-dim: '#ffb959'
  on-primary-fixed: '#2a1800'
  on-primary-fixed-variant: '#643f00'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e8e2d5'
  tertiary-fixed-dim: '#ccc6ba'
  on-tertiary-fixed: '#1e1b14'
  on-tertiary-fixed-variant: '#4a473d'
  background: '#fbf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display:
    fontFamily: Be Vietnam Pro
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Be Vietnam Pro
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Be Vietnam Pro
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-code:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1200px
  gutter: 24px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-gap: 80px
---

## Brand & Style

This design system is tailored for a Frontend Engineer Intern, emphasizing technical clarity, modern professional standards, and high-energy ambition. The brand personality is **Precise, Accessible, and Optimistic**. 

The aesthetic blends **Modern Corporate** structure with **Minimalist** flair. It utilizes generous white space to ensure technical skills are easily digestible, while incorporating warm accent tones to create a memorable personal brand. The interface should feel "engineered"—everything aligned to a grid, with purposeful animations that reflect a high attention to detail in frontend development.

## Colors

The palette is derived from the professional warmth of the reference CV, optimized for digital accessibility.

- **Primary (#E9A23B):** A vibrant, golden amber used for key actions, status indicators, and highlighting specific technical proficiencies.
- **Secondary (#1A1A1A):** A deep, architectural charcoal used for primary text and core structural elements to provide a grounded, professional feel.
- **Tertiary (#FDF6E9):** A soft parchment tint used for section backgrounds and container fills, providing a warmer, more sophisticated alternative to pure white.
- **Neutral (#666666):** A mid-tone gray used for metadata, secondary descriptions, and borders.

The default mode is **Light**, leveraging the Tertiary background to reduce eye strain while maintaining high contrast for code snippets and text.

## Typography

The typography system focuses on readability and international professionalism. 

- **Be Vietnam Pro** is used for headlines to give the portfolio a friendly yet contemporary edge, nodding to the candidate's background.
- **Hanken Grotesk** serves as the primary body face—it is exceptionally clean and professional, ensuring that long project descriptions remain legible.
- **JetBrains Mono** is introduced for "Technical Skills" labels and code snippets, reinforcing the developer identity.

Use **label-caps** for section headers (e.g., "EDUCATION") to create a clear visual hierarchy. Ensure all body text maintains a minimum contrast ratio of 4.5:1 against the background.

## Layout & Spacing

This design system uses a **Fluid Grid** model with a strictly defined 12-column layout for desktop.

- **Desktop (1024px+):** 12 columns, 24px gutters, max-width 1200px. Content is centered.
- **Tablet (768px - 1023px):** 8 columns, 20px gutters. Sidebar navigation may collapse into a top bar.
- **Mobile (<768px):** 4 columns, 16px gutters, 20px side margins. 

The vertical rhythm follows an 8px base unit. Use **section-gap** to separate major portfolio blocks (About, Projects, Contact) to ensure the UI feels airy and un-cluttered.

## Elevation & Depth

To maintain a "Frontend Engineer" aesthetic that feels clean and modern, this system avoids heavy shadows.

- **Tonal Layering:** Use the Tertiary color (#FDF6E9) for the page background and pure White (#FFFFFF) for cards and interactive containers to create subtle depth.
- **Low-Contrast Outlines:** Instead of shadows, use 1px borders in a light neutral shade (#E0E0E0) to define component boundaries.
- **Active Elevation:** Only apply a soft, tinted ambient shadow (Primary color at 10% opacity, 12px blur) when a project card is hovered, signaling interactivity without breaking the flat design language.

## Shapes

The shape language is **Soft (Level 1)**. This choice strikes a balance between the precision of engineering (sharpness) and the approachability of a personal brand (roundedness).

- **Standard Elements:** 0.25rem (4px) corner radius for buttons and input fields.
- **Feature Cards:** 0.5rem (8px) for project and experience cards.
- **Profile/Avatars:** Circular (100%) to provide a friendly focal point amidst the structured grid.

## Components

### Buttons
- **Primary:** Solid Primary (#E9A23B) with White text. Bold weight. High-contrast hover state (darken 10%).
- **Secondary:** Transparent background with a 2px Secondary (#1A1A1A) border.

### Chips (Skills)
- Use **label-code** typography. Background should be a very light tint of the Primary color (5% opacity) with a Primary colored left-border (2px) to denote "Technical Skill" tags.

### Project Cards
- White background, 1px light border. 
- Image at the top, followed by a title in **headline-md**, then a row of skill chips.
- Use a "Glassmorphism" overlay for "View Project" links appearing on hover.

### Input Fields
- Underline style (bottom-border only) to mimic a sleek, minimalist form. Border turns Primary (#E9A23B) on focus.

### Lists
- Experience lists should use a vertical timeline thread in Primary (#E9A23B) to connect work history items, using a small solid dot for the current status.