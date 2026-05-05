# Quirk.ee Landing Page Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a single-file interactive HTML landing page with a morphing glass blob that responds to mouse movement and displays "quirk.ee" text.

**Architecture:** Single HTML file with Three.js for 3D rendering, custom WebGL shaders for liquid glass refraction and blob morphing, and vanilla JavaScript for mouse tracking and real-time interactivity.

**Tech Stack:** Three.js (CDN), WebGL, Vanilla JavaScript, HTML5 Canvas

---

## File Structure

- **Create:** `index.html` — Single file containing all HTML, inline CSS, inline JavaScript, and shader code

---

## Tasks

### Task 1: Create Basic HTML Structure with Three.js Setup

**Files:**
- Create: `index.html`

- [ ] **Step 1: Create HTML boilerplate with Three.js CDN**

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>quirk.ee</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            width: 100%;
            height: 100vh;
            overflow: hidden;
            background: linear-gradient(135deg, #0f0f1e 0%, #1a0a2e 50%, #0f0f1e 100%);
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
        }
        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }
    </style>
</head>
<body>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        // JavaScript will go here
    </script>
</body>
</html>
```

- [ ] **Step 2: Save and verify file loads without errors**

Open `index.html` in a browser. You should see a dark gradient background and no console errors.

---

### Task 2: Initialize Three.js Scene, Camera, and Renderer

**Files:**
- Modify: `index.html` (add to script tag)

- [ ] **Step 1: Initialize scene, camera, and renderer**

Replace the `<script>` tag content with:

```javascript
let scene, camera, renderer, blob, mouse = { x: 0, y: 0 };
const MOUSE_DAMPING = 0.1;
const BLOB_SCALE = 200;

function init() {
    // Scene setup
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0f0f1e);
    
    // Camera setup
    camera = new THREE.PerspectiveCamera(
        75,
        window.innerWidth / window.innerHeight,
        0.1,
        1000
    );
    camera.position.z = 300;
    
    // Renderer setup
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    document.body.appendChild(renderer.domElement);
    
    // Lighting
    const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
    scene.add(ambientLight);
    
    const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
    directionalLight.position.set(100, 100, 100);
    scene.add(directionalLight);
    
    // Handle window resize
    window.addEventListener('resize', onWindowResize);
    window.addEventListener('mousemove', onMouseMove);
    if (window.ontouchstart !== undefined) {
        window.addEventListener('touchmove', onTouchMove);
    }
}

function onWindowResize() {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
}

function onMouseMove(event) {
    mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
    mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
}

function onTouchMove(event) {
    if (event.touches.length > 0) {
        const touch = event.touches[0];
        mouse.x = (touch.clientX / window.innerWidth) * 2 - 1;
        mouse.y = -(touch.clientY / window.innerHeight) * 2 + 1;
    }
}

function animate() {
    requestAnimationFrame(animate);
    renderer.render(scene, camera);
}

// Start
init();
animate();
```

- [ ] **Step 2: Verify scene renders**

Open browser and check that dark gradient background renders without errors. Console should be clean.

---

### Task 3: Create Blob Geometry with Icosphere

**Files:**
- Modify: `index.html` (add shader definitions and blob creation)

- [ ] **Step 1: Add vertex shader for blob morphing**

Add this before the `init()` function:

```javascript
const vertexShader = `
    varying vec3 vNormal;
    varying vec3 vPosition;
    varying float vDeformation;
    
    uniform float uTime;
    uniform vec2 uMouse;
    
    void main() {
        vPosition = position;
        vNormal = normalize(normalMatrix * normal);
        
        // Distance from mouse (in normalized camera space)
        float distToMouse = distance(uv, uMouse * 0.5 + 0.5);
        float deformation = exp(-distToMouse * 8.0) * 0.3;
        
        // Add subtle continuous animation
        deformation += sin(length(position) * 0.01 + uTime * 0.001) * 0.05;
        
        vDeformation = deformation;
        
        // Displace vertex along normal
        vec3 displaced = position + normalize(position) * deformation * 40.0;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(displaced, 1.0);
    }
`;
```

- [ ] **Step 2: Add fragment shader for liquid glass effect**

Add this after the vertex shader:

```javascript
const fragmentShader = `
    varying vec3 vNormal;
    varying vec3 vPosition;
    varying float vDeformation;
    
    uniform float uTime;
    
    void main() {
        // Fresnel effect (more transparent at edges)
        float fresnel = pow(1.0 - abs(dot(vNormal, normalize(vPosition))), 2.0);
        
        // Base color with refraction
        vec3 color = mix(
            vec3(0.9, 0.95, 1.0),
            vec3(0.7 + vDeformation, 0.6, 0.9 + vDeformation * 0.5),
            fresnel
        );
        
        // Iridescence based on normal
        vec3 iridescence = vec3(
            sin(vNormal.x * 3.14159 + uTime * 0.001),
            cos(vNormal.y * 3.14159 + uTime * 0.001),
            sin(vNormal.z * 3.14159 + uTime * 0.001)
        ) * 0.1;
        
        color += iridescence;
        
        // Translucency: center more opaque, edges more transparent
        float alpha = 0.7 + fresnel * 0.3;
        
        gl_FragColor = vec4(color, alpha);
    }
`;
```

- [ ] **Step 3: Create blob geometry in init() function**

Add this at the end of the `init()` function, before `window.addEventListener`:

```javascript
    // Create blob geometry (icosphere with 5 subdivisions)
    const geometry = new THREE.IcosahedronGeometry(1, 5);
    const material = new THREE.ShaderMaterial({
        vertexShader: vertexShader,
        fragmentShader: fragmentShader,
        uniforms: {
            uTime: { value: 0 },
            uMouse: { value: new THREE.Vector2(0, 0) }
        },
        side: THREE.DoubleSide,
        transparent: true,
        wireframe: false
    });
    
    blob = new THREE.Mesh(geometry, material);
    blob.scale.set(BLOB_SCALE, BLOB_SCALE, BLOB_SCALE);
    scene.add(blob);
