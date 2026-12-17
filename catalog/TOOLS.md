# Curated tools catalog

Initial shortlist. Links point to upstream projects; they are not forks or installed packages.

## Design Lab

| Project | Use | Notes |
|---|---|---|
| [shadcn/ui](https://github.com/shadcn-ui/ui) | Accessible, composable UI components | Strong base for web-app interfaces |
| [React Bits](https://github.com/DavidHDev/react-bits) | Animated React components and backgrounds | Use selectively; avoid visual clutter |
| [Magic UI](https://github.com/magicuidesign/magicui) | Motion-oriented UI components | Evaluate component quality and license before production |

## Music Lab

| Project | Use | Notes |
|---|---|---|
| [ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5) | Local AI music generation | Verify GPU VRAM, model license and current install guide |
| [Remiqora](https://github.com/inikolax/remiqora) | Local AI music workspace and multitrack workflows | Evaluate project maturity and supported models |
| [StemForge](https://github.com/tsondo/stemforge) | Stem separation and remix-oriented workflows | Validate dependencies and audio quality on sample tracks |

## Animation Lab

| Project | Use | Notes |
|---|---|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Node-based image/video generation workflows | Core workflow orchestrator; extensions require security review |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Text/image-to-video and animation | Model choice and VRAM requirements are configuration-dependent |
| [Blender](https://github.com/blender/blender) | 3D modelling, animation and rendering | Broad production tool; separate learning/setup track |
| [Remotion](https://github.com/remotion-dev/remotion) | Programmatic video creation with React | Useful for music visualizers and templated shorts |

## Code Lab

| Project | Use | Notes |
|---|---|---|
| [OpenHands](https://github.com/OpenHands/OpenHands) | AI software-development agent platform | Review execution sandbox and permissions |
| [Cline](https://github.com/cline/cline) | IDE coding agent | Keep human approval for terminal and file changes |
| [Aider](https://github.com/Aider-AI/aider) | Terminal pair-programming agent | Git-centric workflow; review every diff |

## Selection rules

- Prefer active upstream maintenance and clear issue/PR activity.
- Check repository license **and** model/dataset/weight licenses independently.
- Verify OS, GPU/VRAM, RAM, storage, Python/Node versions and external services.
- Test on a disposable project before connecting production credentials.
- Do not store API keys, tokens, private VPN configs or user data in this repository.

## Status vocabulary

- **Catalogued** — added to this list only.
- **Evaluated** — license, maintenance and requirements reviewed.
- **Tested** — installation and a representative task completed.
- **Integrated** — wired into a documented workflow.
- **Deployed** — running in a real environment with monitoring and rollback.

Current status of all entries: **Catalogued**. No installations or upstream forks are claimed.
