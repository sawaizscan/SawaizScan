# MCP: image generation (`mcp-image`)

Adds the [`mcp-image`](https://github.com/shinpr/mcp-image) server, which exposes a
`generate_image` tool to Claude.

## Requirements

- Node.js 22 or later
- A Gemini API key (https://aistudio.google.com/apikey)

## Setup

The server is already declared in `.mcp.json` (project scope), so it loads for anyone
who opens this repo in Claude Code. It reads two variables from your shell environment
so no key is ever committed:

```bash
export GEMINI_API_KEY="your-api-key"
export IMAGE_OUTPUT_DIR="/absolute/path/to/generated-images"   # must be absolute
```

Put those in your `~/.zshrc` / `~/.bashrc`, then start Claude Code from this directory
and approve the server when prompted. Verify with `/mcp` — `mcp-image` should be
`connected`.

## Alternative: user-scoped install (available in every project)

```bash
claude mcp add mcp-image \
  --env GEMINI_API_KEY=your-api-key \
  --env IMAGE_OUTPUT_DIR=/absolute/path/to/images \
  -- npx -y mcp-image
```

## Options

- `IMAGE_QUALITY`: `fast` (default), `balanced`, `quality`
- `SKIP_PROMPT_ENHANCEMENT=true`: disable automatic prompt rewriting
- Other providers: `IMAGE_PROVIDER=openai` with `OPENAI_API_KEY`, or
  `IMAGE_PROVIDER=seedream` with `ARK_API_KEY`

## Usage

Just ask, e.g. "generate an image of a neon-lit alley at night". The tool also takes
`inputImagePath`, `aspectRatio`, `imageSize`, `useGoogleSearch` (Gemini only) and
`maintainCharacterConsistency`.
