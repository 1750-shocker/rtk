# Development Plan

## Phase 1: Project Context

- [x] Identify tech stack, package manager, build command, and test command.
- [x] Map repository structure, core modules, entry points, and data flow.
- [x] Identify coding style, testing style, and error handling conventions.
- [x] Assess existing coding-agent adapters.
- [x] Determine whether native OMP support exists.

## Phase 2: OMP Adapter Design

- [ ] Decide whether OMP support should be a new `AgentTarget::Omp`, an alias/migration of `Pi`, or an additional install mode under the existing Pi adapter.
- [ ] Validate the OMP extension API expected import path and event names against current OMP docs and runtime.
- [ ] Define install paths for project-local and user-global OMP extensions: `.omp/extensions/rtk.ts` and `~/.omp/agent/extensions/rtk.ts`.
- [ ] Define uninstall and dry-run behavior matching existing init flows.

## Phase 3: OMP Adapter Implementation

- [ ] Add or adapt the TypeScript extension artifact under `hooks/`.
- [ ] Add Rust init/uninstall plumbing in `src/hooks/init.rs` and CLI routing in `src/main.rs`.
- [ ] Update user docs and hook docs for OMP support.
- [ ] Add tests for install path resolution, dry-run, uninstall, and extension content.

## Phase 4: Verification

- [ ] Run targeted Rust tests for changed init/adapter code.
- [ ] Run `rtk cargo fmt --all --check`.
- [ ] Run `rtk cargo clippy --all-targets` if Rust code changed.
- [ ] Run `rtk cargo test` or narrower equivalent if the change is small and isolated.
