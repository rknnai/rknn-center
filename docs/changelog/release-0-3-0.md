# RKNN Center 0.3.0

[中文](release-0-3-0.cn.md)

## New features

- Add Runtime memory diagnostics, probe suppression after five consecutive failures, health-based lease revocation and manual RK182x reset recovery. Reject reset while a device has an active lease.
- Add model performance testing through the Benchmark application, with model selection, device preflight, managed deployment, cancellable tasks and JSON result export. Support RKNN2/RKLLM board tests and RK182x host execution with paired graph and weight files. Reports show latency, throughput and available resource measurements; missing measurements remain explicit.
- Unify the application directory and overview around registered applications. Open tools from the directory and enter a service's detail page after it reaches running. Keep opened applications accessible through temporary sidebar entries; closing an entry closes its page and invokes the application's optional cleanup callback. Llama uses that callback to stop its service.
- Add caller-owned raw device telemetry recording and current CPU/NPU frequency display. Benchmark reuses these observations for RK182x resource statistics.
- Automatically initialize supported Linux ARM64 boards discovered through ADB using verified headless Gateway assets. Check available space, support temporary-storage fallback, show deployment status and offer explicit retries for failed or conflicting deployments.
- Add model CLI commands `list`/`ls`, `pull`, `show` and `rm`, with foreground refresh/download progress. Extend service launch and status controls, including waiting for readiness and opening llama.cpp after launch. Keep the Gateway alive until explicitly shut down.
- Add local model import with directory inspection, editable metadata, managed file copying, task progress and cleanup on failure or cancellation. Copy only regular files directly in the selected directory; do not recurse into subdirectories.

- Recognize native RKNN3/RKNPU3 devices such as RK3572 over ADB, alongside RKNN2 ADB devices and RK182x USB/PCIe devices. Select Benchmark executors by transport and keep ADB telemetry separate from transfer-device observations.

## Improvements and fixes

- Request RKNN3 service startup when an installed Runtime is ensured or automatic installation completes. Linux delegates to systemd without a hard Gateway dependency; Windows starts the transfer proxy when absent. Startup failures are logged independently of installation health.
- Recover Linux llama.cpp model switching by handling service startup races. Create separate process logs for each llama.cpp and RKLLM service launch, show concise RKLLM service failures, and remove deleted default service instances.

- Generate RKNN3 Benchmark synthetic inputs using typed numeric ranges and SDK model-test control-tensor rules instead of arbitrary bytes. Allocate and bind per-core KV cache required by the model.

- Build automatic board deployment bundles from the complete normal runtime distribution, including reset and future helpers without a separate board file list. Preserve Desktop exclusion and payload integrity checks.
- Refresh devices through equal persistent workers, dispatching from start times at the internal interval (one second by default). Skip busy workers without backlog and publish each completed result independently. Runtime startup/query use a three-second budget and ADB observations retain one-second budgets; SMI keeps native SDK timeouts.
- Detect native SMI USB topology changes on Linux and Windows. Drain in-flight reads before rebuilding sessions, retain existing devices after failed enumeration, and use bounded recovery to collect cards that become ready in batches behind a USB HUB.
- Complete selected-card reset and firmware recovery, including cleanup waiting, unique firmware selectors and bounded Linux PCIe re-enumeration. Preserve active-lease rejection.
- Attribute plugin diagnostics, Operation outcomes and task outcomes to their own managed files. Default to INFO with a persistent live capture-level control in Diagnostics, independent of export filters. Keep routine ADB scans and polling details at TRACE, propagate producers into workers/callbacks, recover removed log directories and report write failures explicitly.
- Stream filtered diagnostic exports in chronological order without the global 50,000-record cutoff. Synchronize remote exports to the local computer; oversized artifacts fail explicitly instead of silently publishing partial reports.
- Apply manually edited managed paths after Gateway restart, with notices matching the effective in-memory paths. Automatic recovery may immediately adopt a verified Runtime installation when the effective Runtime path is absent or unusable. Show the short build revision on version hover, including tracked modifications with a `-dirty` suffix. Make the Linux system data root browsable without making it writable to ordinary users.
- Show sampled maximum CPU/NPU utilization in RK182x Benchmark results using the existing telemetry sources. Keep sidebar selection and close-button hover behavior consistent across applications, and show device occupation through a notification.
- Localize the target selector, deployment status and retry menus in Chinese and English, including live language changes.
- Restore remote overview reads with the declared application permission.
- Update the bundled Linux x86_64, Linux ARM64 and Windows Runtime installers to 1.2.0, with matching checksums and installation/package verification.
- Improve Windows Runtime installation detection by reading live metadata as UTF-8 and retrying verification after installer completion. Rescan installation locations at startup and recover from a stale saved path after Runtime is reinstalled elsewhere, while preserving valid selections and pending manual path edits.
- Renew Benchmark's execution timeout when valid progress arrives, so long tests that continue reporting progress are not stopped by a fixed overall deadline.
- Improve model download size and remaining-time feedback, preserve verified model details across refreshes, and retry failed Hugging Face repositories without discarding successful catalog results.
- Resolve same-name CLI model candidates by compatible device before comparing versions. Require an explicit selection for ambiguous cross-device candidates instead of choosing the globally newest version.
- Cancel paused model downloads by exact model and version identity, clean up matching recovery state and protect completed files. Skip catalog repositories without formal versions and deduplicate model-type filters across case variants.
- Improve local model deletion and combined-device import metadata. Localize and deduplicate device error notifications, and select the device associated with the current route in overview.
- Use the shared API service settings dialog, keep dialog actions visible and improve desktop close and resize handling.

## Development and release

- Support isolated concurrent CI workers, private task access, cancellation and retention controls, worker assignment observation and local administrative draining.
- Define test isolation and flaky-test review requirements; preserve Gateway task identity and clean up controlled ADB fixtures.
- Derive product and packaging versions from the canonical workspace declaration and require signed APT repository publication by default.

## Compatibility and validation

- Migrate scripts using the old `rkllm3-server` and `llama-server` command trees to `rknn-center run <model>`, `ps`, `launch`, `stop <model>` and `stop llama`. Public shortcuts from Device, Desktop, Diagnostics, Remote, Settings and Task are narrowed; consult current command help. Internal `task show` remains available for progress observation.
- Llama changes its plugin identity from `rknn3-llama-server` to `rknn3-application-llama` and its capability from `llama-server@1` to `llama.server@1`. Direct callers must replace `llama_server.status/start/stop` with `application_llama.status/start/stop`. The old standalone `llama_server.overview` is removed without a one-to-one renamed Operation; update integrations to the application contribution model.

- Benchmark now uses the `rknn3-application-benchmark` plugin identity and `application_benchmark.*` Operation namespace. Automation using the preceding experimental Benchmark identity or namespace must update its calls.
- Log capture defaults to INFO and supports a live minimum of TRACE through ERROR through Settings; the legacy `RKNN3_CENTER_LOG_LEVEL` override is ignored. Capture and export severity selections are independent. INFO level-change records obey the newly selected threshold. Rotation and retention still bound stored history, and each exported artifact retains the explicit 16 MiB transfer budget.
- Bundling Runtime 1.2.0 changes the installer offered when Runtime is missing; it does not add an update action for an already installed Runtime.
- Benchmark measurements depend on compatible models, drivers and Runtime packages. Synthetic inputs do not establish model correctness. Board deployment requires the documented board environment; this record does not certify native installation, hardware tests, signing or publication acceptance.
