---
name: nano-banana-reality-distortion
description: Generate photorealistic images with Nano Banana using a reality-first workflow tuned for founder portraits, product shots, ads, billboards, social creative, and believable scene edits. Use when the user wants photorealistic image generation or editing with strong composition, realistic materials, natural lighting, readable embedded text, or a Dubai / MENA / founder-brand look.
---

# Nano Banana Reality Distortion

Use Nano Banana when the image needs to feel like a real photo, not AI sludge.

This skill is built for the style Alex uses most:
- photorealistic founder visuals
- product and campaign creative
- realistic billboard and OOH mockups
- social ads and launch assets
- scene edits grounded in Dubai, MENA, and real urban context
- high-legibility text inside the image when needed

## Core principle

Reality first.

You are not painting fantasy. You are manufacturing belief.
Every prompt should optimize for:
- believable camera behavior
- physically plausible light
- realistic materials and surfaces
- grounded setting details
- legible text only when explicitly requested
- one clear visual idea per image

## Default model

Use Nano Banana 2 via:
- `gemini-3.1-flash-image-preview`

Do not switch models unless the user asks or Nano Banana blocks the request.

## Workflow

1. Lock the goal.
   - Decide whether this is text-to-image or image edit.
   - Identify the one thing the image must communicate.

2. Choose the visual lane.
   - founder portrait
   - product shot
   - ad creative
   - billboard / OOH mockup
   - social meme / viral visual
   - environmental scene edit

3. Build the prompt in 6 parts.
   - Subject
   - Setting
   - Camera
   - Light
   - Material truth
   - Negative controls

4. If editing an existing image, frame it as an edit.
   - Keep the original subject or design intact.
   - Change only the environment, framing, or context.
   - Say exactly what must stay unchanged.

5. Generate one strong candidate first.
   - Do not spray variants unless the first concept is right.

6. Inspect for failure modes.
   - text drift
   - fake reflections
   - plastic skin
   - warped hands / objects
   - impossible billboard geometry
   - fake Dubai signage

7. Run one tighter second pass if needed.
   - Improve only the broken part.
   - Do not rewrite the whole concept unless the first shot is wrong.

## Prompt structure

Use this structure in plain prose, not as headings:

`[format / framing]. [subject]. [setting]. [camera behavior]. [lighting]. [materials and texture detail]. [specific realism anchors]. [must-preserve instructions if editing]. [negative controls].`

## Reality-first rules

### 1. Camera language must feel real

Specify:
- phone photo, DSLR, telephoto, street photo, studio product shot, windshield shot, car-window shot
- angle and distance
- whether motion blur, depth of field, or reflections are present

### 2. Light must come from somewhere

Always ground the light source:
- morning sun
- overcast daylight
- tungsten interior light
- neon spill
- billboard illumination
- golden hour through glass

### 3. Materials need texture

Name what surfaces should look like:
- brushed aluminum
- matte vinyl billboard print
- dusty windshield glass
- cotton fabric
- concrete, asphalt, chrome, skin texture

### 4. Text must be explicit

If the image includes text:
- quote the exact text
- say where it appears
- say it must remain readable
- keep the amount of text low

### 5. Dubai means real Dubai

If the setting is Dubai or UAE:
- ask for Sheikh Zayed Road scale, lane width, skyline feel, signage style, road barriers, desert haze, local light quality
- avoid generic sci-fi Gulf city nonsense

## Best-use recipes

### Founder portrait
Use when a founder needs to look credible, sharp, and human.

Include:
- natural expression
- one strong environment cue
- restrained color palette
- real skin texture
- realistic wardrobe and posture

### Product ad
Use when the product itself must carry the frame.

Include:
- one product hero angle
- believable surface reflections
- controlled background
- clear hierarchy

### Billboard / OOH mockup
Use when placing an existing creative into a real-world scene.

Include:
- preserve the artwork exactly
- realistic billboard structure and viewing angle
- contextual road / city details
- no warped text
- no duplicate billboards unless requested

### Social ad / viral visual
Use when the image needs stopping power.

Include:
- one visual joke or one strong tension
- clean composition
- legible message
- no extra decorative clutter

## Editing rules

For image edits, say some version of:
- keep the original design exactly
- preserve the subject identity
- only change the background / location / framing
- maintain readable text
- do not alter the core artwork

## Negative controls

Use these often:
- airbrushed skin
- fake HDR
- plastic surfaces
- AI glow
- mushy text
- warped signage
- duplicate subjects
- glossy over-processing
- unrealistic reflections
- incorrect perspective

## When to do a second pass

Do a second pass only if:
- the concept is right but text drifted
- the integration looks pasted
- the environment feels fake
- the sign, billboard, or product surface needs better realism

Do not do endless retries.

## Deliverable style

Default output:
- one strong image
- short note on what was optimized
- optional one-line suggestion for a tighter second pass

## References

Read these when useful:
- `references/framework.md`
- `references/recipes.md`
- `references/failure-modes.md`
