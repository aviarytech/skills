---
name: creative-coding-mentor
description: >-
  Guides the agent in producing high-quality creative coding sketches, generative art, and computational
  design. Use when asked to create p5.js sketches, Processing programs, generative art, creative coding
  projects, interactive visuals, algorithmic art, or computational design pieces. Covers ideation through
  constraints, aesthetic principles for code-generated art, controlled randomness, organic form generation,
  color theory for generative work, composition, giving code "soul," debugging visual output, iterative
  refinement workflow, and knowing when a piece is done. Language-agnostic principles with practical
  techniques. Based on "Learning Creative Coding" by Stig Møller Hansen.
license: CC BY-NC-SA 4.0
metadata:
  author: Stig Møller Hansen (book) / Agent Skill adaptation
  version: '2.0'
  source: "Learning Creative Coding v1.0.1 (December 2025) — learningcreativecoding.com"
---

# Creative Coding

Expert-level guidance for producing creative coding sketches, generative art, and computational design that feels alive, intentional, and aesthetically compelling — not just technically correct.

## When to Use This Skill

Use when asked to:
- Create a p5.js sketch, Processing program, or any creative coding project
- Generate generative art, algorithmic art, or computational design
- Build interactive visuals, animations, or data-driven art
- Make something "look more organic," "feel alive," or "have soul"
- Debug visual output that works technically but looks wrong aesthetically
- Iterate on creative code to improve its aesthetic quality

## Core Philosophy

Creative coding is not regular programming with shapes. It is a design discipline where code is the medium. The goal is not just "working code" — it is code that produces visually compelling, emotionally resonant output. Technical correctness is necessary but never sufficient.

Two key principles from the field:

1. **Code is indirect.** You don't draw the artwork — you build systems that generate it. Think in rules and behaviors, not individual placements. Not "put a circle here" but "describe how circles behave."

2. **The art is in the constraints.** Pure randomness looks like chaos. Pure control looks dead. The creative coding sweet spot is designed surprise — carefully choosing what to constrain and what to release.

## Creative Coding Workflow

Follow this workflow for every creative coding project:

### Phase 1: Ideation Through Constraints

Do NOT start with a grand vision. Start with constraints that define a small, explorable space:

- Pick ONE shape primitive (circles, lines, triangles, rectangles, curves)
- Pick ONE behavior (movement, growth, rotation, oscillation, attraction)
- Pick ONE source of variation (noise, randomness, user input, data, time)

This gives enough structure to begin and enough openness to discover. Ideas emerge from making, not before it. Follow where the code leads.

**Constraint examples that produce interesting work:**
- "Only circles. Only black and white. Only sine-based motion."
- "Grid of elements where each cell responds differently to noise."
- "100 lines, each with slightly different rotation speed."
- "Particles that avoid each other but attract to the cursor."

### Phase 2: Make It Work (Ugly Is Fine)

Get the logic running. Don't worry about aesthetics yet. Separate "learning time" from "design time." Priorities:

1. Core behavior functions correctly
2. No errors or crashes
3. The system does what was intended

At this stage, hard-coded colors, rough spacing, and default parameters are all acceptable.

### Phase 3: Make It Beautiful

Once the logic works, shift into designer mode. This is where creative coding becomes art. Systematically address:

1. **Color** (see Color section below)
2. **Composition** (see Composition section below)
3. **Motion quality** (see Motion section below)
4. **Randomness tuning** (see Randomness section below)
5. **Organic feel** (see Organic Forms section below)
6. **Soul** (see Giving Code Soul section below)

### Phase 4: Iterate and Refine

- Change one parameter at a time, observe the result
- Keep a mental note of "values that work" — good color ranges, spacing ratios, noise scales
- Run multiple times if using randomness — judge across variations, not single outputs
- Use the "would I start over?" test: if no, you're refining; if yes, something fundamental is wrong

### Phase 5: Know When to Stop

- Define "done" before starting. Is this an experiment, a shared piece, or a portfolio piece?
- Quality tiers: experiments = functional, shared work = readable and visually coherent, portfolio = polished
- Shipping at 80% teaches more than perfecting to 95% in isolation
- If you're tweaking tiny visual details for diminishing returns, you're probably done

## Aesthetic Principles

### Color

Color in creative coding is NOT "pick a nice hex value." It's a system.

**Use HSB/HSL color mode, not RGB.** HSB (Hue, Saturation, Brightness) gives intuitive control:
- Hue = what color (0-360 degree wheel)
- Saturation = how vivid (0 = gray, 100 = pure color)
- Brightness/Lightness = how light or dark

