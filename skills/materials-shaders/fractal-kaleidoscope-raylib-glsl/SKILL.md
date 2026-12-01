---
name: fractal-kaleidoscope-raylib-glsl
description: "Build a fractal kaleidoscope shader in Raylib with C and GLSL: split the screen into 3 polar slices, run a sin(x)*sin(y) pattern inside each slice, colour it with a cosine palette, and animate pattern and colours with time. The complete shader code is stated in the source post. Trigger when a fullscreen procedural shader needs kaleidoscope symmetry from one pattern, with no textures. FULL: exact code, no game-pipeline claim."
---

# Fractal Kaleidoscope Shader (Raylib, C, GLSL)

## Purpose

This skill reconstructs the exact shader stated in the source post, step by step, so another agent can follow the same process. Every phase has three parts: **Do** (the action), **Check** (how the human verifies it), and **Why** (the principle). The shader's core method is: split the screen into polar slices, run a sine-product fractal pattern inside each slice, colour it with a cosine palette, and animate both with time.

## Source

- Post: "fractal Kaleidoscope using Raylib | C | GLSL" by NazgulResebo, https://www.reddit.com/r/GraphicsProgramming/comments/1y9p20d/fractal_kaleidoscope_using_raylib_c_glsl/ (score 27, 1 comment, AutoModerator rules notice only). Video: https://v.redd.it/zij0u9n4gu4i1. Scout audit 2026-12-01, audit 7.
- AI disclosure, author: "I used AI to understand the fractal then I coded my own version."

## Tools used

Raylib, C, GLSL (`#version 330`). The full shader is stated in the post and reproduced below. No Raylib version, resolution handling, or frame-rate figure is stated.

## The complete shader, as stated

```glsl
#version 330

out vec4 color;
uniform float time;

vec3 palette(float t) {
  vec3 a = vec3(0.5, 0.5, 0.5);
  vec3 b = vec3(0.5, 0.5, 0.5);
  vec3 c = vec3(1, 1, 1);
  vec3 d = vec3(0.0, 0.33, 0.67);

  return a + b*cos( 6.283185*(c*t+d) );
}

void main() {
  float pi = 3.1416;

  vec2 uv = gl_FragCoord.xy / 800;
  uv = uv - 0.5;

  float angle = atan(uv.y, uv.x) * time * 0.3;
  float radius = length(uv);

  float slices = 3;
  float size = pi * 2 / 3;
  float internal_angle = mod(angle, size);
  internal_angle = abs(internal_angle - size /2.0);

  vec2 internal_point= radius *
    vec2(
        cos(internal_angle) * radius,
        sin(internal_angle) * radius
        );

  float pattern =
    sin(internal_point.x * time *10 * 0.5) *
    sin(internal_point.y * time *10 * 0.5);

  vec3 c = palette(pattern + time * 0.5);

  color = vec4(c, 1);
}
```

## Phase 1: Split the screen into slices with polar coordinates

**Do**
1. Compute normalized coordinates: `vec2 uv = gl_FragCoord.xy / 800; uv = uv - 0.5;` [Inference: the 800 divisor is a fixed resolution assumption in the stated code; the author does not discuss other resolutions. Do not change it without testing.]
2. Compute angle and radius: `float angle = atan(uv.y, uv.x) * time * 0.3; float radius = length(uv);`
3. Set 3 slices: `float slices = 3; float size = pi * 2 / 3;` with `pi = 3.1416`.
4. Fold the angle into one slice and mirror it: `float internal_angle = mod(angle, size); internal_angle = abs(internal_angle - size / 2.0);`
5. Build the internal point: `vec2 internal_point = radius * vec2(cos(internal_angle) * radius, sin(internal_angle) * radius);`

**Check**
- The check is visual: 3 mirrored slices, like a pizza, each carrying the same pattern mirrored at the slice boundary. No screenshot measurement is stated.

**Why**
Polar folding turns one pattern into a kaleidoscope: the mirror at each slice boundary is what makes the symmetry, not extra geometry or extra draw calls.

## Phase 2: Run the fractal pattern inside each slice

**Do**
1. Use the well-known fractal-shader pattern the author names: `sin(x) * sin(y)`, inside each slice.
2. In code: `float pattern = sin(internal_point.x * time * 10 * 0.5) * sin(internal_point.y * time * 10 * 0.5);` That is `sin(x * time * 5) * sin(y * time * 5)` in reduced form; the reduced form is arithmetic on the stated code, not a separate value the author states.
3. Animate with time as a parameter in different parts of the shader, per the author's step list: time scales the angle by 0.3, scales the pattern by 5, and shifts the palette (Phase 3).

**Check**
- The pattern must animate and stay inside each slice. The author states the steps; no frame-rate or resolution check is stated.

**Why**
The sine product is the whole pattern: two sines multiplied give the interference-like fractal look without any texture or noise input. Time is the only input that changes.

## Phase 3: Colour with a cosine palette, shifted by time

**Do**
1. Use the palette function stated in the code (see the complete shader above): `a` and `b` are `vec3(0.5, 0.5, 0.5)`, `c` is `vec3(1, 1, 1)`, `d` is `vec3(0.0, 0.33, 0.67)`, returning `a + b * cos(6.283185 * (c * t + d))`.
2. Colour the pixel: `vec3 c = palette(pattern + time * 0.5); color = vec4(c, 1);` with `out vec4 color;` and `uniform float time;`.

**Check**
- The palette must shift as time passes, so the colours animate with the pattern rather than staying fixed to it. No colour-space or output-format check is stated.

**Why**
A cosine palette gives smooth, periodic colour from a single scalar (the pattern value plus time). One function colours the whole screen; no texture lookup is needed.

## Failure modes

- **Fixed 800 divisor at other resolutions.** The stated code divides `gl_FragCoord.xy` by 800. [Inference: at a different resolution the pattern scale changes; the author does not address this.] Fix: test at the target resolution and adjust the divisor deliberately, recording the change.
- **Time as the only input.** If `time` is not updated, nothing animates. Fix: confirm the `time` uniform is driven per frame before debugging the pattern.

## The human method, distilled

1. **Understand first, then code your own version.** The author's AI disclosure is the method: AI to understand the fractal, his own code after.
2. **State the steps before the code.** Slice, pattern, palette, time. The code follows the list, in the same order.
3. **One scalar drives everything.** Pattern value plus time feeds the palette; no extra inputs are needed.

**Depth status:** FULL. The complete shader, the tool stack, the step list, and the AI disclosure are all stated in the post. No transcript is needed: the code is the workflow. The only inference is the fixed-resolution note on the 800 divisor, labeled above. No game-pipeline use is stated, and none is claimed.
