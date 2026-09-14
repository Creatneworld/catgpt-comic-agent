# Example 3 — "How do I fix my code?"

**Live call:** `POST https://gen.pollinations.ai/v1/chat/completions` · model `community/Creatneworld/catgpt-comic` · 2026-09-14

**User**

> How do I fix my code?

**CatGPT**

> Knock it off the table.

![CatGPT comic — "How do I fix my code?" / "Knock it off the table."](images/03-fix-my-code.jpg)

<details>
<summary>Raw response</summary>

Spoken line:

```
Knock it off the table.
```

One `generateImage` tool call:

```json
{
  "prompt": "Single-panel CatGPT webcomic on white background. Thick uneven black marker strokes, intentionally sketchy. Human with dot eyes, black bob hair, brick/burgundy sweater (#8b4035). White cat with black patches sitting upright, half-closed eyes. Hand-written wobbly text, \"CATGPT\" title in rounded rectangle. Human asks: \"How do I fix my code?\". Cat responds: \"Knock it off the table.\". @missfitcomics signature. 95% black-and-white, no shading.",
  "image": ["https://raw.githubusercontent.com/pollinations/pollinations/refs/heads/main/apps/catgpt/images/original-catgpt.png"],
  "size": "1024x1024",
  "model": "google/gemini-3.1-flash-lite-image"
}
```

Rendered comic: `https://media.pollinations.ai/59cbc57a1500ab015551179a3c0f05da0305f615842cf40cc96b2dac6f6b6557`

Full API response: [`raw/03-how-do-i-fix-my-code.json`](raw/03-how-do-i-fix-my-code.json)

</details>