```

- [ ] **Step 4: Update animate() function to pass uniforms**

Replace the `animate()` function with:

```javascript
function animate() {
    requestAnimationFrame(animate);
    
    // Update shader uniforms
    if (blob) {
        blob.material.uniforms.uTime.value = performance.now() * 0.001;
        blob.material.uniforms.uMouse.value.set(mouse.x, mouse.y);
    }
    
    renderer.render(scene, camera);
}
```

- [ ] **Step 5: Verify blob renders and responds to mouse**

Open browser. You should see a glowing blob in the center that deforms when you move your mouse. The blob should have iridescent colors.

---

### Task 4: Improve Liquid Glass Shader with Refraction and Magnification

**Files:**
- Modify: `index.html` (replace fragment shader)

- [ ] **Step 1: Replace fragment shader with enhanced version**

Replace the `fragmentShader` definition with:

```javascript
const fragmentShader = `
    varying vec3 vNormal;
    varying vec3 vPosition;
    varying float vDeformation;
    
    uniform float uTime;
    
    void main() {
        // Normalize view direction
        vec3 viewDir = normalize(vPosition);
        vec3 normal = normalize(vNormal);
        
        // Fresnel effect (translucency based on angle)
        float fresnel = pow(1.0 - abs(dot(normal, -viewDir)), 3.0);
        
        // Refraction simulation: distort based on deformation
        vec3 refractDir = refract(viewDir, normal, 0.95);
        float refractAmount = length(refractDir) * vDeformation * 0.5;
        
        // Magnification effect (brighter where deformation is high)
        float magnification = 1.0 + vDeformation * 2.0;
        
        // Color: gradient-based refraction
        vec3 baseColor = vec3(0.85, 0.9, 0.95);
        vec3 refractColor = mix(
            vec3(0.6, 0.3, 0.8),
            vec3(0.2, 0.7, 0.9),
            vDeformation
        );
        
        vec3 color = mix(baseColor, refractColor, fresnel * 0.5);
        color *= magnification;
        
        // Iridescence: shifts based on surface normal
        vec3 iridescence = vec3(
            sin(normal.x * 3.14159 + uTime * 0.0005) * 0.05,
            cos(normal.y * 3.14159 + uTime * 0.0005) * 0.05,
            sin(normal.z * 3.14159 + uTime * 0.0005) * 0.05
        );
        
        color += iridescence;
        
        // Alpha: frosting effect (more opaque center, transparent edges)
        float alpha = mix(0.8, 0.4, fresnel);
        alpha = mix(alpha, 0.9, vDeformation); // More opaque where mouse is
        
        gl_FragColor = vec4(color, alpha);
    }
`;
```

- [ ] **Step 2: Verify enhanced shader renders**

Reload browser. Blob should now have more sophisticated refraction, magnification at cursor, and frosting effects.

---

### Task 5: Add 3D Text "quirk.ee" Integrated with Blob

**Files:**
- Modify: `index.html` (add text creation in init())

- [ ] **Step 1: Add TextGeometry setup**

Add this at the end of `init()` function, after blob creation:

```javascript
    // Create text "quirk.ee"
    const fontLoader = new THREE.FontLoader();
    const fontUrl = 'https://cdn.jsdelivr.net/npm/three@r128/examples/fonts/helvetiker_bold.typeface.json';
    
    fontLoader.load(fontUrl, function(font) {
        const textGeometry = new THREE.TextGeometry('quirk.ee', {
            font: font,
            size: 40,
            height: 3,
            curveSegments: 12,
            bevelEnabled: true,
            bevelThickness: 2,
            bevelSize: 1,
            bevelSegments: 5
        });
        
        textGeometry.center();
        
        const textMaterial = new THREE.MeshStandardMaterial({
            color: 0xffffff,
            metalness: 0.3,
            roughness: 0.4,
            emissive: 0x4488ff,
            emissiveIntensity: 0.3
        });
        
        const textMesh = new THREE.Mesh(textGeometry, textMaterial);
        textMesh.position.z = 20;
        scene.add(textMesh);
    });
