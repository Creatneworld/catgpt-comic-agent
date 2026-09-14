# Example 2 — "What's the meaning of life?"

**Live call:** `POST https://gen.pollinations.ai/v1/chat/completions` · model `community/Creatneworld/catgpt-comic` · 2026-09-14

**User**

> What's the meaning of life?

**CatGPT**

> Naps. Next question.

![CatGPT comic — "What's the meaning of life?" / "Naps. Next question."](images/02-meaning-of-life.jpg)

<details>
<summary>Raw response</summary>

Spoken line:

```
Naps. Next question.
```

One `generateImage` tool call:

```json
{
  "prompt": "Single-panel CatGPT webcomic on white background. Thick uneven black marker strokes, intentionally sketchy. Human with dot eyes, black bob hair, brick/burgundy sweater (#8b4035). White cat with black patches sitting upright, half-closed eyes. Hand-written wobbly text, \"CATGPT\" title in rounded rectangle. Human asks: \"What's the meaning of life?\". Cat responds: \"Naps. Next question.\". @missfitcomics signature. 95% black-and-white, no shading.",
  "image": ["https://raw.githubusercontent.com/pollinations/pollinations/refs/heads/main/apps/catgpt/images/original-catgpt.png"],
  "size": "1024x1024",
  "model": "google/gemini-3.1-flash-lite-image"
}
```

Rendered comic: `https://media.pollinations.ai/2fe0a2d02b706d5b00f7d69120ffaaaf0bf98a7c32b2b346cb1db0a5c181a2c1`

Full API response: [`raw/02-meaning-of-life.json`](raw/02-meaning-of-life.json)

</details>
