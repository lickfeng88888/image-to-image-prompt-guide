# Image-to-Image AI Prompt Guide

Practical prompt patterns, before/after examples, and an 8-model comparison for **image-to-image AI editing** — editing a photo you already have with an instruction, instead of generating from a blank canvas.

This guide is maintained by the team behind [Reimorph](https://reimorph.com), a reference-driven image-to-image editor. Everything here is written to be useful on its own: the prompt formula, the model trade-offs, and the failure modes apply no matter which tool or API you use. The editor is simply the fastest way to try each workflow in a browser.

---

## The core formula: Change & Preserve

An image-to-image prompt has two jobs, and mixing them up is the #1 cause of bad results:

```text
[ THE CHANGE ] — one focused edit, named explicitly
[ THE PRESERVE ] — the details that must stay exactly as they are
```

**Rules that hold across every model we tested:**

1. **One edit per prompt.** "Make it winter AND remove the bicycle AND restyle her coat" gives the model three competing jobs. Chain the edits instead — each run keeps the previous result as its reference.
2. **Name what must not change.** Faces, pose, framing, logos, camera angle, lighting direction. Models drift toward what you describe; silence is interpreted as "decide for me".
3. **Facts, not wishes.** "The dress was navy blue" beats "make the dress prettier". Known colors, materials, and counts are instructions; adjectives are vibes.
4. **Compare before you trust.** Open the result beside the reference and check the protected details first — identity, markings, edges — then the requested change.

### Worked example (recorded run)

Reference in, edited result out — same perfume bottle, staged scene:

| Reference | Result |
| --- | --- |
| ![Plain perfume bottle on a white surface](assets/recorded/home/fashion-product-plain.webp) | ![The same perfume bottle on a marble pedestal with warm directional light](assets/recorded/home/fashion-product-staged.webp) |

> *Recorded Nano Banana Pro run (1K, 1 reference).*

**The prompt:**

```text
Place this perfume bottle on a polished white marble pedestal in a luxury
still-life scene: warm directional light, soft realistic shadows, blurred
background of ivory silk drapery and golden bokeh, high-end advertising
photography. Keep the bottle exactly as shown — same shape, glass color,
cap and proportions. No added text or logos.
```

Notice the shape: one sentence of change, one sentence of preservation, one sentence of exclusions. That structure repeats through every example in this guide.

---

## Model comparison (8 editing models)

Credit values are [Reimorph](https://reimorph.com)'s billing units for a **1K, single-reference, single-output** edit; other tools will price the same endpoints differently, but the *relative* costs and strengths hold.

| Model | Provider | 1K base | Max refs | Best at |
| --- | --- | :---: | :---: | --- |
| Grok Imagine Image | xAI | 2 | 3 | Economical everyday edits; can apply a lighter style |
| FLUX Kontext Pro | Black Forest Labs | 3 | 1 | Focused object and scene edits |
| FLUX.2 Edit | Black Forest Labs | 3 | 3 | Multi-reference composition |
| Qwen Image Edit 2511 | Alibaba | 3 | 3 | Image composition and visual edits |
| GPT Image 2 | OpenAI | 4 | 3 | Size-aware edits, medium quality tier |
| Nano Banana 2 | Google | 5 | 3 | Everyday transformations |
| FLUX Kontext Max | Black Forest Labs | 5 | 1 | Higher-fidelity Kontext variant |
| Nano Banana Pro | Google | 8 | 3 | Detailed reference edits; strongest identity preservation in our tests |

**How to read this table:**

- **Max refs** = how many reference images the endpoint accepts. Multi-garment outfit try-on (a person photo + two garment flat-lays) needs a 3-ref model.
- Cheap ≠ worse for simple jobs. Object removal and recoloring often come out cleaner on the economical models because there is less "creativity" to misapply.
- Reserve the flagship models for the two things they measurably win at: **identity/likeness preservation** in portraits, and **fine texture work** (fabric weave, glass, brushwork).

---

## Guides

Scenario-specific playbooks with real prompts and known failure modes:

| Guide | Covers |
| --- | --- |
| [Product & interior editing](guides/product-and-interior.md) | Product staging, room furnishing, season/light swaps, sketch-to-render |
| [Anime & cartoon conversion](guides/anime-and-cartoon.md) | Choosing a drawn style, protecting identity, group photos |
| [Sketch & coloring pages](guides/sketch-and-coloring.md) | 12 drawing media, printable line art for kids |
| [Colorize & oil painting](guides/colorize-and-oil-painting.md) | Adding believable color to old photos; brushwork selection |
| [Reverse-engineering prompts](guides/image-to-prompt-structure.md) | The 7-section structure for describing any image as a prompt |

---

## Honesty notes

Every comparison image in this repo is labeled for what it is:

- **`assets/recorded/`** — actual model runs: the reference went into the model, the shown result came out. Source prompts are included verbatim.
- **`assets/illustrative/`** — AI-generated illustration pairs staged to *teach* a concept (e.g. what a colorized family photo should look like). They demonstrate the intended direction, not a recorded output of a specific tool.

No user photos are used. Reference photos are synthetic (AI-generated personas), which is also why faces in them belong to no one.

## License

Text and images in this repository are licensed under [CC-BY-4.0](LICENSE). You may reuse and adapt them with attribution. The Reimorph product itself is not open source — nothing of its code appears here.

## Try the workflows online

Every prompt pattern in this guide can be run as-is in the [Reimorph image-to-image editor](https://reimorph.com) — upload the reference, paste the prompt, compare models and credit costs before generating.
