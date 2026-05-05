# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**quirk.ee** is an interactive landing page for a hardware design studio. It features a single-file HTML application with a 3D morphing blob that responds to mouse movement, using Three.js for rendering and custom WebGL shaders for liquid glass visual effects.

**Purpose:** Brand parking phase with a memorable, experimental visual experience  
**Technology:** Three.js (CDN), WebGL shaders, Vanilla JavaScript, HTML5 Canvas  
**Deployment:** Static HTML file

---

## Development Setup

This is a **static HTML project** with no build process, dependencies, or npm setup required.

### Serving Locally

To preview changes during development, use a simple HTTP server:

```bash
# Python 3
python3 -m http.server 8000

# Node.js (if available)
npx http-server

# Using PHP (if available)
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

**Important:** Opening `index.html` directly in the browser (file://) works but will show CORS warnings for the Three.js CDN font loader. Use an HTTP server to avoid issues.

### Editing

The entire application is contained in `index.html`. Edit directly—all HTML, CSS, and JavaScript are inline:
- **Lines 1–40:** HTML structure and CSS styling
- **Lines 42:** Three.js library loaded from CDN
- **Lines 43–210:** Vertex shader, fragment shader, JavaScript initialization, and animation loop

---

## Architecture

### Single-File Design

The project is intentionally a single HTML file for simplicity and direct deployment to domain parking services. No external dependencies except Three.js via CDN.

### Core Components

**1. Three.js Scene Setup**
- `init()` function (line ~120): Creates WebGL renderer, camera, lighting, and blob geometry
- Ambient light (0.6 intensity) and directional light (0.8 intensity) for sculpted appearance
- Full-viewport canvas with responsive resizing

**2. Blob Geometry**
- IcosahedronGeometry with 5 subdivisions (~1000 vertices)
- Scaled to fill ~40% of viewport (BLOB_SCALE = 200)
- Custom ShaderMaterial with vertex and fragment shaders

**3. Vertex Shader** (lines ~48–78)
- Displaces vertices based on mouse proximity using exponential falloff
- Adds continuous sine-wave animation with subtle turbulence
- Passes deformation amount to fragment shader via `vDeformation` varying

**4. Fragment Shader** (lines ~80–118)
- Fresnel effect: edges transparent, center opaque
- Color mixing: base white refracted toward purple/blue near cursor
- Iridescence: subtle rainbow shimmer based on surface normal
- Magnification effect: brighter where mouse causes deformation
- Final alpha blending for frosted glass appearance

**5. Mouse Interaction** (lines ~181–193)
- Real-time tracking in normalized device coordinates (-1 to 1)
- Converted from client coordinates: `(clientX / width) * 2 - 1`
- Passed to shader uniforms every frame
- Mobile support: `touchmove` events as fallback

**6. Animation Loop** (lines ~195–205)
- `requestAnimationFrame` for 60 FPS target
- Updates shader uniforms: `uTime` (elapsed ms) and `uMouse` (current position)
- Optional blob rotation (subtle: +0.0002/0.0003 per frame)

---

## Key Design Decisions

### Why a Single File?

- **Simplicity:** Direct deployment to domain parking services (no build step, no CI/CD)
- **Minimal HTTP requests:** Three.js via CDN is the only external resource
- **Self-contained:** Easy to version and share
- **Trade-off:** Not suitable for large projects; this project scope justifies it

### Shader Philosophy

- **Vertex Shader:** Handles mouse deformation; doesn't access textures (avoids complexity)
- **Fragment Shader:** Implements visual effects (Fresnel, iridescence, magnification) without heavy computation
- **Performance target:** 60 FPS on modern hardware (GeometrySubdivisions = 5 is a careful balance)

### Mouse Damping

Currently, mouse tracking is direct (no spring physics). If damping becomes necessary:
- Add a `mouse.targetX/targetY` and interpolate: `mouse.x += (mouse.targetX - mouse.x) * DAMPING`
- Update shader uniforms with interpolated values

---

## Common Tasks

### Making Visual Changes

1. **Adjust blob deformation sensitivity:**
   - Vertex shader, line ~65: `exp(-distToMouse * 8.0)` — increase multiplier for tighter/more exaggerated deformation

2. **Change blob color/iridescence:**
   - Fragment shader, lines ~99–109: Modify `iridescence` sine waves or base color mix

3. **Adjust animation speed:**
   - Vertex shader, line ~70: `sin(...* 0.001)` controls wave frequency; multiply by larger number for faster waves
   - Fragment shader, line ~106: `uTime * 0.0005` controls iridescence shimmer speed

4. **Tweak transparency (frosting effect):**
   - Fragment shader, lines ~114–115: Adjust alpha calculation to make blob more/less opaque

### Adding Interactivity

- Currently: Mouse movement only (no clicks, no touch gestures beyond move)
- To add click events: Add `window.addEventListener('click', onClick)` in `init()` function
- To add drag: Track `mousedown` and `mouseup` events alongside `mousemove`

### Optimizing Performance

- **Reduce geometry:** Lower IcosahedronGeometry subdivision count from 5 to 4 (trades visual smoothness for FPS)
- **Reduce animation complexity:** Remove turbulence term in vertex shader (line ~426–429)
- **Profile in DevTools:** Perf tab → Record → identify bottlenecks (typically shader computation on mobile)

---

## File Structure

```
quirk.ee/
├── index.html                      # Single application file (all HTML, CSS, JS inline)
├── docs/
│   └── superpowers/
│       ├── specs/                  # Design specification document
│       └── plans/                  # Implementation plan checklist
└── CLAUDE.md                       # This file
```

---

## Important Notes

### Browser Support

- **Target:** Modern browsers with WebGL 1.0+ support (Chrome, Safari 14+, Firefox, Edge)
- **Mobile:** iOS Safari, Chrome Mobile work; testing on real devices recommended for touch responsiveness
- **Legacy:** No IE11 support (uses ES6 features like arrow functions, const/let)

### CDN Dependencies

- **Three.js:** `https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js`
- **Font loader dependency:** Loads Helvetiker Bold font from CDN during initialization
- **Internet required:** Project will not load offline without cached CDN files

### Accessibility

Currently not accessible (no alt text, no keyboard navigation, no screen reader support). Appropriate for brand parking phase; future phases should address accessibility for broader reach.

---

## Next Steps & Future Considerations

1. **Add text overlay** (if not deforming with blob): Static text outside blob for messaging/CTA
2. **Particle effects:** Emit particles from blob under high deformation for visual drama
3. **Background refraction:** Make background gradients refract through blob (advanced shader technique)
4. **Keyboard controls:** Arrow keys to manually move blob (alternative to mouse)
5. **Sound effects:** Mute button + subtle ambient audio synced to blob deformation
6. **SEO/metadata:** Add Open Graph tags, structured data for social sharing
7. **Analytics:** Track user interaction patterns (hover time, deformation range)

---

## Performance Notes

- **Current FPS target:** 60 FPS on desktop, 30+ FPS on mobile
- **Geometry complexity:** ~1000 vertices (IcosahedronGeometry, 5 subdivisions)
- **Shader operations:** Fresnel, iridescence, magnification—moderate complexity
- **Memory footprint:** ~5–10 MB for Three.js + scene data + textures
- **Battery impact:** Continuous rendering drains mobile battery; consider frame rate throttling for passive viewing
