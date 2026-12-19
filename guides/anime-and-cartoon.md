# Anime & Cartoon Conversion

Turning a photo into a drawn style is the most popular image-to-image job — and the one where expectations drift the most. This guide covers style selection, identity protection, and group photos.

**Try these conversions online:**
- [Image to Anime](https://reimorph.com/image-to-anime) — 16 anime presets with a live comparison slider
- [Image to Cartoon AI](https://reimorph.com/image-to-cartoon-ai) — 24 cartoon treatments previewed on the same reference

---

## What a conversion actually does

The model **redraws photographic features as drawn shapes**. It does not "filter" the photo. That distinction sets expectations for everything below:

- Eyes, skin tone, age and accessories can shift even when the prompt asks them to stay.
- Likeness in a drawn style means *recognizable as the same character*, not pixel-identical.
- The more stylized the preset (chibi), the more proportions change — by design.

## Choosing a style

**Anime presets** (16 total) and what they are good for:

| Preset | Use when |
| --- | --- |
| Cel anime | The classic look — clean outlines, flat shadows. Default choice. |
| Soft shojo | Delicate lines, luminous eyes; portraits of kids and couples. |
| Manga ink | Monochrome, printed-page feel. |
| Chibi | Big-headed, compact characters; intentional proportion change. |
| Retro | Vintage cel finish, slightly faded palette. |
| Cyberpunk | Neon color, night-city mood. |
| Watercolor | Soft washes, paper texture. |
| Pixel anime / pencil sketch | Neighboring aesthetics — if *those* are what you actually want, a dedicated pixel or sketch tool will do them better than an anime preset. |

The remaining presets (fantasy, shonen, ink, mecha, gothic, cozy film, webtoon) follow the same logic: pick by **where the picture will live**, not by which thumbnail looks prettiest.

**Cartoon treatments** (24 total) span classic 2D, comic ink, 3D render, clay, paper cutout, pop art, watercolor and plush. The same rule applies: clay and plush exaggerate volume; comic ink hardens edges; 2D classic preserves the most facial detail.

## Identity protection: the prompt side

A conversion prompt should name the identifying cues and hand everything else to the preset:

```text
Convert this photo to cel anime. Keep her shoulder-length auburn hair,
round glasses, and the green scarf exactly as they are. Retain everyone
in the group and each person's age.
```

What earns its place in the preserve-list, in order of how often it drifts:

1. **Hair** — color and length are the first things to change.
2. **Eyes** — color, glasses shape.
3. **Age** — models age children up; say "keep the child's age".
4. **Accessory anchors** — a scarf, a cap, a pendant. Small, checkable, identity-carrying.
5. **People count** — in groups, "retain everyone" is not optional.

## Recorded example

| Photo reference | Cel anime result |
| --- | --- |
| ![Street portrait photo](../assets/recorded/anime/male-before.webp) | ![The same portrait redrawn in cel anime style](../assets/recorded/anime/demo-cel.webp) |

*Actual model output (synthetic reference photo — the face belongs to no one).*

## Group photos: the checklist

Groups are where conversions lose trust. After generating:

- Count the people first — models merge or omit when faces overlap.
- Check each face individually, not the overall impression.
- Use a photo with visible faces and space between people; crop tight crops even tighter.
- For babies and children, compare age, hands and expression specifically.

## The reverse direction

If you have a *drawing* and want a photographic version of the character, that is a different job with different failure modes (render-plastic skin, hair that reads as a wig). The [Anime to Realistic AI](https://reimorph.com/anime-to-realistic-ai) tool page documents that workflow, including what a render-like failure looks like and how to prompt away from it.

## What conversions cannot do

- Recover text and dense textures — tiny lettering almost always changes.
- Guarantee a specific artist's style; presets describe look families, not artists.
- Keep a perfect likeness at chibi-level stylization. Pick classic cel for likeness, chibi for cuteness.
