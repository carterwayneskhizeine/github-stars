# SleepyZone Character Studio

**English** | [简体中文](README.zh-CN.md)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/G4F32C69BJ)

SleepyZone Character Studio (角色工坊) is a local-first character design workbench for DeepSeek Harness. It runs in the sidebar and turns a character idea into a reusable reference package: **reference images → character card → asset library → character render**. All data stays on disk as JSON and images, so other tools can read the library directly.

![Reference images to character card to asset library to character render](docs/images/workflow.svg)

## Card templates

Choose a template when generating a character card. Hover a template in the UI to see its layout.

| Classic | Studio | Lineup | Outfit reference |
| --- | --- | --- | --- |
| <img src="docs/images/card-classic.jpg" width="290" alt="Classic character card template" /> | <img src="docs/images/card-studio.jpg" width="290" alt="Studio four-panel character card template" /> | <img src="docs/images/card-lineup.jpg" width="290" alt="White lineup character card template" /> | *(no sample preview yet)* |
| **Classic setting sheet**<br>4:3 · profile header, full-body views, head studies, details | **Studio four-panel**<br>3:2 · close-up on the left, front / side / back full-body views, gray studio | **White lineup**<br>16:9 · front / side / back full-body + three head angles, white background | **Outfit reference**<br>3:2 · three views + outfit breakdown + palette; uses the reference outfit |

**Outfit reference** (new) — 3:2 · three full-body views wearing the outfit from the references, plus an outfit breakdown: ghost-mannequin top front/back, collar/bow/cuff/skirt/legwear close-ups, a standalone pair of shoes, fabric details, and a 4–6 swatch color palette. It uses concise module labels and skips the body-proportion, skin-detail and expression grids. Unlike Classic, Studio and Lineup, it keeps the complete outfit from the references instead of the classic character-card outfit. Sample cards use a synthetic demo character generated locally with Codex.

## A look inside

### Asset library

<img src="docs/images/asset-library.jpg" width="820" alt="Asset library with hair, outfit, shoe, and pose assets" />

Parse multiple reference images of one character, review the four extracted asset types, and generate white-background assets. Hair, outfit, shoe, and pose live in separate JSON indexes with searchable tags.

### Character render

<img src="docs/images/character-render.jpg" width="320" alt="3:4 character render" />

A 3:4 render composed from a character card, outfit, pose, and scene notes. The character card (or uploaded image) and every selected asset image are attached as references; asset references guide design details without being treated as a second person. The demo character is synthetic and generated locally with Codex.

### 360° character demo

