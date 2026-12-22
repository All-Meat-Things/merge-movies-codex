# Merge Movies — Codex Skill

Make and edit videos with Codex using [merge.mov](https://merge.mov).

## Install

```bash
$skill-installer install https://github.com/All-Meat-Things/merge-movies-codex/tree/main/merge-movies
```

Restart Codex after installation so the new skill is loaded.

## Setup

1. Sign up at [merge.mov](https://merge.mov)
2. Connect the MCP server:

```bash
codex mcp add merge-movies -- npx mcp-remote https://merge.mov/api/mcp
```

3. Restart Codex, then run `/mcp` — a browser window will open for you to log in
4. Authentication is handled automatically via OAuth — no API keys or environment variables needed

## Skill

### `merge-movies` — Create & update movies

Make a video from a commit range, a branch, a feature, an architecture, or any story you describe, or change one you already have.

## How It Works

Codex writes scenes as code, looks at real rendered frames, fixes what is wrong, and renders the MP4. The skill is thin: current guidance comes from the server (`get_guide`), so it improves without reinstalling.

View your movies at [merge.mov](https://merge.mov).

## License

MIT
