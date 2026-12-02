# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is an Obsidian vault (Markdown notes), not a code project. There is no build, lint, or test tooling. It is not a git repository; Obsidian Sync is enabled (`.obsidian/core-plugins.json`), so edits to files here propagate to the user's other devices.

The vault is currently fresh: it holds only the default `Welcome.md`. Update this file once a folder structure or note conventions emerge.

## Working with notes

- Notes are plain `.md` files. Use Obsidian syntax: wikilinks `[[Note Name]]` (filename without `.md`), `[[Note#Heading]]`, embeds `![[Note]]`, and `#tags`.
- Note metadata goes in YAML frontmatter (the Properties core plugin is enabled).
- When renaming or moving a note, update every `[[wikilink]]` that points to it; Obsidian only does this automatically when the rename happens inside the app.
- Enabled core plugins that create files: Daily notes, Templates, Canvas (`.canvas`, JSON), Bases (`.base`). Their folder and template settings are still at defaults.
- Do not edit `.obsidian/` (app settings and workspace state) unless asked; `workspace.json` is rewritten by the app constantly.
