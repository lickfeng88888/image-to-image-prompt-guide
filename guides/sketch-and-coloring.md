# Sketch & Coloring Pages

Turning photos into hand-drawn media — graphite, charcoal, ink — and into printable line art for coloring. These two jobs look similar and are in fact opposites: a sketch keeps tone and texture, a coloring page deliberately removes them.

**Try these online:**
- [Turn Image into Sketch](https://reimorph.com/turn-image-into-sketch) — 12 drawing media
- [Image to Coloring Page](https://reimorph.com/image-to-coloring-page) — 10 line-art templates, A4/Letter PDF export

---

## Sketching: match the medium to the subject

Twelve drawing media are available, including graphite pencil, soft pencil, charcoal, pen & ink, stipple ink, vintage etching, blue ballpoint, red chalk and pastel. The medium matters more than the prompt wording:

| Subject | Media that work | Why |
| --- | --- | --- |
| Portrait | Graphite, soft pencil, red chalk | Smooth gradients for skin; chalk adds warmth. |
| Pet / animal | Charcoal, soft pencil | Fur reads better with soft, smudgeable tone. |
| Architecture | Pen & ink, vintage etching | Hard edges and hatching suit straight lines. |
| Product / still life | Graphite, blue ballpoint | Clean, technical feel. |

**Prompt pattern:** the preset carries the technique; your note handles one specific concern:

```text
[Medium preset selected]
Note: keep the glasses and the collar visible; darker shadows under the jaw.
```

**Recorded example** (actual model output):

| Photo | Graphite result |
| --- | --- |
| ![Portrait photo of a person with glasses](../assets/recorded/sketch/portrait-before.webp) | ![The same portrait as a graphite pencil drawing](../assets/recorded/sketch/graphite.webp) |

**Check after generating:** proportions survive the conversion (compare head width to shoulder width), facial landmarks stay put, and stray hatching does not colonize flat areas like the background.

## Coloring pages: the art is removal

A usable coloring sheet is *not* a black-and-white filter. Dark photographic shadows and hundreds of texture marks leave nowhere to color. A good result has:

- **Closed outlines** — regions a crayon can fill without leaking.
- **White background** and unfilled regions, asked for explicitly.
- **Line weight variety** — heavier outlines around the subject, lighter interior detail.
- **Detail matched to the colorist** — broad regions for young kids, denser line work for adults.

Template families to choose from, in increasing detail: simple outline → detailed outline → comic line art → storybook outlines. Caricature variants exaggerate features on purpose — great for gag gifts, wrong for a keepsake.

**Prompt pattern:**

```text
[Line-art template selected]
Note: keep the braid and the straps readable; remove the background clutter.
```

**Recorded example** (actual model output of the line-art conversion):

| Photo | Line art result |
| --- | --- |
| ![Portrait photo](../assets/recorded/coloring/portrait-before.webp) | ![The same portrait as a simple line drawing](../assets/recorded/coloring/simple.webp) |

## Printing checklist

- Prefer PDF export (A4 or US Letter) over screenshotting a PNG — it carries margins and avoids printer scaling surprises.
- Print one sheet and inspect it *on paper* before running a batch; screen contrast lies.
- For children, choose the simplest template that still looks like the person — "recognizable" beats "detailed" every time.
- No template guarantees suitability for a particular child; you are the safety standard here.

## What these tools don't do

- A sketch tool does not produce vector line art (no SVG export of editable paths).
- A coloring page is for hand coloring; a digital fill bucket will fight the anti-aliased edges.
- Neither repairs a blurry source. Garbage in, scribbles out.
