<h1 align="center">Lumen Storyboard</h1>

<p align="center">
  <a href="https://github.com/MohMan9/lumen-storyboard"><img src="https://img.shields.io/github/stars/MohMan9/lumen-storyboard?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/MohMan9/lumen-storyboard" alt="Last commit">
  <img src="https://img.shields.io/github/issues/MohMan9/lumen-storyboard" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/MohMan9/lumen-storyboard" alt="Top language">
</p>

<p align="center">A director-style agent skill for cinematic stills, storyboards, and video-generation prompts, with an HTML workspace.</p>

<p align="center">
  <img src="assets/fantasy-brand/fantasy-logo.png" alt="FANTASY logo" width="180">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

This repository mirrors **CINEMA DNA** (FANTASY / 梵想美学), an Agent Skill for cinematic image generation, storyboards, shot lists, AI directing, cinematography, and video-generation planning. It turns a story, a character, a location, or a reference image into cinematic stills and reusable video prompts, with a Chinese-first prompt format and an optional HTML workspace.

The skill handles creative decisions, prompt writing, and generation orchestration. Actual image or video generation is performed by whichever image or video backend your environment provides. The skill does not bundle models, API keys, or a video generation service.

## What it does

- Designs cinematic key frames: camera position, framing, character staging, light sources, and color.
- Plans storyboards as single frames, triptychs (three shots), or nine-shot sequences.
- Writes complete Chinese video prompts covering motion, camera movement, lighting, sound, and continuity.
- Checks continuity of characters, props, and spatial relationships across shots.
- Assembles already-generated shots into composite storyboard images.
- Builds a local HTML workspace for viewing storyboards and copying prompts.

## Features

| Area | What is included |
| --- | --- |
| Output modes | Single frame (1 shot), triptych (3 shots + vertical triptych), nine-shot (9 shots, 3 triptychs, 3×3 overview) |
| Aspect ratio | Default target of about 2.39:1 for each shot |
| Prompt format | Fixed nine-section Chinese template (scene, timeline, camera, performance, lighting, sound, limits, and related sections) |
| Prompt checking | `scripts/check_prompt_template.py` checks structure and language only, not video quality |
| Storyboard compositing | `scripts/compose_nine_shot_storyboard.py` (Python + Pillow) and `scripts/compose-nine-shot-storyboard.ps1` (PowerShell) |
| HTML workspace | `scripts/build_prompt_html.py` builds a workspace from a delivery manifest and TXT prompts |
| Rehearsal tool | Offline storyboard rehearsal page under `分镜预演台/` (labeled Beta upstream) |
| Video model focus | Prompts are primarily written for Seedance 2.5; other backends are adapted to their actual capabilities |
| Jimeng variant | A separate skill package under `jimeng/` with its own `SKILL.md` |
| Case study | A worked example under `cases/赛车短片实战案例/` |

## Quick start / Installation

The skill is invoked as `cinema-dna-21x9x3`. The upstream project documents installation through the skills CLI:

```bash
npx skills add dacnay816y62-hub/cinema-dna-21x9x3 --skill cinema-dna-21x9x3
```

Once installed, reference the skill in your assistant:

```text
使用 $cinema-dna-21x9x3。
把“清晨，一位旅人隔着车窗看见即将离开的家乡”设计成三个连续电影镜头。
先给完整中文提示词，写清导演构图、运镜、光线、胶片质感与镜头衔接。
```

To work from this mirror's files directly, clone the repository:

```bash
git clone https://github.com/MohMan9/lumen-storyboard.git
cd lumen-storyboard
```

For the storyboard compositing scripts, install the Python dependencies:

```bash
pip install -r scripts/requirements-storyboard.txt
```

## Usage

### Start with a triptych

```text
使用 $cinema-dna-21x9x3。
清晨的老公寓，一家人已经开始吃饭，一个人却迟迟没有入座。
生成三个连续镜头，暖色自然光，人物始终在做事。
三个镜头要有不同的观看位置，保留独立源图，再拼成纵向三联。
```

### Nine-shot storyboard

```text
使用 $cinema-dna-21x9x3，生成九镜故事板。
暴雨将至，村民准备收起露天戏台，一名演员仍坚持把最后一段演完。
先把故事因果和人物、服装、戏台位置锁定，再逐镜生成。
交付九张独立镜头、三组三联和一张 3×3 总览。
```

