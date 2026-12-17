# ALFRED AI LAB

A curated, modular workspace for creative production, AI-assisted development, music, animation, and digital products.

## Labs

| Lab | Purpose | Starting points |
|---|---|---|
| Design Lab | UI systems, components, motion and visual direction | [shadcn/ui](https://github.com/shadcn-ui/ui), [React Bits](https://github.com/DavidHDev/react-bits), [Magic UI](https://github.com/magicuidesign/magicui) |
| Music Lab | AI music generation, stem workflows and remix tooling | [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5), [Remiqora](https://github.com/inikolax/remiqora), [StemForge](https://github.com/tsondo/stemforge) |
| Animation Lab | AI image/video workflows, 3D and programmatic video | [ComfyUI](https://github.com/Comfy-Org/ComfyUI), [Wan2.2](https://github.com/Wan-Video/Wan2.2), [Blender](https://github.com/blender/blender), [Remotion](https://github.com/remotion-dev/remotion) |
| Code Lab | Coding agents and developer automation | [OpenHands](https://github.com/OpenHands/OpenHands), [Cline](https://github.com/cline/cline), [Aider](https://github.com/Aider-AI/aider) |

## Repository structure

- `catalog/` — curated upstream projects and evaluation notes.
- `docs/` — architecture, setup and operating guides.
- `projects/obsidian/` — product workspace for the Obsidian VPN.
- `projects/nxghtking/` — music and creator workflow workspace.
- `workflows/` — repeatable production and development workflows.

## Important status note

This repository is a **curated control center**, not a bundle of the upstream software. The projects listed here remain maintained by their original authors. No upstream source code has been copied or installed by this initial setup. Each tool must be evaluated for license, hardware requirements, security, and setup before deployment.

## Principles

1. Prefer official upstream repositories and documentation.
2. Check license and model-weight terms separately.
3. Do not run untrusted install scripts blindly.
4. Keep secrets, API keys, tokens and VPN credentials out of Git.
5. Record tested versions and reproducible setup steps.
