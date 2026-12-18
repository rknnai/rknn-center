# RKNN Center 0.4.0

[中文](release-0-4-0.cn.md)

## New features

- Add macOS (Intel x86_64 and Apple Silicon ARM64) RKNN2 client support, including cross-built executables, verified application archives, bundled universal ADB fallback, native title bar, native macOS storage defaults, login startup, online model downloads, and board deployment assets in the five-target release workflow.
- Recognize RKNN3 devices from ADB platform IPC evidence and route qualified ADB boards to the interactive shell across NPU generations while keeping the RK182x Runtime console.
- Select compatible Runtime cards for RKLLM3 API services from model compatibility metadata, with RK1820 leases falling back to RK1828 when needed and RK1828-only shortages reporting explicit errors. Support stopping and deleting API services while startup is still in progress.
- Display live SMI refresh status in Device management, and add controlled model and configuration selection menus across RKLLM3 API services, Settings, Model, Benchmark, and the environment selector.
- Introduce automatic plugin-owned backend discovery and dependency-ordered initialization, revocable frontend registration lifecycles, and generated provider facades across Core, Gateway, Desktop, and the frontend shell.
- Route Gateway management and plugin inventory commands through Operations (`gateway.*` and `plugin.*`), add multiword CLI operation aliases, and bound completed task history with explicit consumer result release across ADB, Device, Remote, Benchmark, Model, Settings, and Diagnostics.

## Improvements and fixes

- Center the target selector in the title bar, unify CPU and NPU load typography, disable path reset for default Settings paths, localize concise Settings errors, and support legacy WebKit choice controls.
- Allow missing directory revisions during ModelScope model catalog inspection, scope catalog evidence to the configured model root, retain imported models and download state across partial or failed catalog refreshes, simplify download failure messages, and honor download marker worker stop.
- Bound SMI session reconstruction on topology changes, honor ADB discovery deadlines in Remote, finish cancelled ADB shell workers cleanly, release preference locks on exit, shorten preference lock scopes, and publish Core task transitions in order.
- Use static Operation names for RKLLM3 instance actions, treat Linux file-chooser dismissal as cancellation, filter native desktop close events before lookup, hand off synchronous Gateway shutdown cleanly, and preserve shutdown replies through listener cleanup.
- Refresh bundled Runtime 1.2.0 installers and Benchmark board executors, and update official Tauri desktop dependencies.

## Development and release

- Complete plugin-owned development integration: each plugin declares its own verification stages, browser test scenarios, native build/stage/verify artifacts, SDK inputs, package installation policies, and source preparation recipes.
- Prepare verified macOS cross-compilation inputs and pinned SDK/LLVM tools through managed bootstrap, schedule builds and packaging across five targets with continuous worker-slot refilling, show live terminal compiler progress, and publish verified release guides and history.
- Enforce full capability routing verification, explicit plugin ownership scopes, minimal patch review by impact, and unmerged-change revision folding, while stabilizing host-load-sensitive test fixtures across the workspace.

## Compatibility and validation

- macOS builds deliver RKNN2/ADB client capabilities (excluding RK182x Runtime coprocessor execution) and depend on the verified cross-compilation SDK and bundled universal ADB inputs.
- Automatic plugin discovery and package projection require every plugin and application to declare its manifest, backend entry, development stages, and artifact inventory; legacy hardcoded provider lists are removed.
