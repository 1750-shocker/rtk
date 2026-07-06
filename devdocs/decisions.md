# Technical Decisions

| Date | Decision | Reason |
|------|----------|--------|
| 2026-06-23 | Use `.omp/AGENTS.md` as the OMP-native project context file. | OMP docs identify `.omp/AGENTS.md` as the highest-priority native project context format, loaded automatically for future sessions. |
| 2026-06-23 | Treat current Pi support as adjacent but not native OMP support. | Source installs Pi extensions to `.pi/extensions` or `~/.pi/agent/extensions`, while OMP native extension discovery uses `.omp/extensions` and `~/.omp/agent/extensions`. |
| 2026-06-23 | Prefer a thin OMP extension that delegates to `rtk rewrite`. | Existing architecture keeps all rewrite logic in `src/discover/registry.rs`; every adapter should remain a thin shell/plugin/extension delegate. |
