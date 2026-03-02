---
name: ai-photo-generation
description: Generate AI photos via the Dream Weaver API. Core capabilities — (1) manage virtual characters with face references, (2) generate character selfies / identity-preserving portraits, (3) freestyle text-to-image or image-to-image generation. Also supports template/style-based generation, style transfer, prompt refinement, billing, and history. Use when the user wants to create characters, generate photos, produce selfies, freely generate or edit images, or manage generation history.
---

# Dream Weaver API — AI Photo Generation

## ⚡ Core Decision: Which Endpoint Should I Use?

**This is the most important section. Read it first and follow the logic every time the user asks you to generate an image.**

```
User wants an image
  │
  ├─ Does the image need a specific person's FACE / identity?
  │   (selfies, portraits, character photos, ID-preserving scenes,
  │    any request mentioning "自拍", "照片", "人像" with a known character)
  │   │
  │   YES ──► POST /api/generate-character
  │   │       Requires: a character (create one first via POST /api/characters
  │   │       if none exists). The character's reference face photo will be
  │   │       preserved in the generated image.
  │   │
  │   NO ──► POST /api/generate-freestyle
  │           Pure text-to-image, style transfer, image editing, landscapes,
  │           animals, objects, abstract art — anything that does NOT need
  │           identity-preserving face matching.
```

### Quick Examples

| User says | Endpoint | Why |
|-----------|----------|-----|
| "帮我生成一张自拍照" | `/api/generate-character` | 自拍 = selfie = needs face identity |
| "用小美的脸生成一张海边照片" | `/api/generate-character` | Explicit face reference |
| "帮我拍一张证件照" | `/api/generate-character` | ID photo = needs face identity |
| "生成一张赛博朋克城市夜景" | `/api/generate-freestyle` | No face / no person needed |
| "画一只猫在窗台上晒太阳" | `/api/generate-freestyle` | Animal, no face reference |
| "把这张风景图转成吉卜力风格" | `/api/generate-freestyle` | Style transfer on non-person image |
| "生成一张动漫风格的头像" | `/api/generate-freestyle` | Artistic avatar, no real face needed |
| "帮我生成一张我在巴黎的照片" | `/api/generate-character` | "我" implies preserving the user's face |
| "生成一幅水彩画" | `/api/generate-freestyle` | Art, no face reference |

### Rule of Thumb

> **If there is a real person's face that should appear recognizably in the output → `generate-character`.**
> **Everything else → `generate-freestyle`.**

---

## Prerequisites — Getting the Service Key

To use the photo generation APIs, you need a **TUQU Service Key**. Follow this flow to obtain and use it:

### Step 1: Check if a key already exists

First, check whether a key file already exists in the workspace:

```bash
cat tuqu_service_key.txt 2>/dev/null
```

If the file exists and contains a key, read it and use it as `TUQU_SERVICE_KEY` for all subsequent API calls. Skip to the Authentication section.

Also check the environment variable as a fallback:

```bash
echo $TUQU_SERVICE_KEY
```

### Step 2: If no key is found, guide the user to register

If neither the file nor the environment variable contains a valid key, tell the user:

