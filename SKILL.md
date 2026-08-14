---
name: epic-hype-premium-director
description: Plans and authors high-end, variable-length (up to 30 mins) non-static, continuously motion-filled explainer videos. Fuses HyperFrames broadcast-grade logic (restraint, editorial pacing) with Remotion template micro-animations.
---

# Epic-Hype Premium Director

This skill guides the creation of high-end, long-form explainer videos (2, 5, 10, or 30+ minutes). It merges the strict, editorial design principles of **HyperFrames** with the dynamic micro-animations of **epic-remotion-templates**, resulting in broadcast-grade, continuously motion-filled videos perfectly synced to a script.

---

## Phase 1: Pre-Flight & Style Selection

Before touching any code or storyboards, you must prompt the user to select a **Design Style** for the video. Ask them to confirm their preference from the following simplified, descriptive options (or suggest their own):

1. **Warm Editorial (The Claude Paper standard):** Cream backgrounds, warm charcoal ink, and a single restricted accent color (like clay). Best for calm, premium product explainers.
2. **Dark Tech / Cyberpunk:** Deep black/charcoal backgrounds, neon cyan or mint highlights, glitch text effects, and terminal-style aesthetics. Best for developer tools and CLI launches.
3. **Corporate Clean:** Pure white/light grey backgrounds, high-contrast bold typography (black/blue), and smooth, bouncy spring animations. Best for SaaS and B2B marketing.
4. **Custom:** Ask the user if they have a specific brand palette (hex codes and fonts) they want to strictly enforce.

**DO NOT proceed to Phase 2 until the user confirms the style.**

---

## Phase 2: Variable Long-Form Chunking & Storyboarding

Long-form videos (e.g., 30 minutes) cannot be rendered in a single Remotion composition due to memory limits and DX constraints. You must structure the project into **Chunks**.

1. **Script Breakdown**: Read the provided script and divide it into logical **Acts** or **Chapters** (typically 2 to 5 minutes per chunk).
2. **Storyboard Creation**: Create a `STORYBOARD.md` that maps out the chapters.
   - For each chapter, define the **Camera Currents** (e.g., moving leftward continuously, or Z-axis zooming forward).
   - Ensure **State Persistence**: If a UI window or environment appears in Chapter 1, it must seamlessly carry over to Chapter 2 to maintain the illusion of a single continuous world.
3. **Audio Sync**: Each chapter gets its own audio block. Use `ffmpeg` to trim the master audio into chapter-specific MP4/MP3 files. Use `afade` on the edges of audio cuts to prevent popping.

---

## Phase 3: The HyperFrames Design Logic (The "Atoms")

When building the components for the video, strictly adhere to the HyperFrames design philosophy:

- **The Squint Test:** One element must dominate the frame at 3–6× the size of the next element (e.g., a massive stat numeral, or a giant floating claim).
- **The Silence Test:** The screen must feel 55–75% empty. Do not fill negative space just because it is there. Silence is premium.
- **Accent Restraint:** Whatever the chosen accent color is (from Phase 1), it fires **once per frame** at full strength. If a button is the accent color, the text next to it cannot be. 
- **Motion Grammar:** Entrances must "settle". Use `cubic-bezier(.16, 1, .3, 1)` (ease-out). No overshooting or screen-shaking unless specifically executing a cinematic impact moment.

---

## Phase 4: Integrating Remotion Templates

You will use templates from the `epic-remotion-templates` repository to add continuous motion to the scenes. 

**CRITICAL RULE:** Do not use templates "out of the box". You must sanitize them.
- Strip out their default, chaotic colors and hardcode them to the exact **Design Style** chosen in Phase 1.
- E.g., if using `bubble-pop-text.tsx` in a "Warm Editorial" style, remove the blue gradient and replace it with `{colors.ink}` on a `{colors.paper}` background.
- Sync the template's internal timings (e.g., `useCurrentFrame`) strictly to the pacing of the voiceover/script.
- If a scene feels static, use a background template (like `gradient-shift` or `noise-grain`) to keep the frame continuously alive.

---

## Phase 5: Assembly and Rendering

1. **Build the Chunks**: Render each chapter as a standalone high-quality MP4 using the HyperFrames CLI or Remotion CLI.
2. **Hard Cuts on Continuous Loops**: To hide the seams between chapters, ensure the outgoing frame of Chapter 1 perfectly matches the incoming frame of Chapter 2. Avoid crossfade-dips, which muddy the colors.
3. **Final Stitch**: Use `ffmpeg` to concatenate the rendered chunks into the final, elongated master video. 
   ```bash
   # Example concatenation
   ffmpeg -f concat -safe 0 -i chunks.txt -c copy master_final.mp4
   ```

---
> *Remember: Atoms are sacred. Composition is free. The frame is the unit.*
