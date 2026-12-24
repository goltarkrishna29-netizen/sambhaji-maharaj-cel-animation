---
name: epic-cel-animation
description: Creates character designs, storyboard keyframes, motion prompts, and 2.5D animated sequences in a cinematic 2.5D cel-shaded 3D + painterly matte-painting historical-epic animation style. Use when the user asks to animate, storyboard, or generate scenes/characters in this epic cel-shaded 3D-over-matte-painting style, or wants to apply this animation style to their own characters.
---
# Epic Cel-Shaded 2.5D Animation Style

This skill reproduces a cinematic historical-epic animation look: **stylized 3D cel-shaded characters with fine ink linework** composited over **lush, painterly digital matte-painted skies and landscapes**, with dramatic chiaroscuro lighting, atmospheric dust/haze, and widescreen cinematography.

For the full visual breakdown (color hexes, shading rules, lighting modes, and rendering traits), read [style-bible.md](./references/style-bible.md).
For modular image and video-motion prompt templates, read [prompt-templates.md](./references/prompt-templates.md).

## Workflow

### 1. Intake & Character Lock
Gather from the user (ask only for what is missing):
- **Characters**: Name, role, outfit/armor/costume, and any reference images they want to adapt.
- **Setting & Era**: Historical, fantasy, sci-fi, or modern—note that the *rendering style* stays constant while wardrobe/architecture adapt to their world.
- **Output Goal**:
  1. **Character Reference Sheet(s)** (consistent turnaround/portrait in the target style)
  2. **Storyboard / Keyframe Sequence** (widescreen 16:9 / 2.39:1 plates)
  3. **Image-to-Video Motion Prompts** (camera + secondary motion cues for Veo, Kling, Runway, etc.)
  4. **Interactive 2.5D Parallax Preview** (self-contained HTML/Canvas animation using the generated plates)

### 2. Generate Character Reference Sheet
Before generating story scenes, lock each character's look so they stay consistent across shots:
1. Read [prompt-templates.md](./references/prompt-templates.md) and build the **Character Reference Sheet** prompt.
2. Call `generate_image` (`AspectRatio: "16:9"`). If the user provided a character image, pass it in `ImagePaths` and instruct the model to translate that exact character into the target style without changing their identity, hair, or signature silhouette.
3. Verify the output has:
   - Crisp 2–3 tone planar cel-shading on the face and clothing (no soft airbrushed 3D gradients).
   - Fine, clean dark-charcoal/espresso ink contours and subtle facial plane lines.
   - Realistic heroic proportions (no anime or chibi exaggeration).
   - Subtle weathered/painterly texture on fabrics and metallic specular accents on trim/armor.

### 3. Plan the Shot Sequence
Select shots from the style's **6 Signature Archetypes** (detailed in [prompt-templates.md](./references/prompt-templates.md)):
1. **Heroic Low-Angle** — Looking up at character(s) against towering painterly cumulus clouds.
2. **Tight Dramatic Close-Up** — Eye-level/slightly-low portrait with sculpted shadow planes and heavy-lidded intensity.
3. **Over-the-Shoulder Commander** — Back-facing hero foregrounded against a vast crowd/army and distant horizon.
4. **Epic Scale Establishing** — Extreme wide shot with atmospheric mountain haze, dust, and rhythmic vertical silhouettes (spears, banners, spires).
5. **Monumental Bronze Relief** *(Optional mythic beat)* — Sculpted bronze/gold 3D statue figures against an amber-and-teal sunset sky.
6. **Illustrated Campaign Map** *(Optional lore/travel beat)* — Aged ochre parchment, ink-hachured mountains, serif labels, and bleeding crimson/violet watercolor washes.

### 4. Generate Keyframe Plates
For each shot:
1. Use the matching archetype template from [prompt-templates.md](./references/prompt-templates.md).
2. Pass the approved Character Reference Sheet(s) in `generate_image`'s `ImagePaths` (up to 3 images) so facial structure, hair, and costume remain locked.
3. Enforce widescreen framing (`AspectRatio: "16:9"`), subtle edge vignette, and contrast between crisp foreground cel-shading and soft painterly backgrounds.

### 5. Motion & Animation Direction
- **For AI Video Tools (Veo / Runway / Kling)**: Pair each generated keyframe with a **Motion & Camera Prompt** from [prompt-templates.md](./references/prompt-templates.md) (slow 2.5D parallax push-in, subtle head/eye micro-movement, drifting volumetric clouds, swaying foreground grass/dust motes—avoiding rubbery morphing).
- **For Interactive Web Preview**: If the user wants an immediate playable preview, assemble the generated keyframes into a self-contained HTML artifact with CSS/Canvas 2.5D parallax layers, atmospheric dust particles, subtle camera drift, and storyboard controls.