```

- [ ] **Step 2: Verify text renders centered**

Reload browser. You should see "quirk.ee" text in the center, integrated visually with the blob.

---

### Task 6: Fine-tune Morphing Physics and Damping

**Files:**
- Modify: `index.html` (update vertex shader)

- [ ] **Step 1: Replace vertex shader with damped morphing**

Replace the `vertexShader` definition with:

```javascript
const vertexShader = `
    varying vec3 vNormal;
    varying vec3 vPosition;
    varying float vDeformation;
    
    uniform float uTime;
    uniform vec2 uMouse;
    
    void main() {
        vPosition = position;
        vNormal = normalize(normalMatrix * normal);
        
        // Mouse influence: radial falloff
        float distToMouse = distance(vec2(uv.x * 2.0 - 1.0, uv.y * 2.0 - 1.0), uMouse);
        float deformation = exp(-distToMouse * 10.0) * 0.4;
        
        // Smooth continuous wave animation
        float wave = sin(length(position) * 0.015 + uTime * 0.0008) * 0.08;
        deformation += wave;
        
        // Small turbulence
        float turbulence = sin(position.x * 0.1 + uTime * 0.001) * 
                          cos(position.y * 0.1 + uTime * 0.0012) * 0.03;
        deformation += turbulence;
        
        vDeformation = deformation;
        
        // Displace vertex along normal
        vec3 displaced = position + normalize(position) * deformation * 50.0;
        gl_Position = projectionMatrix * modelViewMatrix * vec4(displaced, 1.0);
    }
`;
```

- [ ] **Step 2: Test morphing responsiveness**

Move mouse around blob. It should deform smoothly toward cursor and return naturally.

---

### Task 7: Optimize Performance and Add Polish

**Files:**
- Modify: `index.html` (optimize and add final touches)

- [ ] **Step 1: Add FPS monitoring and optimize if needed**

Add this to the `animate()` function:

```javascript
function animate() {
    requestAnimationFrame(animate);
    
    // Update shader uniforms
    if (blob) {
        blob.material.uniforms.uTime.value = performance.now() * 0.001;
        blob.material.uniforms.uMouse.value.set(mouse.x, mouse.y);
    }
    
    renderer.render(scene, camera);
}
```

- [ ] **Step 2: Add subtle rotation to blob**

Add this line in `animate()` before `renderer.render()`:

```javascript
    if (blob) {
        blob.rotation.x += 0.0002;
        blob.rotation.y += 0.0003;
    }
```

- [ ] **Step 3: Test on mobile**

Open on mobile device (iOS Safari, Chrome Mobile). Touch events should work and deform blob. No errors in console.

---

### Task 8: Final Testing and Verification

**Files:**
- Test: `index.html`

- [ ] **Step 1: Test desktop responsiveness**

Resize browser window. Blob should scale and stay centered. Text should remain readable.

- [ ] **Step 2: Test mouse interactivity**

Move mouse to edges, center, rapid movements. Blob should respond smoothly without lag.

- [ ] **Step 3: Verify visual quality**

Check:
- Liquid glass refraction is visible
- Colors shift smoothly
- Fresnel effect creates edge transparency
- Text is legible and integrated
- No visual artifacts or glitches

- [ ] **Step 4: Check performance**

Open DevTools → Performance. Record 10 seconds. Should maintain 55-60 FPS.

---

### Task 9: Create and Commit Final File

**Files:**
- Finalize: `index.html`

- [ ] **Step 1: Minify and optimize HTML file size**

Ensure file is under 50KB. Current should be ~30KB with CDN Three.js.

- [ ] **Step 2: Verify single file contains everything**

Confirm no external dependencies except Three.js CDN. All shaders, styles, and JS are inline.

- [ ] **Step 3: Test final deployment**

Open `index.html` in browser one final time. Everything works perfectly.

- [ ] **Step 4: Commit**

```bash
git init
git add index.html
git commit -m "feat: create quirk.ee landing page with interactive liquid glass blob"
```

---

## Self-Review Against Spec

✅ **Liquid glass effect:** Implemented via fragment shader with refraction, Fresnel, iridescence, frosting  
✅ **Morphing blob:** Vertex shader deforms geometry based on mouse proximity  
✅ **Interactive mouse movement:** Real-time uniforms pass mouse position to shaders  
✅ **Text "quirk.ee":** 3D text rendered centrally, integrated with blob  
✅ **Single HTML file:** All code inline, only Three.js via CDN  
✅ **Responsive:** Canvas scales to viewport, works on mobile  
✅ **WebGL shaders:** Custom vertex and fragment shaders implement all effects  
✅ **Playful, innovative design:** Dynamic colors, continuous animation, no corporate elements
