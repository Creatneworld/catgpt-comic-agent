# CatGPT Comic — a Pollinations agent

CatGPT answers any question with a short, sarcastic feline reply drawn into a single-panel comic — the comic comes back inline in any Markdown-capable chat client.

Submission for quest [#14822](https://github.com/pollinations/pollinations/issues/14822) (*Turn CatGPT into an agent that replies with comics*).

## Live agent

| Field | Value |
| --- | --- |
| Agent ID | `c35c537b-5bda-4919-bc30-b8b710674ad5` |
| Callable model | `community/Creatneworld/catgpt-comic` (alias `Creatneworld/catgpt-comic`) |
| Type | `prompt_agent` — no code, no hosting |
| Base model | `anthropic/claude-haiku-4.5` |
| Tools | `mcpServers: ["pollinations"]` → `generateImage` |

## What it is

`agent.json` is a **prompt agent** — no code, no scaffolding. It combines the existing CatGPT persona with the existing comic prompt template and the Pollinations `generateImage` tool.

- **Persona** — the exact aloof-cat system prompt from [`apps/catgpt/ai.js`](https://github.com/pollinations/pollinations/blob/main/apps/catgpt/ai.js).
- **Comic template** — the single-panel recipe from [`apps/catgpt/catgpt-prompt-guide.md`](https://github.com/pollinations/pollinations/blob/main/apps/catgpt/catgpt-prompt-guide.md) (thick uneven marker strokes, bob-haired human, white cat with black patches, wobbly hand-written text, `CATGPT` title box).
- **Style reference** — [`apps/catgpt/images/original-catgpt.png`](https://github.com/pollinations/pollinations/blob/main/apps/catgpt/images/original-catgpt.png) is passed to the image model on every generation so the drawing style stays consistent with the original comic.
- **Credit** — the `@missfitcomics` signature instruction from the original prompt guide is preserved, crediting Tanika Godbole.

The agent stays a thin wrapper: it does not reimplement CatGPT behaviour, and the existing CatGPT website and Discord bot are untouched.

## Configuration

| Field | Value | Why |
| --- | --- | --- |
| `baseModel` | `anthropic/claude-haiku-4.5` | The model the CatGPT site already uses for cat replies (`claude-fast` is its alias); supports tool calling. |
| `mcpServers` | `["pollinations"]` | Enables the built-in `generateImage` tool. |
| image model | `google/gemini-3.1-flash-lite-image` | Accepts a reference image, so the original CatGPT artwork drives the style. |

## Create it

Dashboard: [My Models](https://enter.pollinations.ai/my-models) → **Add Agent** → paste `agent.json`.

CLI:

```bash
npx @pollinations/cli agents create \
  --config agent.json \
  --name catgpt-comic \
  --title "CatGPT Comic"
```

## Call it

```bash
curl https://gen.pollinations.ai/v1/chat/completions \
  -H "Authorization: Bearer $POLLINATIONS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "community/Creatneworld/catgpt-comic",
    "messages": [{ "role": "user", "content": "Why do boxes call to me?" }]
  }'
```

The reply contains the cat's short spoken line plus the comic as an inline `![Generated image](...)` Markdown link.

## Verified examples

Three live responses captured from the registered agent on 2026-09-14. Each comic is a real `generateImage` result — the `CATGPT` title box, the question, the cat's answer and the `@missfitcomics` signature are all rendered inside the image.

### 1. "Why do boxes call to me?" → *"They know."*

![CatGPT comic — Why do boxes call to me? / They know.](examples/images/01-boxes.jpg)

Transcript: [`examples/01-why-do-boxes-call-to-me.md`](examples/01-why-do-boxes-call-to-me.md)

### 2. "What's the meaning of life?" → *"Naps. Next question."*

![CatGPT comic — What's the meaning of life? / Naps. Next question.](examples/images/02-meaning-of-life.jpg)

Transcript: [`examples/02-meaning-of-life.md`](examples/02-meaning-of-life.md)

### 3. "How do I fix my code?" → *"Knock it off the table."*

![CatGPT comic — How do I fix my code? / Knock it off the table.](examples/images/03-fix-my-code.jpg)

Transcript: [`examples/03-how-do-i-fix-my-code.md`](examples/03-how-do-i-fix-my-code.md)
