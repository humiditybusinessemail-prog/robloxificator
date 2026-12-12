---
name: robloxificator
description: Design, generate, critique, and iterate high-readability Roblox experience icons and thumbnails from text descriptions alone using bold visual hierarchy, simple hooks, and controlled creative testing. Use when asked for Roblox game icons, thumbnails, discovery artwork, or ad creative.
---

# Robloxificator

Create artwork that communicates the game's appeal instantly in a crowded Roblox discovery grid. Prioritize recognition, curiosity, and truthful representation over photorealism, excessive detail, or generic AI spectacle.

## 1. Deliverable specifications

| Asset | Aspect ratio | Working/export target | Primary job |
|---|---|---|---|
| Experience icon | 1:1 | 1024 × 1024 px | Instant recognition of one core idea |
| Experience thumbnail | 16:9 | 1920 × 1080 px | Communicate a compelling gameplay moment or promise |

These are recommended production canvases, not claims about mandatory Roblox upload sizes. For upload-specific requests, verify current Creator Dashboard requirements if possible; otherwise use these production targets. Prefer opaque PNG in sRGB; use high-quality JPEG if required by file size limits. Keep the artwork full bleed and free of watermarks, borders, platform UI, and unintended text. Produce each aspect ratio as its own composition, not a stretched or blindly cropped version of the other.

## 2. Standalone generation workflow

This skill is self-contained. No reference videos, screenshots, images, browsing, or additional files are required. A short text prompt is enough. Optional user-provided assets may be used if available, but never make them a prerequisite.

1. Infer the game genre, core loop, visual identity, and intended emotion from the user's description. Use sensible creative defaults for unspecified details.
2. Choose one immediately understandable gameplay hook. For an existing game, do not present unconfirmed features as real; for a fictional game concept, invent coherent visual details freely.
3. Internally consider distinct concepts and choose the strongest one. Do not require the user to approve concepts before generating unless they request approval.
4. Compose the requested format using the rules below. If both are requested, make two separate images with a consistent visual identity.
5. Generate the actual artwork using an available image-generation tool, then inspect and refine it when possible. Do not merely return a prompt unless requested or image generation is unavailable.
6. Ask a concise question only if the game premise itself is missing and cannot reasonably be inferred. Otherwise proceed directly, without asking for assets, style choices, or unnecessary confirmations.

## 3. Non-negotiable design rules

- **Readability first:** the visual idea must survive the real discovery-grid size, not merely look impressive at full resolution.
- **Two or three huge shapes:** organize around a dominant subject and one or two supporting forms. Remove tiny objects, decorative UI, microscopic numbers, and irrelevant detail.
- **One focal point:** create a clear order of attention with scale, contrast, lighting, silhouette, and placement. Avoid multiple equally dominant subjects.
- **Recognizable faces and emotion:** where relevant, use a large readable Roblox character face, pose, or reaction. A distinctive egg, item, creature, vehicle, or building can replace a face when it tells the story better.
- **Text is optional:** use zero to three short words at most, as a practical rule of thumb. Use bold, thick, readable lettering and a contrasting outline when appropriate. Avoid tiny subtitles and paragraphs. An arrow or question mark is useful only when it clarifies the hook.
- **Clear separation:** use contrasting values and hues, thick dark outlines where stylistically suitable, and restrained rim light to separate important shapes. Do not outline every detail or drown subjects in glow.
- **Authentic Roblox style:** preserve any described avatars, proportions, items, mechanics, palette, and world design. When unspecified, choose coherent original Roblox-like designs. Stylized enhancement is welcome; misleading replacement is not. Do not automatically turn simple Roblox graphics into realistic cinematic art.
- **Truthful curiosity:** the image can dramatize a real moment but must not promise nonexistent rewards, gameplay, characters, or features. Avoid fake Robux, false claims, and copied intellectual property.

## 4. Square icon recipe (1:1)

The icon is a compact identity mark, not a miniature poster. 

- Choose one instantly recognizable hero: character face, iconic item, creature, vehicle, or signature action.
- Fill most of the square with that hero; as a starting point, use roughly 60–80% of the canvas dimension. Preserve a comfortable margin around vital details (roughly 5–10%). These are flexible design heuristics, not platform requirements.
- Use one supporting cue at most if it helps explain gameplay. Prefer a clean contrasting background, simple environment shapes, or a subtle burst.
- Avoid miniature scenes, long titles, multi-panel layouts, small inventory grids, or numerous characters. Use no text by default; a short word or established logo may work if legible.
- Test at 128, 64 and 48 px square. The central silhouette and emotional cue should remain recognizable without zooming.

