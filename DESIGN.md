---
name: Maximalist Retro Heritage
colors:
  surface: '#fdf9ee'
  surface-dim: '#dddacf'
  surface-bright: '#fdf9ee'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3e8'
  surface-container: '#f1eee3'
  surface-container-high: '#ece8dd'
  surface-container-highest: '#e6e2d8'
  on-surface: '#1c1c15'
  on-surface-variant: '#404848'
  inverse-surface: '#31312a'
  inverse-on-surface: '#f4f1e6'
  outline: '#707978'
  outline-variant: '#c0c8c7'
  surface-tint: '#356666'
  primary: '#002626'
  on-primary: '#ffffff'
  primary-container: '#003d3d'
  on-primary-container: '#76a8a7'
  inverse-primary: '#9dd0cf'
  secondary: '#7c5800'
  on-secondary: '#ffffff'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#460a00'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c1400'
  on-tertiary-container: '#ff7553'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b9eceb'
  primary-fixed-dim: '#9dd0cf'
  on-primary-fixed: '#002020'
  on-primary-fixed-variant: '#1a4e4e'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#ffdad2'
  tertiary-fixed-dim: '#ffb4a2'
  on-tertiary-fixed: '#3c0700'
  on-tertiary-fixed-variant: '#8a1d00'
  background: '#fdf9ee'
  on-background: '#1c1c15'
  surface-variant: '#e6e2d8'
typography:
  display-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 72px
    fontWeight: '800'
    lineHeight: 76px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 52px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Bricolage Grotesque
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Bricolage Grotesque
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 38px
  body-lg:
    fontFamily: Bricolage Grotesque
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 30px
  body-md:
    fontFamily: Bricolage Grotesque
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Space Mono
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
spacing:
  unit: 4px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  border-width: 3px
---

## Brand & Style

This design system moves beyond subtle nostalgia into **Maximalist Retro**, a high-energy aesthetic that blends vintage editorial sensibilities with the aggressive clarity of modern brutalism. It is designed for brands that want to feel established yet defiant, traditional yet loud.

The visual language is defined by high-density information, heavy structural linework, and a saturated "technicolor" palette. It evokes the tactile quality of a high-end 1970s magazine printed on heavy cardstock, updated for high-performance digital interfaces. The emotional response is one of confidence, rhythmic structure, and un-apologetic character.

## Colors

The palette is anchored by extreme contrast and saturated earth tones.

*   **Deep Teal (#003D3D):** The primary structural color. It is dark, ink-heavy, and used for primary buttons, headers, and high-impact containers.
*   **Golden Mustard (#FFB800):** The primary action and highlight color. It is punchy and optimized for visibility against both the teal and the cream.
*   **Terracotta (#AF2B06):** Used for warnings, secondary highlights, and decorative elements to add warmth and depth.
*   **Heritage Cream (#FFFBF0):** A warm, high-contrast background that prevents the design from feeling sterile.
*   **Black (#000000):** Used exclusively for the 3px "Retina-Brutalist" borders and primary text.

## Typography

The typography is "chunky" and expressive. **Bricolage Grotesque** is the workhorse, used for both headlines and body text to maintain a consistent, quirky personality. For technical data, captions, and small labels, **Space Mono** provides a functional, retro-computing contrast.

Headlines should be set with tight leading and negative letter-spacing to emphasize the density of the letterforms. Large display text should often be set in the Deep Teal or Terracotta to anchor the page.

## Layout & Spacing

This design system utilizes a **rigid 12-column grid** with thick gutters that echo the 3px border language. 

- **Density:** High. Components should feel tightly packed but organized.
- **Rhythm:** All spacing (padding, margins) must be multiples of 4px.
- **Borders:** Every major container and interactive element must be bounded by a 3px solid black border.
- **Hard-Edges:** Elements should align strictly to the grid edges, creating a "tiled" look rather than a floating one.

## Elevation & Depth

Depth is not achieved through shadows or blurs, but through **Hard-Offset Layers**.

1.  **Level 0:** The Heritage Cream background.
2.  **Level 1:** Containers with 3px black borders and no offset.
3.  **Level 2:** Interactive elements (buttons, cards) that use a "Hard Shadow"—a solid Deep Teal or Black block offset 4px or 8px to the bottom right.
4.  **No Blurs:** Gaussian blurs, soft shadows, and transparency are strictly forbidden in this system.

## Shapes

The shape language is strictly **Sharp (0px)**. To maintain the brutalist-retro aesthetic, every corner must be a crisp 90-degree angle. This reinforces the "printed matter" feel and the structural integrity of the 3px borders.

## Components

*   **Buttons:** Must have a 3px black border. Use Golden Mustard for Primary actions and Deep Teal for Secondary. On hover, the component should shift 2px up and left, with a solid 4px black "hard shadow" appearing behind it.
*   **Cards:** Solid Cream background, 3px black border. Headers inside cards should be separated by a 3px horizontal line.
*   **Input Fields:** High-contrast white background (distinct from the cream page background) with a 3px border. Labels should be in Space Mono.
*   **Chips/Tags:** Use the Terracotta or Deep Teal with white text. No rounding; keep them rectangular.
*   **Lists:** Items separated by 3px horizontal rules. Use Golden Mustard bullets or icons for high-visibility list markers.
*   **Checkboxes:** Square, 3px border. When checked, the interior should be a solid block of Deep Teal.