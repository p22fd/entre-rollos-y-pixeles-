---
name: Entre Rollos y Píxeles
colors:
  surface: '#fff8f3'
  surface-dim: '#e6d8c5'
  surface-bright: '#fff8f3'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#fff2e2'
  surface-container: '#fbecd9'
  surface-container-high: '#f5e6d3'
  surface-container-highest: '#efe0cd'
  on-surface: '#221a0f'
  on-surface-variant: '#53433d'
  inverse-surface: '#372f22'
  inverse-on-surface: '#feefdb'
  outline: '#86736c'
  outline-variant: '#d9c2b9'
  surface-tint: '#8e4d2e'
  primary: '#8b4b2c'
  on-primary: '#ffffff'
  primary-container: '#a96241'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb595'
  secondary: '#755843'
  on-secondary: '#ffffff'
  secondary-container: '#ffd8bd'
  on-secondary-container: '#7a5d47'
  tertiary: '#53613b'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c7a52'
  on-tertiary-container: '#faffe8'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcc'
  primary-fixed-dim: '#ffb595'
  on-primary-fixed: '#351000'
  on-primary-fixed-variant: '#713619'
  secondary-fixed: '#ffdcc4'
  secondary-fixed-dim: '#e5bfa5'
  on-secondary-fixed: '#2b1706'
  on-secondary-fixed-variant: '#5c412d'
  tertiary-fixed: '#d9e9b9'
  tertiary-fixed-dim: '#bdcc9e'
  on-tertiary-fixed: '#141f02'
  on-tertiary-fixed-variant: '#3e4b28'
  background: '#fff8f3'
  on-background: '#221a0f'
  surface-variant: '#efe0cd'
typography:
  display-lg:
    fontFamily: Bebas Neue
    fontSize: 80px
    fontWeight: '400'
    lineHeight: 80px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Bebas Neue
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 48px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Bebas Neue
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 32px
  headline-md:
    fontFamily: Bebas Neue
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 36px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Bebas Neue
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 18px
    letterSpacing: 0.1em
  label-md:
    fontFamily: Bebas Neue
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 14px
    letterSpacing: 0.1em
spacing:
  unit: 8px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
  container-max: 1440px
---

## Brand & Style
The design system for this platform centers on the tactile intersection of analog soul and digital precision. It evokes the atmosphere of a darkroom—warm, focused, and quiet—balanced with the high-fidelity clarity of modern digital photography. The target audience includes professional photographers, curators, and historians who value the "artisanal" process of image-making.

The visual style is a blend of **Minimalism** and **Tactile/Skeuomorphism**. We avoid artificial gloss in favor of organic textures, heavy whitespace (cinematic spacing), and structural elements reminiscent of film stocks, such as negative frames and grain. The emotional response is one of reverence, nostalgia, and technical excellence.

## Colors
The palette is deeply rooted in the physical materials of photography: chemical tonalities, paper stocks, and light-sensitive emulsions.

- **Primary (Terracotta - #B76E4C):** Used for primary actions, highlight states, and critical brand moments. It represents the warmth of a sunset or the hue of a vintage leather camera strap.
- **Secondary (Coffee Brown - #6B4F3A):** Used for structural accents, borders, and depth-defining elements.
- **Tertiary (Olive Green - #6F7D55):** Reserved for success states and thematic departures related to nature and landscape photography.
- **Neutral (Beige - #F5E6D3):** The primary surface color, mimicking the texture of uncoated archival paper.
- **Carbon Black (#2B2B2B):** Used for high-contrast typography and "darkroom" mode surfaces.

## Typography
The typography contrasts the industrial, vertical strength of **Bebas Neue** with the modern, geometric clarity of **Montserrat**. 

- **Headlines:** Use Bebas Neue in uppercase. It should feel authoritative and cinematic. For "Artistic Titles" (storytelling headers), an external calligraphic font (like Amsterdam) may be used sparingly to break the grid.
- **Body Text:** Montserrat provides the necessary legibility for long-form essays on photographic technique. 
- **CTAs & Labels:** Use Bebas Neue with generous letter-spacing (0.1em) to maintain a premium, curated feel.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to ensure that high-resolution imagery maintains its intended aspect ratio and impact.

- **Grid:** A 12-column system with a 24px gutter. 
- **Margins:** Desktop uses a wide 64px margin to create a "gallery-wall" effect, focusing the eye on the center. 
- **Rhythm:** Spacing follows an 8px incremental scale. Use larger gaps (64px, 80px, 120px) between sections to allow the content to "breathe," echoing the white space in a physical photo album.
- **Mobile:** Reflows to a 4-column grid. Full-bleed imagery is encouraged on mobile to maximize the immersive quality.

## Elevation & Depth
Depth in this design system is not achieved through heavy shadows, but through **Tonal Layers** and **Subtle Grain**.

- **Surfaces:** Use `#FAF8F3` (Bone White) for elements that sit "above" the beige background, such as cards or modals.
- **Shadows:** If used, they must be extremely soft and "ambient" (e.g., `blur: 30px, opacity: 0.05, color: #6B4F3A`).
- **Texture:** Apply a 3% opacity noise/grain overlay across the primary background to simulate film grain.
- **Overlays:** Negative frame borders (black with sprocket hole cutouts) are used to "elevate" specific featured images, creating a sense of a physical object sitting on a light table.

## Shapes
This design system utilizes **Sharp (0)** edges. 

Photography equipment and film strips are traditionally characterized by hard lines and right angles. By maintaining 0px roundedness on buttons, inputs, and image containers, we reinforce the "technical/mechanical" aspect of the craft. Circular elements are permitted only for specific iconography or "lens-style" UI components.

## Components
- **Buttons:** Rectangular, sharp-edged. Primary buttons use Terracotta background with Bone White text. Hover states should involve a slight "exposure" increase (lightening the color).
- **Interactive Cards:** Features a "Developing" reveal. On hover, a grayscale or blurred image transitions to full color/sharpness, mimicking the emergence of an image in a chemical bath.
- **Film Strips:** A horizontal list component for galleries, featuring the `#2B2B2B` negative frame border and subtle sprocket hole iconography at the top and bottom.
- **Input Fields:** Minimalist under-line style (border-bottom only) using Coffee Brown, emphasizing the "journal" or "logbook" feel.
- **Chips/Tags:** Small, sharp-edged boxes with a 1px border of Coffee Brown, using uppercase Label-MD typography.
- **Lists:** Clean, metadata-heavy rows using Montserrat for data (ISO, Shutter Speed, Aperture) and Bebas Neue for titles.