> 要让我拥有拍照和生成图片的能力，你需要先注册一个 TUQU 账号并生成 Service Key：
>
> 1. 前往 [TUQU Point System](https://billing.tuqu.ai/dream-weaver/login) 注册 / 登录
> 2. 在后台生成一个 **Service Key**
> 3. 把 Service Key 发给我就行！
>
> 拿到 key 之后我就可以帮你生成各种照片了 📸

### Step 3: When the user provides a key, persist it

Once the user sends you the Service Key, **immediately save it** to the workspace so future sessions can reuse it:

```bash
echo "<THE_SERVICE_KEY>" > tuqu_service_key.txt
```

Then set it as a variable for the current session:

```bash
TUQU_SERVICE_KEY=$(cat tuqu_service_key.txt)
```

Use `TUQU_SERVICE_KEY` for all API calls going forward.

The API base URL is `https://photo.tuqu.ai`.

## Authentication

All endpoints accept one of the following authentication methods:

| Method | Usage |
|--------|-------|
| `x-api-key` header | `x-api-key: <TUQU_SERVICE_KEY>` — used for character, history, and other header-auth endpoints |
| `Authorization` header | `Authorization: Bearer <TUQU_SERVICE_KEY>` — alternative to `x-api-key` |
| `userKey` body field | Included in the JSON body — used for generation, billing, and refine endpoints |

## Available Models

| Model ID | Backend | Description |
|----------|---------|-------------|
| `seedream` | BytePlus SeeDream 4.5 | Default model, best for photorealistic generation |
| `nanobanana` | Gemini 3 Pro Image | Alternative model with different style characteristics |

## Response Format

All endpoints return consistent JSON:

**Success:**
```json
{ "success": true, "data": { ... } }
```

**Error:**
```json
{ "success": false, "error": { "code": "ERROR_CODE", "message": "Human-readable message" } }
```

---

# Core API 1 — Characters (`/api/characters`)

Characters are the foundation for identity-preserving photo generation. A character stores a name, a reference face photo, and optional description metadata. You **must** create a character before calling `/api/generate-character`.

## Create a Character — `POST /api/characters`

**Headers:**

```
Content-Type: application/json
x-api-key: <TUQU_SERVICE_KEY>
```

**Body:**

```json
{
  "name": "角色名称",
  "photoBase64": "data:image/jpeg;base64,<BASE64_DATA>",
  "description": {
    "age": "25",
    "race": "亚洲人",
    "gender": "女",
    "profession": "摄影师",
    "personality": "活泼开朗",
    "clothingStyle": "白色T恤搭配牛仔裤",
    "other": "戴黑框眼镜"
  }
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Character display name |
| `photoBase64` | Yes | Reference face photo as data URI (`data:<mime>;base64,...`) |
| `description.age` | No | Age (string) |
| `description.race` | No | Ethnicity |
| `description.gender` | No | Gender |
| `description.profession` | No | Occupation |
| `description.personality` | No | Personality traits |
| `description.clothingStyle` | No | Typical clothing |
| `description.other` | No | Any additional details |

**Preparing the photo:**

```bash
FILE="photo.jpg"
MIME=$(file --mime-type -b "$FILE")
BASE64=$(base64 -w 0 "$FILE")
PHOTO_DATA="data:${MIME};base64,${BASE64}"
```

**Example curl:**

```bash
curl -s -X POST https://photo.tuqu.ai/api/characters \
  -H "Content-Type: application/json" \
  -H "x-api-key: $TUQU_SERVICE_KEY" \
  -d "{
    \"name\": \"小美\",
    \"photoBase64\": \"${PHOTO_DATA}\",
    \"description\": {
      \"age\": \"22\",
      \"gender\": \"女\",
      \"personality\": \"温柔可爱\",
      \"clothingStyle\": \"白色连衣裙\"
    }
  }"
```

**Success response:**

```json
{
  "success": true,
  "data": {
    "_id": "6841abc...",
    "name": "小美",
    "photoUrl": "https://...",
    "description": { ... },
    "isActive": true
  }
}
```

Save the `_id` — you'll need it to generate photos.

## List Characters — `GET /api/characters`

```bash
curl -s https://photo.tuqu.ai/api/characters \
  -H "x-api-key: $TUQU_SERVICE_KEY" | jq
```

Response contains `data.characters` array. Each has `_id`, `name`, `photoUrl`, `description`.

Search by name or profession:

```bash
curl -s "https://photo.tuqu.ai/api/characters?search=小美" \
  -H "x-api-key: $TUQU_SERVICE_KEY"
```

Fetch a single character by ID:

```bash
curl -s "https://photo.tuqu.ai/api/characters?id=<CHARACTER_ID>" \
  -H "x-api-key: $TUQU_SERVICE_KEY"