[Download the V4-A.6 demo (ZIP)](https://github.com/sleepy-zone/sleepy-character-lab/raw/refs/heads/main/research/demo/Ivory-360.zip) · [Preview the orbit and read the research notes](research/README.md)

Unzip the download and open `Ivory-360.html` in a browser. Drag to rotate, or play the 384-frame orbit at full, half or quarter speed. Zoom in to inspect the face and shoes. The demo runs offline without installing the plugin.

## Features

- **Character cards**: manage a character list; two-step creation (reference images → profile + generate); multiple reference images of the same character; Codex profile autofill with region-aware names that avoid existing names; four card templates with hover layout previews.
- **Asset library**: parse hair, outfit, shoe, and pose from multiple reference images of the same character; the first image is the primary pose reference; generate white-background assets and store them with JSON indexes; outfits include shoes by default, and a selected shoe can replace the outfit's shoes.
- **Character renders**: start from a character card or an uploaded image, combine hair / outfit / shoe / pose assets with scene notes, and generate a 3:4 single-character image. Selected asset images are attached as image references, not just text. Recent renders are kept.
- **Local-first**: no telemetry, no author-hosted server. Generated images and metadata stay in your local library; generation uses your local Codex CLI.
  The optional **External pose library** panel connects to AI Pose Database's MCP server after a one-time paste of the MCP token value (not the login password, and without a `Bearer` prefix), lets you search and preview poses, and imports a chosen pose as a pose reference. The user does not need to type pose IDs or fields; share codes are generated automatically.
- **Bilingual UI**: follows the DSH Language setting (`Settings → General → Language`). Chinese and English are supported and switch live; other DSH languages fall back to English. Generation prompts and analysis output follow the same language; user-entered content is not translated.
- **Persistent workspace**: current tab, character, editor step, asset drafts, render selections, and in-flight generations survive switching to another DSH main panel or session; returning to the studio restores them. A full page reload or DSH restart resets this in-memory workspace state.
  The top-right refresh button reloads `library.json` and the asset indexes from disk, so changes written by external agents/skills appear without switching panels.

## Requirements

- DeepSeek Harness Desktop 0.3.0-rc.1 or newer
- Codex CLI installed and logged in, with `codex` on `PATH`
- Developed mainly on macOS; Windows and Linux are untested

## Install

This is a local DSH bundle, not a standalone web app.

1. Clone or download this directory.
2. Open DSH → **Plugins** → **Add plugin**, and choose this directory.
3. Restart or reload DSH.
4. Open **Character Studio** in the sidebar.

The plugin loads through `dsh.bundle` and `dsh.client` in `package.json`; there is no build step.

### Install from Git

The repository is public. You can ask a DSH agent to run `plugin_manager install_bundle` with:

```text
git+https://github.com/sleepy-zone/sleepy-character-lab.git#<full commit>
```

Use a full commit; branches and tags are not auto-updated. Restart DSH after installation.

No npm publish is required. `"private": true` only prevents an npm release; it does not affect Git installation. A marketplace listing would still need a registered Git source or a published npm package.

## Quick start

1. **Character card**: create a character → upload, paste, or Codex-generate multiple reference images of the same character → fill the profile or run **Codex autofill** → choose a card template → generate the card.
2. **Asset library**: add multiple reference images of the same character (the first one is the pose reference; use **Set as primary** to change it) → analyze the four asset types → review descriptions and prompts → generate the asset images.
3. **Character render**: choose a character card (or upload an image) → pick an outfit (shoes are included) → optionally replace the shoes → add scene, lighting, and style notes → generate.

You can render from an uploaded image without a character card, or from text without assets. Every generation uses the local Codex CLI.

## Agent skill

The repository carries a tool-agnostic **SleepyZone Character Studio** method skill at [`skills/sleepy-character-studio`](skills/sleepy-character-studio/SKILL.md). It lives in the repo itself — no install, global symlink, or CLI is needed. An agent that can read files, inspect images, and generate images can use the same library and workflows as the plugin.

This is a **method, not an executor**. It describes how to read and safely update the local library, analyze references, complete profiles, make character cards, build asset entries, and produce renders using the agent's own vision and image-generation tools. It does not require a particular image backend, model, or command-line program.

The plugin config remains the source of truth for data settings:

- `libraryDir` (default `~/Documents/character-lab`)
- `maxUploadBytes`, `maxPromptChars`, `maxRecentRenders`, `thumbnailMaxSide`
- `allowRemoteImageFetch`, `allowLocalImagePaths`

The skill has no separate config file and does not set model/timeout/executor settings. Its `references/` includes the data model, workflows, prompt method, and validation checks; the repository's `prompts.js`, `assets.schema.json`, and `profile.schema.json` remain the canonical prompt/schema sources.

Agents can load the folder by its path. DSH's default project skill roots do not include a top-level `skills` folder; add this `skills` directory to the skill provider's custom skill directories if you want DSH automatic discovery.

## Configuration

Plugin configuration lives in the `config` of the matching row in your profile's `cordis.patch.yml`, or in this package's `cordis.patch.yml` defaults. Restart or reload the plugin after changes.

Common fields:

| Field | Default | Description |
| --- | --- | --- |
| `libraryDir` | `~/Documents/character-lab` | Character / asset library root |
| `codexCommand` | empty = auto-detect | Codex executable |
| `imageModel` | `gpt-6-sol` | Image generation model |
| `analysisModel` | `gpt-6-sol` | Analysis / profile model |
| `maxUploadBytes` | `20971520` (20 MiB) | Upload limit, shared by client and host |
| `imageTimeoutMs` | `240000` | Image generation timeout |
| `maxRecentRenders` | `8` | Number of recent renders shown |
| `allowRemoteImageFetch` | `true` | Allow fetching reference images from URLs |
| `allowLocalImagePaths` | `true` | Allow importing reference images from local paths |

See [cordis.patch.yml](cordis.patch.yml) and [docs/CONFIG-DESIGN.md](docs/CONFIG-DESIGN.md) for the full set. During development, `SCL_LIBRARY_DIR`, `CODEX_COMMAND`, and `CODEX_HOME` are still available as fallbacks.

## Data

```text
~/Documents/character-lab/
  library.json        # character cards + character render records
  images/             # cards, reference images, renders
  library/            # asset library
    hair/ outfit/ shoe/ pose/
    _sources/         # asset reference images
```

- Character library `schemaVersion: 3`; asset indexes `schemaVersion: 1`
- Images are stored as PNG / JPG / WebP; thumbnails are WebP
- Back up by copying the whole `character-lab` directory
- Change the location with `libraryDir`; format details are in [docs/DETAIL.md](docs/DETAIL.md)

## Development

There is no build step; edit the JS directly:

```bash
node --check index.js
node --check client.js
node --check settings.js
node --check prompts.js
```

Reload the plugin or refresh the DSH page after changes. Main files:

| File | Purpose |
| --- | --- |
| `index.js` | Host: local library, images, Codex calls, same-origin API |
| `client.js` | Browser: character list, two-step creation, asset library, character renders |
| `settings.js` | Plugin config defaults, validation, resolved settings |
| `prompts.js` | Prompts for cards, references, profile autofill, assets, renders |
| `profile.schema.json` | Profile autofill output schema |
| `assets.schema.json` | Asset analysis output schema |

Use a clean test library while developing; do not run generation against real character data. Issues and PRs are welcome; read [CONTRIBUTING.md](CONTRIBUTING.md) first. Do not commit user data, generated images, or third-party assets.

## Privacy & limits

- No telemetry and no author-hosted data collection.
- Prompts and reference images are sent to your local Codex CLI and its model service when you generate.
- The optional External pose library sends search/get requests to AI Pose Database's MCP server; the MCP token is stored in this browser's local storage and sent only to that configured endpoint.
- No API key is stored; generation uses your local Codex login.
- Adult characters only; no nudity, sexualization, or explicit content.
- Only use reference images you have the right to use.
- Reference images sent to Codex are downscaled to at most 1024px JPEG and compressed to under 160 KB (with further downscaling if needed) for reliable image input; the original files in the library are unchanged.
- Early-stage project: one current card per character; multiple reference images are supported; asset metadata is not editable after ingest; no cloud sync.

## License

This project is **source-available**, not an OSI open-source project:

- **Free** for personal, hobby, learning, research, evaluation, and other noncommercial use under [PolyForm Noncommercial 1.0.0](LICENSE).
- **Commercial use requires a separate license**: internal company tools, client work, paid products or content, SaaS, studio production, resale, and similar uses. See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).
- For commercial licensing, contact [@sleepy-zone](https://github.com/sleepy-zone) or open a `commercial-license` issue.

This project is not affiliated with DeepSeek or OpenAI / Codex.

---

**English** | [简体中文](README.zh-CN.md)