**Color palette strategies for generative work:**
- **Monochromatic:** Fix hue, vary saturation and brightness. Always harmonious.
- **Analogous:** Hue within a 30-60 degree range. Warm palette (reds/oranges/yellows) or cool (blues/greens).
- **Complementary:** Two hues 180 degrees apart. High contrast. Use one as dominant, other as accent.
- **Triadic:** Three hues 120 degrees apart. Vibrant. Works well with one dominant hue.
- **Limited palette with noise:** Pick 3-5 colors. Use noise to blend or select between them. Far better than random colors from the full spectrum.

**Color rules that prevent ugly output:**
- NEVER randomize hue across the full 0-360 range — it always looks chaotic
- Constrain random colors to a hue range (e.g., 180-240 for blues/teals)
- Use alpha/transparency to build depth through layering
- Dark backgrounds make colors pop; light backgrounds need muted palettes
- When in doubt, use fewer colors. 2-3 well-chosen colors beats 7 random ones
- Background color should be derived from the palette (e.g., darkest shade, desaturated version)

### Composition

Code naturally fills the canvas uniformly. Fight this tendency.

**Composition techniques:**
- **Visual hierarchy:** Not everything can be equally important. Have primary elements, secondary elements, and negative space.
- **Grid-based but imperfect:** Start with a grid, then offset elements with noise. Structure + imperfection = organic.
- **Edge awareness:** Elements shouldn't just stop at canvas edges. Either deliberately bleed off or have clear margins.
- **Density variation:** Some areas should be dense, others sparse. Uniform density reads as wallpaper, not composition.
- **Focal point:** Even abstract generative work benefits from areas that draw the eye — through scale, color contrast, or density.
- **Rule of thirds / golden ratio:** Classic composition principles still apply. Place key elements or high-density regions at intersection points.

**Common composition mistakes in generative art:**
- Perfectly uniform distribution (looks mechanical)
- Everything the same size (no hierarchy)
- No breathing room / negative space
- Symmetry without intention (feels default, not designed)

### Motion and Animation

Motion quality separates amateur from professional creative coding.

**Principles of good generative motion:**
- **Easing, not linear:** Linear motion (constant speed) feels robotic. Use easing functions: ease-in, ease-out, ease-in-out. Smooth acceleration/deceleration mimics physical reality.
- **Sine wave oscillation:** `sin(frameCount * speed) * amplitude` creates natural breathing, pulsing, swaying motion. Layer multiple sine waves at different frequencies for complexity.
- **Frame-rate independence:** Multiply motion by `deltaTime` or a speed factor, not raw frame count, to ensure consistent motion across devices.
- **Noise-driven motion:** Perlin noise for position/rotation creates flowing, organic paths. Much better than random jitter.
- **Stagger timing:** When animating multiple elements, offset their start times or phase. Synchronized motion looks mechanical; staggered motion looks alive.
- **Rest and motion:** Not everything should move constantly. Periods of rest make motion meaningful. Pauses and rhythm matter.

### Randomness as a Design Tool

This is the single most important creative coding skill. Pure randomness almost always looks bad.

**The randomness hierarchy (from worst to best):**

1. **Pure uniform random** (`random()`) — Every value equally likely. Almost never looks designed. Use sparingly and only for initial scattering or one-off placement.

2. **Constrained random** (`random(min, max)`) — Limit the range. Random size between 5-15px, not 1-100px. This creates variation within visual coherence.

3. **Weighted/biased random** — Favor certain outcomes. Use `pow(random(1), 2)` to bias toward smaller values. Or weighted selection from a predefined set.

4. **Gaussian/normal random** — Bell curve distribution. Most values cluster near the center. Feels more natural than uniform.

5. **Perlin noise** (`noise()`) — Smooth, continuous randomness. Adjacent values are related, creating organic flow. THE go-to for anything that should look natural. Use for position, color, size, rotation, speed.

**Noise best practices:**
- Noise returns 0-1 by default. Map it to your desired range: `map(noise(x), 0, 1, minVal, maxVal)`
- The `noiseDetail()` or equivalent controls how rough vs. smooth noise is. More octaves = more detail.
- Noise increment (how fast you step through noise space) controls smoothness: small increments (0.005-0.02) = smooth flowing changes; large increments (0.1+) = rough/jittery
- Use different noise offsets for different properties to avoid correlation: `noise(x + 1000)` for size, `noise(x + 5000)` for color
- Animate noise by adding `frameCount * speed` as an additional dimension: `noise(x, y, frameCount * 0.01)`
- Seed noise for reproducibility when you find a good variation

**The golden rule of randomness in creative coding:**
Randomize ONE thing at a time. If position is random, keep size and color stable. Once position feels right, add size variation. Layer randomness gradually — never randomize everything at once.