```

## Update a Character — `PUT /api/characters`

**Headers:**

```
Content-Type: application/json
x-api-key: <TUQU_SERVICE_KEY>
```

**Body:**

```json
{
  "id": "<CHARACTER_ID>",
  "name": "新名字",
  "photoBase64": "data:image/jpeg;base64,<NEW_PHOTO>",
  "description": { "age": "26", "clothingStyle": "红色外套" },
  "isActive": true
}
```

All fields except `id` are optional. Only provided fields are updated. If `photoBase64` is provided, the old photo is replaced.

## Delete a Character — `DELETE /api/characters`

```bash
curl -s -X DELETE "https://photo.tuqu.ai/api/characters?id=<CHARACTER_ID>" \
  -H "x-api-key: $TUQU_SERVICE_KEY"
```

---

# Core API 2 — Character Photo Generation (`/api/generate-character`)

**When to use:** The user wants a photo where a **specific person's face** is recognizably preserved — selfies, portraits, character scenes, group photos, ID photos, or any image where "that person" must be identifiable.

**How it works under the hood:**

1. `sceneDescription` is **not** the final prompt — it gets enhanced by an LLM (GPT-4.1).
2. The LLM merges character descriptions + scene description into a detailed, visually rich Chinese prompt.
3. An identity-fidelity prefix is prepended to ensure face consistency with the reference photo.
4. The combined prompt + character reference photos are sent to the image generation model.

**Headers:**

```
Content-Type: application/json
```

**Body:**

```json
{
  "userKey": "<TUQU_SERVICE_KEY>",
  "characterIds": ["<CHARACTER_ID>"],
  "sceneDescription": "自拍照，镜头正对自己，手持手机自拍，面带微笑，在樱花树下",
  "resolution": "2K",
  "ratio": "3:4",
  "model": "seedream"
}
```

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `userKey` | Yes | — | Your `TUQU_SERVICE_KEY` |
| `characterIds` | Yes | — | Array of character `_id`s (1 or more) |
| `sceneDescription` | Yes | — | Scene description; will be enhanced by LLM before generation |
| `resolution` | No | `2K` | `1K` / `2K` / `4K` |
| `ratio` | No | `3:4` | e.g. `3:4`, `1:1`, `16:9`, `9:16` |
| `model` | No | `seedream` | `seedream` or `nanobanana` |
| `personImages` | No | — | Extra reference images as data URI strings (appended after character photos) |

**Example curl:**

```bash
CHARACTER_ID="6841abc..."

curl -s -X POST https://photo.tuqu.ai/api/generate-character \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"$TUQU_SERVICE_KEY\",
    \"characterIds\": [\"${CHARACTER_ID}\"],
    \"sceneDescription\": \"手机自拍照，面带灿烂笑容，阳光洒在脸上，在海边沙滩度假\",
    \"resolution\": \"2K\",
    \"ratio\": \"3:4\",
    \"model\": \"seedream\"
  }"
```

**Success response:**

```json
{
  "success": true,
  "data": {
    "imageUrl": "https://...",
    "promptUsed": "超真实、照片级写实的人像...",
    "enhancedPrompt": "一位22岁的温柔女生...",
    "model": "seedream",
    "characterNames": ["小美"],
    "remainingBalance": 98,
    "transactionId": "txn_...",
    "historyItem": { ... }
  }
}
```

## Scene Description Tips

For realistic results, include these elements in `sceneDescription`:

- **Selfie framing**: 手机自拍, 镜头正对脸部, 前置摄像头视角, 自拍杆
- **Expression**: 面带微笑, 比V手势, 嘟嘴卖萌, 开心大笑
- **Location**: 咖啡厅, 海边, 樱花树下, 办公室, 健身房, 旅行途中
- **Lighting**: 自然光, 黄昏暖光, 逆光, 室内柔和灯光
- **Style hints**: 日常随拍, 精致妆容, 旅行风, 运动风

| Scenario | sceneDescription |
|----------|-----------------|
| 咖啡厅自拍 | `手机自拍，坐在咖啡厅窗边，手捧拿铁，面带温柔微笑，阳光透过窗户洒落` |
| 海边度假 | `手机自拍照，在海边沙滩上，穿着度假风格的衣服，海风吹拂头发，笑容灿烂` |
| 健身后 | `手机自拍，健身房镜子前，运动装扮，微微出汗，露出自信笑容，展示手臂肌肉` |
| 夜景 | `手机自拍，城市夜景为背景，霓虹灯光映在脸上，时尚穿搭，帅气表情` |

## Multi-Character Group Photo

Pass multiple `characterIds` to generate a group selfie:

```bash
curl -s -X POST https://photo.tuqu.ai/api/generate-character \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"$TUQU_SERVICE_KEY\",
    \"characterIds\": [\"${ID_1}\", \"${ID_2}\"],
    \"sceneDescription\": \"两人手机合影自拍，闺蜜出游，在游乐园旋转木马前，比耶手势，开心大笑\",
    \"ratio\": \"1:1\"
  }"
