# MCP: image generation (`mcp-image`)

Adds the [`mcp-image`](https://github.com/shinpr/mcp-image) server, which exposes a
`generate_image` tool to Claude.

## Requirements

- Node.js 22 or later
- A Gemini API key (https://aistudio.google.com/apikey)

## Install (user scope — available in every project)

Run once on your machine:

```bash
claude mcp add mcp-image -s user \
  --env GEMINI_API_KEY=your-api-key \
  --env IMAGE_OUTPUT_DIR=/absolute/path/to/images \
  -- npx -y mcp-image
```

`-s user` is what makes it global. Without it the server is installed at `local`
scope and only loads in the directory you ran the command from.

`IMAGE_OUTPUT_DIR` must be an absolute path, and the directory should exist.

Verify with `/mcp` in any project — `mcp-image` should show as `connected`.

Useful management commands:

```bash
claude mcp list                # what's installed and where
claude mcp get mcp-image       # show this server's config
claude mcp remove mcp-image -s user
```

## Options

Pass any of these as additional `--env` flags:

- `IMAGE_QUALITY`: `fast` (default), `balanced`, `quality`
- `SKIP_PROMPT_ENHANCEMENT=true`: disable automatic prompt rewriting
- Other providers: `IMAGE_PROVIDER=openai` with `OPENAI_API_KEY`, or
  `IMAGE_PROVIDER=seedream` with `ARK_API_KEY`

## Usage

Just ask, e.g. "generate an image of a neon-lit alley at night". The tool also takes
`inputImagePath`, `aspectRatio`, `imageSize`, `useGoogleSearch` (Gemini only) and
`maintainCharacterConsistency`.
