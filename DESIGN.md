---
name: Starkvoid
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#b6c4ff'
  on-tertiary: '#002780'
  tertiary-container: '#000000'
  on-tertiary-container: '#3568ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#dce1ff'
  tertiary-fixed-dim: '#b6c4ff'
  on-tertiary-fixed: '#001551'
  on-tertiary-fixed-variant: '#0039b3'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 96px
    fontWeight: '700'
    lineHeight: 90%
    letterSpacing: -0.04em
  display-lg-mobile:
    fontFamily: Space Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 95%
    letterSpacing: -0.03em
  headline-xl:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: -0.03em
  headline-xl-mobile:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 120%
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 160%
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 150%
    letterSpacing: 0em
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: 0.1em
  button-text:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: '700'
    lineHeight: 100%
    letterSpacing: 0.02em
spacing:
  margin-edge: 4rem
  margin-mobile: 1.5rem
  gutter: 1rem
  block-gap: 8rem
  element-gap: 1.5rem
---

## Brand & Style
The design system is a high-impact, cinematic framework inspired by premium entertainment and gritty, immersive digital experiences. It prioritizes raw visual power over decorative fluff, utilizing a **Minimalist-Brutalist** hybrid approach. 

The aesthetic is characterized by:
- **Atmospheric Depth:** Utilizing deep blacks and heavy negative space to create a "void" that makes content feel monumental.
- **Cinematic Scale:** Large-scale typography and edge-to-edge media take precedence over traditional UI containers.
- **Gritty Precision:** Sharp edges and solid blocks create a sense of permanence and architectural strength.
- **Aggressive Focus:** Every element on screen serves a singular purpose, removing all secondary distractions to immerse the user in the narrative or product.

## Colors
The palette is built on extreme contrast to ensure maximum legibility and visual punch.

- **Primary (The Void):** `#000000` is the default background state. It is used for all primary surfaces to create an infinite, immersive canvas.
- **Secondary (The Light):** `#FFFFFF` is used for all primary typography and critical icons. It should feel "piercing" against the black background.
- **Accent (Electric Blue):** `#0055FF` is used sparingly. It is reserved for active states, primary call-to-actions, and status indicators. It represents "power" or "signal" within the dark environment.
- **Surface (Charcoal):** `#1A1A1A` is used for subtle differentiation of UI elements like input fields or hover states, ensuring they remain grounded without breaking the dark aesthetic.

## Typography
Typography is the core structural element of this design system. 

- **Headlines:** Use **Space Grotesk** with a bold or semi-bold weight. Tracking must be set to negative values (tight) for large displays to create a dense, "blocky" feel.
- **Body:** Use **Inter** for its neutral, utilitarian clarity. It provides a necessary functional counterpoint to the aggressive headers.
- **Labels:** Small labels and metadata should be set in uppercase **Space Grotesk** with wide letter spacing to maintain legibility and a technical, "gritty" vibe.
- **Alignment:** Stick to left-aligned text for almost all content to maintain a strong vertical axis.

## Layout & Spacing
The layout philosophy is **Structural Brutalism**, relying on massive gaps between content blocks and edge-to-edge imagery.

- **Grid:** A 12-column fluid grid is used, but content typically spans larger chunks (e.g., 6, 8, or 12 columns). Avoid intricate, busy multi-column layouts.
- **Block Spacing:** Use excessive vertical padding (`block-gap`) between sections to allow content to breathe and feel monumental.
- **Margins:** Desktop layouts use a wide `4rem` margin to frame content. Mobile scales down to `1.5rem`.
- **Full-Bleed:** Primary media (video/photography) should always be edge-to-edge, ignoring grid margins to maximize cinematic impact.

## Elevation & Depth
This design system rejects shadows and traditional "z-axis" depth. Instead, depth is achieved through **Tonal Stacking** and **Layering**.

- **Flat Hierarchy:** Elements do not float; they sit directly on the surface or are "cut out" from it.
- **Solid Overlays:** Use 100% opaque solid blocks of color or imagery. If transparency is required, use a high-contrast black tint (80-90% opacity) with no blur.
- **Hover States:** Instead of shadows, use color inversion or the Accent color to indicate interaction. 
- **Active State:** The only "elevation" is the presence of a solid `#0055FF` highlight, often as a bottom bar or a full-block background change.

## Shapes
The shape language is strictly **Sharp**. 

- **Zero Radius:** All buttons, cards, containers, and input fields must have a `0px` border radius. 
- **Right Angles:** The visual language is built on 90-degree intersections. This conveys a sense of hardware, industrial design, and uncompromising structure.
- **Block Weight:** UI elements should feel heavy. Use thick dividers (2px or 4px) rather than hairline strokes when separation is absolutely necessary.

## Components
Consistent execution of these components maintains the cinematic tone of the design system.

- **Buttons:** Large, rectangular blocks.
  - **Primary:** Solid White background with Black text. 
  - **Secondary:** Transparent with a 2px White border.
  - **Active/Hover:** Background shifts to Electric Blue.
- **Input Fields:** Solid `#1A1A1A` background with a 2px bottom-border only (White). When focused, the bottom border turns Electric Blue.
- **Cards:** No borders or shadows. Cards are defined by their content (full-bleed imagery) or a slightly lighter background color than the page. Titles should be overlaid at the bottom of the card in bold caps.
- **Chips/Labels:** Small, sharp-edged rectangles with a Black background and White 1px border. Use wide-tracked uppercase text.
- **Lists:** Separated by 1px solid White dividers with high vertical padding. Interaction on a list item should trigger a full-row background color change to the Accent color.
- **Progress Bars:** Solid blocks. The "filled" portion is Electric Blue, the "unfilled" portion is `#1A1A1A`. No rounded ends.