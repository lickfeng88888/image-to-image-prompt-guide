# Product & Interior Editing

Prompt patterns for the scenarios where image-to-image editing earns its keep: staging a product shot, furnishing an empty room, swapping the season or the light, and turning a sketch into a render.

**Try this workflow online:** [Reimorph image-to-image editor](https://reimorph.com/) — upload the reference, paste any prompt from this page, and compare models before generating.

---

## 1. Product staging

You already have the plain catalog photo. One prompt moves the product into a premium set — without redrawing the product.

**Recorded run** (Nano Banana Pro, 1K, 1 reference):

| Reference | Result |
| --- | --- |
| ![Plain perfume bottle](../assets/recorded/home/fashion-product-plain.webp) | ![The same bottle staged on a marble pedestal](../assets/recorded/home/fashion-product-staged.webp) |

```text
Place this perfume bottle on a polished white marble pedestal in a luxury
still-life scene: warm directional light, soft realistic shadows, blurred
background of ivory silk drapery and golden bokeh, high-end advertising
photography. Keep the bottle exactly as shown — same shape, glass color,
cap and proportions. No added text or logos.
```

**Check after generating:** bottle silhouette against the reference, glass color, cap shape, and label text (models love inventing lettering — the "no added text" clause is load-bearing).

## 2. Furnishing an empty room

**Recorded run** — the empty-room reference and the furnished result:

| Reference | Result |
| --- | --- |
| ![Empty living room](../assets/recorded/home/interior-redesign-before.webp) | ![The same room furnished with a rust sofa and walnut table](../assets/recorded/home/room-edit-live-demo.webp) |

```text
Furnish this empty room with a low rust-colored sofa, a sculptural walnut
coffee table, two cream lounge chairs, an indoor olive tree, and one
abstract artwork. Preserve the architecture, window, fireplace, rug,
floor, camera angle, and morning light.
```

**Why it works:** every piece of furniture is named with a material and a color, and the *architecture* list (window, fireplace, camera angle, light) is just as explicit. Interior edits fail when "redecorate" is left to the model's imagination — it will move windows.

## 3. Season and light swaps

Changing the atmosphere while keeping the story:

```text
Transform this lakeside cabin from late summer to a snowy winter evening.
Add fresh snow, a partly frozen lake, blue-hour light, and a warm glow
inside while preserving the cabin, trees, shoreline, and camera angle.
```

```text
Change this cafe scene from sunny late afternoon to blue hour after light
rain. Add warm interior glow and subtle pavement reflections while
preserving the architecture and composition.
```

**Known failure mode:** snow and reflections invite the model to *add* things — extra trees, second light sources, footprints. Check the skyline and the roofline against the reference; fix with a follow-up edit, not a longer prompt.

*(The lakeside pair is staged below to show the intended direction.)*

| Reference | Intended direction |
| --- | --- |
| ![Cabin beside a lake in late summer](../assets/illustrative/seasons/summer-to-winter-before.webp) | ![The same cabin in snow at blue hour](../assets/illustrative/seasons/summer-to-winter-after.webp) |

## 4. Sketch to render

A sketch states a silhouette more precisely than words. A reference-guided render keeps those proportions visible:

| Sketch | Render direction |
| --- | --- |
| ![Line sketch of a desk lamp](../assets/illustrative/concept/sketch-to-render-before.webp) | ![Photorealistic cobalt-blue lamp](../assets/illustrative/concept/sketch-to-render-after.webp) |

```text
Turn this desk lamp sketch into a photorealistic product made from matte
cobalt-blue anodized aluminum with a warm LED ring. Preserve the exact
silhouette, proportions, base, head shape, and viewing angle.
```

**Honest caveat:** a render generated this way is a visual concept, not a manufacturing drawing and not proof the object can be built.

## Quick reference: recoloring and removal

```text
Recolor the ivory headphones to rich cobalt blue. Keep their exact shape,
materials, position, lighting, backdrop, and natural shadow unchanged.
```

```text
Remove the red bicycle and reconstruct the garden naturally. Keep the
bench, plants, path, framing, colors, lighting, and shadows unchanged.
```

Both are single-change prompts on economical models — you do not need a flagship model for either.
