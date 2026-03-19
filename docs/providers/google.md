---
summary: "Use Google Gemini, Vertex AI, Antigravity, and Gemini CLI in OpenClaw"
read_when:
  - You want to use Google Gemini models in OpenClaw
  - You want to set up Vertex AI or Gemini CLI auth
title: "Google Gemini"
---

# Google Gemini

OpenClaw supports four Google model providers:

| Provider | Auth method |
|---|---|
| `google` | `GEMINI_API_KEY` (API key) |
| `google-vertex` | gcloud ADC |
| `google-antigravity` | OAuth (bundled plugin) |
| `google-gemini-cli` | OAuth (bundled plugin) |

## Option A: Gemini API key

**Best for:** direct API access via [Google AI Studio](https://aistudio.google.com).

### Get an API key

1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Click **Get API key** and create a new key

### CLI setup

```bash
openclaw onboard --auth-choice gemini-api-key
```

Or set the environment variable:

```bash
export GEMINI_API_KEY="your-api-key"
```

### Config snippet

```json5
{
  env: { GEMINI_API_KEY: "AIza..." },
  agents: {
    defaults: { model: { primary: "google/gemini-3-pro-preview" } },
  },
}
```

### Available models

- `google/gemini-3-pro-preview` — Gemini 3 Pro (1M context, 65K output)
- `google/gemini-3-flash-preview` — Gemini 3 Flash (1M context, fast and cost-efficient)

### Key rotation

Supports multiple keys for rate-limit rotation:

```bash
export GEMINI_API_KEYS="key1,key2,key3"
```

Environment variables checked (in priority order):

1. `OPENCLAW_LIVE_GEMINI_KEY` (single live override, highest priority)
2. `GEMINI_API_KEYS` (comma or semicolon list)
3. `GEMINI_API_KEY` (primary key)
4. `GEMINI_API_KEY_1`, `GEMINI_API_KEY_2`, … (numbered list)
5. `GOOGLE_API_KEY` (fallback)

## Option B: Google Vertex AI

**Best for:** enterprise use with Google Cloud projects and gcloud ADC.

### Auth setup

```bash
gcloud auth application-default login
```

Then set the model:

```json5
{
  agents: {
    defaults: { model: { primary: "google-vertex/gemini-3-pro-preview" } },
  },
}
```

## Option C: Antigravity (OAuth)

**Best for:** Google account sign-in without an API key.

Enable the bundled plugin and log in:

```bash
openclaw plugins enable google-antigravity-auth
openclaw models auth login --provider google-antigravity --set-default
```

## Option D: Gemini CLI (OAuth)

**Best for:** users with a Gemini CLI subscription.

Enable the bundled plugin and log in:

```bash
openclaw plugins enable google-gemini-cli-auth
openclaw models auth login --provider google-gemini-cli --set-default
```

Note: do **not** paste a client ID or secret into `openclaw.json`. The login flow stores tokens in auth profiles on the gateway host.

## Notes

- Model refs always use `provider/model` format (see [/concepts/models](/concepts/models)).
- For the full provider and model catalog, see [/concepts/model-providers](/concepts/model-providers).
- Auth profile details and reuse rules are in [/concepts/oauth](/concepts/oauth).
