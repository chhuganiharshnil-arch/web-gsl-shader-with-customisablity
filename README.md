# ShaderPortal — Studio

A sleek, high-performance WebGL and GLSL sandbox environment designed to create and explore stunning mouse-reactive shaders in real-time. Paired with an interactive generative ambient melody engine, ShaderPortal delivers an immersive, synesthetic audiovisual experience right in your browser—with zero external dependencies.

## Overview

ShaderPortal is an all-in-one HTML5 application encompassing a robust WebGL fragment shader rendering pipeline, dynamic HTML/CSS glassmorphic UI, and a procedural Web Audio synthesizer. It comes fully loaded with a curated library of visual effects, ranging from "Quantum Refraction" to "Retro Synthwave," all deeply responsive to cursor movement and velocity.

## WebGL Render Pipeline

The application employs a pure, optimized WebGL setup to maximize performance for complex fragment shaders. The pipeline avoids heavy libraries (like Three.js) and operates closer to the metal:

1. **Fullscreen Geometry**: The engine generates a single large triangle spanning the screen viewport (from `-1` to `3` in clip space). This guarantees that every pixel on the screen is covered by exactly one fragment execution.
2. **Shader Compilation**: Fragment shaders are constructed using a shared `NOISE_LIB` string appended to the specific shader's code (found in the `SHADERS` array).
3. **Uniform State Injection (`uState`)**: At each frame (via `requestAnimationFrame`), the global state injects uniforms into the active GLSL program. Key uniforms include:
    * `u_res`: Canvas dimensions `(width, height)`.
    * `u_mouse`: Normalized mouse coordinates `(x, y)` with aspect-ratio correction applied inside the shaders.
    * `u_time`: Absolute elapsed time in seconds.
    * `u_vel`: Computed mouse velocity, driving dynamic distortion and fluid simulation intensity.
4. **Parameter Uniforms**: Custom variables like `u_speed` or `u_glow` are dynamically created and mapped to uniform slots based on the active shader's configuration.

## Audio Engine

The embedded **Ambient Melody Engine** runs on the native Web Audio API.
* It synthesizes pads and generative arpeggios that adapt to the selected shader profile (matching scales, base frequencies, and wave types).
* Mouse interactions—particularly movement along the Y-axis and velocity spikes—modulate a low-pass filter and trigger generative notes, resulting in a cohesive audiovisual flow.

## How to Adjust Parameters in Code

The visual properties of each shader are highly customizable and modular. The configurations live entirely within the `SHADERS` array. To tweak a shader or add a new parameter, simply modify the corresponding object.

### 1. The `SHADERS` Array

Each object in `SHADERS` has a structure similar to this:
```javascript
{
  name: "Liquid Mercury",
  tag: "metallic fluid",
  dot: "#d4d4d4",
  frag: NOISE_LIB + `
    uniform vec2 u_res, u_mouse;
    uniform float u_time, u_speed, u_viscosity, u_reflection, u_vel;
    void main() { ... }
  `,
  params: [
    { id:"speed", name:"Flow Speed", min:0.1, max:3, step:0.1, val:0.8, fmt:"x" },
    { id:"viscosity", name:"Viscosity", min:0.1, max:2, step:0.05, val:0.8, fmt:"" }
  ],
  presets: [
    { name:"Mirror Pool", tag:"still", v:[0.3, 0.3] },
    { name:"Quicksilver", tag:"fast", v:[2.0, 1.5] }
  ]
}
```

### 2. Modifying Parameters (`params` list)

To adjust what the user can control via the UI sliders, modify the `params` array.
* `id`: This string must perfectly match the uniform name inside the GLSL code minus the `u_` prefix. For example, `{ id: "heat" ... }` binds to `uniform float u_heat;` in the shader.
* `min` & `max`: Define the bounds of the HTML range slider.
* `step`: The granularity of the slider (e.g., `0.05` for fine control).
* `val`: The default initialization value.

### 3. Modifying Presets (`presets` list)

The `presets` array holds predefined arrays of values that overwrite current parameters.
* `v`: This array of numbers must sequentially align with the `params` list. If `params` has `speed` and `viscosity`, `v: [2.0, 1.5]` sets `speed = 2.0` and `viscosity = 1.5`.

### 4. Writing GLSL

Any valid WebGL 1.0 code can be inserted into the `frag` string. The standard uniforms (`u_res`, `u_mouse`, `u_time`, `u_vel`) are always injected. Adding a new `uniform float u_customVar;` simply requires adding `{ id: "customVar" }` to the `params` array to generate an interactive slider automatically.