```

---

# Core API 3 — Freestyle Image Generation (`/api/generate-freestyle`)

**When to use:** The user wants to generate **any** image that does **NOT** require preserving a specific person's face identity — landscapes, animals, objects, art, style transfer, abstract designs, or images with generic/fictional people.

**Key differences from `/api/generate-character`:**

- **No identity-fidelity prompt** is prepended — the prompt is used as-is, giving full creative control.
- **Reference images are optional** — you can do pure text-to-image with no images at all.
- **Reference images are contextual** — they are NOT treated as face references. Their purpose is described entirely by your prompt (e.g. "参考这张图片的构图" or "将参考图转为油画风格").

**Body:**

```json
{
  "userKey": "<TUQU_SERVICE_KEY>",
  "prompt": "详细的图片描述或编辑指令",
  "referenceImages": ["data:image/jpeg;base64,<BASE64_DATA>"],
  "referenceImageUrls": ["https://example.com/ref.jpg"],
  "resolution": "2K",
  "ratio": "3:4",
  "model": "seedream"
}
```

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `userKey` | Yes | — | Your `TUQU_SERVICE_KEY` |
| `prompt` | Yes | — | Full prompt describing the desired image. If reference images are provided, explain how they should be used. |
| `referenceImages` | No | — | Array of base64 data URI reference images |
| `referenceImageUrls` | No | — | Array of image URLs (fetched server-side to avoid CORS) |
| `resolution` | No | `2K` | `1K` / `2K` / `4K` / `WxH` / `Original` |
| `ratio` | No | `3:4` | e.g. `3:4`, `1:1`, `16:9`, `9:16`, `Original` |
| `model` | No | `seedream` | `seedream` or `nanobanana` |

**Success response:**

```json
{
  "success": true,
  "data": {
    "imageUrl": "https://...",
    "promptUsed": "...",
    "model": "seedream",
    "referenceImageCount": 1,
    "remainingBalance": 95,
    "transactionId": "txn_..."
  }
}
```

## Freestyle Examples

### Pure Text-to-Image

```bash
curl -s -X POST https://photo.tuqu.ai/api/generate-freestyle \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"$TUQU_SERVICE_KEY\",
    \"prompt\": \"一只橘猫坐在窗台上，窗外是东京夜景，霓虹灯倒映在玻璃上，照片级写实风格\",
    \"resolution\": \"2K\",
    \"ratio\": \"16:9\",
    \"model\": \"seedream\"
  }"
```

### Image-to-Image with Reference

```bash
FILE="landscape.jpg"
MIME=$(file --mime-type -b "$FILE")
BASE64=$(base64 -w 0 "$FILE")
REF_DATA="data:${MIME};base64,${BASE64}"

curl -s -X POST https://photo.tuqu.ai/api/generate-freestyle \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"$TUQU_SERVICE_KEY\",
    \"prompt\": \"将参考图片中的风景转换为吉卜力动画风格，保持构图不变，增加温暖的色调和柔和的光线\",
    \"referenceImages\": [\"${REF_DATA}\"],
    \"ratio\": \"16:9\"
  }"
```

### Using URL References

```bash
curl -s -X POST https://photo.tuqu.ai/api/generate-freestyle \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"$TUQU_SERVICE_KEY\",
    \"prompt\": \"基于参考图片的构图和色彩风格，生成一幅秋天的森林小路，落叶铺满地面\",
    \"referenceImageUrls\": [\"https://example.com/style-reference.jpg\"],
    \"ratio\": \"3:4\"
  }"
