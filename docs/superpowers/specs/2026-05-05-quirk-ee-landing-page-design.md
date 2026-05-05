# Quirk.ee Landing Page - Design Specification

**Date:** 2026-05-05  
**Project:** quirk.ee Landing Page  
**Status:** Design Approved

---

## Overview

A single-file interactive HTML landing page for quirk.ee (a hardware design studio), featuring a morphing blob with liquid glass effects that responds to mouse movement. The design is playful, innovative, and emphasizes visual delight over traditional corporate messaging.

---

## Purpose & Context

- **Business Goal:** Establish quirk.ee as a brand with a memorable, experimental landing experience while the studio is launching
- **Target Audience:** Design-forward individuals, potential clients, tech enthusiasts
- **Deployment:** Domain parking with a visually distinctive placeholder
- **Tone:** Playful, innovative, experimental—NOT professional or corporate

---

## Design: Morphing Blob Interactive

### Core Architecture

**Single HTML File** containing:
- WebGL canvas (full-screen, responsive)
- Three.js library via CDN
- Inline vertex & fragment shaders
- Mouse tracking event listeners
- Responsive styling

**Technology Stack:**
- Three.js (for 3D rendering, geometry, materials)
- WebGL (vertex & fragment shaders)
- Vanilla JavaScript (mouse tracking, state management)

---

### Visual Design

**Blob Geometry:**
- Icosphere with 5-6 subdivisions for smooth deformation
- Initial scale fills ~40% of viewport
- Dynamically deforms based on mouse proximity and movement

**Color & Lighting:**
- **Blob as glass:** The blob itself is the refractive element—it distorts and refracts the background through its surface
- **Background distortion:** Gradient background gets refracted and magnified through the blob's glass surface
- **Frosting effect:** Matte-glass appearance with crystalline clarity combined
- **Color:** The blob is visually neutral (translucent white/clear) but refracts background colors through it
- **Shader effects:** 
  - Real-time refraction of background through blob geometry
  - Fresnel effect (more transparent at edges, opaque at center)
  - Magnification in cursor proximity zone
  - Iridescence from light refraction
  - Subsurface scattering for depth
- **Lighting:**
  - One directional light (main) to emphasize surface detail
  - Ambient light (soft fill)
  - Specular highlights on glass surface
- **Background:** Dynamic gradient (purples, blues, greens, pinks) that gets refracted through the blob

**Text ("quirk.ee"):**
- Rendered as 3D text geometry inside/integrated with the blob
- Uses a material that responds to blob deformations
- Always legible but deforms with the blob
- Color: White/light, contrasts against blob

---

### Interactivity

**Mouse Tracking:**
- Real-time tracking of cursor position (normalized to -1 to 1 range)
- Passed to shader uniforms for deformation
- **No click/drag required**—pure positional response

**Deformation Behavior:**
- Blob "pulls" toward cursor with damped spring physics
- Maximum deformation when cursor is closest
- Smooth interpolation back to original shape when cursor moves away
- Damping factor ensures motion feels organic, not rigid

**Performance Considerations:**
- Target 60 FPS on modern hardware
- Optimize geometry: limit vertex count (~10k-20k vertices max)
- Use requestAnimationFrame for smooth rendering
- Mobile-friendly: responsive canvas scaling

---

### Shader Implementation

**Vertex Shader:**
- Displaces vertices based on distance to mouse position
- Uses time uniform for continuous subtle animation
- Interpolates smoothly between rest and deformed states
- Applies normal recalculation for proper lighting

**Fragment Shader:**
- Implements sophisticated liquid glass effect (inspired by liquidGL):
  - **Refraction:** Real-time distortion of background gradient through the blob
  - **Fresnel calculation:** Edge highlighting with transparency gradients
  - **Frosting/translucency:** Matte-glass effect combined with crystalline appearance
  - **Magnification effect:** Area under cursor appears magnified through the glass
  - **Iridescence:** Subtle color shifts based on view angle and refraction
  - **Subsurface scattering:** Simulates light penetration through translucent material
- Interpolates effect intensity based on deformation state
- Combines multiple refraction layers for depth and visual sophistication

---

### Responsive Design

- **Canvas:** Full viewport width/height, scales responsively
- **Text size:** Scales based on viewport
- **Touch fallback:** On mobile, uses screen center or average touch position instead of mousemove
- **Aspect ratio:** Maintained for visual consistency

---

### No Interactive Elements Beyond Mouse Movement

- No buttons, forms, or CTAs (brand parking phase)
- No links or navigation
- Pure visual experience

---

## Technical Constraints

- **Single file:** All HTML, CSS, and JavaScript inline or via CDN
- **Browser support:** Modern browsers with WebGL 1.0+ support
- **Performance:** Optimized for 60 FPS on modern devices
- **File size:** Minimal; Three.js via CDN keeps HTML file under 50KB

---

## Success Criteria

✅ Blob renders smoothly and deforms responsively to mouse movement  
✅ Liquid glass shader creates visually distinctive effect  
✅ Text "quirk.ee" is legible and integrated with blob  
✅ Playful, innovative aesthetic—distinct from corporate landing pages  
✅ Responsive across desktop and mobile  
✅ Single file, easy to deploy  

---

## Out of Scope

- Backend integration or data collection
- Multiple pages or navigation
- SEO optimization (brand parking phase)
- Analytics or tracking
- Accessibility features (nice-to-have for future phases)
