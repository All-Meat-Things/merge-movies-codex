---
name: merge-movies
description: Create and update code walkthrough movies using merge.mov. Use when the user wants to make a new movie from code changes or modify an existing one.
metadata:
  short-description: Create & edit merge.mov walkthrough movies
---

# Merge Movies

Make and edit videos with merge.mov: about a change, a feature, a system, a product, or anything the user wants to tell.

The `merge-movies` MCP server does the work, and it also carries the current instructions. Call `get_guide("workflow")` first and follow it; it names the other guides to read. Prefer what the guides say over anything you remember about this tool.

## Setup

If the `merge-movies` server is not listed under `/mcp`, or its calls fail because it is not connected:

1. `codex mcp add merge-movies -- npx mcp-remote https://merge.mov/api/mcp`
2. Restart Codex and run `/mcp`. A browser window opens to sign in.

## Creating

Work out the subject: a commit range, uncommitted changes, a branch, a feature, the architecture, or a story the user describes. Read the real source files and show real material from them. Offer a choice of visual direction before building, unless the user already gave one.

## Updating

Find the movie with `list_movies`, look at it with `preview_movie`, then change the least that does the job: `patch_scene` for one scene, `set_movie_kit` for the look of all of them, `update_movie` without `scenes` for settings.

## Always

- Look at every scene with `preview_scene`, and at the whole with `preview_movie`, before reporting.
- Narration and AI clips cost the user money. Agree on the text or the price first.
- Finish with the studio link (`$MERGE_MOVIES_URL`, default `https://merge.mov`, plus `studioUrl`), and the rendered file if the user wants one.
