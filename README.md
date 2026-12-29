<h1 align="center">spatial-cv</h1>

<p align="center">
  <a href="https://github.com/jojomarkt221-ops/spatial-cv"><img src="https://img.shields.io/github/stars/jojomarkt221-ops/spatial-cv?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/jojomarkt221-ops/spatial-cv/commits"><img src="https://img.shields.io/github/last-commit/jojomarkt221-ops/spatial-cv" alt="Last commit"></a>
  <a href="https://github.com/jojomarkt221-ops/spatial-cv/issues"><img src="https://img.shields.io/github/issues/jojomarkt221-ops/spatial-cv" alt="Open issues"></a>
  <img src="https://img.shields.io/badge/language-TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
</p>

<p align="center">
  A scrolling personal 3D resume built with React Three Fiber, where the scroll position drives the camera through a 3D scene.
</p>

<p align="center">
  <img src="docs/preview.jpg" alt="首屏预览：滚动驱动的 3D 人物模型与 About 文案" width="800">
</p>

## Table of contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Replacing the 3D model](#replacing-the-3d-model)
- [How it works](#how-it-works)
- [Deployment](#deployment)
- [Project structure](#project-structure)
- [Tutorials](#tutorials)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

`spatial-cv` is a single-page web app that presents a personal resume as a 3D scene. A fixed 3D background shows a character model whose camera moves as the visitor scrolls, while a scrollable HTML layer on top carries the content: About, a resume timeline, and a works gallery.

The project is a fork-style mirror of [dayinji/sen-3d-resume](https://github.com/dayinji/sen-3d-resume). It is a pure front-end app with no backend, no database, and no API keys. `npm run build` produces a static `dist/` folder that can be hosted anywhere.

## What it does

- Renders a fixed 3D background (`web/src/scene/Scene.tsx`) that loads `public/models/me.glb`.
- Plays the camera animation baked into the glb, with the scroll position scrubbing the timeline.
- Layers scrollable HTML sections over the scene: About, then the resume timeline, then the works gallery.
- Moves the camera to a focus anchor for each resume entry as the reader reaches it.
- Produces a static build with relative asset paths, so it can run from a subdirectory.

## Features

| Feature | Description |
| --- | --- |
| Scroll-driven camera | The camera path comes from the glb `CameraAction` clip and is scrubbed by scrolling. |
| Auto focus | Depth of field focuses on the anchor for the current section. |
| Eye tracking | The model's eyes follow the mouse cursor. |
| Post-processing | `EffectComposer` chain: DepthOfField, Bloom, and SMAA. |
| Film noise overlay | `NoiseOverlay` adds a grain layer on top of the scene. |
| Loading screen | `LoadingScreen` covers the page until the model has loaded. |
| Works gallery | Gallery with detail modal; detail bodies are written as markdown files. |
| Data-driven content | Resume and works content live in data files, not in 3D code. |
| Dynamic timeline length | Adding a resume entry adds a focus node and its frame range automatically. |
| Environment lighting | IBL from `public/textures/env.hdr`. |
| Static deployment | No backend or router. A GitHub Actions workflow publishes to GitHub Pages on push to `main`. |

## Quick start

### Prerequisites

- Node.js 20 or newer (ESLint 10 requires it).
- npm.
- git.

### Install and run

The front-end app lives entirely in `web/`. All npm commands run from that directory.

```bash
git clone https://github.com/jojomarkt221-ops/spatial-cv.git
cd spatial-cv/web
npm install
npm run dev
```

The dev server runs at `http://localhost:5173`.

## Usage

Run these from the `web/` directory:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the dev server at `http://localhost:5173`. |
| `npm run build` | Type-check and bundle. Output goes to `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm run typecheck` | Type-check only (`tsc -b`). |
| `npm run lint` | Run ESLint. |

```bash
cd web
npm run build
npm run preview
```

## Configuration

There is no configuration file or settings panel. Tunable values are plain constants at the top of each component. Edit the value and rerun the dev server.

| What to change | Where |
| --- | --- |
| Hero About copy | `COPY` in `web/src/App.tsx` |
| Resume entries (education, experience, clients, social links) | `web/src/ui/Resume.tsx` |
| Works sections and items | `web/src/data/works.ts` |
| Detail body for one work | `web/src/content/works/<slug>.md` (frontmatter plus markdown; format in `web/src/data/workDocs.ts`, example in `web/src/content/works/example.md`) |
| Number of resume entries and camera stops | `FOCUS_POINTS` in `web/src/data/focusPoints.ts`, kept in sync with the entries in `Resume.tsx` |
| Lights, depth of field, bloom, background gradient, character position | Constants at the top of each component in `web/src/scene/Scene.tsx` |
| Character model | `web/public/models/me.glb` (see [Replacing the 3D model](#replacing-the-3d-model)) |

Works detail pages use a `slug` on each item in `works.ts`. A work without a matching `.md` file shows a shared placeholder. The placeholder text is set by `detailPlaceholder`, `phImageLabel`, and `phButtonLabel` in `works.ts`.

## Replacing the 3D model

To use your own character, replace `web/public/models/me.glb`. The editable source is [`blender/sen.blend`](blender/sen.blend): edit it in Blender, export a glb, and overwrite the file. You can also rewrite `web/src/scene/Scene.tsx` to use a different scene.

The code finds the following objects by name in the glb. If one is missing, the matching feature stops working.

| Required in the glb | Purpose | If missing |
| --- | --- | --- |
| Camera and an animation clip named `CameraAction` | Scroll-driven camera path. Total frame count is read from the clip at runtime at 24 fps. | No camera movement; the effect is lost. |
| `focus-start` (or `focus-0`) | Empty object used as the hero focus anchor. Both names are accepted. | Automatic focus on the first screen does not work. |
| One empty object per resume entry | Timeline focus anchors, listed in order in `FOCUS_POINTS`. The count is dynamic. | That node does not focus correctly. |
| `focus-works` | Empty object for the works section. Optional. | Reuses the last timeline anchor. |
| Any mesh whose name contains `eye` | Eyes that follow the cursor. | Eyes do not move. |

## How it works

The app is a single-page React app with no routing. The entry chain is `index.html` → `web/src/main.tsx` → `web/src/App.tsx`. `App.tsx` mounts one fixed `<Canvas>` for the 3D background and a scrollable HTML overlay on top.

- **3D background:** `Scene.tsx` loads the glb, splits the camera animation into five scroll-scrubbed segments, and adds auto-focus depth of field and eye tracking. Lighting comes from `Env.tsx`.
- **Scroll content:** Hero (About, inside `App.tsx`), then `Resume.tsx` (timeline), then `Works.tsx` (gallery and detail modal).
- **Overlays:** `LoadingScreen`, `NoiseOverlay`, the scroll-darkening effect, the frosted right rail, and the hero picture frame (all in `App.tsx`).
- **State:** `web/src/store.ts` uses zustand.

The camera stays in sync with the timeline through frame conventions in the glb's `CameraAction` clip (24 fps):

```
frame 0                                                         last frame
  |        |        |        |        |        |                    |
focus-0  focus-1  focus-2  focus-3  focus-4  focus-5  ...  ...  focus-works
hero     |-- 50 frames --| each timeline node is 50 frames apart  tail = works (any length)
```

The timeline length is defined in one place:

```ts
// web/src/data/focusPoints.ts
export const FOCUS_POINTS = ['focus-1', 'focus-2', 'focus-3', 'focus-4', 'focus-5'] as const
export const FRAMES_PER_NODE = 50
```

To add or remove a resume entry, change `FOCUS_POINTS` and the entries in `Resume.tsx`. Node count and frame ranges follow from those.

## Deployment

```bash
cd web
npm run build
```

`web/vite.config.ts` sets `base: './'`, so all asset paths are relative. The `dist/` folder can be opened directly, or placed in any subdirectory. Runtime public assets are resolved with `import.meta.env.BASE_URL`.

To deploy, upload `dist/` to any static host. The repository includes [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which publishes to GitHub Pages on every push to `main`. Tutorials for GitHub Pages and Cloudflare Pages are listed in [Tutorials](#tutorials).

## Project structure

Top-level layout:

| Path | Contents |
| --- | --- |
| [`web/`](web) | Front-end app (React Three Fiber and TypeScript). All code conventions live here. |
| [`blender/`](blender) | Scene source file `sen.blend` (character, camera animation, focus anchors). |
| [`tutor/`](tutor) | Step-by-step guides for deployment, stickers, eye tracking, and model export. |
| [`docs/`](docs) | Preview image used in this README. |
| [`CLAUDE.md`](CLAUDE.md), [`AGENTS.md`](AGENTS.md) | Collaboration notes for AI coding assistants. |
| [`LICENSE`](LICENSE), [`NOTICE`](NOTICE) | License and content notice. |

<details>
<summary>Full layout of <code>web/</code></summary>

```
web/
  src/
    App.tsx              Canvas, scroll content, hero About, loading and overlays
    main.tsx             Entry point
    store.ts             Global interaction state (zustand)
    data/
      works.ts           Works sections and items
      workDocs.ts        Build-time inlining of content/works/*.md with frontmatter parsing
      focusPoints.ts     Timeline focus anchor list (single source of truth for entry count)
    content/works/       Work detail markdown, including example.md template
    scene/
      Scene.tsx          3D scene: glb character, camera animation, scroll and eye tracking
      Env.tsx            Environment lighting (IBL) from env.hdr
    ui/
      Resume.tsx         Resume timeline (contains personal data)
      Works.tsx          Works gallery and detail modal
      LoadingScreen.tsx, NoiseOverlay.tsx, SocialIcons.tsx, ZooopLogo.tsx
  public/
    models/  fonts/  images/  textures/   Static assets
    works/covers/                          Section cover images
  scripts/compress-media.sh                ffmpeg script that compresses images and video in place
```

</details>

## Tutorials

Guides in [`tutor/`](tutor):

| Tutorial | Topic |
| --- | --- |
| [Deploy to GitHub Pages](tutor/部署教程/1-部署到-GitHub-Pages.md) | Publish the build to GitHub Pages. |
| [Deploy to Cloudflare Pages](tutor/部署教程/2-部署到-Cloudflare-Pages.md) | Publish the build to Cloudflare Pages. |
| [Process a model with intro3d](tutor/intro3d处理模型教程/intro3d处理模型教程.md) | Arrange the model and camera in a browser and export `me.glb`. |
| [Eye tracking](tutor/眼球教程/

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/jojomarkt221-ops/spatial-cv"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="jojomarkt221-ops/spatial-cv star, fork and clone history" src="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/jojomarkt221-ops/spatial-cv"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="jojomarkt221-ops/spatial-cv sponsor" src="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/jojomarkt221-ops/spatial-cv/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