### Prompts only

```text
使用 $cinema-dna-21x9x3。
设计一组雨中赛车的三联镜头，强调速度、视线阻挡和赛场压力。
只给精简的中文镜头说明与完整中文提示词，不生成图片。
```

### Build the HTML workspace

Given a task folder with a delivery manifest (`交付清单.json`) and its TXT prompts:

```bash
python scripts/build_prompt_html.py 任务目录/交付清单.json
```

The manifest format and path rules are described in `references/delivery-contract.md`. Open the generated HTML file in a browser. Share the complete task folder, not just the HTML file.

### Check a prompt file

```bash
python scripts/check_prompt_template.py <your-prompt>.txt
```

The checker reports missing or empty sections, leftover placeholders, and non-Chinese body text. It does not validate the generated video.

### Composite a nine-shot storyboard

Python (requires Pillow from the requirements file):

```bash
python scripts/compose_nine_shot_storyboard.py
```

PowerShell (Windows):

```powershell
.\scripts\compose-nine-shot-storyboard.ps1
```

The Chinese run instructions are in `references/九镜拼版使用说明.md`.

### Rehearsal tool

Open `分镜预演台/分镜预演台.html` in a local browser. The page is an offline tool; viewing its source on GitHub does not run the application. Its own instructions are in `分镜预演台/README.md`.

### Example output

The `examples/` folder contains triptych images produced for the skill:

![Apartment family table triptych](examples/apartment-family-table-triptych.jpg)

## Configuration

This repository does not define a configuration file. Behavior is controlled through the prompt you give the skill and the delivery manifest used by the HTML workspace. Backend choice (image or video) follows whatever your environment provides. The design-and-delivery rules are documented in `SKILL.md` and the files under `references/`.

## Project structure

```text
.
├── SKILL.md                     # Skill rules (entry point for the agent)
├── README_EN.md                 # English guide from upstream
├── agents/openai.yaml           # Agent configuration
├── assets/
│   ├── fantasy-brand/           # Logo and brand specification
│   ├── prompt-workspace/        # HTML workspace template
│   ├── prompt-templates/        # Blank full video prompt template
│   └── storyboard-rehearsal/    # Rehearsal tool source (CSS, JS, template)
├── cases/
│   └── 赛车短片实战案例/          # Racing short film case study
├── examples/                    # Triptych images and sample workspace files
├── jimeng/                      # Jimeng variant of the skill
├── references/                  # Specifications, protocols, and testing notes
├── scripts/                     # Builders, checkers, compositors, and tests
├── tests/                       # Regression case list
├── 分镜预演台/                    # Rehearsal tool entry page and docs
└── .github/workflows/storyboard.yml
```

## Development

- Skill rules live in `SKILL.md`; detailed protocols are in `references/`.
- Scripts in `scripts/` use Python. Tests follow the `test_*.py` naming pattern.
- For how the tests are meant to be run, see `references/testing.md`.
- Regression cases are listed in `tests/regression-cases.txt`.
- A GitHub Actions workflow is included at `.github/workflows/storyboard.yml`.

Typical loop:

```bash
pip install -r scripts/requirements-storyboard.txt
python scripts/check_prompt_template.py <prompt-file>.txt
python scripts/build_prompt_html.py <task-folder>/交付清单.json
```

## Contributing

Contributions are welcome. To propose a change:

```bash
git checkout -b my-change
# edit files
git add -A
git commit -m "Describe the change"
git push origin my-change
```

Then open a pull request against `MohMan9/lumen-storyboard` on GitHub. Keep prompt examples in Chinese, follow the fixed nine-section template, and run the checker on any prompt files you change.

## License

No license file is included in this repository. Check the upstream project for its licensing terms before reuse.

## Provenance and credits

This repository is a mirror of [dacnay816y62-hub/cinema-dna-21x9x3](https://github.com/dacnay816y62-hub/cinema-dna-21x9x3), the CINEMA DNA project by FANTASY / 梵想美学. The original authors created the skill, the prompt templates, the rehearsal tool, the racing case study, and the FANTASY brand assets. Please credit them when you reuse this material, and use the original repository for installation and version updates.

The git history in this repository has been re-authored to the owner of this mirror, MohMan9. The content reflects the upstream project as documented at the time it was copied.
