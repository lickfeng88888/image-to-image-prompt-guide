# Colorize & Oil Painting

Two restoration-adjacent jobs that live or die on honest expectations: adding color to a black-and-white photograph, and repainting a photo with visible brushwork.

**Try these online:**
- [Colorize Black and White Photos](https://reimorph.com/colorize-black-and-white-photos) — nine color tones, known-color notes
- [Photo to Oil Painting](https://reimorph.com/photo-to-oil-painting) — ten brushwork techniques

---

## Colorization: the known-colors technique

A black-and-white photograph records **brightness only**. Any color a model adds is a statistically plausible guess. That single fact drives the whole workflow:

1. **You are not recovering history.** The dress was not "found" to be navy — you told the model it was, or the model guessed.
2. **Known colors are the highest-value input.** One sentence of family knowledge beats any amount of "enhance" or "restore".
3. **Present the result as an interpretation.** Print it beside the original; tell people which colors were known.

### The note pattern

```text
[Tone preset: Natural color]
Note: the dress was navy blue, brown eyes, dark auburn hair.
```

Rules for the note:

- Name the **object and its color together** — "the car was red", not just "red".
- Keep it to a sentence or two. Three corrections in one note give the model three competing jobs.
- Facts, not wishes. "The wall was repainted before the photo was taken" is a fact; "make grandma look younger" is not.

### Choosing a tone

Nine tones share one job. The practical defaults:

- **Natural color** — the right start for most family pictures.
- **Warm vintage** — pre-war prints; lifts brick and paint without orange skin.
- **Soft muted** — period clothing that should not look neon.
- **Rich and vivid** — modern B&W shots destined for large prints.
- **Cool tones / Golden hour / Pastel film / Hand-tinted** — situational.
- **Sepia** — the exception: a warm brown *tone*, not full color, for prints that should stay looking old.

### Where colorization fails (check in this order)

1. **Skin** — forehead, cheeks, hands. Orange or gray skin is the most visible failure.
2. **Eyes and hair** — eye color is the most common mismatch *and* the easiest to fix via the note.
3. **Boundaries** — a sleeve picking up the wall color, hair turning green. Bleeding happens where two objects share similar brightness; name the garment and its color, or crop tighter.

*Illustrative pair staged for this guide — what a colorized family group aims at (AI-generated illustration, not a recorded tool output):*

| Black-and-white | Colorized direction |
| --- | --- |
| ![Black-and-white family group photo, AI illustration](../assets/illustrative/colorize/family-before.webp) | ![The same group with added color, AI illustration](../assets/illustrative/colorize/family-natural.webp) |

### What colorization cannot do

It cannot repair torn corners, remove scratches, sharpen a soft face, or upscale a small scan — those are separate jobs. It also does not work on line art or coloring pages: with no photographic shading, there is nothing for color to map onto.

## Oil painting: choose the brushwork, protect the subject

Ten techniques change how the paint behaves. Match them to the subject:

| Subject | Technique | Why |
| --- | --- | --- |
| Portrait | Classic brushwork | Refined strokes keep features readable. |
| Formal portrait | Old master | Glazes and chiaroscuro for depth. |
| Pet | Thick impasto or Smooth blending | Lively fur ridges, or soft edges for long coats. |
| Landscape / garden | Impressionist | Broken color, light. |
| Modern interior | Palette knife | Flat, decisive blades. |
| Dramatic scene | Van Gogh swirls | Every surface flows. |

### The note pattern

```text
[Brushwork: Thick impasto]
Note: keep the dog's collar and white chest; both eyes unchanged.
```

Markings, collars and tags are the whole identity of a pet painting — name them. For people: the smile, the hairline, the glasses.

### How to judge the result

Zoom in. Strokes should **follow forms and change direction with them** — a stroke curving along a cheek, around a fold of fabric. Uniform noise across the whole image is a texture filter, not brushwork. If the result looks plastic, the model smoothed instead of painting: ask for "visible brushstrokes on the face" or switch to a coarser technique.

*Illustrative pair (AI-generated, staged for this guide):*

| Photo | Painting direction |
| --- | --- |
| ![Photo of a woman, AI illustration](../assets/illustrative/oilpainting/portrait-before.webp) | ![The same portrait repainted in oil, AI illustration](../assets/illustrative/oilpainting/portrait-classic.webp) |

## Printing reality check

A 1024-pixel image prints at roughly **6.8 × 6.8 inches at 150 dpi**, 3.4 inches at 300 dpi — photo prints, cards, small frames. A 16×20-inch canvas needs more pixels than these tools produce, and they do not upscale. Order a smaller print or enlarge the file in a dedicated tool first.

And the obvious-but-worth-saying part: these are **digital** images. Nothing is painted by hand, stretched on a bar, or shipped. A hand-painted commission is a different product at a different price — describe yours honestly as a digital AI painting.
