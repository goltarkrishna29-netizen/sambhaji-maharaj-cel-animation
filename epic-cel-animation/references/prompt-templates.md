# Prompt Templates: Epic Cel-Shaded 2.5D Animation

Replace `[BRACKETED]` placeholders with the user's character, wardrobe, and scene details. Always keep the rendering, lighting, and material descriptors intact.

---

## 1. Character Reference Sheet Template

> **Use with `generate_image` (`AspectRatio: "16:9"`).** Pass any user-provided character photo/sketch in `ImagePaths`.

```text
Character design turnaround sheet in a cinematic 2.5D cel-shaded 3D animation style, showing [CHARACTER_DESCRIPTION, e.g., a battle-hardened young commander with short windswept dark hair, a faint cheek scar, wearing a weathered ivory tunic and deep purple cloak clasped with a bronze medallion].
Three views side by side on a neutral warm-gray matte background: front-facing medium portrait, three-quarter full-body pose, and side profile.
Style: stylized 3D character model with crisp 2-tone planar cel-shading, sharp sculpted shadow boundaries on cheekbones, brow, and jaw, and thin clean dark-charcoal ink contour lines. Realistic heroic 8-head proportions, expressive heavy-lidded eyes with tiny catchlights, subtle painterly dirt and fabric grain on matte clothing, burnished metallic specular highlights on clasps and trim. No anime exaggeration, no soft airbrushed 3D gradients, no text labels.
```

---

## 2. Six Signature Shot Archetypes

> **Use with `generate_image` (`AspectRatio: "16:9"`).** Pass the approved Character Reference Sheet(s) in `ImagePaths` for character consistency.

### A. Heroic Low-Angle Shot
```text
Widescreen cinematic animation frame, dramatic low-angle shot looking up at [CHARACTER_AND_ACTION, e.g., the protagonist raising one hand toward the sky, holding a bronze helmet under one arm].
Character rendered in 3D cel-shaded animation style with crisp 2-tone planar shadows, thin dark-charcoal ink outlines, realistic heroic proportions, and subtle weathered texture on matte fabric and metallic armor.
Background: towering, sculptural cumulus clouds parting to reveal bright pale-blue sky, painted with lush oil-and-gouache digital matte-painting brushstrokes, stark contrast between sunlit cream cloud tops and cool slate-gray storm undersides.
Warm directional sunlight rim-lighting the character, subtle dark edge vignette, high-budget historical-epic animation look.
```

### B. Tight Dramatic Close-Up (Somber / Tense)
```text
Widescreen cinematic animation frame, tight medium close-up of [CHARACTER_AND_EXPRESSION, e.g., the protagonist staring forward with a grim, exhausted, heavy-lidded expression].
Stylized 3D cel-shaded character with razor-sharp planar cel shadows across the nose bridge, cheekbones, and jaw, thin clean dark-brown ink contour lines, subtle facial plane lines, and muted desaturated skin tones.
Lighting: low-key, somber overcast ambience with cool slate-gray fill, deep eye-socket shadows, and minimal specular highlights.
Background: softly out-of-focus dark, misty battlefield/interior in muted charcoal and ash tones, subtle dark radial lens vignette.
```

### C. Over-the-Shoulder Commander Shot
```text
Widescreen cinematic animation frame, over-the-shoulder medium shot from behind [HERO_CHARACTER, wearing signature cloak/armor] looking out over a vast, densely packed crowd of [SOLDIERS/FOLLOWERS] stretching toward a distant horizon.
Foreground hero and midground crowd rendered in crisp 3D cel-shaded style with thin dark ink outlines and muted earth-tone, ivory, and oxblood palettes.
Background: distant hazy blue-lavender mountain range and sprawling encampment under a dramatic, painterly overcast sky with billowing sunlit-cream and storm-gray clouds. Atmospheric dust haze, subtle edge vignette.
```

### D. Epic Scale Establishing Shot
```text
Widescreen cinematic animation frame, extreme wide establishing shot of [MASSIVE_SCENE, e.g., thousands of mounted warriors and infantry lined up across a dusty plain before towering mountains].
Tiny foreground/midground figures in 3D cel-shaded style with rhythmic vertical silhouettes of spears and banners, partially veiled in golden-ochre kicked-up dust haze.
Background: vast painterly matte-painted mountain ranges fading into misty lavender-blue atmospheric perspective, dramatic partly-cloudy sky with soft oil-painted cloud volume, subtle dark lens vignette.
```

### E. Monumental Bronze Relief Beat
```text
Widescreen cinematic animation frame, rhythmic row of monumental sculpted bronze and patinated-gold 3D statue figures of [CHARACTERS/WARRIORS] in perspective receding into the distance.
Rich metallic bronze specular highlights, hard amber-gold rim lighting, sculpted cel-like shadow planes.
Background: dramatic golden-hour sunset sky with sweeping teal-slate and warm amber painterly clouds, subtle filmic vignette.
```

### F. Illustrated Campaign Map Beat
```text
Widescreen top-down illustrated historical campaign map on warm aged ochre parchment.
Hand-inked hachured mountain ranges with crisp white snow-capped ridges, pale cerulean seas and winding rivers, clean classic serif uppercase region labels for [REGION_NAMES].
Soft bleeding crimson and royal-violet watercolor washes spreading across [TERRITORY_AREA], subtle paper grain and dark edge vignette.
```

---

## 3. Image-to-Video Motion Prompts (Veo / Kling / Runway)

Pair a generated keyframe with one of these motion cues to preserve the 2.5D cel-shaded look without morphing:

- **2.5D Parallax Push-In (Heroic / Establishing)**:
  `Slow, steady cinematic camera push-in with subtle 2.5D parallax separation between the crisp cel-shaded foreground character and the painterly background clouds. Towering clouds drift slowly; foreground tall grass and dust motes sway gently in the wind. Character holds a grounded, realistic posture with subtle breathing and cloth/cloak flutter. Maintain exact 2D/3D cel-shaded ink lines and planar shadows.`
- **Emotional Micro-Acting (Close-Up)**:
  `Subtle slow camera push-in on the character's face. Realistic, restrained micro-expressions: slow blink, slight furrow of the brow, subtle jaw tension, gentle wind moving strands of hair and cloak edge. Keep cel-shaded shadow boundaries crisp and locked to facial planes; no morphing or soft 3D smoothing.`
- **Army / Scale Pan**:
  `Slow, sweeping horizontal pan across the vast landscape. Midground banners and cloaks ripple in the breeze, kicked-up dust drifts lazily across the plain, distant clouds shift imperceptibly. Maintain crisp ink-lined silhouettes and painterly matte background.`