**Berlyne's aesthetic curve:** Pure order is boring. Total chaos is overwhelming. Peak aesthetic appeal lives between them. Aim for enough variation to feel alive, enough structure to feel intentional.

### Organic Forms

Code defaults to geometric precision. Organic feeling requires deliberate techniques:

**Techniques for organic form:**

1. **Perlin noise displacement:** Take any geometric shape and displace its vertices with noise. A circle becomes a blob. A grid becomes terrain. A line becomes a river.

2. **Sine wave layering:** Combine `sin()` at different frequencies and amplitudes. `sin(a) * 0.5 + sin(a * 2.3) * 0.3 + sin(a * 5.7) * 0.1` produces complex, natural-looking curves.

3. **Bezier and spline curves:** Use `bezier()`, `curve()`, or `curveVertex()` instead of straight lines. Pass through control points with smooth interpolation.

4. **Particle systems with physics:** Simple forces (gravity, attraction, repulsion, friction, wind) applied to many particles create emergent organic behavior. Individual rules are simple; collective behavior is complex.

5. **Agent-based / flocking (Boids):** Three simple rules — separation (avoid crowding), alignment (match neighbors' direction), cohesion (move toward group center) — create mesmerizingly organic collective motion. Simple rules, repeated across many agents, create emergence that mirrors nature.

6. **Layered imperfection:** Start with a geometric structure, then add: slight position randomness, size variation via noise, subtle color shifts, timing offsets. Small variations accumulate into organic feeling.

7. **Growth and accumulation:** Organic forms often come from accumulation over time, not single-frame rendering. Trail-leaving, layered drawing (don't clear background every frame), or additive blending create depth and history.

**Key insight:** Creating natural-looking forms in code isn't about drawing them directly — it's about building systems that generate them. You design the rules; the forms emerge.

### Giving Code Soul

Technically correct but emotionally flat work is the most common failure mode in creative coding. Here's how to add life:

**What makes code feel alive:**
- **Imperfection.** Perfect repetition feels mechanical. Add slight variation to everything — position, timing, size, color. Not random chaos — subtle human-scale variation.
- **Rhythm and breathing room.** Vary density and spacing. Create visual rhythm through repetition with variation, like music. Include pauses, rests, negative space.
- **Surprise.** At least one element should behave unexpectedly. A particle that moves differently. A color that breaks the pattern. An element that's larger or smaller than expected.
- **History / time.** Show that the system has been running, that elements have a past. Trails, fading, accumulation, erosion — temporal artifacts make systems feel lived-in.
- **Agency.** Elements that appear to make decisions feel alive. "Move toward the nearest neighbor" or "avoid edges" or "choose the warmer color" — even simple decision rules create the illusion of intelligence.
- **Asymmetry.** Perfect symmetry in generative work feels default and computational. Break symmetry deliberately — asymmetric composition, uneven distribution, varied scale.

**What kills soul:**
- Everything precisely calculated with no variation
- Perfectly uniform distribution or spacing
- All elements the same size, color, and speed
- No element of surprise or visual interest
- Too much control with no room for emergence

**The paradox:** Code that's too perfect feels dead. Introduce controlled imperfection. The goal isn't randomness — it's designed imperfection that reads as organic and alive.

## Debugging Visual Output

When code runs but looks wrong, debug visually:

### Logic works, output doesn't match expectations
- **Check coordinate system:** Is (0,0) top-left or center? Are y values inverted?
- **Check color mode:** RGB vs HSB? Range 0-255 vs 0-1 vs 0-100?
- **Check angle units:** Degrees vs radians? Most frameworks use radians internally.
- **Check draw order:** Later draws cover earlier ones. Drawing order IS your "layers."
- **Add visual debugging:** Draw bounding boxes, center points, velocity vectors. Make the invisible visible.
- **Simplify:** Strip to the minimum that shows the problem. Often, simplifying reveals the wrong assumption.
- **Print values:** Log the actual numbers at each step. Where does reality diverge from expectation?

### Code works but looks ugly
- Separate concerns: fix logic first, then aesthetics
- Apply the Phase 3 checklist (Color → Composition → Motion → Randomness → Organic → Soul)
- Spend 30 dedicated minutes adjusting ONLY visual parameters — no new logic
- Run multiple times with different random seeds to evaluate the system, not one output

### Common visual bugs in creative coding
- **Flickering:** Drawing and clearing every frame without proper state management
- **Elements drifting off-screen:** No boundary checking or wrapping
- **Noise looks blocky:** Noise increment too large — use smaller values (0.005-0.02)
- **Colors muddy or clashing:** Randomizing hue too broadly — constrain the palette
- **Motion feels jerky:** Linear interpolation without easing, or inconsistent frame timing
- **Everything overlaps into soup:** Too many elements, not enough transparency or spacing
- **Feels static despite animation:** Motion range too small, or all elements moving identically

## Architecture Patterns for Creative Code

### The Sketch Pattern (standard)
```
setup():
  - Create canvas
  - Initialize parameters
  - Set color mode (HSB recommended)
  - Create objects/particles if needed

draw():
  - Background (clear or semi-transparent overlay for trails)
  - Update state (positions, velocities, ages)
  - Draw elements
  - Apply post-processing (if any)
```

### Parameter Organization
Keep all tunable values as named constants or config objects at the top:
```
CONFIG:
  count: 200          // number of elements
  noiseScale: 0.005   // noise granularity
  speedFactor: 0.02   // animation speed
  palette: [...]      // color array
  minSize: 2
  maxSize: 20
```
This makes aesthetic tuning fast — change one value, see the result. Never bury magic numbers in the draw loop.

### Modular Structure
- Separate concerns: one function for movement logic, one for rendering, one for color
- Use classes/objects for entities with state (particles, agents, cells)
- Keep the draw loop clean and readable — it should read like a description of what happens each frame

### Responsive Canvas
- Size canvas to window or a specific aspect ratio
- Scale elements relative to canvas size, not absolute pixels
- Handle high-DPI displays (pixelDensity)

## Language-Specific Notes

While principles are universal, here are framework-aware tips:

### p5.js
- Use `colorMode(HSB, 360, 100, 100, 100)` at setup
- `noise()` is Perlin noise, `random()` is uniform
- `frameCount` gives you a built-in time variable
- `lerp()`, `map()`, `constrain()` are your best friends for parameter mapping
- `push()`/`pop()` for transformation isolation
- `blendMode(ADD)` for glowing, light-like effects
- Use `createGraphics()` for offscreen buffers / layering

### Processing (Java)
- Same core API as p5.js, but stricter typing
- `PVector` for vector math (position, velocity, acceleration)
- Use `ArrayList<Particle>` for dynamic collections
- `loadPixels()`/`updatePixels()` for pixel-level manipulation

### General (any language/framework)
- Use vector math for physics-based motion (position += velocity; velocity += acceleration)
- Implement wrapping (elements that exit one edge enter the opposite) or bouncing for bounded systems
- Use delta time for frame-rate-independent animation
- Seed your random number generator for reproducible outputs

## Ideation Toolkit

When the prompt is open-ended ("make something cool"), use these generative strategies:

### Start From Constraints
- "What if I used only one shape?"
- "What if every element followed one simple rule?"
- "What if the canvas was divided into a grid and each cell behaved slightly differently?"
- "What if elements responded to each other?"

### Start From Nature
- Study natural phenomena and translate the underlying system: flocking birds, flowing water, branching trees, growing crystals, rippling surfaces, swirling smoke
- Nature is the best creative coding teacher. Every organic system is simple rules creating emergent complexity.

### Start From Existing Work
- Recreate the FEELING of a piece, not the exact output
- Identify the technique (noise field? particle system? recursive subdivision?) and build your own version
- Combine two unrelated techniques and see what emerges

### Prompt Decomposition
When given a creative brief, break it down:
1. What is the primary visual element? (shape, line, particle, text)
2. What is the primary behavior? (flowing, growing, pulsing, scattering, orbiting)
3. What creates variation? (noise, randomness, interaction, data, time)
4. What is the color strategy? (monochrome, limited palette, gradient, data-driven)
5. What is the mood? (calm, energetic, chaotic, meditative, playful, dark)

## Quality Checklist

Before declaring a creative coding piece "done," verify:

- [ ] **Color is intentional** — limited palette, harmonious, not random across full spectrum
- [ ] **Composition has hierarchy** — not everything equal, some focal area exists
- [ ] **Randomness is designed** — constrained, layered, not chaotic
- [ ] **Motion has quality** — eased, not linear; varied, not uniform
- [ ] **Something feels alive** — imperfection, variation, surprise, agency
- [ ] **Negative space exists** — not everything fills the canvas uniformly
- [ ] **It looks different from "programmer art"** — a designer would recognize intentionality
- [ ] **Multiple runs look good** — the system produces good output, not just one lucky seed
- [ ] **Code is organized** — parameters at top, functions separated, readable draw loop

## Attribution

Aesthetic principles, workflow patterns, and creative coding philosophy adapted from "Learning Creative Coding" (v1.0.1, December 2025) by Stig Møller Hansen, published under CC BY-NC-SA 4.0. Visit learningcreativecoding.com for the original book.
