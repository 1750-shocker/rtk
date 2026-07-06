# Current Progress

## Status: Phase 1 - Complete

## Last Updated

2026-06-23

## Last Session Summary

Explored rtk without changing business code. Confirmed it is a Rust CLI proxy that filters and compresses command output for AI coding agents, with command routing in `src/main.rs`, filters in `src/cmds/`, rewrite logic in `src/discover/`, installation/integrity in `src/hooks/`, deployed adapters in `hooks/`, and analytics in `src/analytics/`.

## Completed

- Identified stack: Rust 2021 CLI, Clap, anyhow, serde/serde_json, rusqlite, regex/lazy_static, TOML filters, TypeScript/Python/shell hook artifacts.
- Identified package/build/test flow from `Cargo.toml`, `README.md`, `CONTRIBUTING.md`, and `CLAUDE.md`.
- Mapped the core data flow: agent hook/plugin -> `rtk rewrite` -> registry -> `rtk <tool>` -> command filter -> tracking DB -> analytics.
- Reviewed existing agent support: Claude Code, Copilot, Cursor, Gemini CLI, OpenCode, OpenClaw, Pi, Hermes, Cline/Roo, Windsurf, Codex, Kilo Code, Antigravity.
- Confirmed no native OMP adapter exists by name: no `AgentTarget::Omp`, no `hooks/omp/`, no documented `rtk init --agent omp`.
- Confirmed the existing Pi adapter is not OMP-native: it installs to `.pi/extensions` or `~/.pi/agent/extensions`, while OMP native extension discovery uses `.omp/extensions` and `~/.omp/agent/extensions`.
- Created `.omp/AGENTS.md` so future OMP sessions load project-specific guidance automatically.

## In Progress

- Assess whether OMP support should reuse the Pi extension code or become a separate OMP adapter.

## Next Steps

1. Decide integration shape: `--agent omp`, `--omp`, or update `--agent pi` to install into OMP-native paths.
2. If implementing OMP support, create an OMP-native extension artifact that imports from `@oh-my-pi/pi-coding-agent` and delegates to `rtk rewrite`.
3. Add install/uninstall tests for `.omp/extensions/rtk.ts` and `~/.omp/agent/extensions/rtk.ts`.
4. Update `README.md`, `hooks/README.md`, `src/hooks/README.md`, and `docs/guide/getting-started/supported-agents.md`.

## Known Issues / Unknowns

- The installed local `rtk --version` output was `0.38.0`, while `Cargo.toml` declares repo version `0.42.4`; CLI help observed from the installed binary may be stale relative to source.
- OMP docs say legacy `@earendil-works/*` imports are rewritten by the loader, but current examples prefer `@oh-my-pi/pi-coding-agent`; a new adapter should use the current import path.
- OMP docs say `.pi/extensions` is not a native extension root, so current `rtk init --agent pi` output is insufficient for OMP-native auto-discovery unless OMP is launched with explicit extension paths or legacy compatibility outside the documented native roots.

## Notes for Next Session

Read `.omp/AGENTS.md` first, then this file. Do not assume the Pi adapter equals OMP support. Verify current source before editing because this repository's installed `rtk` binary may lag behind the checkout.
