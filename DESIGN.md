---
name: Artisanal Tech Narrative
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
  on-surface-variant: '#414755'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#717786'
  outline-variant: '#c1c6d7'
  surface-tint: '#005bc1'
  primary: '#0058bc'
  on-primary: '#ffffff'
  primary-container: '#0070eb'
  on-primary-container: '#fefcff'
  inverse-primary: '#adc6ff'
  secondary: '#565e74'
  on-secondary: '#ffffff'
  secondary-container: '#dae2fd'
  on-secondary-container: '#5c647a'
  tertiary: '#595c5e'
  on-tertiary: '#ffffff'
  tertiary-container: '#727577'
  on-tertiary-container: '#fbfdff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#dae2fd'
  secondary-fixed-dim: '#bec6e0'
  on-secondary-fixed: '#131b2e'
  on-secondary-fixed-variant: '#3f465c'
  tertiary-fixed: '#e0e3e5'
  tertiary-fixed-dim: '#c4c7c9'
  on-tertiary-fixed: '#191c1e'
  on-tertiary-fixed-variant: '#444749'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Literata
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Literata
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Literata
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  section-padding-desktop: 120px
  section-padding-mobile: 64px
  gutter: 24px
  margin-safe: 32px
---

## Brand & Style
This design system bridges the gap between high-end IT expertise and human-centric craftsmanship. The brand personality is "The Master Artisan of the Digital Peak"—expert, reliable, and deeply personal. It avoids the cold, sterile tropes of modern SaaS in favor of an editorial, high-contrast aesthetic that feels curated rather than generated.

The style is a blend of **Minimalism** and **Editorial Design**. It utilizes expansive white space, intentional asymmetric balance, and a focus on "the hand of the maker." Organic subtle textures and high-quality serif typography evoke the feeling of a premium physical publication, establishing a sense of longevity and trust.

## Colors
The palette is rooted in the "Himalayan Blue" and "Obsidian Black" identified in the logo. The primary blue is used sparingly as a high-impact signal color for call-to-actions and key accents. The secondary navy-black provides the grounding for typography and structural elements, ensuring high legibility and a professional weight.

Backgrounds primarily leverage a warm off-white or very light grey to reduce ocular strain and maintain the "paper-like" editorial feel. Tints of the primary blue are used in soft washes for section backgrounds to create a sense of depth without introducing visual clutter.

## Typography
The typography strategy relies on the tension between a sophisticated serif and a precise sans-serif. 

**Literata** is used for headlines to convey the "handcrafted" and literary aspect of the service. Its rhythmic stems and humanist details provide warmth and authority. **Hanken Grotesk** serves as the functional workhorse for body text and UI labels, offering exceptional clarity and a contemporary, sharp edge that mirrors IT precision. Large display type should use tighter letter spacing to feel "locked-in" and intentional.

## Layout & Spacing
The layout follows a **Fixed Grid** approach for content containers, set against a fluid background to allow for expansive whitespace. A 12-column grid is used for desktop (max-width 1280px), while a 4-column grid is utilized for mobile.

Spacing is generous. We prioritize "breathable" layouts where vertical rhythm is driven by large, intentional gaps between sections (120px+). Components within sections follow an 8px base unit, ensuring mathematical harmony while maintaining a relaxed, human-centric feel. Content should often be offset from the center or utilize "broken" grid alignments to mimic a custom-designed portfolio.

## Elevation & Depth
Elevation in this design system is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows. 

- **Surface Levels:** Primary background is the base. Secondary surfaces (cards, sidebars) use subtle shifts in value (e.g., from #FFFFFF to #F8FAFC) or very thin (1px) borders in a muted neutral-200.
- **Shadows:** If used for interaction feedback (like a hover state), shadows must be "Ambient"—very diffused, with a high blur radius and low opacity (5-8%), tinted with the primary blue to feel like a natural light reflection rather than a drop shadow.
- **Depth:** Overlapping elements (e.g., an image slightly breaking the margin of a text block) are preferred to create a sense of physical layering.

## Shapes
The shape language is **Soft (Level 1)**. We avoid the overly playful "bubbly" look of rounded level 3, and the aggressive rigidity of sharp level 0. 

A 0.25rem (4px) base radius provides just enough softness to feel approachable while maintaining a professional, architectural structure. For large decorative elements or call-to-action sections, "Organic Shapes" (blobs or hand-drawn mountain silhouettes) can be used as background masks to reinforce the Himalayan brand narrative.

## Components
### Buttons
Buttons use a distinct "Hand-Drawn" precision. The Primary CTA is a solid fill of Himalayan Blue with white text, featuring a 4px corner radius. The Secondary CTA is an "Outline" style with a 2px stroke in Obsidian Black. All buttons have a generous horizontal padding (32px) to feel substantial.

### Input Fields
Fields are minimalist: a bottom-border only (2px) is used in the default state, transitioning to a full 1px border on focus. This mimics the feeling of writing on a lined notebook.

### Cards
Cards do not use shadows by default. They utilize a subtle background tint and a 1px border. The "Pixel" aspect of the brand is introduced here via small 8x8 pixel motifs in the corners or as part of the icon set, providing a "digital watermark" on the handcrafted layout.

### Lists & Navigation
Navigation uses the `label-caps` style with high letter spacing. List items in services sections are separated by thin horizontal rules, emphasizing the editorial structure.