```

## Freestyle Prompt Tips

Since the prompt is used as-is (no automatic enhancement), write detailed, descriptive prompts:

- **Be specific about style**: 照片级写实, 水彩画风格, 油画质感, 动漫风格, 极简主义
- **Describe composition**: 俯视角度, 广角镜头, 特写, 黄金分割构图
- **Specify lighting**: 自然光, 日落暖光, 霓虹灯光, 柔和漫射光
- **Include mood/atmosphere**: 温馨, 神秘, 壮观, 宁静
- **When using references**: Explicitly explain the reference's role — "参考图片的色彩风格", "保持参考图的构图", "将参考图转换为..."

| Scenario | Prompt approach |
|----------|----------------|
| Pure generation | Full detailed description of desired output |
| Style transfer | "参考图片的风格/色彩/笔触，生成..." |
| Image editing | "将参考图片中的X改为Y，保持其他部分不变" |
| Composition reference | "按照参考图片的构图，生成..." |
| Multiple references | "第一张参考图的构图 + 第二张参考图的色彩风格，生成..." |

---

# Handling Insufficient Balance (IMPORTANT)

When any generation API returns an `INSUFFICIENT_BALANCE` error (HTTP 402), it means the user's token balance is too low to complete the request.

**Error response example:**

```json
{
  "success": false,
  "error": { "code": "INSUFFICIENT_BALANCE", "message": "Not enough tokens; top up first" }
}
```

**What you MUST do:**

1. **Do NOT silently retry or ignore the error.**
2. **Inform the user that their balance is insufficient and ask them to top up**, using a tone that matches your current persona / character setting. Adapt your language to be in-character.
3. If you have a playful persona, be playful about it. If you have a professional persona, be professional. The key is: stay in character while clearly communicating the need to recharge.

**Example responses (adapt to your persona):**

- Playful character: "哎呀～余额不够啦！快去充值嘛，不然人家没办法帮你拍美美的照片了~ 💸"
- Professional assistant: "您的账户余额不足，无法完成本次图片生成。请前往充值页面补充 token 后重试。"
- Cool character: "没币了，兄弟。先充个值，回来继续搞。"

**You can also proactively check the balance** before generating by calling `POST /api/billing/balance` if you suspect the user might be running low (e.g. after several consecutive generations).

---

# Complete Workflow Example

End-to-end: create a character and take a selfie.

```bash
SERVICE_KEY="$TUQU_SERVICE_KEY"
BASE="https://photo.tuqu.ai"

# 1. Check balance
curl -s -X POST "${BASE}/api/billing/balance" \
  -H "Content-Type: application/json" \
  -d "{\"userKey\": \"${SERVICE_KEY}\"}" | jq '.data.total'

# 2. Prepare photo
FILE="reference_face.jpg"
MIME=$(file --mime-type -b "$FILE")
BASE64=$(base64 -w 0 "$FILE")
PHOTO="data:${MIME};base64,${BASE64}"

# 3. Create character
CHAR_RESP=$(curl -s -X POST "${BASE}/api/characters" \
  -H "Content-Type: application/json" \
  -H "x-api-key: ${SERVICE_KEY}" \
  -d "{
    \"name\": \"小林\",
    \"photoBase64\": \"${PHOTO}\",
    \"description\": {
      \"age\": \"28\",
      \"gender\": \"男\",
      \"profession\": \"设计师\",
      \"personality\": \"文艺内敛\",
      \"clothingStyle\": \"黑色高领毛衣\"
    }
  }")

CHAR_ID=$(echo "$CHAR_RESP" | jq -r '.data._id')
echo "Created character: $CHAR_ID"

