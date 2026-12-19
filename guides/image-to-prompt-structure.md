# Reverse-Engineering Prompts: The 7-Section Structure

You have a picture whose look you want to reuse. Instead of guessing at a prompt, describe the picture in **seven labeled sections** — then edit each section until it says what you actually want. This is the structure used by [Image to Prompt AI](https://reimorph.com/image-to-prompt-ai); it works just as well done by hand.

---

## The seven sections

Each section answers one question about the image. Read in order, they are also a checklist of what image models pay attention to:

| # | Section | Answers | Watch out for |
| --- | --- | --- | --- |
| 1 | **Subject** | Who or what is shown: pose, expression, clothing, notable objects | Claims that aren't visible in the image. |
| 2 | **Setting** | Place, time of day, weather, background | Invented locations ("Paris" for a generic street). |
| 3 | **Composition** | Shot type, camera angle, framing, subject placement | Vague framing words without the angle. |
| 4 | **Lighting** | Light source, direction, softness, shadows | The single highest-impact section — and the most often skipped. |
| 5 | **Color** | Dominant colors, palette, overall tone | Palette drift between sections. |
| 6 | **Style & medium** | Photograph, painting, 3D render, illustration — and its texture | Style words that contradict the medium. |
| 7 | **Camera & detail** | Lens feel, depth of field, focus, level of detail | An inference from the look — never a claim about actual camera hardware. |

## How to use the structure

**Reading a reference (analysis).** Fill the seven sections while looking at the picture. Delete anything that is not actually there; correct colors you know are off. The finished card *is* the prompt — assemble the sections in order and you have a text-to-image prompt that reproduces the look.

**Writing a prompt (synthesis).** Invert the process: decide each section deliberately, then write one line per section. Separating them stops the classic mistake of writing three lines of subject and nothing about light.

### Worked example

A reference photo and its section card:

![Sample reference: a woman in a yellow raincoat holding a clear umbrella](../assets/illustrative/prompt/sample-portrait.webp)

```text
Subject:        Woman in a yellow raincoat holding a clear umbrella
Setting:        Rainy evening street, storefronts behind her
Composition:    Upper-body portrait, subject slightly off-center
Lighting:       Overcast twilight, warm storefront glow from the side
Color:          Yellow raincoat against desaturated blue-grey street
Style & medium: 35mm cinematic street photograph
Camera & detail: Shallow depth of field, rain bokeh, natural grain
```

*The reference is an AI-generated illustration and the card was hand-written for this guide to demonstrate the format — not a recorded analysis output.*

## Why sections beat one-liners

- **Non-experts can say "I like this photo" but not why.** Filling a Composition and Lighting section for a picture you admire teaches the reusable vocabulary — backlit, eye level, shallow focus.
- **Style transfer without copy-paste.** Because subject and style live in different sections, you can keep the style, color and lighting of a reference and swap in your own subject. That is how illustrators and sellers build a consistent image set.
- **Hallucinations are checkable.** A model-written description that invents a detail is caught one section at a time, instead of hiding inside a paragraph.

## Honest limits

- An image file does not store the prompt, seed or settings that made it. Every reverse-engineered prompt is a *new* description of what is visible — a close starting point, not the original text.
- Descriptions cover **appearance only**: no real-person identification, and text inside images is not read reliably.
- Camera & detail is an inference from how the picture looks, never a factual claim about the lens that took it.
