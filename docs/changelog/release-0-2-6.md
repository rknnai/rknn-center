# RKNN3 Center 0.2.6

[中文](release-0-2-6.cn.md)

This is the first recorded version and documents the implemented feature baseline at 0.2.6, rather than changes from an undocumented earlier release. The two version patches synchronize the workspace and derived values; the capabilities below summarize the integrated source, not features introduced solely by those patches. No public release date or platform qualification is implied.

## Desktop and CLI

- Tauri 2 desktop with plugin pages for Overview, Devices, Models, API Service, Applications, and Settings. GUI and CLI share the Operation contracts, and the CLI supports command discovery, human-readable output, and `--json` (`--output json` compatibility). See [CLI output](../cookbook/dev-cli-output.md).
- Native directory selection and opening authorized storage directories in the system file browser; application and Runtime versions are available in About. See [desktop contracts](../../crates/plugins/desktop/docs/api.md).
- Long-running work uses managed tasks with progress, phase, speed/ETA where available, cancellation, and observable terminal outcomes. See [task execution](../design/dev-managed-task-execution.md).

## Devices

- RK182x USB and PCIe discovery, manual re-enumeration, automatic monitoring, and configurable refresh intervals. Device views show identity, transport, availability, firmware, and telemetry such as utilization, temperature, memory, and power when reported by the provider.
- Per-core memory reporting and exclusive device leases for managed inference services, including renewal and cleanup when a service stops or a device becomes unavailable.
- Discovery can remain available through SMI while Runtime is unavailable; Runtime-backed data requires a healthy installation. Permission failures are reported explicitly. See [Device API](../../crates/plugins/device/docs/api.md).

## Models

- A merged catalog from Lenovo and public `RKNNAI/RK182*` ModelScope repositories, durable catalog caching, background refresh, source/type filtering, local availability, chip compatibility, and structured Runtime requirements. ModelScope selects the highest strict `vX.Y.Z` tag and isolates repository failures; compatibility uses supported-chip metadata with repository-name fallback.
- Task-backed model downloads with per-file progress, speed and ETA, conflict checks, pause/resume, cancel-and-delete, interrupted-download recovery, planned-file verification, and optional SHA-256 checking. ModelScope downloads retain the selected repository, revision, and model path.
- Scan, verify, delete, and open local model directories under the configured model root. Source-specific directory names prevent equal display names from overwriting each other; active downloads protect their directories against deletion. See [Model API](../../crates/plugins/model/docs/api.md) and [provider setup](../../crates/plugins/model/docs/setup.md).

## Runtime and settings

- Persisted settings with schema validation and reset, configurable model/log/cache locations, native directory selection, Runtime path detection, and read-only version information. Linux ARM64 can use an existing writable `/userdata/models` as its default model directory.
- RKNN3 Runtime health checks and installation from the bundled, target-matched installer through a foreground managed task, with visible installation state and retry after failure. This baseline does not provide online Runtime downloads, version selection, or Runtime updates. See [Settings API](../../crates/plugins/settings/docs/api.md).

## Inference services and applications

- RKLLM3 API service configuration, complete local LLM/VLM model selection, required device allocation, start/stop, readiness checks, status, service addresses, and logs. Cleanup releases the owned process and leases on stop, prerequisite loss, or host shutdown. See [RKLLM3 Server API](../../crates/plugins/rkllm3-server/docs/api.md).
- A bundled llama.cpp-compatible proxy and embedded Web UI for applications, forwarding inference to the managed RKLLM3 service with model switching. Proxy start/stop and status are managed by the Llama plugin; a usable RKLLM3 backend is required. See [Llama Server API](../../crates/plugins/application/docs/api.md) and [proxy design](../../crates/applications/llama-server/docs/design.md).
- Overview composes device, Runtime, API service, and application summaries with automatic refresh and provider-local failure handling. See [Overview design](../../crates/plugins/overview/docs/design.md).

## Targets and prerequisites

- Build/package targets are Windows x86_64 Setup EXE, Debian 12 x86_64 DEB, and Debian 12 ARM64 DEB. Packages preserve the application, gateway, helpers, proxy, and private dependency layout. Windows requires WebView2 Evergreen; Linux requires the declared desktop libraries and a graphical session for GUI use. See [package workflow](../cookbook/package-release.md).
- Device functions require appropriate RK182x hardware and access permissions; inference requires compatible complete models and a healthy Runtime. Model downloads require network/provider access and a working helper. Models are downloaded separately from the Center installer.
- This capability record is separate from cold-container CI, real-device verification, clean-target installation/upgrade/uninstall, signing, and publication approval. Follow the [release evidence path](../../README.md) for release qualification.