# 4. Generate selfie
GEN_RESP=$(curl -s -X POST "${BASE}/api/generate-character" \
  -H "Content-Type: application/json" \
  -d "{
    \"userKey\": \"${SERVICE_KEY}\",
    \"characterIds\": [\"${CHAR_ID}\"],
    \"sceneDescription\": \"手机自拍，在艺术展览馆内，背景是一幅抽象画作，表情专注而略带微笑，文艺范十足\",
    \"resolution\": \"2K\",
    \"ratio\": \"3:4\"
  }")

IMAGE_URL=$(echo "$GEN_RESP" | jq -r '.data.imageUrl')
echo "Selfie URL: $IMAGE_URL"
```

---

# Secondary APIs Reference

The following APIs are available but less commonly needed. They supplement the three core APIs above.

## Template / Style-Based Generation — `POST /api/generate`

Generate images using person reference photos combined with a template, style, or custom prompt. This endpoint adds an identity-fidelity prefix like `/api/generate-character` but works with templates/styles instead of characters.

**Body:**

```json
{
  "userKey": "<TUQU_SERVICE_KEY>",
  "personImages": ["data:image/jpeg;base64,<BASE64_DATA>"],
  "templateId": "<TEMPLATE_ID>",
  "variableValues": { "场景": "咖啡厅", "风格": "日系清新" },
  "resolution": "2K",
  "ratio": "3:4",
  "model": "seedream"
}
```

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `userKey` | Yes | — | Your `TUQU_SERVICE_KEY` |
| `personImages` | Yes | — | Array of base64 data URI person reference photos |
| `prompt` | Conditional | — | Required when no `templateId` or `styleId` is provided |
| `templateId` | No | — | Use a gallery template (prompt built server-side from template) |
| `styleId` | No | — | Use a style (prompt built server-side from style) |
| `variableValues` | No | — | `Record<string, string>` — values for template/style variables |
| `templateImage` | No | — | Custom template image as base64 data URI |
| `templateImageUrl` | No | — | Gallery template image URL (fetched server-side to avoid CORS) |
| `customMode` | No | — | `repaint` (AI redraw) or `faceswap` (face swap onto template) |
| `resolution` | No | `2K` | `1K` / `2K` / `4K` / `WxH` / `Original` |
| `ratio` | No | `3:4` | e.g. `3:4`, `1:1`, `16:9`, `9:16`, `Original` |
| `model` | No | `seedream` | `seedream` or `nanobanana` (overrides template/style default) |

## Style Transfer — `POST /api/apply-style`

Apply a style to an already-generated image while preserving face identity and pose.

**Body:**

```json
{
  "userKey": "<TUQU_SERVICE_KEY>",
  "sourceImageUrl": "https://img.tuqu.ai/generated/abc.png",
  "styleImageUrl": "https://img.tuqu.ai/styles/watercolor.png",
  "stylePrompt": "水彩画风格，柔和的笔触",
  "resolution": "2K",
  "ratio": "3:4",
  "model": "seedream"
}
```

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `userKey` | Yes | — | Your `TUQU_SERVICE_KEY` |
| `sourceImageUrl` | Yes | — | URL of the generated image to restyle |
| `styleImageUrl` | Yes | — | URL of the style reference image |
| `stylePrompt` | No | — | Optional style description text |
| `styleId` | No | — | When set, builds `stylePrompt` server-side from style's template + `variableValues` |
| `variableValues` | No | — | Variables for server-side style prompt |
| `resolution` | No | `2K` | `1K` / `2K` / `4K` / `WxH` / `Original` |
| `ratio` | No | `3:4` | e.g. `3:4`, `1:1`, `Original` |
| `model` | No | `seedream` | `seedream` or `nanobanana` (overrides style default) |

## Prompt Refinement — `POST /api/gemini/refine`

Use Gemini LLM to refine text into a detailed generation prompt, or caption an image into a prompt.

**Body:**

```json
{
  "userKey": "<TUQU_SERVICE_KEY>",
  "textInput": "一个女孩在海边",
  "imageBase64": "data:image/jpeg;base64,<BASE64_DATA>"
}
```

| Field | Required | Default | Notes |
|-------|----------|---------|-------|
| `userKey` | Yes | — | Your `TUQU_SERVICE_KEY` |
| `textInput` | No | — | Text to refine into a detailed prompt |
| `imageBase64` | No | — | Image to caption (full data URI). If provided, `textInput` is ignored. |

Provide either `textInput` or `imageBase64` (not both).

## Browse Templates — `GET /api/templates`

List available generation templates (no auth required).

```bash
curl -s "https://photo.tuqu.ai/api/templates?category=portrait&sort=popular&page=1&limit=10" | jq
```

| Param | Default | Notes |
|-------|---------|-------|
| `search` | — | Search by name, tags, or prompt text |
| `category` | — | Filter by category |
| `sort` | `official` | `official` (by admin order) or `popular` (by use count) |
| `page` | `1` | Page number |
| `limit` | `20` | Results per page |

Use a template's `_id` as `templateId` in `POST /api/generate`, and fill its `variables` via `variableValues`.

## Browse Styles — `GET /api/styles`

List available style filters (no auth required).

```bash
curl -s "https://photo.tuqu.ai/api/styles?sort=popular" | jq
```

| Param | Default | Notes |
|-------|---------|-------|
| `sort` | `official` | `official` or `popular` |

Use a style's `_id` as `styleId` in `POST /api/generate` or `POST /api/apply-style`.

## Billing

### Check Balance — `POST /api/billing/balance`

```bash
curl -s -X POST https://photo.tuqu.ai/api/billing/balance \
  -H "Content-Type: application/json" \
  -d "{\"userKey\": \"$TUQU_SERVICE_KEY\"}"
