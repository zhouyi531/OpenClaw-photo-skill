# AI Photo Skill

An **Agent Skill** for [Cursor](https://cursor.com) that gives your AI assistant the ability to generate photos using the [Dream Weaver API](https://photo.tuqu.ai) — from identity-preserving selfies to freestyle text-to-image art.

## Features

- **Virtual Characters** — Create and manage characters with face reference photos for identity-preserving generation
- **Character Photo Generation** — Generate selfies, portraits, and scene photos that preserve a specific person's face
- **Freestyle Generation** — Text-to-image, image-to-image, and style transfer without identity constraints
- **Multi-Character Group Photos** — Generate group selfies with multiple characters
- **Template & Style System** — Browse and use curated templates and styles
- **Style Transfer** — Apply artistic styles to generated images
- **Prompt Refinement** — AI-powered prompt enhancement via Gemini LLM
- **Billing & History** — Check token balance and manage generation history

## Quick Start

### 1. Install the Skill

Copy this repository into your Cursor skills directory:

```bash
# Per-user (available in all projects)
git clone https://github.com/user/ai-photo-skill.git ~/.cursor/skills/ai-photo-skill

# Or per-project (available only in that project)
git clone https://github.com/user/ai-photo-skill.git .cursor/skills/ai-photo-skill
```

### 2. Get a Service Key

1. Go to [TUQU Point System](https://billing.tuqu.ai/dream-weaver/login) and sign up / log in
2. Generate a **Service Key** in the dashboard
3. Tell your Cursor agent the key — it will save it for future sessions

### 3. Start Generating

Ask your AI assistant naturally:

| Prompt | What Happens |
|--------|-------------|
| "帮我生成一张自拍照" | Creates a character from your photo, then generates a selfie |
| "用小美的脸生成一张海边照片" | Generates a beach photo preserving 小美's face |
| "生成一张赛博朋克城市夜景" | Freestyle text-to-image generation |
| "把这张风景图转成吉卜力风格" | Style transfer on a reference image |
| "帮我拍一张证件照" | ID photo with face identity preservation |

## How It Works

The skill teaches the agent to choose the right API endpoint based on the user's request:

```
User wants an image
  │
  ├─ Needs a specific person's face?
  │   YES → POST /api/generate-character (identity-preserving)
  │   NO  → POST /api/generate-freestyle (creative freedom)
```

### Supported Models

| Model | Backend | Best For |
|-------|---------|----------|
| `seedream` | BytePlus SeeDream 4.5 | Photorealistic generation (default) |
| `nanobanana` | Gemini 3 Pro Image | Alternative style characteristics |

## API Overview

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/characters` | GET / POST / PUT / DELETE | Manage virtual characters |
| `/api/generate-character` | POST | Identity-preserving photo generation |
| `/api/generate-freestyle` | POST | Freestyle text-to-image / image-to-image |
| `/api/generate` | POST | Template / style-based generation |
| `/api/apply-style` | POST | Style transfer on existing images |
| `/api/gemini/refine` | POST | AI prompt refinement |
| `/api/templates` | GET | Browse generation templates |
| `/api/styles` | GET | Browse style filters |
| `/api/billing/balance` | POST | Check token balance |
| `/api/model-costs` | GET | View per-model token costs |
| `/api/history` | GET / POST / DELETE | Manage generation history |

See [`SKILL.md`](./SKILL.md) for full API documentation with request/response schemas and curl examples.

## Authentication

All API calls use your TUQU Service Key via one of:

- `x-api-key` header — for character and history endpoints
- `Authorization: Bearer` header — alternative to `x-api-key`
- `userKey` body field — for generation and billing endpoints

## Prerequisites

The agent uses standard CLI tools to interact with the API:

- `curl` — HTTP requests
- `jq` — JSON parsing
- `base64` — Image encoding
- `file` — MIME type detection

## Project Structure

```
ai-photo-skill/
├── SKILL.md    # Skill definition — full API docs, decision logic, and examples
└── README.md   # This file
```

## License

MIT
