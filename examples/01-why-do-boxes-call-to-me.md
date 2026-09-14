# Example 1 — "Why do boxes call to me?"

**Live call:** `POST https://gen.pollinations.ai/v1/chat/completions` · model `community/Creatneworld/catgpt-comic` · 2026-09-14

**User**

> Why do boxes call to me?

**CatGPT**

> They know.

![CatGPT comic — "Why do boxes call to me?" / "They know."](images/01-boxes.jpg)

<details>
<summary>Raw response</summary>

Spoken line:

```
They know.
```

One `generateImage` tool call:

```json
{
  "prompt": "Single-panel CatGPT webcomic on white background. Thick uneven black marker strokes, intentionally sketchy. Human with dot eyes, black bob hair, brick/burgundy sweater (#8b4035). White cat with black patches sitting upright, half-closed eyes. Hand-written wobbly text, \"CATGPT\" title in rounded rectangle. Human asks: \"Why do boxes call to me?\". Cat responds: \"They know.\". @missfitcomics signature. 95% black-and-white, no shading.",
  "image": ["https://raw.githubusercontent.com/pollinations/pollinations/refs/heads/main/apps/catgpt/images/original-catgpt.png"],
  "size": "1024x1024",
  "model": "google/gemini-3.1-flash-lite-image"
}
```

Rendered comic: `https://media.pollinations.ai/2cf1ff642ec3aa815fbf357c9786159f8bd645ded019d94428041ae262b16a2a`

Full API response: [`raw/01-why-do-boxes-call-to-me.json`](raw/01-why-do-boxes-call-to-me.json)

</details>