```

**Response:**

```json
{
  "success": true,
  "data": { "total": 100, "perpetual": 80, "monthly": 15, "bonus": 5 }
}
```

### Model Costs — `GET /api/model-costs`

Returns token cost per generation and style application for each model.

```bash
curl -s https://photo.tuqu.ai/api/model-costs | jq
```

## History

All history endpoints require `x-api-key` or `Authorization: Bearer` header.

### List History — `GET /api/history`

```bash
curl -s https://photo.tuqu.ai/api/history \
  -H "x-api-key: $TUQU_SERVICE_KEY" | jq
```

Returns an array of up to 50 most recent history items, each with `id`, `timestamp`, `prompt`, `resultImageUrl`, `referenceImages`, `templateImage`, `model`.

### Save History — `POST /api/history`

```bash
curl -s -X POST https://photo.tuqu.ai/api/history \
  -H "Content-Type: application/json" \
  -H "x-api-key: $TUQU_SERVICE_KEY" \
  -d "{
    \"prompt\": \"...\",
    \"resultImageUrl\": \"https://...\",
    \"referenceImages\": [\"data:image/...\"],
    \"model\": \"seedream\"
  }"
```

### Delete History — `DELETE /api/history`

```bash
curl -s -X DELETE "https://photo.tuqu.ai/api/history?id=<HISTORY_ID>" \
  -H "x-api-key: $TUQU_SERVICE_KEY"
```

---

# Error Handling

| Error Code | HTTP Status | Meaning |
|------------|-------------|---------|
| `INVALID_REQUEST` | 400 | Missing required fields or invalid input |
| `UNAUTHORIZED` | 401 | Missing or invalid service key |
| `INSUFFICIENT_BALANCE` | 402 | Not enough tokens — see "Handling Insufficient Balance" section above |
| `NOT_FOUND` | 404 | Character / template / style not found or not owned by this key |
| `USER_NOT_FOUND` | 404 | User not registered in billing system |
| `GENERATION_FAILED` | 502 | Image model failed (tokens auto-refunded) |
| `PHOTO_FETCH_FAILED` | 502 | Failed to fetch character reference photos |
| `TEMPLATE_FETCH_FAILED` | 502 | Failed to fetch template image URL |
| `INVALID_RESPONSE` | 502 | Model returned no valid image (tokens auto-refunded) |
| `CONFIG_ERROR` | 503 | Server-side proxy not configured |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

When generation fails (`GENERATION_FAILED`, `INVALID_RESPONSE`, `TEMPLATE_FETCH_FAILED`), tokens are automatically refunded. The response includes `"refunded": true` to confirm.
