# Mingzhen Zhuang

[Repositories](https://github.com/Latias94?tab=repositories) · [Blog (Chinese)](https://frankorz.com/) · [Patreon](https://www.patreon.com/cw/Latias94) · Shenzhen, China

I am a game developer with 7+ years of professional experience. Most of my open-source work is written in Rust and sits at the intersection of native UI, graphics and game infrastructure, and developer tools.

I prefer tools that expose their state, keep boundaries explicit, and remain useful before they become polished products.

## Start with merman

<p align="center">
  <a href="https://frankorz.com/merman/">
    <img src="./assets/readme/merman-showcase.webp" width="100%" alt="Architecture, mindmap, and Sankey diagrams rendered by merman">
  </a>
</p>

**[merman](https://github.com/Latias94/merman)** is a parity-focused, browser-independent implementation of Mermaid in Rust. It covers parsing, layout, SVG and raster rendering, terminal output, diagnostics, editor tooling, and web integrations.

[Playground](https://frankorz.com/merman/) · [Repository](https://github.com/Latias94/merman) · [Crates.io](https://crates.io/crates/merman) · [Documentation](https://docs.rs/merman)

## Featured projects

### [dear-imgui-rs](https://github.com/Latias94/dear-imgui-rs)

<p align="center">
  <a href="https://github.com/Latias94/dear-imgui-rs">
    <img src="./assets/readme/dear-imgui-showcase.webp" width="100%" alt="A Dear ImGui game-engine docking editor with smaller node-editor and ImPlot3D examples, running through dear-imgui-rs">
  </a>
</p>

A Rust bindings ecosystem for Dear ImGui with docking, WGPU, OpenGL, and Vulkan backends, plus editor-oriented extensions including ImPlot, ImGuizmo, ImNodes, node editors, file browsers, and reflection-based UI.

[Repository](https://github.com/Latias94/dear-imgui-rs) · [Crates.io](https://crates.io/crates/dear-imgui-rs) · [Documentation](https://docs.rs/dear-imgui-rs)

### [codex-helper](https://github.com/Latias94/codex-helper)

A local Codex CLI helper and proxy for provider routing, usage visibility, fallbacks, request inspection, and session recovery. Its terminal interface keeps routing decisions and token usage observable instead of hiding them behind configuration.

[Repository](https://github.com/Latias94/codex-helper) · [Install and usage](https://github.com/Latias94/codex-helper#readme)

## Currently building

<p align="center">
  <a href="https://github.com/fret-ui/fret">
    <img src="./assets/readme/fret-showcase.webp" width="100%" alt="Fret 3D studio workbench and dark desktop workspace rendered natively in pure Rust">
  </a>
</p>

**[Fret](https://github.com/fret-ui/fret)** is a hostless, data-driven retained UI framework in pure Rust for game HUDs, 3D workbenches, and desktop tools. Author UI in `.fret` and record directly into an existing `wgpu::RenderPass`, rasterize via `fret-cpu`, or bridge through its C99 ABI and Bevy integration—with zero scripting VM and zero JIT.

[Website](https://fret-ui.dev) · [WebGPU Playground](https://fret-ui.dev/demos/playground/) · [Repository](https://github.com/fret-ui/fret)

## More projects

### UI and editor infrastructure

- **[dockspace](https://github.com/Latias94/dockspace)** — renderer-neutral docking layout, constraint solver, gesture, and multiview engine for Rust editor UIs (`gpui 0.3`, `gpui-kit`, `egui`, `ratatui`).
- **[jellyflow](https://github.com/Latias94/jellyflow)** — renderer-agnostic, synchronous Rust node-graph and spatial-knowledge canvas engine for shader graphs, workflows, and mindmaps on desktop and WebAssembly.
- **[mdstream](https://github.com/Latias94/mdstream)** — streaming-first Markdown middleware for incremental LLM output in Rust UIs.

### Game and graphics

- **[nara](https://github.com/Latias94/nara)** — open-source Rust 2D/3D game engine for desktop and WebGPU with stylized PBR and painterly rendering.
- **[baozi](https://github.com/Latias94/baozi)** — pure-Rust (`#![forbid(unsafe_code)]`) 3D asset preprocessing, procedural modeling, SimReady physics, and diagnostics (Rust / Python / WebAssembly).
- **[dopesheet](https://github.com/Latias94/dopesheet)** — pure-Rust `#![no_std]` headless nonlinear timeline sequencer, dope sheet, and F-Curve curve-editor engine.
- **[tex-packer](https://github.com/Latias94/tex-packer)** — deterministic, GPU-aware texture atlas compiler, `#![no_std]` 2D packing kernel, dynamic runtime GPU atlas allocator, CLI, and desktop Inspector.
- **[boxdd](https://github.com/Latias94/boxdd)** — safe Box2D v3 bindings with Bevy integration and browser examples.
- **[boxddd](https://github.com/Latias94/boxddd)** — experimental, engine-agnostic Rust bindings for Box3D and the 3D sibling of `boxdd`.
- **[asset-importer](https://github.com/Latias94/asset-importer)** — high-level Assimp bindings for practical 3D asset import and export.
- **[unity-asset](https://github.com/Latias94/unity-asset)** — parsers and extraction tools for Unity YAML and binary asset formats.
- **[spine2d](https://github.com/Latias94/spine2d)** — an experimental pure-Rust Spine 4.3 runtime for native, web, and Bevy.
- **[renderdog](https://github.com/Latias94/renderdog)** — RenderDoc capture, automation, and MCP tooling for graphics debugging.

### Agent and developer tools

- **[dev-skills](https://github.com/Latias94/dev-skills)** — reusable Codex skills and engineering workflows for large codebases.
- **[jsonrepair](https://github.com/Latias94/jsonrepair)** — a low-dependency Rust library and CLI for repairing malformed JSON.
- **[siumai](https://github.com/YumchaLabs/siumai)** — a type-safe, unified Rust API for multiple LLM providers.

## How I work

AI is part of my development workflow for exploration, tests, documentation, and repetitive implementation. Architecture, priorities, tradeoffs, maintainability, and product taste still require human judgment.

My game-development background shapes the problems I choose: editor workflows, rendering, runtime behavior, content pipelines, debugging, and the tools that connect them.

## Support

All sponsorships are voluntary and greatly appreciated. If my open-source work is useful to you, you can support ongoing development on [Patreon](https://www.patreon.com/cw/Latias94).