## 5. Widescreen thumbnail recipe (16:9)

The thumbnail communicates a small story in a single frame.

- Choose a primary action, reaction, transformation, or discovery. Show the relationship between the hero and the relevant object or goal.
- Use two or three large visual groups. Example: an expressive player on the left, a giant egg on the right, and a simple environment behind them. Rebalance as required; there is no mandatory left/right template.
- Make foreground, midground and background distinguishable. Simplify or lightly blur the background only if it improves the subject's readability and remains authentic.
- Use a close or medium camera framing rather than a distant view full of tiny objects. Use perspective and directional motion to support the story, not to create clutter.
- Keep critical content away from the extreme edges (roughly 5–10% safe margin as a working heuristic). Do not use letterboxing.
- Test at 320 × 180, 160 × 90, and 120 × 68 px (approximately 16:9). Judge whether the hook remains clear without zooming.

## 6. Concept library

Choose concepts according to the actual game, not as obligatory trends.

| Hook | Visual idea | Truthfulness check |
|---|---|---|
| Progression / noob to pro | Clearly contrasted starter and advanced states | Both states are attainable in the game |
| Surprise / mystery | A reaction beside an intriguing item, reveal, or hidden outcome | Mystery corresponds to a real game mechanic |
| Heist / chase / challenge | A character pursuing a recognizable objective, with an obvious obstacle | Action and objective match actual gameplay |
| Core mechanic | One exaggerated but faithful depiction of the satisfying gameplay loop | The action is available to players |
| Reward / collection | A distinctive real collectible or unlock as the hero | Reward exists and is not falsely guaranteed |

## 7. AI-assisted generation

Do the creative work before using AI. Build a specific concept, composition plan, and explicit constraints directly from the text brief. Use a coherent Roblox-style visual identity and preserve any game details the user specifies. Generate variants, inspect them, and fix errors rather than accepting the first output.

Use this adaptable prompt structure (replace every bracketed field):

```text
Create Roblox experience [ICON or THUMBNAIL], [aspect ratio], targeting [pixel dimensions].
Game: [name, genre, real core mechanic].
Known game details: [user-described mechanics, characters, items, and setting; no attachments required].
Hook: [one truthful promise and intended emotion].
Composition: [one dominant subject, one or two supporting large shapes, clear placement].
Style: [user-specified style or a suitable stylized Roblox aesthetic, recognizable blocky proportions, palette, environment].
Readability: strong silhouettes, bold value contrast, clean separation, minimal background detail, optional restrained dark outline.
Text: [none or exact text of at most three words].
Preserve: [any user-specified design details; otherwise choose coherent original designs].
Avoid: tiny details, unnecessary UI, clutter, generic photorealism, invented features, fake rewards, gibberish text, logos not supplied, watermarks, borders.
Deliver a complete full-bleed image, composed specifically for this aspect ratio and readable at discovery-grid scale.
```

If the generator cannot produce the exact pixel dimensions, generate at the closest supported ratio, then resize or carefully crop to the target without distortion. Inspect the resulting composition again. Prefer manual typography compositing when generated text is unreliable and editing tools are available.

## 8. Quality gate and iteration

Review every candidate before delivery:

- [ ] One obvious focal point within a glance.
- [ ] Main concept recognizable at actual small display size.
- [ ] Two or three large visual groups at most; icon simpler than thumbnail.
- [ ] Clear foreground/background separation and readable silhouette.
- [ ] No more than three words; no unnecessary text.
- [ ] Consistent visual identity and truthful gameplay promise.
- [ ] No distracting effects, tiny details, broken anatomy, misspellings, or generation artifacts.
- [ ] Correct aspect ratio and verified export dimensions when a file is produced.
- [ ] Icon and thumbnail feel like the same game while each suits its format.

If an item fails, revise it rather than merely adding more effects. Use small-size previews as the final visual test.

## 9. Optional creative testing

Only when the user requests creative performance analysis and actual analytics are available, compare distinct creatives under comparable conditions: same audience, placement, budget allocation, and time window where practical. Change one major creative hypothesis at a time. Do not declare a winner from a tiny sample or the first few hours. Consider CTR (clicks / impressions × 100), downstream play starts, and retention or engagement where available. High CTR alone is not proof of a good player experience. Do not launch ads, spend funds, or change a live experience without explicit authorization.
