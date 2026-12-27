# Mingzhen Zhuang

[Repositories](https://github.com/Latias94?tab=repositories) · [Crates.io](https://crates.io/users/Latias94) · [Blog (Chinese)](https://frankorz.com/) · [Patreon](https://www.patreon.com/cw/Latias94) · [Afdian (爱发电)](https://afdian.com/a/Latias94) · Shenzhen, China

I am a game developer with 7+ years of professional experience. Most of my open-source work is written in Rust and sits at the intersection of native UI, graphics, deterministic simulation, game infrastructure, and developer tools.

I prefer libraries that stay headless and renderer-agnostic, keep boundaries explicit, and remain useful before they become polished products.

## Start here

- **[merman](https://github.com/Latias94/merman)** — Parity-focused, browser-independent Mermaid in Rust across 35 diagram families (parsing, layout, SVG/raster/PDF/terminal output, diagnostics, LSP, WebAssembly, npm, PyPI, Flutter, and Typst).
  [Playground](https://frankorz.com/merman/) · [Crates.io](https://crates.io/crates/merman) · [Docs](https://docs.rs/merman)

- **[dear-imgui-rs](https://github.com/Latias94/dear-imgui-rs)** — Rust bindings ecosystem for Dear ImGui with docking, WGPU / Vulkan / OpenGL / SDL3 / Bevy backends, and editor extensions (ImPlot, ImPlot3D, ImGuizmo, ImNodes, node editor, code editor, file browser, test engine, and reflection UI).
  [Crates.io](https://crates.io/crates/dear-imgui-rs) · [Docs](https://docs.rs/dear-imgui-rs)

- **[Fret](https://github.com/fret-ui/fret)** — Hostless, data-driven retained UI framework in pure Rust for game HUDs, 3D workbenches, and desktop tools. Author UI in `.fret` and record directly into an existing `wgpu::RenderPass`, rasterize via `fret-cpu`, or bridge through C99 / Bevy—with zero scripting VM and zero JIT.
  [Website](https://fret-ui.dev) · [WebGPU Playground](https://fret-ui.dev/demos/playground/)

- **[Nara](https://github.com/Latias94/nara)** — Open-source Rust 2D/3D game engine (`bevy_ecs` + WGPU) for desktop and WebGPU with stylized PBR and painterly rendering, deterministic RON scenes, and a lightweight editor. Also serves as the proving ground connecting `fret`, `dockspace`, `dopesheet`, `tex-packer`, and `baozi`.
  [Gallery](https://frankorz.com/nara/)

## Ecosystem

### Simulation, physics, and animation

| Project | What it does | Links |
| --- | --- | --- |
| **[baryx](https://github.com/Latias94/baryx)** (+ **[verim](https://crates.io/crates/verim)**) | Deterministic pure-Rust 2D/3D rigid-body & soft-body physics (`no_std`, wide SIMD, CoW rollback, character/vehicle/ragdoll/VHACD). Ships standalone zero-dep bit-exact math & SIMD crate **`verim`**. | [Playground](https://frankorz.com/baryx/showcase/playground/) · [Docs](https://frankorz.com/baryx/) · [Crates.io](https://crates.io/crates/baryx) |
| **[prepose](https://github.com/Latias94/prepose)** | Deterministic `no_std`, `#![forbid(unsafe_code)]` skeletal animation frontend: offline compression (`prepose-cook`), `AoSoA<8>` SIMD blending, root motion, WGSL compute, and fast-path FK. | [Sandbox](https://frankorz.com/prepose/sandbox/) · [Docs](https://frankorz.com/prepose/) · [Crates.io](https://crates.io/crates/prepose) |
| **[afterpose](https://github.com/Latias94/afterpose)** | Deterministic `no_std` skeletal pose post-processing: inertialization, IK (Two-Bone/Aim/FABRIK/CCD), foot-planting, spring bone, humanoid retargeting, and motion matching. | [Docs & Sandbox](https://frankorz.com/afterpose/) · [Crates.io](https://crates.io/crates/afterpose) |
| **[dopesheet](https://github.com/Latias94/dopesheet)** | Pure-Rust `no_std` zero-allocation headless nonlinear timeline sequencer, dope sheet, and F-Curve engine (`egui`, `dear-imgui`, C99 FFI, WASM). | [Docs](https://docs.rs/dopesheet) · [Crates.io](https://crates.io/crates/dopesheet) |
| **[spine2d](https://github.com/Latias94/spine2d)** | Unofficial pure-Rust (`#![forbid(unsafe_code)]`) Spine 4.3 skeletal runtime for `wgpu`, Bevy, and WebGPU/WebGL2. | [Web Demo](https://frankorz.com/spine2d/) · [Crates.io](https://crates.io/crates/spine2d) |
| **[boxdd](https://github.com/Latias94/boxdd)** / **[boxddd](https://github.com/Latias94/boxddd)** | Safe Rust bindings and Bevy integrations for Box2D v3 (2D) and Box3D (3D). | [boxdd](https://frankorz.com/boxdd/) · [boxddd](https://frankorz.com/boxddd/) |

### UI and editor infrastructure

| Project | What it does | Links |
| --- | --- | --- |
| **[dockspace](https://github.com/Latias94/dockspace)** | Renderer-neutral docking layout, constraint solver, gesture, and multiview engine (`gpui 0.3`, `gpui-kit`, `egui`, `ratatui`). | [Docs](https://frankorz.com/dockspace/) · [Crates.io](https://crates.io/crates/dockspace) |
| **[jellyflow](https://github.com/Latias94/jellyflow)** | Renderer-agnostic spatial graph canvas, visual research workspace, mindmap, matrix, timeline, and node-graph engine (`gpui 0.3`, `gpui-kit`, `egui`, WASM). | [WASM Demo](https://frankorz.com/jellyflow/demo/#research) · [Docs](https://frankorz.com/jellyflow/) · [Crates.io](https://crates.io/crates/jellyflow) |
| **[gridloom](https://github.com/Latias94/gridloom)** | Pure-Rust `no_std`, `#![forbid(unsafe_code)]` headless Data Grid and TreeGrid engine (sub-pixel axes, 3-pane pinning, 2D selection, transactional editing). | [Docs](https://docs.rs/gridloom) · [Crates.io](https://crates.io/crates/gridloom) |
| **[mdstream](https://github.com/Latias94/mdstream)** | Local-first, container-aware streaming Markdown engine with stable node identity and exact CommonMark/GFM convergence for LLM UIs. | [Docs](https://docs.rs/mdstream) · [Crates.io](https://crates.io/crates/mdstream) |

### 3D assets and graphics tooling

| Project | What it does | Links |
| --- | --- | --- |
| **[baozi](https://github.com/Latias94/baozi)** | Pure-Rust (`#![forbid(unsafe_code)]`) 3D asset preprocessing, procedural `.bzi` modeling, SimReady physics, and diagnostics across glTF/USD/FBX/COLLADA/3MF/URDF/MuJoCo (Rust / Python / WASM). | [Website](https://frankorz.com/baozi/) · [Crates.io](https://crates.io/crates/baozi) |
| **[tex-packer](https://github.com/Latias94/tex-packer)** | Deterministic GPU-aware PBR texture atlas compiler, `no_std` 2D layout kernel, dynamic runtime GPU atlas, CLI, and desktop Inspector. | [Docs](https://docs.rs/tex-packer-core) · [Crates.io](https://crates.io/crates/tex-packer-core) |
| **[unity-asset](https://github.com/Latias94/unity-asset)** | Rust SDK, CLI, local search daemon, and Unity Editor UPM client for inspecting, decoding, and losslessly editing Unity YAML and binary assets. | [Docs](https://docs.rs/unity-asset) · [Crates.io](https://crates.io/crates/unity-asset) |
| **[asset-importer](https://github.com/Latias94/asset-importer)** | Safe high-level Rust bindings for Assimp v6 (3D asset import/export). | [Docs](https://docs.rs/asset-importer) · [Crates.io](https://crates.io/crates/asset-importer) |
| **[renderdog](https://github.com/Latias94/renderdog)** | RenderDoc in-app API wrapper, automation helpers, and MCP server for graphics debugging. | [Docs](https://docs.rs/renderdog) · [Crates.io](https://crates.io/crates/renderdog) |

### AI and developer tools

| Project | What it does | Links |
| --- | --- | --- |
| **[siumai](https://github.com/YumchaLabs/siumai)** | Provider-faithful AI SDK and agent runtime for Rust across 8 portable model-family contracts, with MCP client sessions and server gateway codecs. | [Docs](https://docs.rs/siumai) · [Crates.io](https://crates.io/crates/siumai) |
| **[jsonrepair](https://github.com/Latias94/jsonrepair)** | Fast, low-dependency Rust library, CLI, and Python/C bindings for repairing malformed JSON (streaming & writer APIs). | [Docs](https://docs.rs/jsonrepair) · [Crates.io](https://crates.io/crates/jsonrepair) |

## How I work

AI is part of my development workflow for exploration, tests, documentation, and repetitive implementation. Architecture, priorities, tradeoffs, maintainability, and product taste still require human judgment.

My game-development background shapes the problems I choose: editor workflows, rendering, deterministic runtimes, content pipelines, debugging, and the tools that connect them.

## Support

All sponsorships are voluntary and greatly appreciated. If my open-source work is useful to you, you can support ongoing development on [Patreon](https://www.patreon.com/cw/Latias94) or [Afdian (爱发电)](https://afdian.com/a/Latias94).
